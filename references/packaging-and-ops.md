# Plugin Packaging and Operations Reference (Stages 4 and 6)

Use this reference to package an MCP App as an Antigravity plugin, register MCP v2 HTTP or Stdio servers, and iterate quickly.

## Plugin directory layout

Place the plugin under `~/.gemini/config/plugins/<name>/`. Antigravity detects any folder with a valid `plugin.json` automatically without manual registration.

```text
~/.gemini/config/plugins/tasks/
├── plugin.json       # Required: {"name": "tasks", "description": "..."}
├── mcp_config.json   # Server registration (MCP v2 HTTP or local Stdio)
├── dist/app.html     # Optional: local single-file UI bundle
├── bin/tasks-server  # Optional: local server binary for Stdio fallback
└── assets/logo.svg   # Optional: plugin icon
```

Antigravity namespaces plugin servers as `<plugin>_<server>`. For example, a `tasks` server inside the `tasks` plugin becomes `tasks_tasks`. Use that full name in RPC calls and logs.

---

## Registering `mcp_config.json`

### Option A: MCP v2 Streamable HTTP (recommended primary)

Point `url` at the stateless Streamable HTTP endpoint (normally `/mcp`, never `/sse`):

```json
{
  "mcpServers": {
    "tasks": {
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

For production deployments, use an `https://` URL behind standard HTTP routing and load balancers.

### Option B: Local Stdio fallback

Use Stdio only when the server must run as a local child process. `${PLUGIN_ROOT}` expands to the plugin folder, and `${PLUGIN_DATA}` expands to a persistent data folder.

```json
{
  "mcpServers": {
    "tasks": {
      "command": "node",
      "args": ["${PLUGIN_ROOT}/dist/server.js", "--data_dir=${PLUGIN_DATA}"]
    }
  }
}
```

---

## Reloading an active MCP server

Antigravity detects new plugins without a restart. If a server already runs, restart it from **MCP Servers** settings or call `RefreshMcpServers` from an Antigravity terminal.

### Windows PowerShell

```powershell
$lsAddress = if ($env:ANTIGRAVITY_LS_ADDRESS) { $env:ANTIGRAVITY_LS_ADDRESS } else { "localhost:5387" }
Invoke-RestMethod `
  -Method Post `
  -Uri "http://$lsAddress/exa.language_server_pb.LanguageServerService/RefreshMcpServers" `
  -Headers @{ "x-codeium-csrf-token" = $env:ANTIGRAVITY_CSRF_TOKEN } `
  -ContentType "application/json" `
  -Body '{"serverName": "tasks_tasks"}'
```

### Bash (Linux and macOS)

```bash
curl -sf -H "Content-Type: application/json" \
  -H "x-codeium-csrf-token: ${ANTIGRAVITY_CSRF_TOKEN}" \
  -d '{"serverName": "tasks_tasks"}' \
  "http://${ANTIGRAVITY_LS_ADDRESS:-localhost:5387}/exa.language_server_pb.LanguageServerService/RefreshMcpServers"
```

---

## Rapid UI iteration (Stage 6)

To edit the Stage 3 UI without server rebuilds:

1. Configure the server to read the HTML file from an environment variable such as `TASKS_APP_HTML`.
2. Rebuild only the single-file HTML bundle after each UI edit.
3. Reopen the MCP App view in Antigravity so the host fetches the updated `ui://` document.
4. Keep the Stage 2 server and Stage 4 `mcp_config.json` unchanged during visual iteration.
