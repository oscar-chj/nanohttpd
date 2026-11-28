The server uses one listener thread that accepts connections, and each accepted connection gets its own new worker thread. Nothing is pooled, and nothing caps the number of threads. This is from reading the code; I did not run the server.

**Threads**

1. **"NanoHttpd Main Listener"** is created in `NanoHTTPD.start(timeout, daemon)`. It runs a `ServerRunnable`, which binds the server socket and then loops on `accept()`. `start()` waits until the bind succeeds or fails, and rethrows a bind failure. The thread is a daemon by default (`start()` calls `start(timeout)`, which calls `start(timeout, true)`).

2. **"NanoHttpd Request Processor (#N)"** is created by `DefaultAsyncRunner.exec()`. The listener thread calls `exec()` for each accepted socket. `exec()` adds the `ClientHandler` to a synchronized `running` list, then creates and starts a new daemon thread. `#N` is a request counter.

**Flow for each connection**

`ServerRunnable.run()` accepts a socket, applies the read timeout (`SOCKET_READ_TIMEOUT`, 5000 ms, when started through `start()`), gets the input stream, and calls `httpd.asyncRunner.exec(httpd.createClientHandler(...))`. The listener then goes straight back to `accept()`, so it never waits on request processing. Concurrency comes from the number of live worker threads.

**Worker lifetime**

`ClientHandler.run()` builds an `HTTPSession` and calls `session.execute()` in a loop while the socket is open, which supports keep-alive. When a read fails, `HTTPSession.execute()` turns the `IOException` into `SocketException("NanoHttpd Shutdown")`. `ClientHandler` treats that as a normal exit. The `finally` block closes the streams and socket, then calls `asyncRunner.closed(this)` to remove the handler from the running list. An idle keep-alive connection therefore holds its thread for up to about 5 seconds.

**Stopping**

`NanoHTTPD.stop()` does three things:
1. It closes the server socket. The blocked `accept()` throws, and `ServerRunnable` exits because the socket is closed.
2. It calls `asyncRunner.closeAll()`, which closes the input stream and socket of every running `ClientHandler`. Blocked reads in the workers fail and the workers exit through the shutdown path.
3. It calls `join()` on the listener thread only. Worker threads are not joined, so `stop()` can return while some workers are still finishing.

`closeAllConnections()` just calls `stop()`, so it also shuts down the listener.

**Things to know**

- **No thread limit.** Each connection creates a new thread, so many simultaneous connections create many threads. To bound this, supply a pooled `IAsyncRunner` through `setAsyncRunner()`.
- **Possible race in `stop()`.** The listener may accept a socket just before the server socket closes. If `closeAll()` runs before the listener calls `exec()`, that socket is not in the running list and is not closed. Its worker then runs until the 5-second read timeout. I found this by reading the code and did not reproduce it.

Key files (under `core/src/main/java/org/nanohttpd/protocols/http/`): `NanoHTTPD.java` (`start`, `stop`, `createClientHandler`), `ServerRunnable.java` (accept loop), `ClientHandler.java` (per-connection loop and cleanup), `HTTPSession.java` (`execute`, which converts read errors), `threading/DefaultAsyncRunner.java` (thread creation and tracking), `threading/IAsyncRunner.java` (the pluggable strategy).
