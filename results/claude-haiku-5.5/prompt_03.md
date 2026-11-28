Traced one GET request from NanoHTTPD.start() to the socket writes. Paths are relative to core/src/main/java/org/nanohttpd/protocols/http/.

Setup:
1. NanoHTTPD.start() -> start(int timeout) -> start(int timeout, boolean daemon). start(int, boolean) creates the server socket via DefaultServerSocketFactory.create(), builds ServerRunnable via createServerRunnable(timeout), and starts thread "NanoHttpd Main Listener".
2. ServerRunnable.run(): binds the socket, then loops on accept(). For each socket it sets SoTimeout if timeout > 0, gets the InputStream, and calls httpd.asyncRunner.exec(httpd.createClientHandler(socket, inputStream)).
3. NanoHTTPD.createClientHandler() returns new ClientHandler(this, inputStream, socket).
4. DefaultAsyncRunner.exec(ClientHandler): adds to the running list and starts a daemon thread (createThread) that runs the handler.

Per request:
5. ClientHandler.run(): gets socket.getOutputStream(), creates a temp file manager, creates HTTPSession, and loops session.execute() while the socket is open.
6. HTTPSession.execute(): reads up to 8192 bytes until findHeaderEnd() finds the blank line, resets and skips to the body position, then calls decodeHeader() to parse the request line (method, URI, query parms) and headers.
7. execute() sets method via Method.lookup, creates CookieHandler, computes keepAlive, and calls httpd.handle(this).
8. NanoHTTPD.handle(IHTTPSession): runs interceptors first; if none returns a response, calls httpHandler, which by default calls the deprecated serve() (returns 404).
9. execute() prepares the response (cookies.unloadQueue, setRequestMethod, setUseGzip, setKeepAlive) and calls r.send(outputStream).
10. Response.send(OutputStream): wraps the stream in PrintWriter(BufferedWriter(OutputStreamWriter)), writes the status line "HTTP/1.1 " + status + " \r\n" and the headers, then the blank line and pw.flush(). This is the first socket write.
11. Body: sendBodyWithCorrectTransferAndEncoding -> sendBodyWithCorrectEncoding -> sendBody, which reads from this.data in 16 KB blocks and calls outputStream.write(). Chunked responses go through ChunkedOutputStream, gzip through GZIPOutputStream. Then outputStream.flush().
12. execute() throws SocketException("NanoHttpd Shutdown") if not keep-alive, otherwise ClientHandler loops. The finally blocks close the resources and call asyncRunner.closed(this).

Notes: Response.send catches IOException and only logs it, so execute() cannot detect failed writes. The status line has a trailing space before CRLF ("HTTP/1.1 200 OK \r\n").
