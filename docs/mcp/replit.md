# Replit Integration

Connect [Replit](https://replit.com) to Publora so Replit Agent can draft, schedule and publish your social media posts. You add Publora once, sign in with your Publora account, and then mention it in the Agent chat: "Use the Publora MCP server to schedule this for Tuesday at 9am on LinkedIn."

[![Add to Replit](https://replit.com/badge?caption=Add%20to%20Replit)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IlB1YmxvcmEiLCJiYXNlVXJsIjoiaHR0cHM6Ly9tY3AucHVibG9yYS5jb20vbWNwIn0=)

## Prerequisites

- A Publora account with at least one social account connected in the Publora dashboard. Replit Agent posts to the accounts you connected there; it can't connect new ones.
- A Replit account with a verified phone number. Adding Publora works on a free Replit account, but Agent chat needs a paid plan: on a new free account, Replit asks you to choose a plan before Agent answers.

The free Publora Starter plan works: 3 social accounts and 15 posts a month on every network except X. Posting to X needs the Pro plan.

## Connect

### With the button

**1. Open the install link.** Click **Add to Replit** above. Replit opens **Connect Publora** with the name and server address already filled in:

- **Display name:** `Publora`
- **MCP Server URL:** `https://mcp.publora.com/mcp`

Keep **Scan tool output for prompt injection** turned on.

**2. Test the connection.** Click **Test & save**. Replit reports that the server requires authentication and shows **Authorize Publora**.

**3. Sign in to Publora.** Click **Authorize Publora**. Publora opens; sign in and click **Approve**.

**4. Verify.** Open **Settings → Integrations → Your integrations**. Publora is listed with an **MCP** label and the status **Active**.

### By hand

Open **Settings → Integrations → Your integrations**, select **Add custom → Add personal MCP server**, enter the display name and server URL above, and continue from step 2.

Replit registers itself with Publora automatically, so you don't need an API key. After you connect, Agent fetches Publora's tools and can use them in all your projects.

## Ask before publishing

Agent picks tools by itself. To keep the final say, say it in the request: "Draft it and wait for my approval." If a tool needs confirmation, Replit asks before it runs.

## Using with Replit Agent

Mention Publora in the chat. Start with a request that only reads:

```text
"Use the Publora MCP server to list the social accounts I have connected."
```

Then:

```text
"Use Publora to write a LinkedIn post about our new pricing page and keep it as a draft."
"Schedule that post for Tuesday at 9:00 on LinkedIn and Bluesky."
"What is scheduled in Publora for next week?"
```

A post stays a draft when `scheduledTime` is omitted and `publishNow` is omitted or `false`. Setting `publishNow: true` publishes immediately, even without a scheduled time. To keep a post unpublished, explicitly ask Agent to save it as a draft.

To check that Agent can call Publora without reaching a real audience, ask it to post to `publora-playground`. Publora acknowledges the request without saving or publishing a post. This checks connectivity only; it does not verify real social-account access, quotas, scheduling, media processing or platform-specific publishing requirements.

## Disconnect

In Replit, open **Settings → Integrations → Your integrations**, select **Manage integration** next to Publora and choose **Disconnect**. In Publora, open **MCP** in the dashboard, go to **Connections** and disconnect **Replit MCP Connector**.

## Troubleshooting

**Agent asks you to choose a plan.** Agent chat isn't available on a free Replit account. Publora stays connected; it works once your Replit plan includes Agent.

**A post to Instagram, TikTok or YouTube won't schedule.** Instagram and TikTok need an image or video. YouTube requires a video; an image alone won't work. Attach the required media and ask again.

**Posting to X fails on the free plan.** X is available on the Pro plan.

**Tools stop working.** Open **Your integrations** and check Publora's status. If it isn't **Active**, disconnect it and add it again with the button above. If you disconnected Replit in your Publora dashboard, sign in again the same way.

**You'd rather use an API key.** Use the sign-in above instead. If you need a key, add it under **Advanced settings** as a custom header `Authorization` with the value `Bearer sk_YOUR_API_KEY`, and never paste it into the chat. If you already did, delete that key on the **API** page of your Publora dashboard and create a new one.

Questions: support@publora.com
