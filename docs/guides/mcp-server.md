# Publora MCP Server

Control Publora directly from AI assistants like Claude Code, Claude Desktop, Cursor, and any MCP-compatible client. No coding required -- just describe what you want in plain English.

## Choose your connection

To publish to one account at a time in your personal workspace, use [Instagram MCP](https://docs.publora.com/mcp/instagram) for photos, Reels, Stories and insights or [TikTok MCP](https://docs.publora.com/mcp/tiktok) for videos and photo posts. Follow the [client setup guide](https://docs.publora.com/mcp/client-setup#choose-your-client) to add the full URL as a custom server.

Each connection shows only its network's tools and results. The same Publora credential can still access your other channels through the general server or API. For cross-posting, Agency work or managing existing posts directly in chat, use the general server described below.

## Overview

[Model Context Protocol (MCP)](https://modelcontextprotocol.io) is an open standard that lets AI assistants connect to external tools and services. Publora provides a remote MCP server at `mcp.publora.com` -- one-time setup, then just talk to your AI.

**Perfect for:**
- **Marketers** -- schedule campaigns, check analytics, manage multiple accounts
- **Content creators** -- post to all platforms at once without leaving your AI chat
- **Business owners** -- delegate social media tasks to your AI assistant
- **Developers** -- integrate Publora into AI-powered workflows

**Just describe what you want:**

> "Show my connected social accounts"
> "Schedule a post to LinkedIn for tomorrow at 9am"
> "Delete my scheduled post for tomorrow"
> "Post this announcement to all my accounts"

## Quick Start

### Using Claude? Start here

Publora is in the Claude connectors directory. Open [claude.ai/directory/publora](https://claude.ai/directory/publora) and select **Connect** — that is the whole setup, on web, desktop and mobile alike. The steps below cover other MCP clients and Claude Code, which can sign in with OAuth or use a static key.

### 1. Get Your API Key

Log in to [Publora](https://publora.com) → **API** in the sidebar → Copy your key (`sk_...`). Click **MCP** in the sidebar for additional setup instructions.

### 2. Configure Your MCP Client

Add Publora to your MCP configuration:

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

> **Note:** Both `https://mcp.publora.com/` and `https://mcp.publora.com/mcp` work as the MCP endpoint URL.

### 3. Restart Your Client

After restarting, your client lists personal and Company tools. Personal tools are included on every plan, with individual features subject to plan limits; Company tools require the appropriate Company account and role; client workspace publishing requires Agency access. Try asking:

> "List my connected social media accounts"

---

## Client-Specific Setup

### Claude Code (CLI)

Sign in with OAuth — no API key:

```bash
claude mcp add --transport http --scope user publora https://mcp.publora.com/mcp
```

Then run `/mcp`, select **publora**, choose **Authenticate** and sign in to Publora in the browser.

To use a static key instead (CI, headless machines), edit `~/.claude.json` or create `.mcp.json` in your project:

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

Restart Claude Code. Verify with `/mcp` command.

### Claude Desktop

Claude Desktop uses the same connectors as Claude on the web: open [claude.ai/directory/publora](https://claude.ai/directory/publora) and select **Connect**. There is no config file to edit — **Settings → Developer → Edit Config** is for local MCP servers only. To add Publora by URL instead, see [MCP Client Setup](../mcp/client-setup.md).

### Cursor

Create `.cursor/mcp.json` in your project:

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

### Using with Other MCP Servers

MCP servers don't conflict -- Claude loads all servers and merges their tools. Example with Context7:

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

---

## Available Tools

The general server offers 22 personal tools and 55 Company tools. When the server lists `submit_feedback`, the catalog totals 78 tools. The tables below list the personal tools. The [55 `company_*` tools](https://docs.publora.com/mcp/tools-reference#company-tools) cover Agency client work and permitted Company account administration; the [Agency quickstart](https://docs.publora.com/guides/agency-quickstart) shows the client post flow. Access follows the current account type and role.

### Posts

| Tool | Description |
|------|-------------|
| `list_posts` | List posts with filters (status, platform, dates, pagination; `responseFormat: concise` for token-lean previews) |
| `create_post` | Create a draft, schedule a post, or publish now with `publishNow: true`; accepts `mediaUrls` (fast media path), `platformSettings` and first comments |
| `get_post` | Get post group details |
| `update_post` | Edit a draft/scheduled post: replace `content` or the `platforms` target set, change status/schedule, publish now with `publishNow: true`, append `mediaUrls`, or merge `platformSettings` |
| `delete_post` | Delete a post group and all platform posts |

### Media

| Tool | Description |
|------|-------------|
| `attach_media` | Attach a file from ChatGPT (for example, one the user uploaded) with an optional SEO `fileName`; Publora downloads and checks it and leaves the post as a draft |
| `get_upload_url` | Get a presigned S3 URL for media upload |
| `complete_media` | Finalize a file uploaded via `get_upload_url` |
| `delete_media` | Remove a media slot from a post |
| `prune_media_reference` | Remove a stale media reference that `delete_media` cannot handle (fixes `MEDIA_REFERENCE_MISSING`) |

### Account and Connections

| Tool | Description |
|------|-------------|
| `account_context` | Your plan, available features, publishing quotas and schedule horizon — check before a batch of posts or after a quota error |
| `list_connections` | List all connected social media accounts |

<a id="statistics-mastodon-and-bluesky"></a>

### Personal statistics

| Tool | Description |
|------|-------------|
| `post_stats` | Published post counters for Instagram, Threads, YouTube, Mastodon, Bluesky or LinkedIn |
| `profile_stats` | Current profile counters or a LinkedIn summary for one connected account |

### LinkedIn Engagement

| Tool | Description |
|------|-------------|
| `linkedin_create_reaction` | React to a post (LIKE, PRAISE, EMPATHY, etc.) |
| `linkedin_delete_reaction` | Remove a reaction |
| `linkedin_create_comment` | Post a comment on a LinkedIn post |
| `linkedin_delete_comment` | Delete a comment from a LinkedIn post |
| `linkedin_create_reshare` | Reshare a LinkedIn post, optionally with commentary and visibility settings |
| `linkedin_list_mentionables` | List mentionable LinkedIn people with ready-to-paste mention tokens (paid plans) |
| `linkedin_company_lookup` | Turn a LinkedIn company page link into an organization mention token |
| `linkedin_person_lookup` | Turn a public LinkedIn profile link into a mention token through your own LinkedIn Page (paid plans and trials, 20 per day) |

> The two statistics tools need a plan with analytics (Pro, or a legacy Premium plan). The general server uses `post_stats` and `profile_stats` for personal LinkedIn metrics. Use [REST](https://docs.publora.com/openapi.yaml) for dedicated LinkedIn account and follower endpoints. LinkedIn feed-retrieval tools (`linkedin_posts`, `linkedin_post_comments`, `linkedin_post_reactions`) are implemented but disabled pending LinkedIn's `r_member_social` approval.

---

## Send private product feedback

When your general server connection lists `submit_feedback`, you can ask in a live chat to send your opinion about Publora to the Publora team. Connect with writable Publora OAuth or a writable Publora API key. The message is private and linked to the account you used to sign in. If you need to sign in, use [Publora](https://app.publora.com).

The assistant shows the exact message, sentiment and topic before sending. Approve that preview in a separate reply, ask for a change or decline. An assistant may offer this once per chat after helping with your task if you explicitly praise or criticize Publora or identify a product gap as a problem. Automated reports and background submissions are outside this flow. For help with a specific issue, use support@publora.com.

See the [approval example](https://docs.publora.com/mcp/examples#send-private-product-feedback) and [feedback tool reference](https://docs.publora.com/mcp/tools-reference#submit_feedback) for the fields, privacy and deletion process.

## Example Conversations

> **Note:** Analytics examples below illustrate REST-API capabilities. For [Agency metrics](https://docs.publora.com/endpoints/agency-analytics), use `company_post_stats` or `company_profile_stats` on the general server. Both support LinkedIn.

### Schedule a Post

> **You:** Schedule a post to my LinkedIn saying "Excited to announce our new product launch!" for tomorrow at 9am EST

> **Claude:** I'll schedule that post for you. Let me first check your connected accounts...
>
> Done! Post scheduled to LinkedIn for 2026-02-20 at 9am EST.

### Cross-Platform Posting

> **You:** Post "We're hiring! Check out our careers page" to Twitter, LinkedIn, and Bluesky right now

> **Claude:** I'll post that to all three platforms...
>
> Done! Published to:
> - Twitter: https://twitter.com/...
> - LinkedIn: https://linkedin.com/...
> - Bluesky: https://bsky.app/...

### Check Post Analytics

> **You:** How did my last LinkedIn post perform?

> **Claude:** Your post from Feb 15 received:
> - 1,250 impressions
> - 680 unique viewers
> - 28 reactions, 5 comments, 3 reshares
> - Engagement rate: 2.9%

### Content Planning

> **You:** Show me all my scheduled posts for next week

> **Claude:** You have 5 scheduled posts:
> 1. Mon 9am - LinkedIn: "Product update..."
> 2. Tue 2pm - Twitter + LinkedIn: "Blog post..."
> 3. Wed 10am - LinkedIn: "Case study..."
> 4. Thu 3pm - Twitter: "Quick tip..."
> 5. Fri 9am - LinkedIn + Bluesky: "Week recap..."

### Campaign Management

> **You:** Cancel all my draft posts and show me what's still scheduled

> **Claude:** Deleted 3 draft posts. You still have 2 scheduled:
> - Tomorrow 10am - LinkedIn: "Q1 results..."
> - Friday 2pm - Twitter: "Weekend tips..."

### Weekly Review

> **You:** Give me a summary of how my LinkedIn performed this week

> **Claude:** This week's LinkedIn performance:
> - 5 posts published
> - 4,230 total impressions
> - 89 reactions, 12 comments
> - Best performer: "Product launch" (1,850 impressions)
> - Follower growth: +47

---

## Python Client Example

For programmatic access or testing:

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    headers = {"Authorization": "Bearer sk_YOUR_API_KEY"}

    async with streamablehttp_client("https://mcp.publora.com", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # List tools
            tools = await session.list_tools()
            print(f"Available: {len(tools.tools)} tools")

            # Get connections
            result = await session.call_tool("list_connections", {})
            print(result.content[0].text)

asyncio.run(main())
```

Install dependencies:

```bash
pip install mcp httpx
```

---

## Verification

### Health Check

```bash
curl https://mcp.publora.com/health
# {"status":"ok","service":"publora-mcp"}
```

### Test MCP Handshake

```bash
curl -X POST https://mcp.publora.com \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer sk_YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}'
```

---

## Authentication

Tool calls are authenticated in one of two ways:

- **OAuth 2.1 sign-in** — Claude, Claude Code and other browser-capable clients open a Publora window; approving it mints a dedicated key for that client.
- **Your Publora API key** (the same key as for the REST API) via `Authorization: Bearer sk_...` (recommended) or `x-publora-key: sk_...`.

---

## HTTP Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/mcp` or `/` | MCP messages (Streamable HTTP) |
| GET | `/mcp` or `/` | SSE stream (server notifications) |
| DELETE | `/mcp` or `/` | Close session |
| GET | `/health` | Health check |

---

## Troubleshooting

### "API key required" Error

Ensure your Authorization header is correctly formatted:
- Correct: `Authorization: Bearer sk_abc123...`
- Wrong: `Authorization: sk_abc123...`

### Tools Not Showing

1. Check your MCP config syntax (valid JSON)
2. Verify the `type` is `"http"` (not `"url"`)
3. Restart your MCP client completely
4. Run `/mcp` in Claude Code to verify connection

### Session Errors

MCP uses sessions for stateful connections. If you see "Invalid or missing session", the server will automatically create a new one on the next request.

---

## Comparison: MCP vs REST API

| Feature | MCP Server | REST API |
|---------|------------|----------|
| **Interface** | Natural language via AI | HTTP requests |
| **Best for** | Interactive exploration, quick tasks | Programmatic integration, automation |
| **Setup** | One-time config | Per-request auth |
| **Tools** | Personal and Company tools (access depends on your account and role) | Full API access |
| **Rate limits** | Same as REST API | Same |

Use MCP for conversational workflows. Use REST API for production integrations.

---

*[Publora](https://publora.com) is built by [Creative Content Crafts, Inc.](https://cccrafts.ai) Need AI-powered content creation for LinkedIn, Threads, and X? Try [Co.Actor](https://co.actor) — the best AI service for authentic thought leadership at scale.*
