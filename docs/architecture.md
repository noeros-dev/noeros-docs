# Architecture

One editor, one engine, one theme. The engine is a graph runtime; the editor is
its client (planned).

```
┌──────────────────────────────────────────────────────────┐
│ z1 — the editor                                          │
│   VS Code 1.143.1 source + z1 branding                   │
│   extensions/theme-defaults  ← the theme                 │
│                                                          │
│   ┌────────────────────────────────────────────────────┐ │
│   │ starts the engine (planned: CLI or in-process)     │ │
│   └───────────────────────┬────────────────────────────┘ │
└───────────────────────────┼──────────────────────────────┘
                            │ CLI · JSON-RPC over WebSocket
                            ▼
┌──────────────────────────────────────────────────────────┐
│ noeros-sdk — the agent engine                                │
│                                                          │
│   apps/cli        noeros run/tree/fork/module/serve/studio    │
│   apps/canvas     React Flow graph editor                │
│   packages/server JSON-RPC over WebSocket, run control   │
│   packages/protocol method map, events, transport        │
│                          │                               │
│                          ▼                               │
│   ┌────────────────────────────────────────────────────┐ │
│   │ graph engine                                       │ │
│   │   @noeros/node      node contract, ports, autonomy      │ │
│   │   @noeros/graph     document, validation, digest        │ │
│   │   @noeros/runtime   executor: dataflow + flow           │ │
│   │   @noeros/nodes     core, flow, llm, tool, prompt       │ │
│   │   @noeros/agent     the agent loop as a graph           │ │
│   └───────┬───────────────────┬───────────────┬────────┘ │
│           │                   │               │          │
│           ▼                   ▼               ▼          │
│   @noeros/journal          @noeros/memory       @noeros/module       │
│   SQLite runs,         branch-tree      manifests,       │
│   forks, blobs         context          grants, audit    │
│                                              │           │
│                                              ▼           │
│                                     @noeros/node-host        │
│                                     child process,       │
│                                     capability broker    │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│ noeros-tools — the `com.z1.tools` module                     │
│   fs, search, shell and git behind one `tools` service   │
└──────────────────────────────────────────────────────────┘
```

## Editor

`z1` is the VS Code source tree at 1.143.1 with VSCodium's build patches and
z1's branding. The application is compiled from `src/`, not wrapped.

What z1 adds on top of upstream:

| Addition | Location |
| --- | --- |
| Landing screen in the empty editor group | `src/vs/workbench/browser/parts/editor/z1Landing.ts` |
| Empty-editor watermark with rotating body and cursor-tracking eyes | `src/vs/workbench/browser/parts/editor/z1Watermark.ts` |
| Three built-in themes | `extensions/theme-defaults/themes/z1-*.json` |
| Carbon product icons as the default | `extensions/icons-carbon/`, default set in `themeConfiguration.ts` |
| Square corners everywhere | `src/vs/workbench/browser/media/style.css` |
| No command center in the title bar | `src/vs/workbench/browser/workbench.contribution.ts` |
| No Welcome page | `src/vs/workbench/contrib/welcomeGettingStarted/` |

The default dark theme is a constant, not a setting:
`COLOR_THEME_DARK = 'z1 Default'` in
`src/vs/workbench/services/themes/common/workbenchThemeService.ts`, together
with `COLOR_THEME_DARK_INITIAL_COLORS` that prevents a blue flash while the real
theme loads.

The editor does not start the engine yet: no panel, no process manager, no
client. That is the next piece of work.

## Agent engine (`noeros-sdk`)

The engine is a standalone node-graph runtime in the `noeros/` workspace.
The `@noeros/*` packages compose the provider, tool and session boundaries.
The SDK repository retains the original DeepSeek Harness license and notices.

A run is a graph, not a chat turn. Nodes have typed data ports and ordered flow
ports. The executor pulls data from cache and follows flow tokens; loops and
maps are nested graphs, not free cycles. Every execution is a checkpoint in an
append-only SQLite journal, so a run resumes after a crash and a fork is a
pointer rather than a copy.

Data flow, end to end:

```
CLI / canvas / server
  → graph document (or template)
  → @noeros/runtime executor
      → node registry (built-in, module, service)
          → llm · tools · fs · artifacts · memory · approval
              → provider  (OpenAI-compatible HTTP)
              → module worker  (child process, capability broker)
  → @noeros/journal  (runs, events, blobs, forks)
  → @noeros/memory   (ancestors, siblings, recent steps)
```

The server exposes the same runtime over JSON-RPC/WebSocket:
`node.list`, `graph.*`, `run.start/resume/cancel/get/subscribe/fork`,
`approval.respond`, `artifact.get` and `module.*`. `noeros studio` serves the built
canvas from that server.

### Subagents

A subagent is the engine calling itself with a smaller surface. The parent's
`subagent` tool resolves a **tool grant** (a filtered subset of the parent's
tools), starts a **child run** in the same journal, and returns either the
child's text or a run id.

```
parent run ──subagent──▶ grant resolution ──▶ child run ──▶ result text
    │                      (enable/disable,       │            │
    │                       no nesting,           │            └─▶ tool result (wait: true)
    │                       unknown name fails)   │            └─▶ delivery block (next turn)
    └── budget: 4 concurrent, 8 per session ──────┘
```

The child is an ordinary run with its own graph, so it inherits the journal,
the approval path and the module sandbox. What it does not inherit is the
parent's conversation, context or tools beyond the grant.

Details, including the background/`wait` split and cancellation, are in
[subagents.md](subagents.md).

The engine tour is in [sdk.md](sdk.md); the contracts for ownership, state, the
executor and the journal are in [engineering.md](engineering.md); failure
contracts and their remaining limits are in [hardening.md](hardening.md).

## Theme

The theme is a separate repository because a colour theme is a distributable
artifact on its own. It is also vendored into the editor at
`extensions/theme-defaults/themes/`, which is what makes it the default.

Its rules are documented in [theme.md](theme.md). The short version: white
surfaces, black accents, no hue that does not carry a state.

## What is deliberately not here

| Absent | Why |
| --- | --- |
| Telemetry endpoints and update feed | removed by configuration |
| Microsoft Marketplace | Open VSX instead |
| Concrete agent tools | a separate repository (`noeros-tools`, the `com.z1.tools` module) |
| Editor ↔ engine integration | planned; the canvas is standalone for now |

