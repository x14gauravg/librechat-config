# LibreChat — Nomupay Integration Setup

Custom LibreChat configuration for the Nomupay & ACI payment integration assistant.

## What's included

| File | Purpose |
|---|---|
| `librechat.yaml` | MCP servers, agent instructions, interface lockdown, modelSpecs |
| `docker-compose.override.yml` | Custom image build, service overrides |
| `Dockerfile.custom` | Extends LibreChat image with git (required by uvx) |
| `.env.example` | Environment variable template (copy to `.env` and fill in secrets) |

## Quick Start

1. Clone the official LibreChat repo:
   ```bash
   git clone https://github.com/danny-avila/LibreChat.git librechat
   cd librechat
   ```

2. Copy these config files into the LibreChat directory:
   ```bash
   cp /path/to/this-repo/librechat.yaml .
   cp /path/to/this-repo/docker-compose.override.yml .
   cp /path/to/this-repo/Dockerfile.custom .
   cp /path/to/this-repo/.env.example .env
   ```

3. Edit `.env` and fill in your secrets (API keys, JWT secrets, etc.)

4. Start LibreChat:
   ```bash
   docker compose up -d
   ```

5. Open http://localhost:3080, register an account, and start chatting with the Nomupay Integration Agent.

## MCP Servers

| Server | Source | Purpose |
|---|---|---|
| `nomupay-dev-docs` | [x14gauravg/nomupay-dev-docs-mcp](https://github.com/x14gauravg/nomupay-dev-docs-mcp) | Nomupay API docs, endpoints, payment methods |
| `aci-dev-docs` | [x14gauravg/aci-dev-docs-mcp](https://github.com/x14gauravg/aci-dev-docs-mcp) | ACI gateway docs, COPYandPAY, result codes |
| `fetch` | [mcp-server-fetch](https://pypi.org/project/mcp-server-fetch/) | Fetch and read URLs |
| `context7` | [@upstash/context7-mcp](https://www.npmjs.com/package/@upstash/context7-mcp) | Live library documentation |
| `web-search` | [mcpcn-web-search-mcp](https://pypi.org/project/mcpcn-web-search-mcp/) | DuckDuckGo + Wikipedia search |
| `sequential-thinking` | [@modelcontextprotocol/server-sequential-thinking](https://www.npmjs.com/package/@modelcontextprotocol/server-sequential-thinking) | Structured problem-solving |

## Architecture

- **Agents-only mode**: No free chat with raw models. Users interact only through predefined agents.
- **MCP servers run inside LibreChat** via stdio (spawned as child processes by uvx/npx).
- **MongoDB** runs as a separate container for user data, chat history, and agent configs.
