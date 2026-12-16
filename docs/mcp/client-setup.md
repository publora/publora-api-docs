# MCP Client Setup Guide

Connect your AI assistant to Publora for all your channels or choose a dedicated Instagram or TikTok connection.

## Choose a server

| What you want | Connection name | Server URL |
|---|---|---|
| All channels, cross-posting or Agency work | `publora` | `https://mcp.publora.com/mcp` |
| [Instagram](https://docs.publora.com/mcp/instagram) posts, Reels, Stories and insights | `publora-instagram` | `https://mcp.publora.com/instagram` |
| [TikTok](https://docs.publora.com/mcp/tiktok) videos and photo posts | `publora-tiktok` | `https://mcp.publora.com/tiktok` |

The Instagram and TikTok servers show tools and results for one network in your personal workspace. They use the same Publora permissions as the general server. Your credential can still access other channels through the general server or API.

## Choose your client

For Instagram or TikTok, add a **custom** connection. Use the name and entire URL from [your row](#choose-a-server) in place of the general server name and URL in the setup examples. Keep existing entries if you add another server. Each connection may ask you to sign in separately.

- [Claude on web or desktop](#adding-it-by-url-instead) · [Claude Code](#claude-code-cli)
- [ChatGPT](#chatgpt) · [Grok Bot](https://docs.publora.com/mcp/grok-bot#connect)
- [Cursor](#cursor) · [VS Code](#vs-code) · [Other MCP clients](#other-remote-clients)

After signing in, ask the assistant to list the accounts on the connection you just added. Try the preview in the [Instagram guide](https://docs.publora.com/mcp/instagram#try-a-preview) or [TikTok guide](https://docs.publora.com/mcp/tiktok#try-a-preview). The publishing examples further down this page use the general server.

## Prerequisites

1. **Publora account** — Sign up at [publora.com](https://publora.com)
2. **Connected social account** — At least one platform connected in the Publora dashboard
3. **API key** — only for clients that authenticate with a static key. Get it from **API** in the sidebar (starts with `sk_`). Claude and other clients that sign in with OAuth don't need one.

> **Both auth paths work.** OAuth is the default in Claude — the client opens a browser window and you never paste a key — and Claude Code, Codex/ChatGPT, Cursor, VS Code, Manus and other browser-capable clients can complete the same flow. Static API-key headers (`Authorization: Bearer sk_...` or `x-publora-key: sk_...`) remain fully supported for any client that can send a header, and are the only option for headless / non-interactive environments.

> **Auth headers:** Direct REST API calls to `api.publora.com` require `x-publora-key: sk_...`. MCP accepts `Authorization: Bearer sk_...` (recommended for MCP clients) and also `x-publora-key: sk_...`. The key-based examples below use the recommended Bearer format.

> **MCP client header:** The MCP server automatically sends an `x-publora-client: "mcp"` header on internal API calls. This identifies MCP traffic server-side. Your account must have `mcpAccess` enabled. All standard plans — including the free Starter plan — have MCP access; only custom accounts with `mcpAccess` disabled will receive a `403` error.

---

## Claude (web, desktop and mobile)

For Instagram or TikTok, [add a custom connector by URL](#adding-it-by-url-instead). For the general server, select **Connect** in the Publora directory listing.

**[claude.ai/directory/publora](https://claude.ai/directory/publora)**

1. Claude opens a Publora window. Sign in to Publora if you aren't already; the consent page reads *"An application is requesting access to your Publora account"* and shows which account you are authorizing as.
2. Click **Approve**. Publora mints a dedicated API key for this connector (named `MCP (Claude #<id>)`) and hands it to Claude as the access token — **you never paste a key**. Manage or revoke it any time on the **API** page in your dashboard.
3. The general connector provides personal tools and `company_*` tools for Agency work and permitted Company account administration. Re-authorize the same way if you revoke the key.

No API key, no config file, no URL to paste. The connector belongs to your Claude account, so the same connection works in Claude on the web, in Claude Desktop and in the Claude mobile apps.

### Adding it by URL instead

Use a custom connector to choose your server.

1. In Claude, open **Customize → Connectors** ([claude.ai/customize/connectors](https://claude.ai/customize/connectors)), click **+** and choose **Add custom connector**.
2. Enter the [connection name and server URL](#choose-a-server) for the channels you want.
3. Leave **OAuth Client ID** and **OAuth Client Secret** under **Advanced settings** empty. Claude registers itself with Publora automatically through **OAuth 2.1** (Dynamic Client Registration + PKCE).
4. Click **Add**, then **Connect** — the same Publora window opens.

---

## Claude Desktop

Claude Desktop uses the same connectors as Claude on the web: open [the listing](https://claude.ai/directory/publora) and select **Connect**, or add Publora by URL as described above. There is no config file to edit. If Claude Desktop was already running when you connected on the web, restart it to see Publora.

The **Settings → Developer → Edit Config** file (`claude_desktop_config.json`) is for local MCP servers that run on your own machine. Publora is a remote server, so you don't need it.

### Verification

Start a new conversation and ask:

```text
"What MCP tools do you have available?"
```

Check the tools under the connection you added. Instagram and TikTok each offer `list_connections`, `create_post`, `list_posts` and `get_post`. Instagram also offers `profile_stats` and `post_stats`. The general server includes additional tools such as `account_context` and `company_*` tools for authorized workspaces.

---

## Claude Code (CLI)

In the commands below, replace both `publora` and its URL with the [name and URL you chose](#choose-a-server). Select that name when you run `/mcp`.

### Option 1: Sign in with OAuth (recommended)

```bash
claude mcp add --transport http --scope user publora https://mcp.publora.com/mcp
```

Then run `/mcp` inside Claude Code, select your connection, choose **Authenticate** and sign in to Publora in the browser window that opens. No API key needed. `--scope user` makes Publora available in every project; leave it out to add Publora to the current project only.

### Option 2: CLI Command with an API Key

For CI, a shared machine, or any environment that cannot open a browser, send a static key instead:

```bash
claude mcp add --transport http --scope user publora https://mcp.publora.com/mcp \
  --header "Authorization: Bearer sk_YOUR_API_KEY"
```

### Option 3: Global Configuration

Edit `~/.claude.json`:

```json
{
  "mcpServers": {
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com/mcp",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

### Option 4: Project Configuration

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com/mcp",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

Leave out the `headers` block in either file to sign in with OAuth through `/mcp` instead.

### Verification

After restarting Claude Code:

```bash
# Check connected MCP servers
/mcp

# Test Publora connection
"Show my connected social accounts"
```

---

## ChatGPT

For **Instagram or TikTok**, use ChatGPT on the web if your workspace allows [custom MCP servers](https://developers.openai.com/api/docs/guides/custom-mcp-server).

1. In **Plugins**, select **+ → Add custom MCP server**.
2. Enter the [connection name and full server URL](#choose-a-server). Choose **OAuth**.
3. Review the access request and select **Create as a plugin** if you agree.
4. Find the plugin in your personal or workspace plugins and **install** it. Sign in to Publora when prompted.
5. In chat, type `@` and choose the installed plugin.

For the **general server**, add the Publora app from the directory.

**[Publora in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a7074e91c008191942479b885fb0d9b)**

1. ChatGPT opens a Publora window. Sign in to Publora if you aren't already, and approve access. Publora mints a dedicated API key for this connection (named `MCP (<client name> #<id>)`), so you never paste a key. Manage or revoke it any time on the **API** page in your dashboard.
2. Start a chat and ask ChatGPT to use Publora, for example *"List my connected Publora accounts"*.

The app belongs to your ChatGPT account, so the same connection is available in the ChatGPT desktop app and in Codex when you sign in with that account. Files you generate or upload in a ChatGPT conversation can be attached to a draft with the `attach_media` tool.

---

## Cursor

Use `.cursor/mcp.json` for one project or `~/.cursor/mcp.json` for all projects. The example below uses the general server. For Instagram or TikTok, replace both the name and the URL with the [values for that server](#choose-a-server). If `mcpServers` already exists, add just the new entry inside it.

```json
{
  "mcpServers": {
    "publora": { "url": "https://mcp.publora.com/mcp" }
  }
}
```

Sign in to Publora when Cursor prompts you.

If you use an API key instead, set `PUBLORA_API_KEY` in the environment that launches Cursor. Inside your chosen server entry, add `"headers": { "Authorization": "Bearer ${env:PUBLORA_API_KEY}" }` alongside `"url"`. See [Cursor MCP configuration](https://cursor.com/docs/context/mcp) for details.

### Verification

1. Restart Cursor
2. Open the AI chat
3. Ask the assistant to list accounts using the connection name you added.

---

## VS Code / JetBrains / Other MCP Clients

### VS Code

Run **MCP: Add Server** from the Command Palette. Choose HTTP, paste the [full server URL](#choose-a-server) and use the connection name as the server ID. Choose where to save it and sign in when prompted. See the [VS Code MCP guide](https://code.visualstudio.com/docs/copilot/customization/mcp-servers) for configuration options.

### Other remote clients

In JetBrains or another client that supports custom remote MCP servers, choose **Streamable HTTP**. Enter the [server URL and connection name](#choose-a-server). Sign in with OAuth if supported. For key-based clients, use `Authorization: Bearer sk_YOUR_API_KEY` or `x-publora-key: sk_YOUR_API_KEY` in the client's secure settings. Keep keys out of chat.

Refer to your client's MCP configuration docs for the exact config-file path and top-level JSON key (commonly `mcpServers`, `servers`, or a client-specific path). The Claude Code, Cursor, and mcporter examples on this page cover the most common config shapes.

---

## Windsurf

Windsurf is an AI-powered IDE by Codeium.

### Configuration

Create or edit `.windsurf/mcp.json`:

```json
{
  "mcpServers": {
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

---

## Manus

Publora is a **published connector in [Manus](https://manus.im)' own directory** — nothing to install, no config file. Add it from **Settings → Connectors → Browse Connectors → Apps**, then authorize with your API key (some builds offer Publora's OAuth sign-in instead).

See [Manus Integration](./manus.md) for the full walkthrough, including the direct connector link and the mobile caveat.

---

## Replit

Add Publora to Replit Agent with the install link, or from **Settings → Integrations → Your integrations → Add custom → Add personal MCP server** with the URL `https://mcp.publora.com/mcp`. Click **Test & save**, then **Authorize Publora** and sign in; no API key needed. Agent chat needs a paid Replit plan.

See [Replit Integration](./replit.md) for the full walkthrough and the **Add to Replit** button.

---

## OpenClaw / mcporter CLI

[mcporter](https://github.com/openclaw/mcporter) is a CLI tool for connecting MCP servers to OpenClaw and other agents.

### List Available Tools

```bash
mcporter list --http-url https://mcp.publora.com --name publora
```

### With Authentication

```bash
mcporter list \
  --http-url https://mcp.publora.com \
  --name publora \
  --header "Authorization: Bearer sk_YOUR_API_KEY"
```

### Persist Configuration

```bash
mcporter list \
  --http-url https://mcp.publora.com \
  --name publora \
  --header "Authorization: Bearer sk_YOUR_API_KEY" \
  --persist config/mcporter.json
```

### Configuration File

Create `config/mcporter.json`:

```json
{
  "mcpServers": {
    "publora": {
      "url": "https://mcp.publora.com",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

See [OpenClaw Integration Guide](./openclaw.md) for complete autonomous agent examples.

---

## Multiple MCP Servers

You can use Publora alongside other MCP servers. They don't conflict — tools are merged.

### Example: Publora + Context7

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

### Example: Publora + GitHub + Filesystem

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_YOUR_TOKEN"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/files"]
    },
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com",
      "headers": {
        "Authorization": "Bearer sk_YOUR_API_KEY"
      }
    }
  }
}
```

---

## Programmatic Access (Python)

For testing or custom integrations, use Python:

### Installation

```bash
pip install mcp httpx
```

### Basic Example

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    headers = {"Authorization": "Bearer sk_YOUR_API_KEY"}

    async with streamablehttp_client("https://mcp.publora.com", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # List available tools
            tools = await session.list_tools()
            print(f"Available tools: {len(tools.tools)}")
            for tool in tools.tools:
                print(f"  - {tool.name}: {tool.description}")

            # Get connections
            result = await session.call_tool("list_connections", {})
            print(result.content[0].text)

asyncio.run(main())
```

### Full Workflow Example

```python
import asyncio
from datetime import datetime, timedelta
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def schedule_post_workflow():
    """Complete workflow: check connections, create post, verify."""
    headers = {"Authorization": "Bearer sk_YOUR_API_KEY"}

    async with streamablehttp_client("https://mcp.publora.com", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # Step 1: Get connections
            print("Getting connections...")
            connections = await session.call_tool("list_connections", {})
            print(connections.content[0].text)

            # Step 2: Schedule a post
            tomorrow = (datetime.utcnow() + timedelta(days=1)).replace(
                hour=9, minute=0, second=0, microsecond=0
            ).isoformat() + "Z"

            print(f"\nScheduling post for {tomorrow}...")
            result = await session.call_tool("create_post", {
                "content": "Hello from Python MCP client!",
                "platforms": ["linkedin-YOUR_PLATFORM_ID"],
                "scheduledTime": tomorrow
            })
            print(result.content[0].text)

            # Step 3: List scheduled posts
            print("\nListing scheduled posts...")
            posts = await session.call_tool("list_posts", {
                "status": "scheduled"
            })
            print(posts.content[0].text)

asyncio.run(schedule_post_workflow())
```

---

## Programmatic Access (TypeScript)

### Installation

```bash
npm install @modelcontextprotocol/sdk
```

### Basic Example

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

async function main() {
  const transport = new StreamableHTTPClientTransport(
    new URL("https://mcp.publora.com"),
    {
      headers: {
        Authorization: "Bearer sk_YOUR_API_KEY",
      },
    }
  );

  const client = new Client({
    name: "publora-client",
    version: "1.0.0",
  });

  await client.connect(transport);

  // List tools
  const tools = await client.listTools();
  console.log(`Available tools: ${tools.tools.length}`);

  // Get connections
  const result = await client.callTool({
    name: "list_connections",
    arguments: {},
  });
  console.log(result.content[0]);

  await client.close();
}

main();
```

---

## cURL Testing

Test the MCP server directly with cURL:

### Health Check

```bash
curl https://mcp.publora.com/health
# {"status":"ok","service":"publora-mcp"}
```

### Initialize Session

```bash
curl -X POST https://mcp.publora.com \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer sk_YOUR_API_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "capabilities": {},
      "clientInfo": {
        "name": "curl-test",
        "version": "1.0.0"
      }
    }
  }'
```

### List Tools

```bash
curl -X POST https://mcp.publora.com \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer sk_YOUR_API_KEY" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }'
```

---

## Environment Variables

For security, store your API key in environment variables:

### Shell

```bash
export PUBLORA_API_KEY="sk_YOUR_API_KEY"
```

### Configuration with env variable

Some clients support environment variable interpolation:

```json
{
  "mcpServers": {
    "publora": {
      "type": "http",
      "url": "https://mcp.publora.com",
      "headers": {
        "Authorization": "Bearer ${PUBLORA_API_KEY}"
      }
    }
  }
}
```

---

## Troubleshooting Setup

### Tools not appearing

1. **Restart your client** — MCP servers load on startup
2. **Check JSON syntax** — Validate the file locally, especially if it includes credentials.
3. **Check the transport** — Choose Streamable HTTP if your client asks for a transport.
4. **Check the URL** — Keep the full [server path](#choose-a-server). Both `https://mcp.publora.com/mcp` and `https://mcp.publora.com` open the general server.

### Authentication errors

For OAuth, reconnect the selected server and approve access in the Publora window. For a static API key, check the following.

1. **Include "Bearer" prefix** — `Authorization: Bearer sk_...`
2. **Check key format** — Should start with `sk_`
3. **Generate new key** — At publora.com → **API** in sidebar

> **Note:** Direct REST API calls to `api.publora.com` require `x-publora-key: sk_...`. MCP accepts both headers; use `Authorization: Bearer sk_...` for MCP client configurations unless your client or proxy requires the `x-publora-key` fallback.

### Connection refused

1. **Check internet** — Verify connectivity
2. **Test health endpoint** — `curl https://mcp.publora.com/health`
3. **Check firewall** — Ensure HTTPS is allowed

---

## Next Steps

- [Tools Reference](./tools-reference.md) — General server tools and single-network inputs
- [Examples](./examples.md) — Real-world conversation examples
- [Troubleshooting](./troubleshooting.md) — Common issues and solutions
