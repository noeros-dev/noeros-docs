# AGENTS.md

Working notes for anyone — person or agent — who picks up Noeros. Read this before
touching code, and update it when the state changes.

The goal is that switching between agents costs nothing: the next one reads this
file and knows what is true, what is decided and what is off limits.

---

## What Noeros is

Noeros is a terminal agent with a journaled graph runtime and a separate Tool SDK.
The earlier VS Code editor sits outside the current agent migration.

The four active checkouts live side by side:

| Repository | Purpose |
| --- | --- |
| `noeros` | terminal agent in `cli/`, SDK and Canvas in `noeros/` |
| `noeros-tools` | core module in `core/`, web module in `web/module/` |
| `noeros-docs` | operator and engineering guides |
| `noeros-tool-sdk` | custom tool authoring, approval and QuickJS runtime |

The legacy editor, providers and theme have separate local checkouts.

## State

What is done:

- **Editor** builds, runs and is branded. Landing screen, watermark, Carbon
  product icons, square corners, Open VSX gallery, no command center in the
  title bar, Welcome page removed. VS Code 1.143.1.
- **Engine** builds and runs the agent loop with a mock model or a live
  OpenAI-compatible provider. It has a node/graph contract, executor, SQLite
  journal with resume and fork, branch memory, prompt nodes, sandboxed modules
  with worker services, a JSON-RPC server, a canvas and a CLI. The SDK builds
  under `noeros/` with `pnpm build` from the repository root. See the [SDK layout](docs/sdk.md#layout)
  and [test notes](docs/engineering.md#testing-strategy).
- **Terminal agent** (`cli/` in Noeros) uses the tools module, loads enabled skills
  automatically, stores transcripts in `.noeros/transcripts/`, and supports
  clipboard images and window screenshots on Windows. `browser.use` starts an
  isolated BrowserOS Neo session with a persistent workspace profile on Windows x64. `/reboot` reopens
  the saved session when available. See the [terminal guide](docs/commands.md#terminal-agent).
- **Tools** ships `com.z1.tools@0.5.5` as one worker-mode tools service.
  It provides filesystem operations, shell, background tasks, Git, images,
  planning and `social.search` for public sources. See the [manifest](https://github.com/ayzitix/z1-tools/blob/defcee2/manifest.json)
  and [tool reference](https://github.com/ayzitix/z1-tools/blob/defcee2/README.md).
- **Web tools** ships `com.z1.web@0.4.2` for public web fetch, Stack Exchange
  search, and GitHub issue search. The CLI uses Phrona for general web search. See the [web module](https://github.com/ayzitix/z1-web/blob/e56aad0/module/index.js).
- **Subagents** run and are reviewed: a parent can delegate to a child agent
  with a narrowed tool grant, and children run **in the background by default**
  (`wait: true` restores blocking). A settled child's report is delivered in an
  automated turn of its own — the session wakes itself, so the parent does not
  need the user to type again. The live row is green. See
  [docs/subagents.md](docs/subagents.md).
- **Theme** is finished: `z1 Ocean` (white), `z1 Default` and `z1 Soft` (dark),
  released as a VSIX and documented with generated palette cards.

What is not done:

- **The editor does not start the engine.** No panel, no process management, no
  client. This is the next piece of work, and it should start with the smallest
  slice: start the engine, show its status, send one prompt.
- **Cooperative worker cancellation** remains limited. The host stops the
  worker when a tool stays blocked in `ctx.process.run`. See the
  [subagent cancellation limits](docs/subagents.md).
- **No OS sandbox** for untrusted modules. Node's permission model is not a
  network boundary.
- **Approval modes beyond per-node `auto | ask | deny`** are not designed.
  Escalation at runtime is a separate decision and is not implemented.

The editor ships the released themes as-is: `z1 Ocean` (light), `z1 Default`
and `z1 Soft`. `z1 Ocean` is the default light theme and `z1 Default` the
default dark theme. `z1 Dark` was dropped.

---

## Rules

These are not preferences. They are what the project has decided, mostly after
getting it wrong once.

### One engine in the Noeros repository

The active engine is in `noeros/packages/`, and the terminal console is in
`cli/` of the same repository. The launcher dispatches graph and module
commands to `noeros/apps/cli/`.

### No concrete tools in the SDK

Tools live in `noeros-tools`, a separate repository. The SDK owns the tools service
contract, the module capability broker and the worker adapters — not `read`,
`write`, `shell` or `git` implementations. Adding one to the SDK is a design
change, not a feature.

### Verify the SDK workspace

Use `pnpm build` and `pnpm test` from the Noeros repository root. The build covers the
packages in `noeros/`. See the SDK notices for inherited provenance.

### Commit frequently

Small commits at working boundaries, not one commit at the end of a session.
Noeros moves in milestones; each task ends with a review of the diff and the
checks, and the lead commits. Uncommitted work is work the next agent has to
rediscover.

### Do not copy

Clean room. The interface of other editors may be studied and measured, but not
copied: no source, no prompts, no assets, no CSS lifted from Cursor or anything
else proprietary. Reimplement from behaviour.

### Branch per experiment

Exploratory work goes on a branch, never on `main`. If an experiment is
abandoned, delete the branch rather than leaving debris on `main`.

### No half-finished work

One piece at a time, finished and verified, rather than five started. If a
change cannot be verified, say so instead of calling it done.

### Verify, then report

Never report a command as successful from its exit code alone — read its output.
A build script that swallows a failure and exits 0 has already cost this project
an hour. For any UI claim, look at pixels, not at the JSON that should have
produced them.

### Only change what you were asked to change

Editing the theme means editing `z1-theme`. Editing the editor means editing
`z1`. Editing the engine means editing the Noeros repository. A theme cannot fix a widget
drawn by the editor, and an editor CSS patch is not a theme change.

### Facts over guesses

Every claim in this repository's documentation cites a file. If something is
unknown, write that it is unknown. Do not fill gaps with plausible details.

---

## Conventions

| Area | Rule |
| --- | --- |
| Documentation | English, in this repository. Code comments in English. |
| Commits | `area: summary` — e.g. `sdk: fix the fork cursor`. Lowercase after the colon. |
| Areas | `editor`, `sdk`, `theme`, `docs`. |
| Versioning | `z1` follows the VS Code version. `noeros-sdk` is `0.x` until the editor integration lands. `z1-theme` is independent. |
| Theme colors | White surfaces, black accents, no hue that is not a state. See `docs/theme.md`. |
| Generated files | `noeros/packages/*/lib`, `noeros/apps/*/dist` and `packages/client/src/**/generated/**` are generated. Regenerate them, never edit them. |
| Images in docs | Generated from data by a script, never screenshots. |

---

## Where things live

```text
noeros/
  cli/                    terminal UI, browser, Phrona adapter, and CLI tests
  noeros/packages/        graph runtime, journal, sessions, checkpoints and hosts
  noeros/apps/cli/        SDK command dispatcher
  noeros/apps/canvas/     graph editor and run inspector

noeros-tools/
  core/                   com.z1.tools, including its manifest and tests
  web/module/             com.z1.web, including its manifest and worker code
  web/test/               web module tests

noeros-tool-sdk/
  src/creator/            proposal, review, build and install flow
  src/runtime/            QuickJS sandbox and broker
```

## Handing over

When you stop, leave the next reader these three things:

1. **What changed** — the commits, and whether they are pushed.
2. **What is verified** — which commands you actually ran and what they printed.
3. **What is next** — the single next step, not a wish list.

Then update the Status section above so the next agent starts from truth rather
than from the last conversation.

---

## Known traps

Summarised here, detailed in [docs/gotchas.md](docs/gotchas.md):

- `z1` needs **Node 24** with the same major as `.nvmrc`; the install aborts
  otherwise. `npm` must be below 13, and yarn must not be present.
- The editor build writes `VSCode-linux-x64` **next to** the repository, not
  inside it. `z1-build.sh` moves it.
- Checksums in `product.json` are unpadded base64.
- `pnpm noeros` runs with the workspace root as its cwd, so the CLI reads
  `INIT_CWD`; only `run` has `--cwd`.
- Rebuild `noeros/packages/node-host/lib/worker.js` after changing the node host.
- `noeros fork --at` counts a run's **own** sequence numbers; `run.get` replay uses
  merged numbering.
- A module grant, not its manifest, is the authority.
- `--no-modules` disables everything; `--no-service-modules` disables services
  only.
- A theme cannot color the watermark, the space behind modern panels, or window
  buttons. Those are editor CSS, not theme keys.
- **Never run `git status --ignored`** in `noeros`. It walks `node_modules`, hits
  long paths, and holds `.git/index.lock` for minutes; it has already blocked a
  commit. Use `git status --porcelain`.
- **On Windows a `process.kill` can lie.** SIGTERM to a detached child is often
  swallowed while Node reports success, and `process.kill(pid, 0)` can report a
  dead process as alive. Verify with `tasklist /FI "PID eq <n>"`, not with the
  signal call.
