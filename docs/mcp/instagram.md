# Instagram MCP by Publora

Connect a professional Instagram account to a chat assistant through Publora. Plan a carousel, schedule a Reel or check a Story.

## Connect Instagram

Copy this server URL into a client that supports custom remote MCP servers over Streamable HTTP.

```text
https://mcp.publora.com/instagram
```

[Choose your client and follow its setup steps](https://docs.publora.com/mcp/client-setup#choose-your-client). Name the connection `publora-instagram` and use the full URL above. For cross-posting or Agency work, use the [general Publora server](https://docs.publora.com/mcp/client-setup#choose-a-server).

**Before you approve access** — This connection shows only Instagram tools and results. Your credential still grants normal Publora access, including your other channels through the general server or API. Your existing plan and limits apply.

## Try a preview

> Use publora-instagram to show my Instagram accounts. Preview a caption for a three-photo carousel without saving anything.

Use a professional account eligible for Instagram Login for Business. Personal Instagram accounts are unsupported. If your account is missing or needs attention, [connect or reconnect Instagram](https://app.publora.com/dashboard/accounts), then ask for the list again. If you have several accounts, name the one you want.

## Create a post

- **Feed** — Send one photo or give up to 10 direct photo links in carousel order. Keep photos and videos separate.
- **Reel** — Provide one video. You can add a JPEG cover, choose whether to share it to the feed and request an AI disclosure.
- **Story** — Use one photo or video per Story. Give the post a short description for Publora. Story viewers won't see that text as a caption.

> Schedule this video as a Reel on @myshop next Tuesday at 10 am Tbilisi time. Share it to the feed and show me the scheduled time and editor link.

Include a direct HTTPS file link for scheduling or immediate publishing. If the file is only in chat, ask to save a draft, open the returned editor link and add the file there.

## Check your post

Ask for the publication status and a link if available. A submitted post can still be processing. A published post can have no public link.

If the request times out, check your posts first. The original request may still be running. Only retry within 24 hours using the exact same request and idempotency key. If the assistant cannot do that, or the 24 hours have passed, check the Publora dashboard before taking further action. A new request could create a duplicate.

Use the editor link to edit, cancel or publish a saved draft. Check every destination before editing a shared post. The assistant shows only Instagram results. If your account has analytics access, ask for profile counters or metrics for a published post. Missing metrics are unavailable.

See [Instagram formats and requirements](https://docs.publora.com/platforms/instagram).
