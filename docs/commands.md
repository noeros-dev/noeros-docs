# Commands

Every command here was read from the repository it belongs to. Times are
estimates from the shape of the task, not measurements.

- [Agent engine](#agent-engine)
- [Terminal agent](#terminal-agent)
- [Editor (`z1`)](#legacy-editor-z1)
- [Theme (`noeros-theme`)](#theme-noeros-theme)

---

## Agent engine

### Requirements

| Item | Value | Where it is enforced |
| --- | --- | --- |
| Node | **24.9.0** or newer | `engines.node` in `package.json` |
| pnpm | **11** (`11.28.5` pinned) | `packageManager` in `package.json` |
| git | not needed to build; used by the repository | — |
| canvas only | a Chromium-based browser for the e2e test | Playwright |

```bash
node -v        # v24.9+ ; v26 is fine
pnpm -v        # 11.x
```

Node 24.9 is the first release with the stable `node:sqlite` API the journal
uses. A missing or older Node fails at import time, not at install time.

### Install and build

```bash
pnpm install
pnpm -C noeros build                 # tsc -b tsconfig.json; no output on success
pnpm -C noeros test                  # Vitest
pnpm noeros:canvas:build             # production canvas bundle (for studio)
```

`pnpm -C noeros build` is a solution build: it typechecks every `@noeros/*` package and
writes `lib/` next to each `src/`. Run it after changing `@noeros/node-host`; the
worker bootstrap `noeros/packages/node-host/lib/worker.js` is what child processes
execute.

`pnpm -C noeros clean` removes the build outputs.

### Commands

All commands are run from the Noeros repository root as `pnpm noeros <command>`.
The root launcher delegates SDK commands to `noeros/apps/cli/src/bin.ts`.

| Command | What it does | Output |
| --- | --- | --- |
| `pnpm noeros list` | list registered built-in nodes | `id  version  category  title`, one per line |
| `pnpm noeros validate <graph.json>` | parse and validate a graph | `ok: <n> nodes, <m> edges` or `code: message` lines, exit 2 |
| `pnpm noeros run <graph.json>` | run a graph document | `status: completed` then `port = value`; `--json` prints one object |
| `pnpm noeros run --template agent.loop --message <text>` | build and run the agent loop | `status: completed` then `output = "..."` |
| `pnpm noeros template list` | list built-in and static templates | `agent.loop@1.0.0  Agent loop` |
| `pnpm noeros tree` | list runs and their lineage | `runId  status  graphId  digest  ISO time  <- parent@seq` |
| `pnpm noeros fork <runId> --at <path\|seq>` | fork a run at a node path or own sequence | new run id, or `{ runId, parentRunId, forkSeq }` with `--json` |
| `pnpm noeros memory context <runId>` | print the branch-tree envelope | markdown sections, or JSON with `--json` |
| `pnpm noeros module list` | installed modules and their grants | id, version, services, capabilities |
| `pnpm noeros module propose <dir>` | hash and stage a module | `proposed <id>@<version>`, capabilities, integrity, next step |
| `pnpm noeros module approve <id>[@version]` | record a grant and install | `approved <id>@<version>`, grant, services |
| `pnpm noeros module rollback <id>` | return to the previous version | `rolled back <id> to <version>` |
| `pnpm noeros module audit` | print the hash-chained audit log | one JSON entry per line |
| `pnpm noeros serve` | headless JSON-RPC/WebSocket server | `noeros listening on ws://127.0.0.1:7331 token=<hex>` |
| `pnpm noeros studio` | server plus the built canvas | `noeros studio on http://127.0.0.1:7331/?token=...` |

Useful flags:

| Flag | Commands | Meaning |
| --- | --- | --- |
| `--json` | all of the above | one JSON value on stdout, nothing else |
| `--trace` | `run` | every run event as one JSON line on stderr |
| `--db <path>` | `run`, `tree`, `fork`, `memory context`, `serve`, `studio` | journal path (default `.noeros/runs.db`) |
| `--message <text>` / `--input <json>` / `--input-file <path>` | `run` | run seed; `--message` is plain text, `--input` is JSON |
| `--resume <runId>` / `--suspend` | `run` | continue or pause at an approval |
| `--approve auto\|ask\|deny` | `run` | node autonomy; `ask` prompts on stdin |
| `--module-approve ask\|auto\|deny` | `run` | module node approvals, default `ask` |
| `--model <provider>/<model>` / `--live` | `run --template`, `serve`, `studio` | real provider instead of the mock |
| `--no-modules` / `--no-service-modules` | `run` | disable node modules / service modules |
| `--cwd <path>` | `run` | project directory for config and relative paths |
| `--host` / `--port` / `--token` | `serve`, `studio` | bind address, default `127.0.0.1:7331` |

`--cwd` exists only on `run`. Under `pnpm`, the CLI otherwise uses `INIT_CWD`,
because pnpm runs the script with the package root as the process cwd.

Exit codes: `0` completed, `1` failed, `2` invalid graph or usage, `3`
cancelled, `4` suspended.

### Running the agent loop

```bash
# deterministic mock model; [[tool:echo]] makes the mock emit a tool call
pnpm noeros run --template agent.loop --message '[[tool:echo]] hi'
# status: completed
# output = "mock: done"

# a real OpenAI-compatible endpoint
export OPENAI_API_KEY=sk-...
pnpm noeros run --template agent.loop --live \
  --model openai/gpt-4.1-mini --message 'hello'

# a local server
export OPENAI_API_KEY=local
export Z1_OPENAI_BASE_URL=http://127.0.0.1:11434/v1
pnpm noeros run --template agent.loop --live --model openai/qwen3 --message 'hello'
```

`--model` without `--live` warns and keeps the mock. OpenAI is the documented
example; River and any compatible endpoint are configured the same way. Add a
provider in `noeros.config.json` (`id`, `envKey`, `baseURL`) and select it with
`--model <id>/<model>`. `Z1_<ID>_BASE_URL` overrides a base URL. Rate limits and
5xx retries are tuned with `Z1_LLM_RETRY_ATTEMPTS`, `Z1_LLM_RETRY_BASE_MS`,
`Z1_LLM_RETRY_MAX_MS`.

### Server and canvas

```bash
pnpm noeros:canvas:build
pnpm noeros studio
# noeros studio on http://127.0.0.1:7331/?token=...
```

`noeros studio` refuses to start with `canvas build not found; run
pnpm noeros:canvas:build` when `noeros/apps/canvas/dist/index.html` is absent. `noeros serve
--json` prints `{ "url": "ws://…", "token": "…", "port": … }`. The server
authenticates WebSocket requests with `Authorization: Bearer <token>` or
`?token=`.

### Diagnostics

```bash
pnpm -C noeros test --reporter=verbose       # per-test names
pnpm -C noeros test noeros/packages/runtime      # one package (path filter)
pnpm -C noeros exec tsc -b tsconfig.json     # same build, without the script
```

The journal is a SQLite file; `sqlite3 .noeros/runs.db '.tables'` shows `runs`,
`events` and `blobs`. Inspect it read-only while a command is not running.

---

## Terminal agent

The interactive console is in `cli/` and uses the SDK built from the same
Noeros checkout. Install the workspace dependencies and run `pnpm build` from
the repository root.

Run `pnpm noeros` from the repository root. To run in a different workspace,
invoke the launcher from that workspace. The examples assume the Noeros
checkout is a sibling directory.

```powershell
& '..\noeros\noeros.cmd'
& '..\noeros\noeros.cmd' --once 'Summarise this repo'
```

```sh
../noeros/cli/noeros
../noeros/cli/noeros --help
```

For a live model, configure the selected provider's API key, such as
`RIVER_API_KEY` or `OPENAI_API_KEY`. Use `NOEROS_SDK_REPO` to point the
launcher to a separate SDK build when developing the runtime.

| Flag | Meaning |
| --- | --- |
| `--model <provider/model>` | model for this session (also `/model`) |
| `--view compact\|medium\|full` | how much of each tool call is shown (also `/view`) |
| `--once "<prompt>"` | answer one prompt, print it, exit |
| `--image <file>` | attach a local image to a `--once` prompt |
| `--help` | print usage and the subagent policy, exit |

### Local state

Workspace data lives in `.noeros/`. The journal is `.noeros/runs.db`,
transcripts are in `.noeros/transcripts/`, and the browser profile is in
`.noeros/browser/profile`. Installed custom tools and their approvals live in
`.noeros/tools/`; Tool Creator drafts live in `.noeros/proposals/`.
The default per-user module store is `~/.noeros/modules`.

Close earlier releases before starting the updated launcher. It migrates
workspace `.z1/` and known Tool Creator entries under `.z2q/` to `.noeros/`.
A collision reports both paths before overwriting either destination. The
session fallback is `~/.noeros/projects/` or `$XDG_DATA_HOME/noeros/projects/`.
Override the session store with `NOEROS_SESSIONS_DIR`.

### Slash commands

| Command | What it does |
| --- | --- |
| `/agents` | open the subagent picker: list, open a transcript, stop one |
| `/agents <n\|runId>` | print that child's transcript |
| `/agents stop <n\|runId>` | stop a background child |
| `/context` | what the turn was built from: sources, tokens, read time |
| `/tools` | picker for enabling and disabling tools |
| `/sessions` | switch, rename or delete a session |
| `/view` | compact, medium or full output |
| `/model` | choose the model |
| `/paste` | attach an image from the Windows clipboard |
| `/reboot` | restart Noeros and reopen the current saved session when available |
| `/new` | new conversation; **running children survive** |
| `/exit` | cancel running children, wait briefly, exit |

`/agents` is an overlay rather than printed output so it can be opened **while a
turn is running**. Inside it: arrows and digits move, `Enter` opens a
transcript, `x` stops the selected child and keeps the picker open, `Esc`
closes without touching the draft.

### Skills

Use `.noeros/skills/<name>/SKILL.md` for project skills. Noeros also discovers skills
under `skills/` at the repository root or in the current workspace. Put
personal skills shared across projects in `~/.noeros/skills/<name>/SKILL.md`.
Project skills take precedence over personal skills. Within the project,
`.noeros/skills/` takes precedence over `skills/`, and within either layout the
copy nearest the workspace wins.

Noeros brings enabled skills into the prompt automatically on each turn, up to a
combined 32 KiB of skill context. `/tools` and `noeros tools` show `skill.<name>`
entries with the `✦ skill` marker. Use `/tools off skill.<name>` to disable
one and `/tools on skill.<name>` to re-enable it. The optional `requires-tools`
field flags missing tools. Each tool still uses its own permissions.

```markdown
---
name: reading-guide
description: Guide for reading project files
requires-tools: [read]
---

Read the project index before exploring individual files.
```

[CLI skill integration](https://github.com/ayzitix/z1-cli/blob/6a1775b/skills.ts) · [SDK skill discovery](https://github.com/ayzitix/z1-sdk/blob/6ac176fa/z1/packages/skills/src/catalog.ts)

### Isolated browser and local previews

The root `pnpm install --frozen-lockfile` installs the Playwright library.
On Windows x64, the first `browser.use` open or handoff installs the pinned
BrowserOS Neo release under `cli/native/browser-navigator/`.

Call `browser.use` with `action: "open"` and an HTTP(S) `url`. For a visible
window, set `headless: false`. The main workspace profile persists in
`.noeros/browser/profile`, including cookies and site data. Subagents use
temporary profiles. Use `handoff` for a manual step and select **Continue**
in the terminal after finishing it.

| Action | What it does |
| --- | --- |
| `snapshot` | Read the page and get element references for subsequent actions |
| `resize` | Pass `viewport: { width, height }` in CSS pixels. On Windows, also resize the visible browser window in screen pixels |
| `console`, `network` | Read console messages and network requests |
| `evaluate` | Run JavaScript in the page context |
| `click`, `type`, `press`, `tabs` | Interact with elements and manage tabs |
| `screenshot`, `close` | Save a page PNG in `.noeros/screenshots/` or close the isolated browser |

Launch dev servers and watchers with `background.start`. Bind local previews
to loopback and check readiness with `background.output` or an HTTP request.
Use `background.stop` to stop the task. On Windows the SDK blocks common
unmanaged launchers such as `cmd /c start` and PowerShell `Start-Process`.

[Browser tool and setup](https://github.com/ayzitix/z1-cli/blob/711e787/README.md#browser-previews-and-background-servers) · [Windows launch guard](https://github.com/ayzitix/z1-sdk/blob/5c79fc98/z1/packages/node-host/src/process-launch.ts)

### Web search and social media search

General `web.search` and `web.status` run through Phrona, which is built from
a pinned source revision. Run `/web build` in chat or `pnpm build:phrona` from
the Noeros root. Run `/web` to check the executable.

Install the web module from the `noeros-tools` checkout to add `web.fetch`,
`stack.search`, and `github.issues`. Use `grep` or `glob` for local project
files.

`social.search` handles public source lookups. Install `rsrc` with
`uv tool install research-sources==0.2.1` and make sure it is on `PATH`.
Use `source`, `action`, and `input` for each lookup.

| Source | Supported actions |
| --- | --- |
| `hn` | Search Hacker News or read a discussion |
| `appstore` | Search for apps or read a listing and its reviews |
| `x` | Read a public post by `/status/<id>` URL or numeric post ID |
| `reddit` | Read a public thread from the Arctic Shift archive |

For keyword searches on X or Reddit, use `web.search` with `site: "x.com"`
or `site: "reddit.com"`, then pass the result's post URL to `social.search`.
The archive can omit recent Reddit content. These lookups do not open a
personal browser profile or load session cookies.

[Social media search reference](https://github.com/ayzitix/z1-tools/blob/defcee2/README.md#social-media-search) · [Web module](https://github.com/ayzitix/z1-web/blob/e56aad0/module/index.js)

### Images and window screenshots

On Windows, copy an image or a single image file, press **Ctrl+V** in the
composer and press **Enter** to send it. If Windows Terminal handles the
shortcut itself, use `/paste` or unbind `ctrl+v` in its settings. To attach an
image already on disk, use `noeros --once "Describe this image" --image photo.png`.

Select an image-capable model with `/model`. Noeros recognizes
`river/deepseek-ai/DeepSeek-V4.1-Flash` by default. If you set
`Z1_VISION_MODELS`, its list replaces the built-in model list. The tools
module also provides `image.read` for images inside the workspace.

On Windows, `window.screenshot` lists window titles when called without
arguments. Give it an exact title or a unique fragment to capture one window.
It captures only the selected window, even when another window covers it.
Z1 briefly restores a minimized target and minimizes it again after capture.
When Windows Terminal is in the foreground, interactive Z1 also briefly
minimizes its own terminal and restores it when the operation ends, including
on capture errors. The PNG is saved in `.noeros/screenshots/` and returned to a
vision model for inspection.

[CLI image workflow](https://github.com/ayzitix/z1-cli/blob/6a1775b/README.md#images-on-windows) · [SDK vision model list](https://github.com/ayzitix/z1-sdk/blob/6ac176fa/z1/packages/node/src/image.ts) · [Tools reference](https://github.com/ayzitix/z1-tools/blob/29435f0/README.md)

### Sessions and restart

The CLI stores transcripts in `.noeros/transcripts/` in the project. A marked
legacy `z1/` transcript store can move there when the session opens. See
[state locations and overrides](engineering.md#where-state-lives).

Type `/reboot` to restart the launcher-backed console. If the agent requests
a restart using `reboot`, the terminal shows its reason and asks you to
confirm. Declining keeps the session running. Use `background.stop` to stop an
individual task started by Z1.

[CLI restart implementation](https://github.com/ayzitix/z1-cli/blob/6a1775b/reboot.ts) · [SDK process guard](https://github.com/ayzitix/z1-sdk/blob/6ac176fa/z1/packages/node-host/src/process-cleanup.ts)

### Project context

The agent reads `AGENTS.md` — that exact name and no other — and puts the
text into the system prompt of every turn, so the model starts from what the
project has decided instead of guessing it.

Code: `cli/project-context.ts` (discovery, limits, normalisation),
`cli/chat.ts` (the system stack and `/context`),
`cli/tests/project-context.test.mts`.

**Where it is read from.** From the working directory upwards to the git root
(`findRepoRoot`, `noeros/packages/session/src/paths.ts`), one `AGENTS.md` per
directory. The files are then concatenated from the root **down** to the working
directory, so the nearest file comes last in the text — naturally the
strongest where two files disagree. Outside a repository — no `.git` in any
directory above — only the working directory's own file is read; the walk does
not go higher.

**Limits.** Two, both measured in bytes:

| Limit | Value | What happens when it is hit |
| --- | --- | --- |
| one file | 32768 bytes (32 KiB) of text | only that much is used, cut on a character boundary and marked on a line of its own after a blank line: `… [z1: AGENTS.md truncated at 32768 bytes] …` |
| the whole chain | 65536 bytes (64 KiB) | the files furthest from the working directory are the ones dropped, and they are named |

The marker is a line of text, not a log line, and it costs about 50 bytes on top
of the per-file limit — so a cut file's block is slightly larger than 32768
bytes. That is deliberate: a model holding a prefix must know it holds a prefix,
and a prompt that stops mid-sentence in silence invites it to invent the rest.
At a small enough limit the marker is the whole body of the block — the heading
that names the file stays — and only a chain budget that drops every file
leaves a section that is nothing but the marker.

An empty file — or one holding only whitespace and a BOM — adds nothing at all
when it was read whole: there is no heading without a body. A file that was cut
is never silent, though: when the text that survives is only whitespace, the
marker still stands in its block.

What the chain budget dropped is named, farthest first, relative to the
repository root and comma-separated. The noun follows the count, and the budget
prints in bytes below 1 KiB:

```
[z1: 1 earlier project context file omitted: 2 KiB budget: AGENTS.md]
[z1: 2 earlier project context files omitted: 512 bytes budget: AGENTS.md, a/AGENTS.md]
```

Those two are file limits, not the prompt's: the stack this section joins has a
budget of its own, and the CLI raises it to take the section (see below).

**Normalisation.** A UTF-8 BOM is stripped and CRLF becomes LF, so the same text
does not change just because a file was checked out on Windows. The per-file
limit counts those normalised bytes, not the file on disk: a CRLF file that
fits once its line endings are gone is not cut. Reading costs at most
`2×limit+4` disk bytes per file — about 64 KiB at the default — which is enough
normalised text to fill the limit.

**The stack budget.** The prompt stack has a ceiling of its own: 6000 tokens by
default (`noeros/packages/prompt/src/stack.ts`). Everything the CLI adds —
the tool inventory, the session state and this project context — rides in one
non-required section, and a stack that has to cut drops only non-required
sections, that one before all the others. The CLI therefore raises the ceiling
by the section's own estimate plus a small margin, so this section fits with
room for the current tool inventory: a long `AGENTS.md` cannot push the tool
list out of the prompt. With no
`AGENTS.md` there is nothing to make room for, and the stack keeps its default.

**When it is read.** On every graph build, which is every turn. There is no
reload command and nothing to restart: an edit to `AGENTS.md` applies from the
next turn. `/context` reports what the turn was built from: the sources, how
many files the budget dropped (`N earlier omitted`), the token estimate and the
time the files were read. With a marker-only chain, the sources it lists are
the dropped files' paths, so nothing disappears without a name.

**Not in this slice.** No global level, so `~/.config/z1/AGENTS.md` is not read.
No `CLAUDE.md` fallback, so a repository carrying only that file gets no project
context. No `@import`: the text is taken as written. No subdirectory files on
demand: an `AGENTS.md` below the working directory is not picked up while the
agent works on files there.

Planned: the global level and the on-demand subdirectory files are later slices.

**Resume.** The project context is part of the prompt, so it is inside the
digest the run records. `noeros run --resume <runId>` after editing `AGENTS.md` is
therefore a different input and fails with `RESUME_MISMATCH` rather than
replaying with the old text; see [sdk.md](sdk.md#journal-resume-and-fork). That
is intended: the alternative is a resume that answers from context the file no
longer holds. The interactive CLI never meets it, because every turn is a new
run.

### What the transcript looks like

One line per fact, with a fixed vocabulary. The glyph is the state, the colour
is the meaning, and the text is prose:

| Row | Reads |
| --- | --- |
| your prompt | `❯ fix the failing test` (dim) |
| the model is thinking | `∴ Thinking…` (spinner) |
| assistant text | `⬢ I'll read the config first.` |
| a tool call | `⬢ Read package.json` |
| its result | `  ⎿  ✓ Read 7 lines` |
| a failure | `  ⎿  ✗ ENOENT: no such file or directory, lstat 'cli/x.ts'` |
| a turn ending | `⬢ done · 3.2s` |

A tool row is a **verb and its target**, never the argument JSON: `Read
package.json`, `Grep TODO`, `Shell git status --short`, `Move a.ts → b.ts`. An
absolute path keeps only its last segments (`…/src/main.ts`); the file name is
what identifies it. An unknown tool gets a humanised verb and its first
argument, so nothing ever prints `{"path":…}`.

A result says **what came back**, not how long it took: `Read 7 lines`, `List 32
entries`, `(no output)`. Timing stays in the journal, not on the row. A failure
drops the tool's `cannot read "x":` prefix (the call row already named the file)
and any absolute path, keeping the code and the sentence.

One blank line separates blocks - your prompt, each assistant message, each tool
round - and none sits inside a block. The three `/view` modes differ in what
they *keep*, not in vocabulary:

| | compact | medium (default) | full |
| --- | --- | --- | --- |
| assistant text | yes | yes | yes |
| tool call | only failures and background launches | one line per call; same-family calls fold (`⬢ Read 3 files · ✓`) | call row plus a result row |
| result | - | `· ✓ 7 lines` on the call line | `  ⎿  ✓ Read 7 lines` |

### Notes

- The prompt is composited, not a single line: `Esc` clears it, `Ctrl-C`
  exits (twice if armed), `Ctrl-D` on an empty prompt also exits.
- A settled background child's answer is delivered in its own turn, without
  waiting for you to type; see [subagents.md](subagents.md).
- `Z1_NO_WAIT=1` with `--once` leaves background children running instead of
  waiting for them; the run ids are printed.
- Tests run on `tsx`, one file per behaviour:

```bash
cd cli
node ../node_modules/tsx/dist/cli.mjs --tsconfig tsconfig.runtime.json tests/agents.test.mts
```

---

## Legacy editor (`z1`)

### Requirements

| Item | Value | Where it is enforced |
| --- | --- | --- |
| Node | **24.18.0**, same major as `.nvmrc` | `build/npm/preinstall.ts` |
| npm | below 13 | `build/npm/preinstall.ts` |
| yarn | must not be present | `build/npm/preinstall.ts` |
| Electron headers | 43.7.7, fetched by node-gyp | `.npmrc` |
| Python | 3.11 per `BUILD.md` | — |
| System libraries | `git jq python gcc make pkg-config libx11 libxkbfile libsecret krb5 fakeroot` | `BUILD.md` |

```bash
cat .nvmrc && node -v && npm -v && python3 --version
```

If the Node major does not match, the install prints
`*** Please use Node.js v24.18.0 or newer with the same major version (24)` and
throws before installing anything. `VSCODE_SKIP_NODE_VERSION_CHECK=1` bypasses
the gate, which is not recommended: the native headers are Electron's, not
Node's.

### Commands

| Command | What it does | Time | Writes |
| --- | --- | --- | --- |
| `npm ci` | clean install, runs `preinstall` and `postinstall` | 4–10 min cold | `node_modules/`, `build/npm/gyp/node_modules/`, `~/.cache/node-gyp/43.7.7` |
| `npm i` | same, but exits fast when state is unchanged | seconds | install-state hashes |
| `npm run compile` | TypeScript compile | 2–6 min | `out/` |
| `npm run build-fast` | incremental esbuild build | 1–3 min | `out/`, `.build/` |
| `./scripts/code.sh` | dev launch from source | first run, minutes | `.build/electron/` |
| `npm run electron` | download and unpack Electron | ~1 min | `.build/electron/` |
| `npm run gulp vscode-min-prepack` | compile built-in extensions | 3–8 min | `.build/extensions/` |
| `npm run gulp vscode-linux-x64-min-packing` | bundle and package | 5–15 min | `out-vscode-min/`, `out-build/`, `../VSCode-linux-x64/` |
| `./z1-build.sh` | the whole build | 10–25 min | `z1-linux-x64/` |
| `npm run test-node` | node unit tests | 1–5 min | — |
| `./scripts/test.sh --run <file>` | Electron unit tests | 2–10 min | `.build/crashes/` |
| `npm run test-extension` | integration tests | 5–20 min | temp workspaces |
| `npm run typecheck-client` | `tsc --noEmit` | 3–8 min | `.tsbuildinfo` |
| `npm run hygiene` | lint and hygiene gates | 1–6 min | — |

### `z1-build.sh`

1. `set -euo pipefail`, `cd` to its own directory.
2. `NODE_OPTIONS=--max-old-space-size=8192` — gulp and esbuild run out of memory
   without it.
3. `npm ci`.
4. `npm run gulp vscode-min-prepack` — the packing task alone bundles only a
   handful of extensions, so this step is not optional.
5. `npm run gulp vscode-linux-x64-min-packing`.
6. Find `VSCode-linux-x64` in the repository or next to it, else exit 1.
7. `rm -rf z1-linux-x64 && mv "$SRC" z1-linux-x64`.

### Scripts that do not exist

`verify-clean.sh`, `scrub-built-telemetry.sh`, `fix-checksums.sh` and
`rebrand.sh` are not in the tree. Branding is applied by committing the assets;
checksums are written by gulp; telemetry is removed by configuration, not by a
script.

---

## Theme (`noeros-theme`)

### Requirements

| Item | Value |
| --- | --- |
| bun | for `script/check-colors.ts` |
| python3 | for `script/make-images.py` |
| rsvg-convert | required by `make-images.py` |
| node/npm | only for `npx @vscode/vsce` |

There are no dependencies and no lockfile: the theme JSON files are the product.

### Commands

| Command | What it does | Time | Writes |
| --- | --- | --- | --- |
| `bun script/check-colors.ts` | rejects `include` chains, malformed hex, colours that read blue after compositing, and dark surfaces in the light theme | <1 s | nothing |
| `python3 script/make-images.py` | redraws the palette card from the theme JSON | 1–3 s | `.github/compare.svg`, `.github/compare.png` |
| `npm run package` | builds the VSIX | 5–20 s | `noeros-theme-<version>.vsix` |
| `code --install-extension noeros-theme-<version>.vsix` | installs it | seconds | the editor's extension directory |

Installing does not activate the theme. The user still has to pick it:
`Ctrl+K Ctrl+T`.
