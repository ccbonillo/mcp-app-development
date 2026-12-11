---
name: mcp-app-development
description: >-
  Use when you build, package, modify, or debug MCP Apps for Antigravity.
  Apply this skill when an MCP tool renders an interactive HTML interface in
  the conversation, the side pane, or the full sidebar view. Prioritize
  stateless MCP v2 servers with Streamable HTTP before local Stdio servers.
metadata:
  icon: handyman
---

# Developing MCP Apps (MCP v2 Process)

An **MCP App** is an MCP tool that delivers an interactive HTML interface. The tool metadata references a `ui://` resource on the same server. When the tool runs, Antigravity fetches one HTML document and renders it in an isolated iframe. The iframe communicates with Antigravity over JSON-RPC on `postMessage`.

This skill implements the [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps) specification (`SEP-1865`) plus Antigravity extensions. It prioritizes the **MCP v2** protocol (`2026-07-28` specification) with stateless **Streamable HTTP** servers.

## Protocol priority rule

Follow this transport order for every MCP App:

1. Use **MCP v2 stateless Streamable HTTP** (`/mcp`) as the default server transport.
2. Use **Stdio** (`command` and `args`) only if the server must run as a local child process without HTTP.
3. Do not use the legacy HTTP+SSE transport (`2024-11-05`).

## Process overview

Follow six independent stages to build or update an MCP App. Each stage defines clear inputs, steps, and exit gates. You can re-enter and modify any stage without a full rewrite.

| Stage | Purpose | Reference |
| --- | --- | --- |
| Stage 1 | Define scope, transport, surfaces, and data limits | Inline below |
| Stage 2 | Build the stateless MCP v2 server and UI metadata | [references/mcp-v2-server.md](references/mcp-v2-server.md) |
| Stage 3 | Build and bundle the single-file HTML interface | [references/ui-app-and-host.md](references/ui-app-and-host.md) |
| Stage 4 | Package the plugin and register the server | [references/packaging-and-ops.md](references/packaging-and-ops.md) |
| Stage 5 | Run end-to-end verification and debug faults | Inline below |
| Stage 6 | Modify a target stage and iterate fast | [references/packaging-and-ops.md](references/packaging-and-ops.md) |

---

## Stage 1: Define scope and architecture

**Inputs:** User goal, target data sources, and required UI interactions.

1. Select **MCP v2 Streamable HTTP** as the primary transport.
2. Select **TypeScript** (`@modelcontextprotocol/server` and `@modelcontextprotocol/node`) or **Python** (`mcp>=2.0.0`).
3. Choose the UI surfaces: `inline`, `aux_pane`, or `global`.
4. Separate model text (`content`) from UI payloads (`structuredContent`).
5. Plan app-only tools for state persistence and for payloads above 1 MiB.
6. Confirm that the bundled HTML size stays under 10 MiB.

**Exit gate:** You have a written list of tools, `ui://` URIs, surfaces, and transport type.

**Modification hook:** To add a new surface or change transport, edit this stage first and update Stage 2 or Stage 4.

---

## Stage 2: Build the MCP v2 server

**Inputs:** Stage 1 tool list, `ui://` URIs, and chosen SDK.

Read [references/mcp-v2-server.md](references/mcp-v2-server.md) for complete TypeScript and Python MCP v2 code examples.

1. Initialize a stateless MCP v2 server (`McpServer` in TypeScript or `MCPServer` in Python).
2. Avoid session pinning and avoid `Mcp-Session-Id` state dependencies.
3. Register each UI resource with a `ui://` URI and MIME type `text/html;profile=mcp-app`.
4. Add optional `_meta.ui.csp` and `_meta.ui.prefersBorder` fields on the resource only when needed.
5. Register model tools with `_meta.ui.resourceUri` set to the `ui://` URI.
6. If the app opens in the side pane or sidebar, add `com.google.antigravity/ui.entrypoints`.
7. Make all tool arguments optional on entrypoint tools because Antigravity calls them with `{}`.
8. Register app-only tools with `_meta.ui.visibility` set to `["app"]`.
9. Return both `content` for the model and `structuredContent` for the app.
10. Expose the server on a Streamable HTTP endpoint such as `/mcp`.

**Exit gate:** The server starts cleanly, declares the `resources` capability, and serves valid `ui://` HTML under 10 MiB.

**Modification hook:** To add tools, change `_meta.ui`, or switch SDKs, modify only Stage 2 and keep the HTML contract stable.

---

## Stage 3: Build the self-contained UI app

**Inputs:** Stage 2 tool schemas, `structuredContent` shape, and app-only tool names.

Read [references/ui-app-and-host.md](references/ui-app-and-host.md) for SDK handlers, host capabilities, Antigravity extensions, theming, and CSP rules.

1. Install `@modelcontextprotocol/ext-apps` instead of custom `postMessage` code.
2. Create an `App` instance (or `useApp` and `useHostStyles` in React).
3. Register `ontoolinput`, `ontoolresult`, `ontoolcancelled`, and `onhostcontextchanged` before you call `app.connect()`.
4. Call `app.connect()` and read `app.getHostCapabilities()` and `app.getHostContext()`.
5. Hide buttons whose required capabilities are absent on the current surface.
6. Apply `theme` and `styles.variables` after `connect()` and on every `onhostcontextchanged` event.
7. Declare CSS fallback values for every host theme variable.
8. Save user edits immediately through `app.callServerTool()` because Antigravity never sends `ui/resource-teardown`.
9. Do not store persistent state in `localStorage`, `IndexedDB`, or cookies because iframe origins are temporary.
10. Bundle all scripts and styles into one HTML file with `vite-plugin-singlefile` or `esbuild --bundle`.

**Exit gate:** One self-contained HTML file renders with no external network requests under `default-src 'none'`.

**Modification hook:** To redesign the UI or change styling, modify only Stage 3 and point the server HTML path to the new build.

---

## Stage 4: Package and register the plugin

**Inputs:** Running MCP v2 server endpoint (or local executable) and bundled HTML file.

Read [references/packaging-and-ops.md](references/packaging-and-ops.md) for `plugin.json`, `mcp_config.json`, and Windows PowerShell or Bash reload commands.

1. Create a plugin folder at `~/.gemini/config/plugins/<name>/`.
2. Add `plugin.json` with required `name` and `description` fields.
3. Add `mcp_config.json` with the MCP v2 `url` endpoint (for example, `http://localhost:8000/mcp`).
4. If the server uses local Stdio fallback, configure `command`, `args`, `${PLUGIN_ROOT}`, and `${PLUGIN_DATA}` instead.
5. Restart an already active server from **MCP Servers** settings or call `RefreshMcpServers`.

**Exit gate:** Antigravity lists the `<plugin>_<server>` server as active and shows its tools and entrypoints.

**Modification hook:** To move from local Stdio to remote MCP v2 HTTP, edit only `mcp_config.json` in Stage 4.

---

## Stage 5: Verify and debug

**Inputs:** Registered plugin in Antigravity.

Run every check before you finish:

1. Confirm that the server responds to stateless HTTP requests with no `Mcp-Session-Id` requirement.
2. Confirm that the `ui://` resource returns MIME `text/html;profile=mcp-app` and stays under 10 MiB.
3. Confirm that inline rendering loads data and resizes up to 800 px.
4. If you declared entrypoints, confirm that the app appears in the `+` menu or left sidebar and opens with `{}`.
5. Switch between light and dark themes and confirm that colors update immediately.
6. Confirm that app-only tools persist edits and stay invisible to the model.

### Debugging checklist

| Symptom | Cause and fix |
| --- | --- |
| Error instead of app | Confirm MIME `text/html;profile=mcp-app`, non-empty HTML under 10 MiB, and server `resources` capability. |
| Blank frame | Confirm `app.connect()` ran without errors. Bundle assets inline or allow origins in `_meta.ui.csp.resourceDomains`. |
| Input appears without data | Result exceeds 1 MiB or `ontoolresult` registered after `connect()`. Register handlers first and fetch large data via an app-only tool. |
| `tools/call` fails | Tool is disabled, lacks `"app"` in `visibility`, belongs to another server, or exceeds 24 concurrent calls. |
| HTTP 400 or session error | Server enforces stateful MCP v1 session headers. Switch the server to stateless MCP v2 handling. |
| Connection fails on `/sse` | Legacy HTTP+SSE is unsupported. Point `mcp_config.json` `url` at the Streamable HTTP endpoint (`/mcp`). |
| Message or context buttons fail | Global view lacks `message` and `updateModelContext` capabilities. Gate controls on `app.getHostCapabilities()`. |
| Missing from `+` menu or sidebar | `com.google.antigravity/ui.entrypoints` is absent or attached to a tool without `resourceUri`. |
| `toggle-aux-pane` returns `isError` | `uri` is not a valid `file://` URI, or the active surface has no side pane. |
| Wrong colors after theme change | Re-apply `styles.variables` in `onhostcontextchanged`, or use `useHostStyles`. |

---

## Stage 6: Modify any stage safely

Use this matrix to re-enter only the affected stage:

| Change goal | Target stage | Required follow-up |
| --- | --- | --- |
| Add a tool or change payload schema | Stage 2 | Update Stage 3 handlers if `structuredContent` changed, then run Stage 5. |
| Change layout, components, or theme | Stage 3 | Rebuild HTML or use the env var HTML path, then reopen the view. |
| Add external CDN or API domain | Stage 2 | Update `_meta.ui.csp` origins, reload server, and run Stage 5. |
| Switch from Stdio to MCP v2 HTTP | Stage 2 and Stage 4 | Expose Streamable HTTP `/mcp`, update `mcp_config.json` `url`, and run Stage 5. |
| Add `aux_pane` or `global` entrypoint | Stage 2 | Add `com.google.antigravity/ui.entrypoints`, make args optional, and run Stage 5. |
