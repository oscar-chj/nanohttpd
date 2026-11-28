### How NanoHTTPD Handles Multiple Clients Concurrently

NanoHTTPD uses a **one-thread-per-connection** model (customizable via the `IAsyncRunner` strategy, defaulting to `DefaultAsyncRunner`):

1. **Accept loop**: In `ServerRunnable.run()` (`core/src/main/java/org/nanohttpd/protocols/http/ServerRunnable.java`), the main listener thread binds `myServerSocket` and loops on `httpd.getMyServerSocket().accept()` while `!httpd.getMyServerSocket().isClosed()`.
2. **Dispatch per client**: For each accepted `Socket` (`finalAccept`), `ServerRunnable` applies `finalAccept.setSoTimeout(this.timeout)` (if `timeout > 0`; default `NanoHTTPD.SOCKET_READ_TIMEOUT = 5000` ms), creates a `ClientHandler` via `httpd.createClientHandler(finalAccept, inputStream)`, and passes it to `httpd.asyncRunner.exec(...)`.
3. **Concurrent execution**: `DefaultAsyncRunner.exec(ClientHandler)` (`core/src/main/java/org/nanohttpd/protocols/http/threading/DefaultAsyncRunner.java`) spawns and starts a new `Thread` immediately and returns, allowing `ServerRunnable` to go right back to `accept()` while each client is served on its own thread.
4. **Keep-alive per connection**: On that client thread, `ClientHandler.run()` (`core/src/main/java/org/nanohttpd/protocols/http/ClientHandler.java`) creates an `HTTPSession` and loops `while (!this.acceptSocket.isClosed()) { session.execute(); }`, handling multiple sequential HTTP/1.1 keep-alive requests on the same connection. (In `NanoWSD` / `WebSocket`, an upgraded WebSocket connection stays on this same `ClientHandler` thread inside `WebSocket.readWebsocket()`.)
5. **Customizability**: Callers can replace the default thread-per-connection runner via `NanoHTTPD.setAsyncRunner(IAsyncRunner)` (`core/src/main/java/org/nanohttpd/protocols/http/NanoHTTPD.java`).

---

### Which Threads Exist & Who Creates Them

1. **Listener thread (`"NanoHttpd Main Listener"`)**
   - **Created & started by**: `NanoHTTPD.start(final int timeout, boolean daemon)` (`core/src/main/java/org/nanohttpd/protocols/http/NanoHTTPD.java:600-621`).
   - **Runnable**: `ServerRunnable` (created via `createServerRunnable(timeout)`).
   - **Daemon mode**: Controlled by the `daemon` parameter (`start()` and `start(timeout)` pass `true`; `ServerRunner.executeInstance()` in `core/src/main/java/org/nanohttpd/util/ServerRunner.java` passes `false`).
   - `start(...)` waits in a `Thread.sleep(10L)` loop until `serverRunnable.hasBinded()` is true or `serverRunnable.getBindException()` is non-null.

2. **Client / request processor threads (`"NanoHttpd Request Processor (#<requestCount>)"`)**
   - **Created & started by**: `DefaultAsyncRunner.exec(ClientHandler)` -> `DefaultAsyncRunner.createThread(ClientHandler)` (`core/src/main/java/org/nanohttpd/protocols/http/threading/DefaultAsyncRunner.java:78-89`), called from `ServerRunnable.run()` on each accepted socket.
   - **Runnable**: `ClientHandler`.
   - **Daemon mode**: Always daemon (`t.setDaemon(true)`).
   - **Tracking**: `DefaultAsyncRunner` adds each `ClientHandler` to `running` (`Collections.synchronizedList(new ArrayList<ClientHandler>())`) before starting the thread, and removes it in `ClientHandler.run()`'s `finally` block via `httpd.asyncRunner.closed(this)`.

---

### How They Are Stopped

#### Server shutdown (`NanoHTTPD.stop()` / `NanoHTTPD.closeAllConnections()`)
`NanoHTTPD.stop()` (`core/src/main/java/org/nanohttpd/protocols/http/NanoHTTPD.java:626-636`) performs shutdown in three steps:
1. **Unblock and stop the listener thread**: Calls `safeClose(this.myServerSocket)`. Closing the `ServerSocket` causes any blocked `accept()` in `ServerRunnable.run()` to throw `IOException` (caught and logged at `Level.FINE`), and the loop condition `!httpd.getMyServerSocket().isClosed()` becomes false, so `ServerRunnable.run()` exits.
2. **Close all active client handlers**: Calls `this.asyncRunner.closeAll()`. `DefaultAsyncRunner.closeAll()` iterates over a copy (`new ArrayList<ClientHandler>(this.running)`) and calls `clientHandler.close()` on each.
   - `ClientHandler.close()` (`ClientHandler.java:62-65`) calls `NanoHTTPD.safeClose(this.inputStream)` and `NanoHTTPD.safeClose(this.acceptSocket)`.
   - Closing the socket/input stream unblocks any read in `HTTPSession.execute()` (where an `IOException` on `inputStream.read(...)` closes the streams and throws `SocketException("NanoHttpd Shutdown")`) and terminates the `while (!this.acceptSocket.isClosed())` loop in `ClientHandler.run()`.
   - `ClientHandler.run()`'s `finally` block closes `outputStream`, `inputStream`, and `acceptSocket`, and calls `httpd.asyncRunner.closed(this)` to remove itself from `running`, after which the thread exits.
3. **Wait for the listener thread**: `NanoHTTPD.stop()` calls `this.myThread.join()` (if `this.myThread != null`). Note that it joins only the listener thread (`myThread`), not the individual daemon client processor threads.

#### Normal per-client termination (without server shutdown)
A client thread also finishes on its own when:
- Keep-alive is false or `Response.isCloseConnection()` is true (`HTTPSession.execute()` throws `SocketException("NanoHttpd Shutdown")`),
- The client closes the connection (`inputStream.read(...) == -1` in `HTTPSession.execute()`), or
- A read times out (`SocketTimeoutException` from `setSoTimeout`, caught silently in `ClientHandler.run()`), triggering the `finally` cleanup.