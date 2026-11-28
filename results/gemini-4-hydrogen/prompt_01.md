This repository (`org.nanohttpd:nanohttpd-project`, version `2.3.2-SNAPSHOT`, configured via both Maven in `pom.xml` and Gradle in `settings.gradle` / `build.gradle`) is organized into **7 active build modules** under the root parent POM, plus a legacy **`relocation/`** POM tree for the old `com.nanohttpd` Maven groupId.

---

### 1. Active Modules & What Each Does

1. **`core/` (`org.nanohttpd:nanohttpd` — `NanoHttpd-Core`)**
   - **Purpose:** The foundational embeddable HTTP/1.1 & HTTPS server library.
   - **What it contains (`org.nanohttpd.protocols.http.*`, `org.nanohttpd.util.*`):**
     - Server lifecycle & socket handling: `NanoHTTPD`, `ServerRunnable`, `ClientHandler`, `ServerRunner`, `DefaultServerSocketFactory`, `SecureServerSocketFactory` (SSL/TLS).
     - Request/session parsing & cookies: `IHTTPSession`, `HTTPSession`, `Method`, `ContentType`, `Cookie`, `CookieHandler`.
     - Responses & chunked transfer: `Response`, `Status`, `IStatus`, `ChunkedOutputStream`.
     - Temp file management (for large bodies/uploads) & threading: `ITempFileManager`, `DefaultTempFileManager`, `DefaultTempFileManagerFactory`, `ITempFile`, `DefaultTempFile`, `IAsyncRunner`, `DefaultAsyncRunner`, plus factory/handler interfaces (`IFactory`, `IFactoryThrowing`, `IHandler`) and default MIME type mappings (`META-INF/nanohttpd/default-mimetypes.properties`, `mimetypes.properties`).

2. **`webserver/` (`org.nanohttpd:nanohttpd-webserver` — `NanoHttpd-Webserver`)**
   - **Purpose:** A standalone local directory HTTP file server built on top of `core`, also packaged as an executable fat JAR (`jar-with-dependencies` via `maven-assembly-plugin`).
   - **What it contains (`org.nanohttpd.webserver.*`):**
     - `SimpleWebServer`: Serves static files from one or more local root directories, with directory listings, index file lookup (`index.html`, `index.htm`), range/partial content, ETags, 301 directory redirects, CORS (`--cors`), and `ServiceLoader`-based plugin discovery.
     - `WebServerPluginInfo`, `WebServerPlugin`, `InternalRewrite`: Extension/plugin SPI for handling custom MIME types or URI rewrites.

3. **`markdown-plugin/` (`org.nanohttpd:nanohttpd-webserver-markdown-plugin` — `NanoHttpd-Webserver-Markdown-Plugin`)**
   - **Purpose:** A runtime plugin for `webserver` that renders Markdown files (including `index.md` for `text/markdown`) to HTML on the fly.
   - **What it contains (`org.nanohttpd.markdown.*`):**
     - `MarkdownWebServerPluginInfo` (registered via `META-INF/services/org.nanohttpd.webserver.WebServerPluginInfo`) and `MarkdownWebServerPlugin` (uses PegDown's `PegDownProcessor` to convert `.md` files to `text/html` responses).

4. **`websocket/` (`org.nanohttpd:nanohttpd-websocket` — `NanoHttpd-Websocket`)**
   - **Purpose:** Low-profile RFC 6455 WebSocket server support layered on `core`.
   - **What it contains:**
     - Core WebSocket implementation (`org.nanohttpd.protocols.websockets.*`): `NanoWSD` (extends `NanoHTTPD` to handle the HTTP `Upgrade: websocket` handshake), `WebSocket`, `WebSocketFrame`, `CloseFrame`, `CloseCode`, `OpCode`, `State`, `WebSocketException`.
     - Built-in samples (`org.nanohttpd.samples.websockets.*`, excluded from the default JAR and packaged separately with classifier `echo`): `DebugWebSocketServer`, `EchoSocketSample`.

5. **`nanolets/` (`org.nanohttpd:nanohttpd-nanolets` — `NanoHttpd-nano application server`)**
   - **Purpose:** Lightweight servlet-like URL routing framework ("nanolets") on top of `core`.
   - **What it contains (`org.nanohttpd.router.*`):**
     - `RouterNanoHTTPD` (extends `NanoHTTPD`) with `UriResponder` (`get`, `put`, `post`, `delete`, `other`), `DefaultStreamHandler`, static/general handlers, and priority-ordered URI pattern matching with URL parameters.

6. **`fileupload/` (`org.nanohttpd:nanohttpd-apache-fileupload` — `NanoHttpd-apache file upload integration`)**
   - **Purpose:** Integrates Apache Commons FileUpload with NanoHTTPD's `IHTTPSession` for streaming/parsing `multipart/form-data` POST uploads.
   - **What it contains (`org.nanohttpd.fileupload.*`):**
     - `NanoFileUpload` (extends `org.apache.commons.fileupload.FileUpload`) and `NanoHttpdContext` (adapts `IHTTPSession` to `UploadContext`).

7. **`samples/` (`org.nanohttpd:nanohttpd-samples` — `NanoHttpd-Samples`)**
   - **Purpose:** Small example servers showing how to subclass and customize `NanoHTTPD`.
   - **What it contains:**
     - `org.nanohttpd.samples.http.HelloServer`
     - `org.nanohttpd.samples.http.DebugServer`
     - `org.nanohttpd.samples.tempfiles.TempFilesServer`

*(Note: **`relocation/`** is not listed in the root `pom.xml` `<modules>` or `settings.gradle`; it holds `com.nanohttpd:*` version `2.2.0` POMs (`nanohttpd`, `nanohttpd-webserver`, `nanohttpd-webserver-markdown-plugin`, `nanohttpd-samples`, `nanohttpd-websocket`) that redirect Maven users to the newer `org.nanohttpd` groupId.)*

---

### 2. Module Dependency Graph

Every module depends on `core` (`org.nanohttpd:nanohttpd`). Only `markdown-plugin` and `samples` additionally declare dependencies on `webserver`:

```text
core (nanohttpd)
 ├── webserver (nanohttpd-webserver)
 │    └── markdown-plugin (nanohttpd-webserver-markdown-plugin)  [depends on core + webserver (both provided) + pegdown]
 ├── samples (nanohttpd-samples)                                 [depends on core + webserver]
 ├── websocket (nanohttpd-websocket)                             [depends on core]
 ├── nanolets (nanohttpd-nanolets)                               [depends on core]
 └── fileupload (nanohttpd-apache-fileupload)                    [depends on core (provided) + commons-fileupload + servlet-api (provided)]
```

#### Detailed Dependency Table (from each module's `pom.xml`)

| Module Directory | Maven `artifactId` | Internal Module Dependencies | Notable Compile/Provided External Deps | Notable Test Deps |
|---|---|---|---|---|
| `core` | `nanohttpd` | *(none)* | *(none — JDK only)* | `junit:4.12` (inherited), `httpclient:4.2.5`, `httpmime:4.2.5` |
| `webserver` | `nanohttpd-webserver` | `nanohttpd` (`compile`) | *(none)* | `httpclient:4.4.1` |
| `markdown-plugin` | `nanohttpd-webserver-markdown-plugin` | `nanohttpd` (`provided`), `nanohttpd-webserver` (`provided`) | `org.pegdown:pegdown:1.4.1` | *(junit inherited)* |
| `samples` | `nanohttpd-samples` | `nanohttpd` (`compile`), `nanohttpd-webserver` (`compile`) | *(none)* | *(junit inherited)* |
| `websocket` | `nanohttpd-websocket` | `nanohttpd` (`compile`) | *(none)* | `mockito-all:1.9.5`, `jetty websocket-client:9.3.0.M2` |
| `nanolets` | `nanohttpd-nanolets` | `nanohttpd` (`compile`) | *(none)* | `httpclient:4.4.1` |
| `fileupload` | `nanohttpd-apache-fileupload` | `nanohttpd` (`provided`) | `commons-fileupload:commons-fileupload:1.3.1`, `javax.servlet:servlet-api:2.5` (`provided`) | `httpclient:4.4.1`, `httpmime:4.4.1` |