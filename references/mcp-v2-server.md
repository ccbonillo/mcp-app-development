# MCP v2 Server Reference (Stage 2)

Use this reference to implement a stateless **MCP v2** (`2026-07-28`) server for Antigravity MCP Apps. Both TypeScript and Python examples expose a Streamable HTTP endpoint at `/mcp`.

## MCP v2 stateless design rules

Follow these rules on every server:

1. Handle each HTTP request without session pinning or `Mcp-Session-Id` state.
2. Serve each UI view as a resource with a `ui://` URI and MIME type `text/html;profile=mcp-app`.
3. Keep each HTML document under 10 MiB. Antigravity fetches the HTML on each view open and never stores it in the trajectory.
4. Return both `content` (text for the model) and `structuredContent` (data for the app).
5. Do not place secrets in `content` because the model reads `content`.
6. Keep model `CallToolResult` payloads under 1 MiB because trajectory storage caps them. Fetch larger payloads through an app-only tool.

## Host metadata rules

Antigravity enforces these metadata constraints:

- `resourceUri` must start with `ui://`. If it does not, Antigravity drops the tool UI metadata. Antigravity also reads the legacy key `_meta["ui/resourceUri"]`.
- `visibility` accepts `"model"`, `"app"`, or both. An empty or absent list allows both. Tools with `["app"]` stay hidden from the model.
- `com.google.antigravity/ui.entrypoints` accepts `aux_pane` and `global` only on tools with `resourceUri`. Unknown entrypoint types are dropped.
- Each entrypoint accepts an optional `title`. Without `title`, Antigravity shows the tool name.
- Antigravity calls entrypoint tools with `{}`. Make every argument optional and return a valid default view.
- A finished call to an `aux_pane` tool can open automatically in the side pane. A second call updates that same pane.
- Optional resource `_meta.ui` fields include `csp` (`connectDomains`, `resourceDomains`, `frameDomains`, `baseUriDomains`) and `prefersBorder` (boolean).

---

## TypeScript MCP v2 example (primary)

Install the v2 TypeScript packages:

```bash
npm install @modelcontextprotocol/server @modelcontextprotocol/node zod
```

Create `server.ts` with a stateless Streamable HTTP handler:

```typescript
import fs from "node:fs";
import http from "node:http";
import { McpServer } from "@modelcontextprotocol/server";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/node";
import { z } from "zod";

const APP_URI = "ui://tasks/app.html";
const HTML_PATH = process.env.TASKS_APP_HTML ?? "./dist/app.html";

const INLINE_META = { ui: { resourceUri: APP_URI } };
const PANE_META = {
  ui: { resourceUri: APP_URI },
  "com.google.antigravity/ui": {
    entrypoints: [
      { type: "aux_pane", title: "Tasks" },
      { type: "global", title: "Tasks" },
    ],
  },
};
const APP_ONLY_META = { ui: { visibility: ["app"] } };

function createServer(): McpServer {
  const server = new McpServer({ name: "tasks-v2", version: "2.0.0" });

  server.registerResource(
    "tasks-app",
    APP_URI,
    {
      title: "Tasks App",
      mimeType: "text/html;profile=mcp-app",
      _meta: { ui: { prefersBorder: false } },
    },
    async () => ({
      contents: [
        {
          uri: APP_URI,
          mimeType: "text/html;profile=mcp-app",
          text: fs.readFileSync(HTML_PATH, "utf8"),
        },
      ],
    })
  );

  server.registerTool(
    "open_tasks",
    {
      title: "Tasks",
      description: "Open the task board view.",
      inputSchema: { filter: z.string().optional() },
      _meta: PANE_META,
    },
    async ({ filter }) => {
      const board = { filter: filter ?? "all", items: [] };
      return {
        content: [{ type: "text", text: `Opened task board (${board.filter}).` }],
        structuredContent: board,
      };
    }
  );

  server.registerTool(
    "create_board",
    {
      title: "Create a task board",
      description: "Create an inline task board.",
      inputSchema: { title: z.string() },
      _meta: INLINE_META,
    },
    async ({ title }) => ({
      content: [{ type: "text", text: `Created board: ${title}` }],
      structuredContent: { title, items: [] },
    })
  );

  server.registerTool(
    "app_save_board",
    {
      title: "Save board state",
      description: "Persist task board edits from the UI.",
      inputSchema: { items: z.array(z.string()) },
      _meta: APP_ONLY_META,
    },
    async ({ items }) => ({
      content: [{ type: "text", text: `Saved ${items.length} items.` }],
      structuredContent: { ok: true, count: items.length },
    })
  );

  return server;
}

const httpServer = http.createServer(async (req, res) => {
  if (req.url !== "/mcp") {
    res.writeHead(404).end("Not found");
    return;
  }
  const server = createServer();
  const transport = new StreamableHTTPServerTransport({ req, res });
  await server.connect(transport);
});

httpServer.listen(8000, () => {
  console.log("MCP v2 stateless server active on http://localhost:8000/mcp");
});
```

---

## Python MCP v2 example (primary)

Install the v2 Python SDK:

```bash
pip install "mcp[cli]>=2.0.0"
```

Create `server.py` with `MCPServer` and Streamable HTTP:

```python
import os
from pathlib import Path
from mcp.server import MCPServer

APP_URI = "ui://tasks/app.html"
HTML_PATH = Path(os.environ.get("TASKS_APP_HTML", "dist/app.html"))

INLINE_META = {"ui": {"resourceUri": APP_URI}}
PANE_META = {
    "ui": {"resourceUri": APP_URI},
    "com.google.antigravity/ui": {
        "entrypoints": [
            {"type": "aux_pane", "title": "Tasks"},
            {"type": "global", "title": "Tasks"},
        ]
    },
}
APP_ONLY_META = {"ui": {"visibility": ["app"]}}

mcp = MCPServer("tasks-v2", stateless_http=True, host="127.0.0.1", port=8000)


@mcp.resource(
    APP_URI,
    name="Tasks app",
    mime_type="text/html;profile=mcp-app",
    meta={"ui": {"prefersBorder": False}},
)
def app_html() -> str:
    return HTML_PATH.read_text(encoding="utf-8")


@mcp.tool(name="open_tasks", title="Tasks", meta=PANE_META)
def open_tasks(filter: str = "all") -> dict:
    return {
        "content": [{"type": "text", "text": f"Opened task board ({filter})."}],
        "structuredContent": {"filter": filter, "items": []},
    }


@mcp.tool(title="Create a task board", meta=INLINE_META)
def create_board(title: str) -> dict:
    return {
        "content": [{"type": "text", "text": f"Created board: {title}"}],
        "structuredContent": {"title": title, "items": []},
    }


@mcp.tool(meta=APP_ONLY_META)
def app_save_board(items: list[str]) -> dict:
    return {
        "content": [{"type": "text", "text": f"Saved {len(items)} items."}],
        "structuredContent": {"ok": True, "count": len(items)},
    }


if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

---

## Local Stdio fallback

Use Stdio only if the server cannot expose an HTTP port and must run as a local child process.

- In Python v2, call `mcp.run(transport="stdio")`.
- In TypeScript v2, connect `McpServer` to `StdioServerTransport` instead of `StreamableHTTPServerTransport`.
- Keep all `ui://` resource metadata and tool `_meta` fields identical across transports.
