I read the request parsing code in `core` (HTTPSession.java, ClientHandler.java, ContentType.java, and the decode helpers in NanoHTTPD.java). I did not run these cases, so each finding comes from reading the code. The list is ordered roughly by impact.

**1. Malformed percent-encoding drops the connection without an HTTP response.**
`NanoHTTPD.decodePercent` calls `URLDecoder.decode`, which throws `IllegalArgumentException` on input like `%zz` or a trailing `%`. `decodePercent` only catches `UnsupportedEncodingException`. It is called from `decodeHeader` (URI and query), `decodeParms`, and `decodeParameters`. `execute()` only catches SocketException, SocketTimeoutException, SSLException, IOException, and ResponseException, so this runtime exception reaches `ClientHandler.run()`. That method logs it at SEVERE and closes the socket. A request such as `GET /%zz HTTP/1.1` should get a 400 but gets no response.

**2. Headers larger than 8 KB are not rejected, and the stream can desync.**
`execute()` reads at most `BUFSIZE` (8192) bytes. If no blank line appears in that window, `splitbyte` stays 0. The check `splitbyte < rlen` then calls `reset()` and `skip(0)`, which rewinds the stream to the start of the request. `decodeHeader` parses the truncated buffer, and the body is read from the first byte of the request. No 400 or 431 is sent. `MAX_HEADER_SIZE` (1024) only applies to multipart part headers, so its name suggests a limit that does not exist for request headers.

**3. Body framing is weak. This enables request smuggling and keep-alive desync.**
- `Transfer-Encoding` is never read. Chunked request bodies are not decoded. `getBodySize()` falls back to whatever bytes arrived in the first read.
- Duplicate headers overwrite each other (`headers.put`), so the last value wins. Conflicting `Content-Length` values are not rejected.
- Header names are trimmed, so `Content-Length : 5` (whitespace before the colon, which RFC 7230 forbids) is accepted.
- `Content-Length` goes through `Long.parseLong` with no validation. A non-numeric value throws `NumberFormatException`, which is not caught in `execute()`, so the connection drops. A negative value is accepted and the body is treated as empty.
- Core never consumes the body. `parseBody` runs only if the handler calls it. If a handler skips it, the unread bytes are parsed as the next request on a keep-alive connection.
- `parseBody` has no size limit. Large bodies go to a temp file, so disk use is unbounded.
- If a connection closes mid-body, `read()` returns -1, the loop exits silently, and the truncated body is accepted with no error.
- Without `Content-Length`, only bytes from the first read count as body. A body sent in a later TCP segment is lost and then parsed as the next request.

**4. The request line and headers are lenient.**
- The protocol version token is not validated. Extra tokens after it are ignored. A missing version is treated as HTTP/1.1.
- Keep-alive is enabled only when the version is exactly `"HTTP/1.1"` (case-sensitive), so `http/1.1` closes the connection.
- Header lines without a colon are silently dropped. Obsolete line folding (continuation lines) is not handled.
- A blank line before the request line produces a 400. RFC 7230 says servers should ignore it.
- The unknown method token is echoed into the 400 message. The response is plain text, so the risk is low.

**5. Query and form decoding issues.**
- `URLDecoder` is used for the URI path, so a literal `+` in a path becomes a space.
- A form key with no `=` maps to `""` in `HTTPSession.decodeParms`, but the static `NanoHTTPD.decodeParameters` drops it entirely. The two paths behave differently.
- No limit on the number or size of parameters.
- Default charsets are inconsistent. With no Content-Type header, the encoding is UTF-8. With a header but no `charset`, it is US-ASCII. Non-ASCII form bodies can be mangled.
- An unknown charset name throws, and the generic catch returns a 500 whose body includes `e.toString()`. That leaks exception details.

**6. Multipart parsing.**
- The boundary is searched as raw bytes without the leading `--`. Boundary text inside file content can cause a false split. The boundary is also converted with the platform default charset (`getBytes()`).
- Part headers are read through a 1024-byte buffer. Larger headers produce a 500 instead of a 400.
- `scipOverNewLine` has no bounds check. A malformed part can throw `ArrayIndexOutOfBoundsException`. The generic catch then returns a 500 that includes the exception text.
- Part data ends 4 bytes before the next boundary, which assumes CRLF. Clients using LF-only line endings lose 2 bytes per part. An empty part can make the length negative (`NegativeArraySizeException`), which also produces a 500.
- A part with a Content-Type header but no filename is stored as a file, and `values.add(fileName)` adds `null` to the parameter list.
- `pcount` is shared across all fields. A second file in a different field gets renamed (for example `avatar1`), which can collide with a real field name.
- The filename from the client is passed to the application unsanitized. The temp file hint is ignored by `DefaultTempFile`, so core is not exposed to path traversal, but an application that uses `filename` directly could be.
- The boundary regex `[^\"^'^;^,]` also excludes `^` because `^` is literal inside a character class.
- `getBoundaryPositions` rebuilds the result array on every match, which is O(n²) with many parts. This is a performance issue, not a correctness one.

**Suggested first fixes:** item 1 (catch the decode failure and return 400), item 2 (enforce a header size limit and return 431 or 400), and item 3 (reject `Transfer-Encoding` and conflicting or invalid `Content-Length`, and drain unread bodies). I can write failing tests for these if you want to confirm them.
