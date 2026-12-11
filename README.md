<div align="center">

# Noeros documentation

**Build and run the Noeros terminal agent, SDK, and tools.**

</div>

Noeros is a terminal agent built on a journaled node-graph runtime.
The earlier VS Code editor and theme have their own build instructions.

| Repository | What it is | Stack |
| --- | --- | --- |
| [z1](https://github.com/ayzitix/z1) | the editor — VS Code 1.143.1 source with z1 branding | TypeScript, Node 24, gulp |
| [noeros-sdk](https://github.com/ayzitix/z1-sdk) | the agent engine — a node-graph runtime, CLI, server and canvas | TypeScript, Node 24.9+, pnpm 11 |
| [noeros-cli](https://github.com/ayzitix/z1-cli) | interactive terminal agent with skills, sessions, images, an isolated browser and subagents | TypeScript, Node 24.9+ |
| [noeros-tools](https://github.com/ayzitix/z1-tools) | `com.z1.tools` module for filesystem, social search, shell, background tasks, Git and plans | JavaScript |
| [noeros-web](https://github.com/ayzitix/z1-web) | `com.z1.web` module for public web search and page fetching | JavaScript |
| `noeros-tool-sdk` | author, build and run custom tools in QuickJS | TypeScript, Node 20+ |
| `noeros-providers` | provider definitions and project config installer | TypeScript, Node 22.18+ |
| `noeros-theme` | the colour themes, shipped alone so they can be installed anywhere | JSON only |

The editor integration of `noeros-sdk` is planned. The canvas is currently a
standalone app.

This repository holds the documentation for all of them. It is written for
someone who has just cloned a repository and needs to know what to type, and
for an agent that needs to continue the work without rediscovering it.

## Start here

- **[docs/commands.md](docs/commands.md)** — every command, with requirements
  and expected output. Start here if you want to build or run.
- **[Terminal agent guide](docs/commands.md#terminal-agent-noeros-cli)** — launch
  Z1, add skills, send images, and use the isolated browser or public search.
- **[AGENTS.md](AGENTS.md)** — the ground rules: what is done, what is not, what
  not to touch, and how to hand work to the next person or agent.
- **[docs/architecture.md](docs/architecture.md)** — how the editor, the engine
  and the theme fit together.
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
pnpm --dir noeros-sdk install --frozen-lockfile
pnpm --dir noeros-sdk build

npm --prefix noeros-tool-sdk ci
npm --prefix noeros-tool-sdk run build
npm --prefix noeros-cli ci

./noeros-cli/noeros --help
./noeros-cli/noeros tool --help
```

On Windows use `noeros-cli\noeros.cmd`. To add a provider, run
`node /path/to/noeros-providers/scripts/install-providers.ts --only openai`
from the project directory. It updates `noeros.config.json` or an existing
`z1.config.json`.

The module IDs `com.z1.tools`, `com.z1.web` and `com.z1.providers` keep existing
installations compatible. See the [editor](docs/editor.md) and [theme](docs/theme.md)
guides for the earlier editor setup.

## Status

The editor builds and ships the themes. The SDK runs the agent loop with a
mock model or a live OpenAI-compatible provider. The terminal agent uses the
tools module, loads project and personal skills automatically, and can send
clipboard images and window captures on Windows. Editor integration is
planned. See [project status](AGENTS.md#state).

## License

MIT. z1 is derived from VS Code and VSCodium, and the engine from DeepSeek
Harness; the original notices are kept in each repository.
