# Hyperflow plugins

Connect AI agents to Hyperflow's indexed multichain data (blocks, transactions, logs, ERC-20 transfers, balances, gas) over MCP.

Pick one or both:

| Plugin | Environment | Server URL |
|---|---|---|
| `hyperflow` | Production | `https://api.hyperflowlabs.com/mcp` |
| `hyperflow-stage` | Stage (testing) | `https://stage.api.hyperflowlabs.com/mcp` |

The commands below install production. For stage, use `hyperflow-stage`.

## Claude Code

```
/plugin marketplace add hyperflowfinance/hyperflow-plugins
/plugin install hyperflow@hyperflow
```

## Claude (web and desktop)

Customize > Plugins > Add > Add marketplace, enter `hyperflowfinance/hyperflow-plugins`, then install the plugin.

## Codex

```
codex plugin marketplace add hyperflowfinance/hyperflow-plugins
codex plugin add hyperflow@hyperflow
```

## GitHub Copilot CLI

```
copilot plugin marketplace add hyperflowfinance/hyperflow-plugins
copilot plugin install hyperflow@hyperflow
```

## VS Code

Add to your settings (experimental), then run **Chat: Open Customizations** and install:

```json
"chat.plugins.marketplaces": ["hyperflowfinance/hyperflow-plugins"]
```

## Gemini CLI

Installs production only.

```
gemini extensions install https://github.com/hyperflowfinance/hyperflow-plugins
```

## ChatGPT

Plugins > + > add a custom MCP server, paste a server URL, choose OAuth.

## Cursor

Open an install link:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=hyperflow&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcGkuaHlwZXJmbG93bGFicy5jb20vbWNwIn0=
cursor://anysphere.cursor-deeplink/mcp/install?name=hyperflow-stage&config=eyJ1cmwiOiAiaHR0cHM6Ly9zdGFnZS5hcGkuaHlwZXJmbG93bGFicy5jb20vbWNwIn0=
```

Or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hyperflow": {
      "url": "https://api.hyperflowlabs.com/mcp"
    },
    "hyperflow-stage": {
      "url": "https://stage.api.hyperflowlabs.com/mcp"
    }
  }
}
```

## Windsurf

In `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "hyperflow": {
      "serverUrl": "https://api.hyperflowlabs.com/mcp"
    },
    "hyperflow-stage": {
      "serverUrl": "https://stage.api.hyperflowlabs.com/mcp"
    }
  }
}
```

## Cline

MCP Servers > Remote Servers, or in the JSON config:

```json
{
  "mcpServers": {
    "hyperflow": {
      "type": "streamableHttp",
      "url": "https://api.hyperflowlabs.com/mcp"
    },
    "hyperflow-stage": {
      "type": "streamableHttp",
      "url": "https://stage.api.hyperflowlabs.com/mcp"
    }
  }
}
```

## Any other MCP client

Add a server URL from the table as a Streamable HTTP server.
