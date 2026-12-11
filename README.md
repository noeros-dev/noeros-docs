<div align="center">

# Noeros documentation

**Build and run the Noeros terminal agent, SDK, and tools.**

</div>

Noeros is a terminal agent built on a journaled node-graph runtime.
The earlier VS Code editor and theme have their own build instructions.

| Repository | What it is | Stack |
| --- | --- | --- |
| `noeros` | the terminal agent, graph SDK, server and Canvas | TypeScript, Node 24.9+, pnpm |
| `noeros-tools` | `core/` for filesystem, shell, plans, Git and social search, and `web/module/` for public page fetch and specialized search | JavaScript |
| `noeros-docs` | documentation for the agent, SDK and tools | Markdown |
| `noeros-tool-sdk` | author, build and run custom tools in QuickJS | TypeScript, Node 20+ |

Canvas is a standalone app in Noeros. Legacy and provider sources remain local.

This repository holds the documentation for all of them. It is written for
someone who has just cloned a repository and needs to know what to type, and
for an agent that needs to continue the work without rediscovering it.

## Start here

- **[docs/commands.md](docs/commands.md)** — every command, with requirements
  and expected output. Start here if you want to build or run.
- **[Terminal agent guide](docs/commands.md#terminal-agent)** — launch
  Noeros, add skills, send images, and use the isolated browser or public search.
- **[AGENTS.md](AGENTS.md)** — the ground rules: what is done, what is not, what
  not to touch, and how to hand work to the next person or agent.
- **[docs/architecture.md](docs/architecture.md)** — how the terminal, runtime, and tools fit together.
- **[docs/sdk.md](docs/sdk.md)** — the engine in depth: nodes, graphs, journal,
  memory, modules, providers, protocol and canvas.
- **[docs/engineering.md](docs/engineering.md)** — the engineering handbook: who
  owns what, where state lives, and the contracts the executor, journal, prompt,
  modules and server keep.
- **[docs/hardening.md](docs/hardening.md)** — failure contracts from the
  hardening pass: constants, error strings, the test that pins each, and the
  limits that remain.
- **[docs/subagents.md](docs/subagents.md)** — child agents: the grant, the
  background default, and what a user sees in the terminal.
- **[docs/gotchas.md](docs/gotchas.md)** — the traps that cost hours.

## The short version

Run these commands from the directory containing the Noeros checkouts.

```bash
pnpm --dir noeros install --frozen-lockfile
pnpm --dir noeros build

npm --prefix noeros-tool-sdk ci
npm --prefix noeros-tool-sdk run build

./noeros/cli/noeros --help
./noeros/cli/noeros tool --help
```

On Windows, use `noeros\noeros.cmd` in place of `./noeros/cli/noeros`.
Once the launcher is on `PATH`, install the modules from the directory
containing the four checkouts:

```sh
noeros module propose ./noeros-tools/core
noeros module approve com.z1.tools@0.5.5
noeros module propose ./noeros-tools/web/module
noeros module approve com.z1.web@0.4.2
```

Phrona provides general web search. Build it with `/web build` or
`pnpm --dir noeros build:phrona`. The web module adds public page fetch,
Stack Exchange search, and GitHub issue search.

The updated module versions preserve the original module IDs. Project state
lives under `.noeros/`; see the terminal guide for [state and migration](docs/commands.md#local-state).
The provider checkout remains local and can write `noeros.config.json` from
the workspace with `node /path/to/noeros-providers/scripts/install-providers.ts --only openai`.

The [legacy editor](docs/editor.md) and [theme](docs/theme.md) have separate
reference guides.

## License

MIT. z1 is derived from VS Code and VSCodium, and the engine from DeepSeek
Harness; the original notices are kept in each repository.
