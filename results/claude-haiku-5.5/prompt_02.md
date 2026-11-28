The http package (`core/src/main/java/org/nanohttpd/protocols/http`) has five top-level types:

- **NanoHTTPD** (abstract class, `NanoHTTPD.java`): The public server base class. Subclasses implement `serve()`, and it provides `start()`/`stop()`, the server socket setup, and the static `ResponseException` type.
- **HTTPSession** (class, `HTTPSession.java`): Parses one incoming request (headers, query and body parameters, multipart uploads, cookies) in `execute()` and passes it to `serve()`.
- **IHTTPSession** (interface, `IHTTPSession.java`): The contract for a session. It exposes `execute()` plus accessors for method, URI, headers, parameters, cookies, and input stream.
- **ClientHandler** (class, `ClientHandler.java`): A `Runnable` that handles one accepted client connection, creating the session and writing the response.
- **ServerRunnable** (class, `ServerRunnable.java`): A `Runnable` for the main listening thread. It binds the server socket and accepts incoming connections.

Subpackages:
- `content/`: `ContentType`, `Cookie`, `CookieHandler` handle Content-Type and cookie parsing.
- `request/`: `Method` enum for HTTP verbs.
- `response/`: `Response`, `Status`, `IStatus`, and `ChunkedOutputStream` build and send responses.
- `sockets/`: `DefaultServerSocketFactory` and `SecureServerSocketFactory` create plain and SSL server sockets.
- `tempfiles/`: `ITempFile`, `ITempFileManager`, and default implementations store uploaded file data.
- `threading/`: `IAsyncRunner` and `DefaultAsyncRunner` run each client connection on a thread.
