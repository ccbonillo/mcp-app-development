# UI App and Host Reference (Stage 3)

Use this reference to build the self-contained HTML application with `@modelcontextprotocol/ext-apps` and integrate it with Antigravity host capabilities.

## SDK setup and lifecycle

Build the app with `@modelcontextprotocol/ext-apps`. Use the `App` class in vanilla TypeScript or `useApp` and `useHostStyles` from `@modelcontextprotocol/ext-apps/react`. Do not write a custom `postMessage` bridge because the SDK handles handshake, version negotiation, `ping`, auto-resize, and validation.

Bundle the SDK and application code into one HTML file. Use Vite with `vite-plugin-singlefile`, or use `esbuild --bundle` and inline the output in HTML.

```ts
import {
  App,
  applyDocumentTheme,
  applyHostStyleVariables,
} from "@modelcontextprotocol/ext-apps";

const app = new App({ name: "Tasks", version: "2.0.0" }, {});

// Register handlers before connect() so the app receives all notifications.
app.ontoolinput = ({ arguments: args }) => renderLoading(args);
app.ontoolresult = (result) => render(result.structuredContent);
app.onhostcontextchanged = (ctx) => {
  if (ctx.theme) applyDocumentTheme(ctx.theme);
  if (ctx.styles?.variables) applyHostStyleVariables(ctx.styles.variables);
};

await app.connect();
const ctx = app.getHostContext();
if (ctx?.theme) applyDocumentTheme(ctx.theme);
if (ctx?.styles?.variables) applyHostStyleVariables(ctx.styles.variables);
```

### Lifecycle steps

1. Call `app.connect()` to send `ui/initialize` and `ui/notifications/initialized`.
2. Read `app.getHostCapabilities()` and `app.getHostContext()` after `connect()` finishes.
3. Receive tool inputs (`ontoolinput`), results (`ontoolresult`), cancellations (`ontoolcancelled`), and theme updates (`onhostcontextchanged`).
4. Persist state on every user edit with `app.callServerTool()`. Queue or debounce rapid edits to stay under 24 concurrent calls. Antigravity does not send `ui/resource-teardown` and aborts open requests when the frame closes.

---

## Host capabilities and Antigravity extensions

Capabilities vary by surface. A `global` view has no conversation, so `message` and `updateModelContext` are absent there. Always check `app.getHostCapabilities()` and hide unsupported controls.

| SDK call or method | Capability | Antigravity behavior |
| --- | --- | --- |
| `app.callServerTool()` | `serverTools` | Calls an enabled, app-visible tool on the same server. Limit: 24 concurrent calls. Open calls abort on close or reload. |
| `app.sendMessage()` | `message` | Sends text to the active conversation. Add `_meta: {"com.google.antigravity/message": {"target": "new"}}` to start a background conversation and receive `conversationId`. |
| `app.updateModelContext()` | `updateModelContext` | Replaces pending context with `text` and `resource_link` blocks. Empty `content` clears it. Attach context only after a user action. |
| `app.openLink()` | `openLinks` | Accepts `http` and `https` URLs only and opens outside the app. |
| `com.google.antigravity/toggle-aux-pane` | Not advertised | Opens a workspace file in a side pane tab with `{"tabType": "fileView", "uri": "file:///..."}`. Returns `{"isError": true}` on failure. |
| Auto-resize | Enabled by default | Inline only: frame height grows from 150 px up to 800 px. Side pane and global views fill their container. |

To show a readable pill label in `updateModelContext`, set `_meta: {"com.google.antigravity/ui": {"label": "..."}}` on a text block or `title` on a resource link. Antigravity shows that label only to the user.

### Calling `toggle-aux-pane`

The SDK drops unknown capability keys, so send `com.google.antigravity/toggle-aux-pane` through `app.request()` and handle error `-32601` on other hosts:

```ts
import { z } from "zod";

const result = await app.request(
  {
    method: "com.google.antigravity/toggle-aux-pane",
    params: { tabType: "fileView", uri: "file:///path/to/file.ts" },
  },
  z.object({ isError: z.boolean().optional() }).passthrough()
);
```

---

## Host context and theming

`hostContext` provides `theme` (`light` or `dark`), `styles.variables`, `platform: "web"`, `displayMode: "inline"` (the only mode Antigravity offers), `locale`, `timeZone`, and `containerDimensions.maxHeight` for inline views.

`styles.variables` uses standard token names:

- `--color-background-{primary,secondary,tertiary,inverse,disabled,info,danger,success,warning}`
- `--color-text-{primary,secondary,tertiary,inverse,info,danger,success,warning,disabled}`
- `--color-border-{primary,secondary,inverse,info,danger,success,warning}`
- `--color-ring-{primary,info,danger,success,warning}`
- `--font-sans`

Always declare fallback values because Antigravity omits missing tokens:

```css
body {
  background: var(--color-background-primary, #ffffff);
  color: var(--color-text-primary, #1f1f1f);
  font-family: var(--font-sans, system-ui, sans-serif);
}
```

---

## Isolation and CSP rules

- Each view loads in an isolated iframe with a unique or opaque origin.
- Browser storage (`localStorage`, `IndexedDB`, and cookies) is unavailable or temporary and never persists across views. Store state on the server.
- Default CSP is `default-src 'none'`. Inline scripts, inline styles, and `data:` or `blob:` media work by default.
- Network requests (`fetch`, WebSocket), nested frames, `<base>`, forms, and plugins stay blocked by default.
- To allow external origins, declare `_meta.ui.csp` on the `ui://` resource with `resourceDomains`, `connectDomains`, `frameDomains`, or `baseUriDomains`.
- Use bare `http(s)` or `ws(s)` origins with optional `*.` subdomain or port. Antigravity drops paths, keywords, and quotes silently.
- Prefer `app.callServerTool()` over `connectDomains` so credentials stay on the server and calls remain auditable.
