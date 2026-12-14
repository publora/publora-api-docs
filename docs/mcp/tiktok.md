# TikTok MCP by Publora

Use a chat assistant to save a TikTok draft, schedule a video or prepare a photo post through your personal Publora workspace.

## Connect TikTok

Copy this server URL into a client that supports custom remote MCP servers over Streamable HTTP.

```text
https://mcp.publora.com/tiktok
```

[Choose your client and follow its setup steps](https://docs.publora.com/mcp/client-setup#choose-your-client). Name the connection `publora-tiktok` and use the full URL above. For cross-posting or Agency work, use the [general Publora server](https://docs.publora.com/mcp/client-setup#choose-a-server).

**Before you approve access** — This connection shows only TikTok tools and results. Your credential still grants normal Publora access, including your other channels through the general server or API. Your existing plan and limits apply.

## Try a preview

> Use publora-tiktok to show my TikTok accounts. Preview a private photo post without saving anything.

If your account is missing or needs attention, [connect or reconnect TikTok](https://app.publora.com/dashboard/accounts), then ask for the list again. If you have several accounts, name the one you want.

## Choose the audience and format

Choose who can see the post, even when saving a draft. For a private post, say “Only me.” If TikTok rejects a setting, review the account options before choosing another audience.

- **Video** — Supply one video. Ask explicitly to allow comments, Duet or Stitch if you want them.
- **Photo post** — Supply up to 10 direct photo links in order. For larger sets, save a draft and check the supported files in the editor. You can ask TikTok to choose music automatically. You cannot preview or select a particular track here.
- **Disclosures** — Tell the assistant about sponsored, promotional or AI-generated content before scheduling.

> Schedule these photos in this order for @myshop on Friday at 4 pm Tbilisi time. Only me. Let TikTok choose the music. Keep comments off and show me the editor link.

Include direct HTTPS file links for scheduling or immediate publishing. If the files are only in chat, ask to save a draft and add the files in the Publora editor.

## Check your post

Ask for the publication status and a link if available. A submitted post can still be processing. A published post can have no public link.

If the request times out, check your posts first. The original request may still be running. Only retry within 24 hours using the exact same request and idempotency key. If the assistant cannot do that, or the 24 hours have passed, check the Publora dashboard before taking further action. A new request could create a duplicate.

Use the editor link to edit, cancel or publish a saved draft. Check all destinations before editing a shared post. The assistant shows only TikTok results.

See [TikTok publishing requirements](https://docs.publora.com/platforms/tiktok).
