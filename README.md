# MCP Workbench

**Connect, inspect and experiment with MCP tools.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A lightweight Model Context Protocol client for server connections, tool discovery and AI-assisted tool interaction.

> Status: existing prototype under active refinement. Current features are based on source inspection; no fresh runtime tests were run for this documentation change.

## What it does

MCP Workbench (formerly EasyMCP) is a terminal-based MCP client for connecting language models to tools. The existing implementation uses the Python MCP SDK and OpenAI, with local subprocess servers and legacy SSE connections.

| Capability | Current baseline |
| --- | --- |
| Local MCP servers | stdio, launched using NPX or UV configuration |
| Remote MCP servers | SSE |
| Tool interaction | Discover server tools and invoke them through an OpenAI-powered chat loop |
| Configuration | JSON server lists and add_server.py |
| Interface | Interactive terminal |

A dedicated tool inspector, modern Streamable HTTP support, permission controls, tracing and replay are **planned**, not currently shipped.

## Quick start

```bash
git clone https://github.com/mshojaei77/EasyMCP.git
cd EasyMCP
python -m venv .venv
```

Activate the environment and run:

```bash
python -m pip install -r requirements.txt
```

Create a local `.env` file with your authorized provider credentials:

```dotenv
OPENAI_API_KEY=your-key
OPENAI_MODEL=gpt-4o
```

The current default model is gpt-4o; use a model supported by your account. Do not commit credentials. Review configured servers before launching them: local server commands can execute code with your account's permissions, and remote endpoints may receive queries or tool arguments. Install NPX or UV only if your selected server requires it.

```bash
python main.py
```

Choose a trusted server and enter a query. To add a server, inspect and use:

```bash
python add_server.py
```

These are source-derived instructions, not a verified fresh installation. The existing SDK, SSE endpoints and provider calls may require compatibility updates. There is no verified bundled .env.sample file.

## Architecture at a glance

```mermaid
flowchart LR
  A[Terminal query] --> B[OpenAI tool selection]
  B --> C[MCP client session]
  C --> D[Selected server]
  D --> C
  C --> B
  B --> E[Response]
```

The current client is not a sandbox or production-grade tool authorization system. Do not connect untrusted servers or give it sensitive filesystem, database or write access. Tool outputs are untrusted data.

## Project map

- [main.py](main.py): connection lifecycle, tool invocation and chat.
- [add_server.py](add_server.py): configuration helper.
- [npx_servers.json](npx_servers.json), [uv_servers.json](uv_servers.json), [sse_servers.json](sse_servers.json): historical server definitions; inspect before use.
- [pyproject.toml](pyproject.toml): existing project dependencies.

The intended repository slug is MCPWorkbench. The current clone URL and commands intentionally retain EasyMCP until the GitHub settings and package migration are complete.

## Roadmap and contribution

See [ROADMAP.md](ROADMAP.md), [architecture](docs/ARCHITECTURE.md), [evaluation](docs/EVALUATION.md), [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) for original project software and documentation. Third-party dependencies and source data retain applicable rights.
