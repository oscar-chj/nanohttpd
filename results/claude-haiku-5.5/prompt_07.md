Both modules extend the core `NanoHTTPD` class but hook into it differently.

**websocket (`NanoWSD`)**
- `NanoWSD` is `public abstract class NanoWSD extends NanoHTTPD` (websocket/src/main/java/org/nanohttpd/protocols/websockets/NanoWSD.java).
- It does not override `serve()` or `handle()`. Its constructors call `addHTTPInterceptor(new Interceptor())`. The `Interceptor` calls `handleWebSocket(session)`.
- In `NanoHTTPD.handle()` (core NanoHTTPD.java ~line 529), interceptors run first. If one returns a non-null `Response`, that response is used. Otherwise the request goes to the default handler, which calls `serve()`.
- For a normal HTTP request, `handleWebSocket` returns `null`, so the request falls through to `serve()`. The base `serve()` returns 404 "Not Found" unless a subclass overrides it.
- For an upgrade request, `handleWebSocket` checks the version and key headers, calls the abstract `openWebSocket(IHTTPSession)`, and adds the `Sec-WebSocket-Accept` header to the handshake response.
- Overrides: the only abstract method subclasses must implement is `openWebSocket(IHTTPSession)`. `DebugWebSocketServer` does this. It also overrides the abstract `WebSocket` callbacks (`onOpen`, `onClose`, `onMessage`, `onPong`, `onException`) and the debug hooks in its inner `DebugWebSocket` class. These are not `NanoHTTPD` methods.

**nanolets (`RouterNanoHTTPD`)**
- `public class RouterNanoHTTPD extends NanoHTTPD` (nanolets/src/main/java/org/nanohttpd/router/RouterNanoHTTPD.java).
- It overrides `serve(IHTTPSession)` and delegates to `router.process(session)`, where `router` is a `UriRouter`. The router matches the URI against registered `UriResource` routes and calls the matched handler's `get`, `post`, `put`, `delete`, or `other` method.
- The override is `public`, while the base method is `protected` and marked `@Deprecated` in core. The override widens access.
- It does not override `handle()` or add interceptors. Its constructors only call `super(...)` and create the router.
- Its handler classes (`DefaultHandler`, `DefaultStreamHandler`, `GeneralHandler`, `StaticPageHandler`, `Error404UriHandler`, and others) implement `UriResponder`. They do not extend `NanoHTTPD`.

**Summary**
- websocket: extends `NanoHTTPD`, adds an interceptor in the constructor, and requires subclasses to implement `openWebSocket`. It does not override any `NanoHTTPD` method.
- nanolets: extends `NanoHTTPD` and overrides `serve()` to route requests by URI.
