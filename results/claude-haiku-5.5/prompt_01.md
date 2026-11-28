The repository is a multi-module build (Maven root pom.xml and Gradle settings.gradle, both listing the same modules). Seven modules are built. The `relocation/` folder holds five stub POMs for the old `com.nanohttpd` coordinates, not build modules.

**Modules and what they do**

| Directory | Maven artifactId | Purpose | Internal dependencies |
|---|---|---|---|
| `core` | `nanohttpd` | The HTTP/HTTPS server engine: `NanoHTTPD`, sessions, request parsing, responses, cookies, temp-file handling, async runners, socket factories, and `util.ServerRunner`. | None |
| `webserver` | `nanohttpd-webserver` | Standalone static file server (`SimpleWebServer`) built on core. Defines the `WebServerPlugin` extension point. | `core` |
| `websocket` | `nanohttpd-websocket` | WebSocket support (`NanoWSD`, `WebSocket`, frames, close codes). Also contains a debug echo sample (`samples/websockets/DebugWebSocketServer`). | `core` |
| `nanolets` | `nanohttpd-nanolets` | Servlet-like routing layer (`RouterNanoHTTPD`) for building small app servers. | `core` |
| `samples` | `nanohttpd-samples` | Example servers (`HelloServer`, `DebugServer`, `TempFilesServer`). | `core`, `webserver` (declared; no main-source import of webserver found) |
| `markdown-plugin` | `nanohttpd-webserver-markdown-plugin` | Webserver plugin that renders Markdown using pegdown. | `core` and `webserver` (compile-time only, provided by the host at runtime); pegdown (external) |
| `fileupload` | `nanohttpd-apache-fileupload` | Adapter that uses Apache Commons FileUpload to parse multipart uploads from a NanoHTTPD session (`NanoFileUpload`). | `core` (provided); commons-fileupload and servlet-api (external) |

**Dependency graph**

```
core  (no internal deps)
 ├── webserver
 │    ├── samples
 │    └── markdown-plugin (compile-only, also needs core)
 ├── websocket
 ├── nanolets
 ├── samples (also needs core directly)
 └── fileupload (compile-only, also needs core)
```

`core` is the only root. Every other module depends on it, directly or through `webserver`. `webserver` is the only module that other modules depend on besides `core`. The markdown plugin uses the webserver's `WebServerPlugin` interface and is loaded by the webserver at runtime, so its link to `webserver` exists by design even though it is only compile-time in the build files.

Gradle (`build.gradle` files, Gradle 4.4.1) and Maven (module POMs) declare the same internal edges. Gradle uses `compile` for internal dependencies and `compileOnly` for the provided ones.

**Discrepancies to be aware of**

- The README says the project has "four parts" but lists six directories, and it says `core` is "one Java file". `core` actually has about 30 source files.
- `samples` declares a dependency on `webserver`, but I found no import of it in main source. Test code might use it, so I did not confirm whether it is needed.
- The debug WebSocket sample lives in `websocket`, not in `samples`.
