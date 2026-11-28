I audited the request-parsing code in `core` (`HTTPSession.java`, `NanoHTTPD.java`, `ContentType.java`, `CookieHandler.java`, `ClientHandler.java`, `ServerRunnable.java`, `DefaultAsyncRunner.java`, and `tempfiles/*`). Below are the concrete weaknesses found, grouped by area.

---

### 1. HTTP Framing, Smuggling & Keep-Alive Desynchronization
* **Unread request body corrupts subsequent keep-alive requests** (`HTTPSession.java` lines 415–420):
  `execute()` leaves `TODO` stubs around skipping unread body bytes after `httpd.handle(this)`. If a handler does not call `parseBody()` (e.g., a `GET` with `Content-Length`, or a `POST`/`PUT` whose body the handler ignores) on a persistent `HTTP/1.1` connection, the unconsumed body remains in `inputStream` and is parsed as the next HTTP request on the same socket.
* **No `Transfer-Encoding` / `chunked` support** (`HTTPSession.java` lines 593–600):
  `getBodySize()` only inspects `content-length` or `this.rlen - this.splitbyte`. `Transfer-Encoding: chunked` (and conflicting `TE`/`CL` headers) is ignored, causing body framing desynchronization behind proxies or for chunked clients.
* **Header size limit silently truncates instead of rejecting** (`HTTPSession.java` lines 347–380):
  `execute()` reads into a fixed 8192-byte buffer (`BUFSIZE = 8192`). Once `this.rlen == BUFSIZE`, `inputStream.read(buf, 8192, 0)` returns `0` and exits the loop with `this.splitbyte == 0`. `this.splitbyte < this.rlen` then calls `inputStream.reset(); inputStream.skip(0);`, so the partial 8192-byte buffer is parsed as a complete header block and any remaining header bytes are left in `inputStream` as body/next-request data, rather than returning `431`/`400`.
* **Duplicate headers silently overwrite ("last wins")** (`HTTPSession.java` line 177):
  `decodeHeader()` calls `headers.put(name.toLowerCase(Locale.US), value)`, silently overwriting earlier occurrences. Conflicting `Content-Length` or `Host` headers are not rejected per RFC 7230, creating request-smuggling discrepancies with proxies.
* **Header-end vs. line-reading mismatch** (`HTTPSession.java` lines 136, 173–180, 467–483):
  `findHeaderEnd()` splits on `\r\n\r\n` or bare `\n\n`, whereas `decodeHeader()` uses `BufferedReader.readLine()`, which also splits on bare `\r`.

---

### 2. Request-Line & Header Parsing Weaknesses
* **Lenient request-line parsing and missing `Host` validation** (`HTTPSession.java` lines 141–172):
  `StringTokenizer(inLine)` splits on arbitrary whitespace (` `, `\t`, `\r`, `\n`, `\f`), ignores extra trailing tokens on the request line, and assumes `HTTP/1.1` when the version token is missing. `HTTP/1.1` requests without a `Host` header are accepted.
* **Malformed header lines silently ignored & platform-default charset** (`HTTPSession.java` lines 174–180, 390):
  Header lines lacking `:` are silently skipped (`if (p >= 0)`) instead of returning `400 Bad Request`. Line folding is unsupported, control/NUL characters are not rejected, and `new InputStreamReader(...)` at line 390 uses the JVM default charset rather than ISO-8859-1/US-ASCII.
* **Trusting client-supplied IP headers when 4-arg constructor is used** (`HTTPSession.java` lines 114–128, 396–399):
  When `remoteIp != null`, `execute()` overwrites `remote-addr` and `http-client-ip`. If the 4-argument `HTTPSession` constructor is used (`remoteIp == null`), attacker-supplied `Remote-Addr` or `HTTP-Client-IP` headers remain intact.
* **Naive `Connection` and `Accept-Encoding` matching** (`HTTPSession.java` lines 410–411, 425–430):
  `connection.matches("(?i).*close.*")` and `acceptEncoding.contains("gzip")` match substrings rather than comma-separated HTTP tokens (e.g., ignoring `;q=0` or matching unrelated substrings).

---

### 3. Body & `Content-Length` Parsing Weaknesses
* **Uncaught `NumberFormatException` & no negative/upper-bound checks on `Content-Length`** (`HTTPSession.java` lines 593–600, 606–627):
  `getBodySize()` calls `Long.parseLong(this.headers.get("content-length"))` directly. A non-numeric `Content-Length` throws an uncaught `NumberFormatException` out of `execute()` (terminating the socket in `ClientHandler.run()` with a `SEVERE` log rather than returning `400 Bad Request`). Negative values are not rejected (`size > 0` skips the read loop). There is no maximum body size limit.
* **Premature EOF bug (`size -= this.rlen` on `-1`)** (`HTTPSession.java` lines 621–627):
  In `parseBody()`, `this.rlen = this.inputStream.read(...)` is immediately followed by `size -= this.rlen;` before checking `this.rlen >= 0`. On premature EOF (`-1`), `size` increments by 1 and the loop exits cleanly without throwing an error, silently accepting a truncated request body. It also overwrites the `this.rlen` field used by `getBodySize()`.
* **Truncated body when `Content-Length` is absent** (`HTTPSession.java` lines 596–598):
  Without `Content-Length`, `getBodySize()` returns `this.rlen - this.splitbyte`, silently discarding any body bytes beyond the initial 8192-byte header buffer.
* **Heap OOM / integer overflow on non-multipart `POST` bodies** (`HTTPSession.java` lines 633, 648–650):
  Bodies `>= 1024` bytes are written to a temp file and mapped via `FileChannel.map(...)`, then for non-multipart `POST` requests `parseBody()` allocates `new byte[fbuf.remaining()]` on the JVM heap. Large bodies (>2 GB or exceeding heap) cause `IllegalArgumentException` or `OutOfMemoryError`.

---

### 4. Multipart `form-data` Parsing Weaknesses (`HTTPSession.java` & `NanoHTTPD.java` & `ContentType.java`)
* **Out-of-bounds read in `scipOverNewLine` on bare `\r`** (`HTTPSession.java` lines 249–251, 295–300):
  `scipOverNewLine()` loops `while (partHeaderBuff[index] != '\n') { index++; }` with no bounds check against `partHeaderBuff.length` (`1024`) or `len`. Because `BufferedReader.readLine()` treats bare `\r` as a line terminator while `scipOverNewLine` only stops at `\n`, bare `\r` in part headers triggers `ArrayIndexOutOfBoundsException` (reported as `500 Internal Error`).
* **Unchecked subtraction `- 4` in `partDataEnd` (`NegativeArraySizeException` / data corruption)** (`HTTPSession.java` lines 257, 269, 275):
  `partDataEnd = boundaryIdxs[boundaryIdx + 1] - 4` assumes `\r\n--` (4 bytes) precedes the boundary. If `\n--` is used or boundaries appear closer together, `partDataEnd - partDataStart` can be negative (causing `NegativeArraySizeException` on `new byte[partDataEnd - partDataStart]` or silent empty file in `saveTmpFile`) or truncate the last byte of data.
* **Boundary search misses `--` prefix, fails at buffer end, and uses default charset** (`HTTPSession.java` lines 194, 490–529):
  - `getBoundaryPositions()` searches for `contentType.getBoundary().getBytes()` using the platform default charset and **without** the RFC 2046 `--` prefix, so occurrences of the boundary string inside uploaded content or part headers falsely split parts.
  - `first_fill - boundary.length` (line 501) with `j < new_bytes` (line 505) is off by one when the body is smaller than `search_window.length`, missing a boundary at the very end of the buffer.
* **Global `pcount` bug & `null` `partName`** (`HTTPSession.java` lines 215, 228–238, 261–265, 276–284):
  - If a part lacks `Content-Disposition` or `name="..."`, `partName` remains `null`, inserting a `null` key into `parms` and `files`.
  - `pcount` is tracked globally across the entire request rather than per field name, causing the second file field (even with a distinct `name`) to have an integer appended to its field name (e.g., `field2` becomes `field21`).
* **Heap allocation for parts without `Content-Type`** (`HTTPSession.java` lines 267–273):
  Any multipart part lacking a `Content-Type` header is read entirely into a heap `byte[]` via `new byte[partDataEnd - partDataStart]`, allowing large non-file parts to trigger `OutOfMemoryError`.
* **Broken attribute/header regexes & uncaught charset exceptions** (`NanoHTTPD.java` lines 127–137; `ContentType.java` lines 45–56; `HTTPSession.java` lines 205, 272, 650):
  - `CONTENT_DISPOSITION_ATTRIBUTE_REGEX` and `ContentType` regexes use `['|\"]` (treating `|` as a quote character) and `[^\"^']*` / `[^\"^'^;^,]*` (forbidding `^`, failing on apostrophes inside double quotes, rejecting unquoted disposition attributes or escaped quotes, and failing on `;`/`,` inside quoted boundaries).
  - Invalid/unknown `charset=` values in `Content-Type` cause uncaught `UnsupportedCharsetException` / `IllegalCharsetNameException` / `UnsupportedEncodingException` in `Charset.forName(...)` and `new String(...)`.

---

### 5. URI, Percent-Decoding & Parameter Parsing Weaknesses
* **Uncaught `IllegalArgumentException` in `NanoHTTPD.decodePercent`** (`NanoHTTPD.java` lines 478–486):
  `URLDecoder.decode(str, "UTF8")` throws `IllegalArgumentException` on malformed percent sequences (e.g., `%ZZ` or truncated `%2`) in the URI path, query string, or `x-www-form-urlencoded` body. `decodePercent` only catches `UnsupportedEncodingException`, so malformed encoding crashes `execute()` and drops the connection without a `400` response.
* **`+` decoded as space in URI path** (`HTTPSession.java` lines 158–160):
  `decodeHeader()` calls `NanoHTTPD.decodePercent()` on the URI path (not only on query parameters), converting `+` characters in paths into spaces contrary to RFC 3986.
* **No path canonicalization / traversal normalization** (`HTTPSession.java` lines 155–161):
  Percent-encoded `..`, `/`, `\`, and NUL (`%00`) in the URI are decoded without normalization or validation.
* **Key trimming & `queryParameterString` overwrite** (`HTTPSession.java` lines 312, 321–324, 653):
  `decodeParms()` trims whitespace from parameter keys and overwrites `this.queryParameterString` when parsing `application/x-www-form-urlencoded` POST bodies. Parameter counts are also unbounded.

---

### 6. Cookie Parsing Weaknesses (`CookieHandler.java` lines 56–67)
* **Cookies containing `=` in values are dropped**:
  `token.trim().split("=")` with `if (data.length == 2)` silently discards any cookie whose value contains `=` (e.g., Base64 padding or signed/token cookies). Quoted cookie values containing `;` are also mis-split by `raw.split(";")`.

---

### 7. Resource Exhaustion / DoS & Error Handling
* **Unbounded thread-per-connection & Slowloris** (`DefaultAsyncRunner.java` lines 78–89, `ServerRunnable.java` lines 69–76, `NanoHTTPD.java` line 165):
  Every accepted connection spawns an unrestricted new `Thread`. Combined with a per-`read()` `SO_TIMEOUT` of 5000 ms (and no overall request/header/body deadline), slow byte-by-byte writes can hold worker threads for hours or exhaust threads under concurrent connections.
* **`MappedByteBuffer` locks temp files on Windows & `Error` thrown on temp file failure** (`HTTPSession.java` lines 580, 633, 686; `DefaultTempFile.java` lines 63–68; `DefaultTempFileManager.java` lines 68–77):
  - `FileChannel.map(...)` is never explicitly unmapped before `tempFileManager.clear()` runs in `finally`, causing `file.delete()` to fail on Windows until GC and potentially leaving temp files behind.
  - `getTmpBucket()` and `saveTmpFile()` wrap exceptions into `throw new Error(e)`, bypassing `Exception` handlers in `execute()` and `ClientHandler.run()`.

---

**Files audited:**
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\HTTPSession.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\NanoHTTPD.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\content\ContentType.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\content\CookieHandler.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\ClientHandler.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\ServerRunnable.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\threading\DefaultAsyncRunner.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\tempfiles\DefaultTempFile.java`
- `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\core\src\main\java\org\nanohttpd\protocols\http\tempfiles\DefaultTempFileManager.java`