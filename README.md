<div align="center">

# mcp-app-development

**Drop-in Antigravity skill that turns MCP App development into a replicable six-stage MCP v2 process written in ASD-STE100 English.**

[Quick Start](#quick-start) · [What You Get](#what-you-get) · [How It Works](#how-it-works) · [References](./SKILL.md) · [Scope and Limits](#scope-and-limits)

[![Protocol](https://img.shields.io/badge/MCP-v2%20(2026--07--28)-blue.svg)](https://modelcontextprotocol.io)
[![Spec](https://img.shields.io/badge/MCP%20Apps-SEP--1865-green.svg)](https://github.com/modelcontextprotocol/ext-apps)
[![Writing](https://img.shields.io/badge/Style-ASD--STE100%20Issue%209-orange.svg)](#)
[![SDKs](https://img.shields.io/badge/SDKs-TypeScript%20%7C%20Python-purple.svg)](./references/mcp-v2-server.md)

</div>

## Quick Start

Override the built-in Antigravity `mcp-app-development` skill in under one minute by copying this folder into your global or workspace skills directory:

```powershell
Copy-Item -Recurse -Force "D:\skill\mcp-app-development" "$env:USERPROFILE\.gemini\config\skills\mcp-app-development"
```

| Scope | Platform | Command |
| --- | --- | --- |
| Global (all projects) | Windows PowerShell | `Copy-Item -Recurse -Force "D:\skill\mcp-app-development" "$env:USERPROFILE\.gemini\config\skills\mcp-app-development"` |
| Global (all projects) | Linux / macOS Bash | `cp -R ./mcp-app-development ~/.gemini/config/skills/mcp-app-development` |
| Workspace only | Windows PowerShell | `Copy-Item -Recurse -Force "D:\skill\mcp-app-development" ".\.agents\skills\mcp-app-development"` |

Because Antigravity loads workspace (`.agents/skills/`) and global (`~/.gemini/config/skills/`) skills before built-in skills, keeping `name: mcp-app-development` replaces the built-in skill automatically without editing application files.

## What You Get

- **MCP v2 priority by default.** Prioritizes stateless MCP v2 (`2026-07-28`) over Streamable HTTP (`/mcp`) and reserves local Stdio strictly as an explicit fallback.
- **Replicable six-stage pipeline.** Splits creation into independent stages with inputs, numbered imperative steps, exit gates, and modification hooks.
- **TypeScript and Python v2 examples.** Provides ready-to-adapt stateless server implementations using `@modelcontextprotocol/server` and `mcp>=2.0.0`.
- **ASD-STE100 Issue 9 compliance.** Uses short active-voice sentences, simple verbs, and consistent terminology across `SKILL.md` and all reference files.
- **Cross-platform operations.** Includes both Windows PowerShell and Bash `RefreshMcpServers` reload commands plus rapid HTML iteration via environment variables.

## How It Works

```mermaid
flowchart LR
    S1["Stage 1: Scope & Architecture"] --> S2["Stage 2: MCP v2 Server"]
    S2 --> S3["Stage 3: Single-File UI App"]
    S3 --> S4["Stage 4: Plugin & Transport"]
    S4 --> S5["Stage 5: Verify & Debug"]
    S5 --> S6["Stage 6: Modify Any Stage"]
    S6 -. "Re-enter any stage" .-> S2
    S6 -. "UI-only rebuild" .-> S3
    S6 -. "Transport swap" .-> S4
```

1. **Define the contract (Stage 1).** Select MCP v2 Streamable HTTP, SDK language, UI surfaces (`inline`, `aux_pane`, `global`), and size limits.
2. **Build server and UI separately (Stages 2–3).** Register `ui://` resources and tool metadata on a stateless server, then bundle `@modelcontextprotocol/ext-apps` into one HTML file.
3. **Register, verify, and iterate (Stages 4–6).** Point `mcp_config.json` at `/mcp`, pass the six-point verification checklist, and re-enter any single stage for later edits.

## Built-in Skill vs. Improved Skill

| Area | Built-in `mcp-app-development` | This `mcp-app-development` |
| --- | --- | --- |
| Default MCP transport | Local `stdio` (`bash` command) | **MCP v2 stateless Streamable HTTP (`/mcp`)** |
| Process structure | Flat reference document | **Six modular stages with exit gates and re-entry hooks** |
| Server examples | Python snippet only | **TypeScript v2 and Python v2 complete examples** |
| Reload commands | Bash `curl` only | **Windows PowerShell and Bash** |
| Writing standard | Informal technical prose | **ASD-STE100 Issue 9 compliant English** |

<details>
<summary>View repository structure and reference files</summary>

```text
mcp-app-development/
├── SKILL.md                         # Main skill: frontmatter, 6-stage process, checklists
├── README.md                        # Repository overview and installation guide
└── references/
    ├── mcp-v2-server.md             # Stage 2: TypeScript & Python stateless MCP v2 servers
    ├── ui-app-and-host.md           # Stage 3: @modelcontextprotocol/ext-apps, theming, CSP
    └── packaging-and-ops.md         # Stages 4 & 6: plugin layout, mcp_config.json, reloads
```

</details>

## Scope and Limits

> [!NOTE]
> This skill targets **Antigravity MCP Apps** (`SEP-1865`, `ui://` resources, and `com.google.antigravity/*` extensions). It enforces the 1 MiB trajectory cap on model `CallToolResult` payloads, the 10 MiB HTML cap, and stateless HTTP routing. Legacy HTTP+SSE (`2024-11-05`, `/sse`) is not supported.

## Documentation and Contributing

- Read [SKILL.md](./SKILL.md) for the complete six-stage workflow and debugging table.
- Keep all edits compliant with **ASD-STE100 Issue 9** (maximum 20 words per procedure sentence, 25 words per descriptive sentence, active voice, no contractions, no semicolons).
- Open an issue or pull request to propose additional SDK examples or host extension updates.

## License

Released under the MIT License. See [LICENSE](LICENSE) for details.
