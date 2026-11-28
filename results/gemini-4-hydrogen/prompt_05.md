Here is how `HTTPSession` (`core/src/main/java/org/nanohttpd/protocols/http/HTTPSession.java`) parses request headers and bodies, along with all applicable size limits:

### 1. Request Header Parsing
Handled in `execute()` (lines 339–412), `findHeaderEnd()` (lines 467–483), and `decodeHeader()` (lines 133–186):
1. **Buffered read & boundary detection (`execute`, lines 347–380):**
   - Marks `this.inputStream` (`BufferedInputStream` with size `BUFSIZE = 8192`) with readlimit `8192` and reads into `byte[] buf = new byte[8192]`.
   - Loops while `read > 0`, accumulating `this.rlen += read` and calling `findHeaderEnd(buf, this.rlen)`, which searches for `\r\n\r\n` (returning `splitbyte + 4`) or, as tolerance, `\n\n` (returning `splitbyte + 2`).
   - If body bytes were already read into `buf` (`this.splitbyte < this.rlen`), it calls `this.inputStream.reset()` and `this.inputStream.skip(this.splitbyte)` to rewind the stream back to the start of the body.
2. **Header decoding (`decodeHeader`, lines 133–186):**
   - Wraps `buf[0..rlen]` in a `BufferedReader` and reads the request line.
   - Uses `StringTokenizer` to extract `method` and `uri` (throwing `Status.BAD_REQUEST` if either is missing) and optional `protocolVersion` (defaulting to `"HTTP/1.1"` if omitted).
   - Splits `uri` at `?`: parses query parameters via `decodeParms()` into `this.parms` (`Map<String, List<String>>`) and percent-decodes the path via `NanoHTTPD.decodePercent()`.
   - Reads subsequent non-empty lines, splitting on the first `:` and storing lowercased (`Locale.US`), trimmed header names and trimmed values in `this.headers`.
   - Back in `execute()` (lines 396–412), injects `"remote-addr"` / `"http-client-ip"` if `remoteIp != null`, resolves `Method.lookup(...)` (else `400 BAD_REQUEST`), creates `CookieHandler`, computes `keepAlive`, and invokes `httpd.handle(this)`.

---

### 2. Request Body Parsing
Body parsing is **not** performed automatically in `execute()`; handlers invoke `parseBody(Map<String, String> files)` (lines 603–667):
1. **Body length (`getBodySize`, lines 593–600):**
   - Uses `Long.parseLong(this.headers.get("content-length"))` if `"content-length"` is present; otherwise `this.rlen - this.splitbyte` if `this.splitbyte < this.rlen`; otherwise `0`.
2. **Buffering to memory or temp file (lines 610–635):**
   - If `size < MEMORY_STORE_LIMIT` (`1024`), writes to an in-memory `ByteArrayOutputStream` (`DataOutputStream`).
   - If `size >= 1024`, writes to a `RandomAccessFile` created via `getTmpBucket()` (`tempFileManager.createTempFile(null)`).
   - Reads from `this.inputStream` in chunks of up to `REQUEST_BUFFER_LEN` (`512` bytes) until `size` reaches `0` (or `this.rlen < 0`).
   - Wraps the result in a `ByteBuffer` (`ByteBuffer.wrap` for memory, or `FileChannel.map(MapMode.READ_ONLY, ...)` for temp file).
3. **Method-specific decoding (lines 639–663):**
   - **`POST`:** Constructs `ContentType(headers.get("content-type"))`:
     - `multipart/form-data`: requires a non-null boundary (else `400 BAD_REQUEST`) and calls `decodeMultipartFormData()` (lines 191–293). It locates boundary positions (`getBoundaryPositions()` using a `4096 + boundary.length` sliding window, requiring at least 2 boundaries), parses each part's headers (`Content-Disposition` `name`/`filename` and `Content-Type`), and either stores string fields (`partContentType == null`) in `this.parms` or writes file parts via `saveTmpFile()` and puts the temp file path into `files` (and `fileName` into `this.parms`).
     - `application/x-www-form-urlencoded`: reads `fbuf` into a `byte[]`, decodes with `contentType.getEncoding()`, trims, and parses parameters via `decodeParms(..., this.parms)`.
     - Other non-empty `POST` bodies: stores the trimmed decoded string in `files.put("postData", postLine)` (`HTTPSession.POST_DATA`).
   - **`PUT`:** Saves the entire `fbuf` via `saveTmpFile()` and stores the temp file path in `files.put("content", ...)`.

---

### 3. Size Limits & Buffer Constants
Defined in `HTTPSession` (lines 78–84):
- **`BUFSIZE = 8192` bytes (8 KB):** `BufferedInputStream` buffer size, `inputStream.mark(8192)` readlimit, and fixed `byte[8192]` header read buffer in `execute()`. The entire HTTP request header must fit within `8192` bytes (once `rlen == 8192`, `read(buf, rlen, 0)` returns `0` and ends the header loop).
- **`MAX_HEADER_SIZE = 1024` bytes (1 KB):** Fixed `byte[1024]` buffer (`partHeaderBuff`) for reading each multipart part's boundary line and headers in `decodeMultipartFormData()`. If `partHeaderLength >= len - 4` (lines 253–255), it throws `ResponseException(Status.INTERNAL_ERROR, "Multipart header size exceeds MAX_HEADER_SIZE.")`.
- **`MEMORY_STORE_LIMIT = 1024` bytes (1 KB):** Bodies with `size < 1024` are kept in memory (`ByteArrayOutputStream`); bodies `>= 1024` bytes are spilled to a temp file (`RandomAccessFile` + memory-mapped `ByteBuffer`).
- **`REQUEST_BUFFER_LEN = 512` bytes:** Read chunk size when transferring the body from `inputStream` into the memory/file sink in `parseBody()`.
- **Total body size:** `getBodySize()` returns a `long` with no explicit hard cap enforced in `HTTPSession`. However, non-multipart `POST` bodies (line 648: `new byte[fbuf.remaining()]`), non-file multipart parts (line 269: `new byte[partDataEnd - partDataStart]`), and `ByteBuffer` / `getBoundaryPositions` offsets use `int` indexing, effectively bounding in-memory/mapped offsets to `Integer.MAX_VALUE`.