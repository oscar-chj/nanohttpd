Both modules extend `org.nanohttpd.protocols.http.NanoHTTPD`, but they hook into its request-handling pipeline differently:

### 1. `websocket` module — `NanoWSD`
- **Class:** `public abstract class NanoWSD extends NanoHTTPD` (`C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\websocket\src\main\java\org\nanohttpd\protocols\websockets\NanoWSD.java`, line 47)
- **Overridden `NanoHTTPD` methods:** **None.** `NanoWSD` does not override `serve(...)` or any other `NanoHTTPD` method.
- **How it extends `NanoHTTPD`:**
  - In both constructors (`NanoWSD(int port)` at lines 132–135 and `NanoWSD(String hostname, int port)` at lines 137–140), it calls `addHTTPInterceptor(new Interceptor())` (inherited from `NanoHTTPD.addHTTPInterceptor`, lines 385–387 of `NanoHTTPD.java`).
  - `NanoWSD.Interceptor` implements `IHandler<IHTTPSession, Response>` (lines 121–130), whose `handle(IHTTPSession input)` calls `handleWebSocket(input)`.
  - In `NanoHTTPD.handle(IHTTPSession)` (`NanoHTTPD.java`, lines 529–536), registered `interceptors` are invoked before `httpHandler.handle(session)` (which delegates to `serve(session)`).
  - `handleWebSocket(IHTTPSession)` (lines 159–188) checks `isWebsocketRequested(session)` (`Upgrade: websocket` and `Connection` containing `Upgrade`):
    - If not a WebSocket request, it returns `null` so `NanoHTTPD` falls through to other interceptors or `httpHandler` / `serve(...)`.
    - If it is a WebSocket request, it validates `sec-websocket-version` (`13`) and `sec-websocket-key`, calls `protected abstract WebSocket openWebSocket(IHTTPSession handshake)` (line 157), sets `sec-websocket-accept` (and `sec-websocket-protocol` if present) on `webSocket.getHandshakeResponse()`, and returns that `Response`.
  - Additionally, `WebSocket` (`C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\websocket\src\main\java\org\nanohttpd\protocols\websockets\WebSocket.java`, lines 64–75) creates an anonymous subclass of `org.nanohttpd.protocols.http.response.Response` (`Status.SWITCH_PROTOCOL`) that overrides `Response.send(OutputStream out)` to write the HTTP 101 handshake via `super.send(out)`, transition to `State.OPEN`, call `onOpen()`, and run `readWebsocket()`.
  - Concrete subclasses (e.g., `DebugWebSocketServer` in `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\websocket\src\main\java\org\nanohttpd\samples\websockets\DebugWebSocketServer.java`, line 49) extend `NanoWSD` and override `NanoWSD.openWebSocket(IHTTPSession)` (line 63).

### 2. `nanolets` module — `RouterNanoHTTPD`
- **Class:** `public class RouterNanoHTTPD extends NanoHTTPD` (`C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\nanolets\src\main\java\org\nanohttpd\router\RouterNanoHTTPD.java`, line 64)
- **Overridden `NanoHTTPD` methods:** **`serve(IHTTPSession session)`** only (lines 669–673).
- **How it extends `NanoHTTPD`:**
  - Its constructors (`RouterNanoHTTPD(int port)` at lines 624–627 and `RouterNanoHTTPD(String hostname, int port)` at lines 629–632) call `super(...)` and initialize a `UriRouter` (`this.router = new UriRouter()`).
  - Its overridden `serve(IHTTPSession session)` delegates directly to `router.process(session)`.
  - It exposes routing configuration methods (`addMappings()`, `addRoute(...)`, `removeRoute(...)`, `setNotImplementedHandler(...)`, `setNotFoundHandler(...)`, `setRoutePrioritizer(...)`) that configure `UriRouter`, which matches normalized URIs against prioritized `UriResource` entries (or a 404 handler) and dispatches HTTP methods to `UriResponder` implementations.
  - Subclasses (such as `AppNanolets` in `C:\Users\haojc\GitHub Repositories\Assignments\nanohttpd\nanolets\src\test\java\org\nanohttpd\junit\router\AppNanolets.java`, line 62) typically override `RouterNanoHTTPD.addMappings()` rather than `NanoHTTPD` methods.