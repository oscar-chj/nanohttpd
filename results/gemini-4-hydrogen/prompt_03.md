Here is the ordered trace of an HTTP GET request from `NanoHTTPD.start()` to the bytes written to the socket, naming each class and method (all under `core/src/main/java/org/nanohttpd/protocols/http/`):

### 1. Server startup & listener binding
1. `NanoHTTPD.start()` -> `NanoHTTPD.start(int timeout)` (`SOCKET_READ_TIMEOUT = 5000`) -> `NanoHTTPD.start(int timeout, boolean daemon)` (`daemon = true`) (`NanoHTTPD.java`)
   - `NanoHTTPD.getServerSocketFactory()` -> `DefaultServerSocketFactory.create()` creates an unbound `ServerSocket` (`myServerSocket`), then `setReuseAddress(true)` is called.
   - `NanoHTTPD.createServerRunnable(int timeout)` instantiates `ServerRunnable`.
   - Starts `myThread` (`"NanoHttpd Main Listener"`) running `ServerRunnable` and waits until `ServerRunnable.hasBinded()` is true (or `getBindException()` is non-null).
2. `ServerRunnable.run()` (`ServerRunnable.java`)
   - Binds `myServerSocket.bind(...)` and sets `hasBinded = true`.

### 2. Connection acceptance & worker thread dispatch
3. `ServerRunnable.run()` (accept loop while `!myServerSocket.isClosed()`)
   - `ServerSocket.accept()` blocks and returns the client `Socket` (`finalAccept`).
   - Calls `finalAccept.setSoTimeout(timeout)` and `finalAccept.getInputStream()`.
   - Calls `NanoHTTPD.createClientHandler(Socket, InputStream)` -> instantiates `ClientHandler`.
   - Calls `DefaultAsyncRunner.exec(ClientHandler)` (via `httpd.asyncRunner.exec(...)`, `DefaultAsyncRunner.java`).
4. `DefaultAsyncRunner.exec(ClientHandler)`
   - Registers the handler in `running`, calls `DefaultAsyncRunner.createThread(ClientHandler)` (`"NanoHttpd Request Processor (#N)"`), and calls `Thread.start()`.

### 3. Session setup & HTTP GET request parsing
5. `ClientHandler.run()` (`ClientHandler.java`)
   - Calls `acceptSocket.getOutputStream()` to obtain `outputStream`.
   - Calls `NanoHTTPD.getTempFileManagerFactory()` -> `DefaultTempFileManagerFactory.create()` -> instantiates `DefaultTempFileManager`.
   - Instantiates `HTTPSession` (`new HTTPSession(httpd, tempFileManager, inputStream, outputStream, acceptSocket.getInetAddress())`), wrapping `inputStream` in a `BufferedInputStream` (`BUFSIZE = 8192`).
   - Loops `while (!acceptSocket.isClosed())` calling `HTTPSession.execute()`.
6. `HTTPSession.execute()` (`HTTPSession.java`)
   - Marks `inputStream` (`mark(8192)`) and reads bytes into `buf` in a loop, calling `HTTPSession.findHeaderEnd(byte[], int)` until `\r\n\r\n` (or `\n\n`) is found (`splitbyte`).
   - Resets and skips to `splitbyte` if extra bytes were read (`inputStream.reset()`, `inputStream.skip(splitbyte)`).
   - Wraps header bytes in a `BufferedReader` and calls `HTTPSession.decodeHeader(BufferedReader, Map, Map, Map)`:
     - Reads the request line (`GET /path?query HTTP/1.1`).
     - If `?` is present, calls `HTTPSession.decodeParms(String, Map)` (which uses `NanoHTTPD.decodePercent(String)`) and decodes the URI path with `NanoHTTPD.decodePercent(String)`.
     - Parses `protocolVersion` and reads header lines into `this.headers` with lowercased keys.
   - Records `remote-addr` and `http-client-ip` in `this.headers`.
   - Calls `Method.lookup(String)` (`Method.java`) -> resolves `Method.GET`.
   - Instantiates `CookieHandler(Map)` (`CookieHandler.java`) to parse the `cookie` request header.
   - Determines `keepAlive` from `protocolVersion` (`"HTTP/1.1"`) and the `connection` header.

### 4. Request handling & Response construction
7. `NanoHTTPD.handle(IHTTPSession)` (`NanoHTTPD.java`, called by `HTTPSession.execute()`)
   - Iterates `interceptors` calling `IHandler.handle(IHTTPSession)`; if none returns a `Response`, calls `httpHandler.handle(IHTTPSession)`.
   - The default `httpHandler` (anonymous `IHandler` created in `NanoHTTPD`'s constructor) calls `NanoHTTPD.serve(IHTTPSession)` (or a subclass's overridden `serve(IHTTPSession)`), which constructs and returns a `Response` (typically via `Response.newFixedLengthResponse(...)` or `Response.newChunkedResponse(...)`).

### 5. Response preparation & writing bytes to the socket
8. Back in `HTTPSession.execute()`:
   - `CookieHandler.unloadQueue(Response)` -> `Response.addCookieHeader(String)`.
   - `Response.setRequestMethod(Method.GET)`.
   - `Response.setUseGzip(false)` if request `accept-encoding` is null or lacks `"gzip"`.
   - `Response.setKeepAlive(boolean)`.
   - Calls `Response.send(OutputStream)` (`Response.java`) with the socket's `outputStream`.
9. `Response.send(OutputStream)` (`Response.java`)
   - Resolves encoding via `ContentType` (`new ContentType(mimeType).getEncoding()`) and creates `PrintWriter` -> `BufferedWriter` -> `OutputStreamWriter` -> `outputStream`.
   - Writes the status line `"HTTP/1.1 <status> \r\n"`.
   - Writes headers via `Response.printHeader(PrintWriter, String, String)`: `Content-Type`, `Date`, custom `header` entries, `Set-Cookie` entries, and `Connection`.
   - Checks `Response.getHeader(String)` and `Response.useGzipWhenAccepted()`:
     - If gzip is enabled: writes `Content-Encoding: gzip` and calls `Response.setChunkedTransfer(true)`.
   - Since `requestMethod != Method.HEAD`:
     - If `chunkedTransfer` is true: writes `Transfer-Encoding: chunked`.
     - Else if not gzip: calls `Response.sendContentLengthHeaderIfNotAlreadyPresent(PrintWriter, long)`, which writes `Content-Length: <size>\r\n` if not already set.
   - Appends `"\r\n"` and calls `PrintWriter.flush()`, pushing the status line and header bytes to the socket `OutputStream`.
   - Calls `Response.sendBodyWithCorrectTransferAndEncoding(OutputStream, long)`:
     - If `chunkedTransfer`: wraps `outputStream` in `ChunkedOutputStream`, calls `Response.sendBodyWithCorrectEncoding(ChunkedOutputStream, -1)`, then `ChunkedOutputStream.finish()` (writes `"0\r\n\r\n"` to `out`).
     - Else: calls `Response.sendBodyWithCorrectEncoding(outputStream, pending)`.
   - `Response.sendBodyWithCorrectEncoding(OutputStream, long)`:
     - If `useGzipWhenAccepted()`: wraps the stream in `GZIPOutputStream`, calls `Response.sendBody(GZIPOutputStream, -1)`, then `GZIPOutputStream.finish()`.
     - Else: calls `Response.sendBody(outputStream, pending)`.
   - `Response.sendBody(OutputStream, long)`:
     - Reads up to 16 KB buffers from `this.data.read(...)` and writes them via `outputStream.write(byte[], int, int)`:
       - Direct socket `OutputStream.write(...)` for fixed-length non-gzip responses.
       - `ChunkedOutputStream.write(byte[], int, int)` (`ChunkedOutputStream.java`) for chunked responses, writing `<hex-len>\r\n`, payload bytes, and `\r\n` to the underlying socket `OutputStream` (with `GZIPOutputStream` compressing before `ChunkedOutputStream` if gzip is active).
   - Calls `outputStream.flush()` on the socket `OutputStream` and `NanoHTTPD.safeClose(this.data)`.

### 6. End-of-request cleanup
10. Back in `HTTPSession.execute()` / `ClientHandler.run()`:
    - `HTTPSession.execute()` checks `!keepAlive || r.isCloseConnection()` (`Response.isCloseConnection()`); if closing, throws `SocketException("NanoHttpd Shutdown")`.
    - `finally` in `HTTPSession.execute()` calls `NanoHTTPD.safeClose(r)` and `DefaultTempFileManager.clear()`.
    - If keep-alive stays open, `ClientHandler.run()` loops to the next `HTTPSession.execute()`; otherwise `ClientHandler.run()`'s `finally` calls `NanoHTTPD.safeClose(...)` on `outputStream`, `inputStream`, and `acceptSocket`, and `DefaultAsyncRunner.closed(this)`.