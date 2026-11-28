Here are the classes, interfaces, and enums under `core/src/main/java/org/nanohttpd/protocols/http`, grouped by package, with a one-line responsibility for each:

### `org.nanohttpd.protocols.http` (root package)
- **`NanoHTTPD`** (`NanoHTTPD.java`): Abstract embeddable HTTP server base class managing server lifecycle, socket/SSL configuration, MIME type lookup, and request dispatch via `serve()`.
- **`NanoHTTPD.ResponseException`** (`NanoHTTPD.java`): Checked exception carrying an HTTP `Status` and message for aborting request processing with a specific error response.
- **`ServerRunnable`** (`ServerRunnable.java`): Main listening loop `Runnable` that binds the `ServerSocket`, accepts incoming client sockets, and dispatches each to `ClientHandler` via the async runner.
- **`ClientHandler`** (`ClientHandler.java`): Per-connection `Runnable` that creates a temp file manager and `HTTPSession`, executes requests in a keep-alive loop until socket close, and cleans up resources.
- **`IHTTPSession`** (`IHTTPSession.java`): Interface representing a single HTTP request/response session, exposing request metadata, parameters, cookies, body parsing, and `execute()`.
- **`HTTPSession`** (`HTTPSession.java`): Default `IHTTPSession` implementation that parses HTTP request lines, headers, query/form/multipart bodies, and writes the server's `Response`.

### `org.nanohttpd.protocols.http.request`
- **`Method`** (`Method.java`): Enum of supported HTTP/WebDAV request methods (`GET`, `POST`, `PUT`, `DELETE`, `PROPFIND`, etc.) with string lookup.

### `org.nanohttpd.protocols.http.response`
- **`Response`** (`Response.java`): Represents an HTTP response (status, MIME type, headers, cookies, body stream) and handles serialization, chunked encoding, and optional GZIP compression.
- **`IStatus`** (`IStatus.java`): Interface defining an HTTP status code (`getRequestStatus()`) and reason phrase (`getDescription()`).
- **`Status`** (`Status.java`): Enum implementing `IStatus` for standard HTTP response status codes (101, 2xx, 3xx, 4xx, 5xx).
- **`ChunkedOutputStream`** (`ChunkedOutputStream.java`): `FilterOutputStream` wrapper that encodes writes as HTTP/1.1 chunked transfer-encoding frames.

### `org.nanohttpd.protocols.http.content`
- **`ContentType`** (`ContentType.java`): Parses a `Content-Type` header into its MIME type, character encoding, and multipart boundary.
- **`Cookie`** (`Cookie.java`): Simple immutable representation of an HTTP cookie name, value, and GMT expiration string.
- **`CookieHandler`** (`CookieHandler.java`): Parses incoming `Cookie` request headers and queues outgoing `Set-Cookie` headers onto a `Response`.

### `org.nanohttpd.protocols.http.sockets`
- **`DefaultServerSocketFactory`** (`DefaultServerSocketFactory.java`): Factory creating standard unbound TCP `ServerSocket` instances.
- **`SecureServerSocketFactory`** (`SecureServerSocketFactory.java`): Factory creating TLS `SSLServerSocket` instances configured with optional enabled protocols.

### `org.nanohttpd.protocols.http.tempfiles`
- **`ITempFileManager`** (`ITempFileManager.java`): Interface for per-request creation and cleanup of temporary files.
- **`ITempFile`** (`ITempFile.java`): Interface representing a temporary file backing storage, providing stream access, file path, and deletion.
- **`DefaultTempFileManager`** (`DefaultTempFileManager.java`): Default `ITempFileManager` storing temp files in `java.io.tmpdir` and deleting all tracked files on `clear()`.
- **`DefaultTempFileManagerFactory`** (`DefaultTempFileManagerFactory.java`): Factory producing `DefaultTempFileManager` instances for incoming requests.
- **`DefaultTempFile`** (`DefaultTempFile.java`): Default `ITempFile` implementation backed by `File.createTempFile("NanoHTTPD-", "", tempdir)` and a `FileOutputStream`.

### `org.nanohttpd.protocols.http.threading`
- **`IAsyncRunner`** (`IAsyncRunner.java`): Pluggable strategy interface for executing `ClientHandler` tasks asynchronously and closing active connections.
- **`DefaultAsyncRunner`** (`DefaultAsyncRunner.java`): Default `IAsyncRunner` that tracks active handlers and spawns a named daemon `Thread` per connection.