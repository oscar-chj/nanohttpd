Here is how `Response` selects fixed-length, chunked, and gzip output, and how keep-alive is decided in `nanohttpd`:

### 1. Fixed-Length vs. Chunked vs. Gzip Output

#### Initial Fixed-Length vs. Chunked Setup (`Response`)
- `Response(IStatus, String, InputStream, long totalBytes)` (`core/src/main/java/org/nanohttpd/protocols/http/response/Response.java:132-145`) sets `this.contentLength = (data == null ? 0L : totalBytes)` and `this.chunkedTransfer = this.contentLength < 0`.
  - `Response.newFixedLengthResponse(...)` (`Response.java:394-433`) passes `totalBytes >= 0`, so `chunkedTransfer` starts `false`.
  - `Response.newChunkedResponse(...)` (`Response.java:390-392`) passes `-1`, so `chunkedTransfer` starts `true`.
  - Handlers can also call `setChunkedTransfer(boolean)` (`Response.java:367-369`).

#### Gzip Selection & Interaction with Chunked / Fixed-Length
- `Response.gzipUsage` defaults to `GzipUsage.DEFAULT` and can be forced via `setUseGzip(boolean)` (`GzipUsage.ALWAYS` or `GzipUsage.NEVER`, `Response.java:117-123, 435-438`).
- In `HTTPSession.execute()` (`core/src/main/java/org/nanohttpd/protocols/http/HTTPSession.java:425-430`), before `r.send(...)`:
  - If the request's `Accept-Encoding` header is `null` or does not contain `"gzip"`, it calls `r.setUseGzip(false)` (overriding even a handler's `setUseGzip(true)`).
- In `Response.send(OutputStream)` (`Response.java:253-265`):
  1. **Explicit `Content-Length` disables gzip**: if `getHeader("content-length") != null`, it calls `setUseGzip(false)`.
  2. **`useGzipWhenAccepted()` (`Response.java:442-447`)** decides gzip:
     - If `gzipUsage == GzipUsage.DEFAULT`: `true` iff `mimeType != null` and `mimeType.toLowerCase()` contains `"text/"` or `"/json"`.
     - Otherwise: `true` iff `gzipUsage == GzipUsage.ALWAYS`.
  3. **Gzip forces chunked transfer**: if `useGzipWhenAccepted()` is `true`, `send()` emits `Content-Encoding: gzip` and calls `setChunkedTransfer(true)` (`Response.java:256-259`).
  4. **Transfer / Length headers & Body writing (`Response.java:260-365`)**:
     - **Chunked (`requestMethod != Method.HEAD && chunkedTransfer`)**:
       - Emits `Transfer-Encoding: chunked` (no `Content-Length`).
       - Wraps `outputStream` in `ChunkedOutputStream` (`core/src/main/java/org/nanohttpd/protocols/http/response/ChunkedOutputStream.java:45-76`) and calls `sendBodyWithCorrectEncoding(chunkedOutputStream, -1)` followed by `chunkedOutputStream.finish()` (`0\r\n\r\n`).
     - **Fixed-length (`!chunkedTransfer` or `Method.HEAD`)**:
       - In the `else if (!useGzipWhenAccepted())` branch, calls `sendContentLengthHeaderIfNotAlreadyPresent(pw, pending)` (`Response.java:281-294`), printing `Content-Length: <pending>` if not already present (or parsing an existing `content-length` header into `pending`).
       - Calls `sendBodyWithCorrectEncoding(outputStream, pending)`.
     - **`sendBodyWithCorrectEncoding` (`Response.java:312-329`)**:
       - If `useGzipWhenAccepted()` is `true`, wraps the target stream in `GZIPOutputStream`, streams all bytes (`pending = -1`), and calls `gzipOutputStream.finish()`.
       - Otherwise streams up to `pending` bytes (or all bytes if `pending == -1`) directly to the stream.
     - *(Edge case visible in code)*: if `requestMethod == Method.HEAD` and `useGzipWhenAccepted()` is `true`, neither `Transfer-Encoding: chunked` nor `Content-Length` is printed, and `sendBodyWithCorrectTransferAndEncoding` falls into the `else` branch and still calls `sendBodyWithCorrectEncoding(outputStream, pending)`.

---

### 2. How Keep-Alive Is Decided

1. **Request-side evaluation (`HTTPSession.java:167-172, 410-411`)**:
   - `decodeHeader()` sets `protocolVersion` from the request line (defaulting to `"HTTP/1.1"` if missing).
   - `execute()` computes:
     ```java
     String connection = this.headers.get("connection");
     boolean keepAlive = "HTTP/1.1".equals(protocolVersion) && (connection == null || !connection.matches("(?i).*close.*"));
     ```
     So keep-alive requires `HTTP/1.1` and a `Connection` header that is either absent or does not case-insensitively contain `"close"`.
2. **Response header emission (`HTTPSession.java:431`, `Response.java:143, 186-199, 221-223, 250-252`)**:
   - `Response` defaults `this.keepAlive = true`, and `HTTPSession.execute()` overwrites it with `r.setKeepAlive(keepAlive)`.
   - In `Response.send()`, if the response has no explicit `"connection"` header (`getHeader("connection") == null`), it writes `Connection: keep-alive` when `this.keepAlive` is `true`, or `Connection: close` when `false`.
   - Handlers can also force closing by calling `r.closeConnection(true)` (which puts `"connection" -> "close"` in `header`) or `r.addHeader("Connection", "close")`.
3. **Socket loop termination (`HTTPSession.java:434-436`, `ClientHandler.java:74-93`)**:
   - `ClientHandler.run()` loops `while (!this.acceptSocket.isClosed()) { session.execute(); }`.
   - After `r.send(...)`, `HTTPSession.execute()` checks:
     ```java
     if (!keepAlive || r.isCloseConnection()) {
         throw new SocketException("NanoHttpd Shutdown");
     }
     ```
     where `r.isCloseConnection()` checks `"close".equals(getHeader("connection"))` (`Response.java:197-199`).
   - Throwing `SocketException("NanoHttpd Shutdown")` breaks out of `ClientHandler`'s loop without logging an error (`ClientHandler.java:85`), and the `finally` block closes `outputStream`, `inputStream`, and `acceptSocket`.
   - Note: exception-handling responses (`SSLException`, `IOException`, `ResponseException` in `HTTPSession.java:445-456`) immediately call `NanoHTTPD.safeClose(this.outputStream)` after sending.