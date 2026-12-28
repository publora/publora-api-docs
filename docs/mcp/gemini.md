# Gemini Integration

Connect [Gemini](https://gemini.google.com) to Publora and let it draft, schedule and publish your social media posts from a chat. You add Publora once as a custom app, sign in with your Publora account, and then ask in plain words: "Schedule this for Tuesday at 9am on LinkedIn and Bluesky."

On this page:

- [Gemini app](#gemini-app) on the web and on your phone
- [Gemini CLI](#gemini-cli) in the terminal

## Gemini app

### Prerequisites

- A Publora account with at least one social account connected in the Publora dashboard. Gemini posts to the accounts you connected there; it can't connect new ones.
- A personal Google account. Work and school accounts don't show the **Custom** button, so you can't add Publora from them yet.
- Google's other requirements for custom apps: you're 18 or over and in the US, Gemini is in English, and History is on in Gemini. See [Connect & manage custom apps for Gemini Apps](https://support.google.com/gemini/answer/17209137).

No Gemini subscription is needed. The free Publora Starter plan works: 3 social accounts and 15 posts a month on every network except X. Posting to X needs the Pro plan.

### Connect

Add custom apps on a computer, at [gemini.google.com](https://gemini.google.com). Once Publora is connected, you can use it in the Gemini mobile app too.

**1. Open the connection form.** Open this link while signed in to Gemini:

```text
https://gemini.google.com/customize/connectors?mcp_url=https://mcp.publora.com/mcp
```

It opens **Customize → Connectors** with the Publora server address already filled in. To do it by hand, click **Customize** in the sidebar, open the **Connectors** tab and click **+ Custom**.

![The Connectors tab in Gemini with the + Custom button next to the search field](../images/gemini/gemini-a-connectors.png)

For Instagram or TikTok, use the [URL for your network](https://docs.publora.com/mcp/client-setup#choose-a-server) instead of `https://mcp.publora.com/mcp`.

**2. Check the address and click Next.** The **MCP Server URL** field shows `https://mcp.publora.com/mcp`. Leave **Additional settings** empty: Publora registers Gemini on its own, so no client ID or secret is needed.

![The Connect to an MCP server form with the Publora server address filled in](../images/gemini/gemini-b-server-url.png)

**3. Accept Google's notice.** Gemini lists what a custom app can do and warns that Google hasn't reviewed it. The form can take a few seconds to load. Tick **I understand and accept the security and privacy risks of connecting this custom app** and click **Connect**.

![Google's notice for custom apps with the acceptance checkbox ticked and the Connect button](../images/gemini/gemini-c-consent.png)

**4. Sign in to Publora.** A Publora window opens. Sign in and click **Approve**.

![The Connect Publora window with the Approve button](../images/gemini/gemini-d-publora-approve.png)

**5. Save the app.** Back in Gemini, the **Save your custom app** window shows the name Publora and the list of available actions. Click **Connect**.

![The Save your custom app window with the name Publora and the list of available actions](../images/gemini/gemini-e-save-app.png)

**6. Verify.** Gemini shows "Publora is connected and ready to use", and Publora appears under **Custom apps** at the bottom of the Connectors tab.

![Publora listed under Custom apps in the Connectors tab](../images/gemini/gemini-f-installed.png)

For a single network, try the [Instagram preview](https://docs.publora.com/mcp/instagram#try-a-preview) or [TikTok preview](https://docs.publora.com/mcp/tiktok#try-a-preview). The examples below use the general server.

### Using with Gemini

Type `@` in the chat box and choose **Publora**, then write your request.

![The @ menu in the Gemini chat box with Publora listed under Connectors](../images/gemini/gemini-g-mention.png)

Start with a request that only reads:

```text
"Which social accounts are connected to my Publora workspace?"
```

Then:

```text
"Write a LinkedIn post about our new pricing page and keep it as a draft."
"Schedule that post for Tuesday at 9:00 on LinkedIn and Bluesky."
"Post this image link to Bluesky now."
"What is scheduled for next week?"
```

A post stays a draft when `scheduledTime` is omitted and `publishNow` is omitted or `false`. Setting `publishNow: true` publishes immediately, even without a scheduled time. To keep a post unpublished, explicitly ask Gemini to save it as a draft.

To check that Gemini can call Publora without reaching a real audience, ask it to post to `publora-playground`. Publora acknowledges the request without saving or publishing a post. This checks connectivity only; it does not verify real social-account access, quotas, scheduling, media processing or platform-specific publishing requirements.

### Approve each change

Before Gemini creates, changes or deletes anything in Publora, it asks for permission and shows what it is about to send. Click the arrow next to the question to see the accounts and the text.

![Gemini asking "Let Gemini use Create post?" with the Bluesky account, the post text and the Don't allow, Allow once and Always allow buttons](../images/gemini/gemini-h-confirm.png)

- **Allow once** runs this one action.
- **Always allow** lets Gemini run that action without asking again.
- **Don't allow** cancels it.

Keep **Allow once** for actions that publish, schedule or delete posts, so you keep the final say on what goes out.

![Gemini confirming that the post was saved as a draft in Publora](../images/gemini/gemini-i-draft-saved.png)

### Disconnect

Open **Customize → Connectors**, find Publora under **Custom apps**, click **⋯** and choose **Disconnect**. To remove it from the list, choose **Delete**.

![The Publora menu under Custom apps with Use now, Disconnect and Delete](../images/gemini/gemini-j-disconnect.png)

### Troubleshooting

**There is no + Custom button.** You are signed in with a work or school Google account, or your account doesn't meet Google's requirements above. Switch to a personal Google account.

**"Account linking is required to use this custom app. Try again."** The Publora sign-in window didn't open or was closed before you clicked **Approve**. Allow pop-ups for gemini.google.com, click **Next** again and finish the sign-in.

**Gemini answers without using Publora.** Type `@`, choose **Publora** and send the request again.

**A post to Instagram, TikTok or YouTube won't schedule.** Instagram and TikTok need an image or video. YouTube requires a video; an image alone won't work. Give Gemini a public link to the media and ask again.

**Posting to X fails on the free plan.** X is available on the Pro plan.

**Tools stop working.** Open **Customize → Connectors**, disconnect Publora and connect it again with the link in step 1.

## Gemini CLI

Publora has an extension in the [Gemini CLI extension gallery](https://geminicli.com/extensions/). Install it:

```bash
gemini extensions install https://github.com/publora-team/gemini-cli-publora
```

Start Gemini CLI and sign in to Publora once:

```text
/mcp auth publora
```

A browser window opens. Sign in to Publora and click **Approve**. There is no key to paste: the extension points at the hosted Publora server.

On a machine without a browser (SSH, CI), create an API key on the **API** page of your Publora dashboard, export it as `PUBLORA_API_KEY` and add this to `~/.gemini/settings.json`. It takes precedence over the extension's server of the same name:

```json
{
  "mcpServers": {
    "publora": {
      "url": "https://mcp.publora.com/mcp",
      "type": "http",
      "headers": { "Authorization": "Bearer $PUBLORA_API_KEY" }
    }
  }
}
```

Then ask in plain words, for example "Show my connected accounts" or "Draft a post about today's release for LinkedIn and Mastodon".

Questions: support@publora.com
