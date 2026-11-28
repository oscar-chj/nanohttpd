I traced this from `core/src/main/java/org/nanohttpd/protocols/http/HTTPSession.java`, `ClientHandler.java`, `ServerRunnable.java`, and `NanoHTTPD.java`. I did not run anything.

**Key point:** `execute()` parses only the headers. It then calls the application's `serve()`. The body is read only if the application calls `parseBody(files)`.

**Header parsing (`execute()` then `decodeHeader()`)**
1. `execute()` reads up to 8192 bytes (`BUFSIZE`) and marks the stream. It loops until `findHeaderEnd()` finds `CRLF CRLF`, or `LF LF` as a tolerance.
2. If the header ends before the end of the buffer, the stream is reset and skipped to the body start. Any body bytes already read stay buffered.
3. `decodeHeader()` parses the buffer line by line:
   - Request line: method, URI, and optional protocol. The protocol defaults to HTTP/1.1 if missing.
   - Query string: split on `&`, percent-decoded, and stored as lists in `parms`. The URI path is percent-decoded.
   - Header lines: read until a blank line. Each is split at the first `:`. Names are trimmed and lowercased, values trimmed. Lines without `:` are ignored. A repeated name overwrites the earlier value.
4. An unknown method returns 400. Keep-alive is on for HTTP/1.1 unless `Connection: close` is sent.

**Body parsing (`parseBody()`)**
- Length: `getBodySize()` uses `Content-Length` via `Long.parseLong`. A non-numeric value throws `NumberFormatException`, which is not caught here. Without the header, the length is the number of bytes already buffered after the header. The file has no chunked `Transfer-Encoding` handling.
- Storage: bodies under 1024 bytes (`MEMORY_STORE_LIMIT`) go to memory. Larger bodies go to a temp file from `ITempFileManager`, which is then memory-mapped.
- Read loop: reads in 512-byte chunks until `size` bytes are read. It runs for every method. If the client disconnects early, the loop stops and the short body is accepted without error.
- POST:
  - `multipart/form-data`: parsed by `decodeMultipartFormData()`.
  - `application/x-www-form-urlencoded`: parsed into `parms`.
  - Other types: the trimmed body is stored as `files["postData"]` if non-empty.
- PUT: the body is saved to a temp file under `files["content"]`. An empty body produces no entry.
- Other methods: the body is read and discarded.

Multipart handling:
- The whole body is scanned for the boundary. Fewer than two boundaries returns 400.
- Each part's headers are read from at most 1024 bytes (`MAX_HEADER_SIZE`). If the header block does not fit, the response is 500 "Multipart header size exceeds MAX_HEADER_SIZE."
- `name` and `filename` come from `Content-Disposition`. A part with a `Content-Type` is saved to a temp file. Duplicate file field names get numeric suffixes. Plain fields are stored as strings.
- Other exceptions return 500.

**Limits**

| Limit | Value | Behavior when exceeded |
|---|---|---|
| Request line plus headers | 8192 bytes total (`BUFSIZE`) | No error. See below. |
| Multipart part headers | 1024 bytes (`MAX_HEADER_SIZE`) | 500 INTERNAL_ERROR |
| In-memory body | under 1024 bytes | Spills to a temp file |
| Total body size | none | Unbounded. Written to disk. |
| Socket read timeout | 5000 ms per read (`SOCKET_READ_TIMEOUT`), applied when `start()` is used | Connection closed |

Problems this code has:
- **Oversized headers are not rejected.** If no blank line appears in the first 8192 bytes, `findHeaderEnd()` returns 0. The stream is then reset to the start of the request, and the headers are parsed truncated. If the handler calls `parseBody()`, the body is read from the beginning of the request, so body parsing is misaligned. No 431 or 400 is sent.
- **No total body cap.** A large `Content-Length` fills the temp directory. A value above `Integer.MAX_VALUE` makes `FileChannel.map()` throw `IllegalArgumentException`. `parseBody()` has no catch for it, so it escapes as an unchecked exception.
- **Unread bodies break keep-alive.** If the handler never calls `parseBody()`, the body bytes stay in the stream. The next keep-alive request then starts inside the old body. The TODO comments in `execute()` show that skipping the body is not implemented.
