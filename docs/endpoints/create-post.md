# Create Post

Schedule or immediately queue a post across multiple social media platforms.

## Endpoint

```
POST https://api.publora.com/api/v1/create-post
```

## Headers

| Header | Required | Description |
|--------|----------|-------------|
| `x-publora-key` | Yes | Your API key |
| `x-publora-client` | No | Client identifier (e.g., `mcp` for MCP integrations). Affects which access controls are checked. |
| `Idempotency-Key` | No | Opt-in duplicate protection. A client-generated unique string. Retrying with the **same key and same body** replays the original response instead of creating a second post. See [Idempotency](#idempotency). |
| `Content-Type` | Yes | `application/json` |

> **Browser usage:** CORS permits `x-publora-key`, `x-publora-client`, and `Idempotency-Key`, but only requests from origins in Publora's deployment allowlist are accepted. An arbitrary integrator origin can still fail preflight. Even from an allowed origin, embedding a secret API key in client-side code exposes it; prefer a server-side proxy.

## Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `content` | string | Conditional | Normally required and non-empty. It may be omitted or empty when a targeted LinkedIn connection has repost intent through `platformSettings.linkedin.repostEnabled: true` or a non-empty `repostParentUrn`; the repost settings must still form a valid parent/enable combination. Non-string truthy values (numbers, objects) can pass the initial content gate but cause unexpected behavior. |
| `platforms` | string[] | Yes | Array of `<lowercase-prefix>-<id>` connection IDs. The ID cannot contain whitespace, `/`, `?`, or `#`; colons are allowed (e.g., `twitter-123456789`, `bluesky-did:plc:abc123`). Each ID must appear at most once — a repeated ID is rejected with `400 "Platforms must not contain duplicates"`. |
| `scheduledTime` | string | No | ISO 8601 UTC date and time. Omit for a draft or with `publishNow: true`. See [Past scheduled times](#past-scheduled-times). |
| `requireFutureSchedule` | boolean | No | Set to `true` to reject a draft or immediate delivery. The time must remain more than five seconds ahead through media processing. Defaults to `false`. |
| `publishNow` | boolean | No | `true` publishes immediately. The server uses its own current time as `scheduledTime`, creates the post as `scheduled` and starts delivery at once. Omitted or `false` keeps the default: a draft without `scheduledTime`, a scheduled post with it. Cannot be combined with a future `scheduledTime` or `status: "draft"` (`400 PUBLISH_NOW_CONFLICT`). See [Publish now](#publish-now). |
| `platformSettings` | object | No | Per-platform settings that are merged with server-side defaults. User-provided values override defaults on a per-platform basis. The accepted keys are `tiktok`, `instagram`, `youtube`, `threads`, `twitter`, `telegram`, and `linkedin`. **Any unknown top-level platform or unknown nested key is rejected with `400 PLATFORM_SETTING_UNKNOWN` and nothing is persisted** — see [Unknown platformSettings paths](#unknown-platformsettings-paths) for the exact accepted tree. Each platform key must map to a plain object. Validation errors (`"Invalid platformSettings JSON"`, `"platformSettings must be an object"`) are returned if the field is present and malformed. |
| `firstComment` | object | No | Legacy single-comment form `{ "text": "…", "platforms": ["linkedin"] }`; equivalent to the first item of `firstComments`. Do not send both fields. See [First comments](#first-comment). |
| `firstComments` | object[]/null | No | Up to three ordered `{ text, platforms?, delaySeconds? }` comments. `null` or `[]` means none. `platforms` are platform **types**, not connection IDs; `delaySeconds` is an integer from 0 to 86,400. See [First comments](#first-comment). |
| `mediaUrls` | string[] | No | Up to **10** public **https** image/video URLs. Publora downloads them server-side and attaches them to the post **before** validation, so you can attach media *and* schedule in one call (pass together with `scheduledTime`). This is the one-shot alternative to the draft → `get-upload-url` → schedule flow. Ingestion is rate-limited to 60 URLs/hour. See [Posts with Media](#posts-with-media). |
| `expectedMediaType` | string | No | With `mediaUrls`, require every downloaded file to match `image` or `video`. Works for drafts too. |

## Check timing and file type before saving

Use either check independently on `POST /create-post` with real destinations. The playground acknowledges requests without running these checks. Omitting both fields preserves existing behavior.

```json
{
  "content": "Meet the team",
  "platforms": ["instagram-YOUR_CONNECTION_ID"],
  "scheduledTime": "2027-03-01T14:00:00Z",
  "requireFutureSchedule": true,
  "mediaUrls": ["https://cdn.example.com/team.mp4"],
  "expectedMediaType": "video",
  "platformSettings": { "instagram": { "videoType": "REELS" } }
}
```

Replace the account, time and file URL before sending. Publora checks the time when it receives the request and again before the first save. If a download takes too long, HTTP 400 `FUTURE_SCHEDULE_REQUIRED` includes `serverTime`. Choose a later time with enough room for the transfer. Standard date and `publishNow` validation runs first.

Publora checks the detected file type, even if the URL ends in a different extension. A mismatch returns HTTP 400 with an `error` message. Neither check creates a post on failure.

Both fields count toward the [idempotency](#idempotency) request body. A completed replay returns the original result before checking the time again.

## Response

Returns HTTP **200** on success (not 201).

```json
{
  "success": true,
  "postGroupId": "507f1f77bcf86cd799439011",
  "scheduledTime": "2027-03-01T14:00:00.000Z"
}
```

Use the `postGroupId` to track, update, or delete the post.

| Field | Always present | Description |
|-------|----------------|-------------|
| `success` | Yes | `true` on a 200 |
| `postGroupId` | Yes | Post group ID — use it to track, update, or delete the post |
| `scheduledTime` | Yes | The **effective** scheduled time actually stored (ISO 8601 UTC), or `null` for a draft. Trust this over the value you sent — a permitted past-time clamp may change it; a plan-horizon violation is rejected rather than adjusted. |
| `warnings` | No | Present only when the request was accepted with a caveat. Array of `{ code, message, requested, effective }`. |
| `media` | No | Per-URL ingestion results, present only when `mediaUrls` was supplied |

When a past `scheduledTime` is clamped, the response carries a warning and `scheduledTime` reflects the clamped value:

```json
{
  "success": true,
  "postGroupId": "507f1f77bcf86cd799439011",
  "scheduledTime": "2026-03-01T14:03:11.000Z",
  "warnings": [
    {
      "code": "SCHEDULED_TIME_COERCED",
      "message": "Requested scheduled time 2026-03-01T14:01:00.000Z was in the past and was changed to server time 2026-03-01T14:03:11.000Z.",
      "requested": "2026-03-01T14:01:00.000Z",
      "effective": "2026-03-01T14:03:11.000Z"
    }
  ]
}
```

## Publish now

Set `publishNow: true` to publish a post immediately instead of at a scheduled time:

```json
{
  "content": "We just shipped dark mode 🌙",
  "platforms": ["twitter-123456789", "linkedin-ABC123"],
  "publishNow": true
}
```

- **Server time.** Publora assigns its own current time, so the client clock does not matter. The response is the usual `{ "success": true, "postGroupId": "…", "scheduledTime": "<server time>" }` and the post group is `scheduled`.
- **Asynchronous.** The response does not wait for the platforms. Read the outcome with [Get Post](get-post.md) or a [webhook](webhooks.md).
- **Same checks as scheduling.** Connections, plan platforms, content, media (Instagram, TikTok and YouTube still need media, otherwise `400 MEDIA_REQUIRED`) and first comments are validated exactly as for a scheduled post.
- **Limits.** Publish Now uses the monthly post allowance, so `403 POST_LIMIT_REACHED` still applies. It does **not** take a slot in the scheduled-post queue and ignores the schedule horizon: a Starter account with a full queue (3 of 3) can still publish now while it has monthly posts left.
- **Conflicts.** `publishNow: true` with a future `scheduledTime` or with `status: "draft"` returns `400 PUBLISH_NOW_CONFLICT`. A `scheduledTime` that is not in the future is ignored in favour of server time. A non-boolean `publishNow` returns `400 INVALID_PUBLISH_NOW`.
- **Retries.** A retried Publish Now request can publish twice. Send an [`Idempotency-Key`](#idempotency) and reuse it with the identical body.

> **Immediate delivery.** Without `requireFutureSchedule: true`, a time up to five seconds ahead can trigger immediate publication. Use `publishNow: true` when you intend to publish immediately.

## Past scheduled times

Without `requireFutureSchedule: true`, the server adjusts a time less than five minutes in the past to its current time and returns a `SCHEDULED_TIME_COERCED` warning. For older timestamps, strict mode returns HTTP 400 `SCHEDULED_TIME_IN_PAST`. With strict mode disabled, the server adjusts those times too.

With `requireFutureSchedule: true`, an adjusted time fails the future check. Strict mode can reject the original timestamp first.

A strict-mode rejection looks like this.

```json
{
  "error": "Scheduled time is in the past. Server time is 2026-03-01T14:03:11.000Z UTC.",
  "code": "SCHEDULED_TIME_IN_PAST",
  "serverTime": "2026-03-01T14:03:11.000Z"
}
```

Use `serverTime` to measure your clock offset against Publora's.

## Unknown platformSettings paths

`platformSettings` is validated against a strict allowlist **before anything is
persisted**. An unrecognized top-level platform (e.g. `facebook`, `bluesky`) or an
unrecognized nested key returns `400` and creates no post:

```json
{
  "error": "Unknown platformSettings path: youtube.thumbnail.mediaID",
  "code": "PLATFORM_SETTING_UNKNOWN",
  "field": "youtube.thumbnail.mediaID"
}
```

> **Why this matters:** a typo like `youtube.thumbnail.mediaID` (capital `D`) or
> `instagram.coverurl` previously passed silently and *wiped* the corresponding
> setting. It is now a loud `400` naming the exact `field`.

Nested reference objects are checked to their leaves — `youtube.playlist` and
`youtube.thumbnail` cannot carry extra keys. The complete accepted tree:

| Platform | Accepted keys |
|----------|---------------|
| `tiktok` | `viewerSetting`, `allowComments`, `allowDuet`, `allowStitch`, `autoAddMusic`, `commercialContent`, `brandOrganic`, `brandedContent`, `aiGenerated` |
| `instagram` | `videoType`, `shareToFeed`, `coverUrl` (alias `cover_url`), `aiGenerated` |
| `youtube` | `privacy`, `title`, `tags`, `madeForKids`, `aiGenerated`, `categoryId`, `playlist.{id,platformId}`, `thumbnail.{mediaId,id,url,path}` |
| `threads` | `replyControl` |
| `twitter` | `replyTo`, `quoteTweet`, `aiGenerated` |
| `telegram` | `disableNotification`, `disableWebPagePreview`, `protectContent` |
| `linkedin` | `repostEnabled`, `repostParentUrn`, `repostVisibility` |

`tiktok.autoAddMusic` is an optional JSON boolean for **photo Direct Post**.
Set `true` to let TikTok automatically choose music; Publora cannot select or
preview a specific track. Explicit `false` is preserved; omission does not
silently enable music. Enabling it for known non-photo media is rejected;
`false` disables music and permits switching to video. A draft without media
may save it for later photo uploads. See
[TikTok automatic photo music](../platforms/tiktok.md#automatic-music-for-photo-posts).

`aiGenerated` is an optional boolean on `instagram`, `tiktok`, `youtube` and
`twitter` (default `false`) that self-discloses realistic AI-generated or
AI-altered media to the platform: Instagram `is_ai_generated`, TikTok `is_aigc`,
YouTube `status.containsSyntheticMedia` and X `made_with_ai`. See
[AI-Generated Content Disclosure](#ai-generated-content-disclosure).

LinkedIn repost settings default to `false`, an empty parent URN, and an empty visibility. When enabled, use a canonical `urn:li:share:...` or `urn:li:ugcPost:...` parent. `CONNECTIONS` visibility is supported only for personal connections; scheduling a company-page repost with it returns `400` with `"LinkedIn company-page reposts cannot use CONNECTIONS visibility; choose PUBLIC"`. See [LinkedIn Repost Settings](#linkedin-repost-settings) for the full contract (commentary, media rules, error strings).

Still accepted, unchanged:

- **REST aliases** — `instagram.cover_url`, `youtube.thumbnail.id` (for `mediaId`),
  `youtube.thumbnail.path` (for `url`).
- **String booleans** — `"false"` / `"0"` / `"off"` coerce to `false` on `telegram` and
  existing `tiktok` boolean keys, and on `aiGenerated` for all four disclosing
  platforms (`"true"` / `"1"` / `"yes"` / `"on"` coerce to `true`). `tiktok.autoAddMusic`
  accepts JSON booleans only.
- **Comma-separated `youtube.tags`** — a string is split into an array.
- **Legacy flat fields** — `youtube.playlistId` and `youtube.thumbnailUrl` are not
  `PLATFORM_SETTING_UNKNOWN`; they keep returning their existing migration-hint `400`
  (e.g. *"playlistId is not supported; use …playlist"*). They are never persisted.

## Idempotency

Send an optional `Idempotency-Key` request header to make `create-post` safe to retry.
This solves the classic agent failure: **the request times out or the connection drops,
the client retries, and the user ends up with two identical posts**. With a key, the
retry replays the original response — one post, not two.

```bash
curl -X POST https://api.publora.com/api/v1/create-post \
  -H "Content-Type: application/json" \
  -H "x-publora-key: YOUR_API_KEY" \
  -H "Idempotency-Key: 8f1c0b6e-6a2f-4a1e-9f3b-2b1d0c9a7e55" \
  -d '{
    "content": "Excited to share our new product launch! 🚀 #launch",
    "platforms": ["twitter-123456789"],
    "scheduledTime": "2027-03-01T14:00:00.000Z"
  }'
```

| Situation | Result |
|-----------|--------|
| Key not seen before | Request runs normally; the response is recorded against the key |
| Same key + **same** body | The original response is **replayed** verbatim (same status, same `postGroupId`). No second post. |
| Same key + **different** body | `422` / `IDEMPOTENCY_KEY_CONFLICT` |
| Same key, first request **still running** | `409` / `IDEMPOTENCY_IN_FLIGHT` — retry shortly |

> **Opt-in.** Without the header, behaviour is exactly as before — no dedup, no new
> failure modes.

**Client guidance:**

- Generate a **fresh key per logical create** (e.g. `crypto.randomUUID()`), and reuse
  that same key for *every retry of that one create* — that is the entire point.
- Never reuse a key across different posts; the second one gets `422`.
- On `409`, wait and retry the identical request rather than dropping the key — a stuck
  in-flight claim frees up after ~3 minutes and the retry then completes or replays.
- Keys are scoped to the API key's user, so keys cannot collide across accounts.
- **Records expire after 24 hours.** After that a reused key is treated as new and
  creates a second post — keep retries well inside that window.
- Body comparison is order-insensitive (JSON keys are canonicalized), so re-serializing
  the same payload does not trip a conflict. Extremely deeply nested bodies (>200 levels)
  are rejected with `400` / `IDEMPOTENCY_BODY_TOO_COMPLEX`.

## Posts with Media

> **Publishable media-required platforms (Instagram, TikTok, YouTube):** these platforms require media on every post. `create-post` **validates this at the scheduling gate**: if `scheduledTime` is set (so the post is created as `scheduled`) and one of these platforms has no media, the call is **rejected up front with HTTP 400 `MEDIA_REQUIRED`** — the validator runs with an empty media list. It is *not* accepted-then-failed-at-publish. Two ways to satisfy it: (1) pass `mediaUrls` (public https URLs) in the **same** `create-post` call to attach and schedule in one shot, or (2) create a **draft** (omit `scheduledTime`), attach media, then schedule via [Update Post](update-post.md). Creating a draft with no media is always allowed (drafts skip validation). Pinterest is connect-only: its registry limits and media validation do not imply publishing support. See [Validation](../guides/validation.md) for the per-platform media matrix.

> **Two supported media flows:**
>
> **A. One-shot with `mediaUrls`** (public https URLs — best for agents):

```
POST /create-post   → content + platforms + scheduledTime + mediaUrls[]  (attached + scheduled in one call)
```

> **B. Draft → upload → schedule** (for local files):

```
1. POST /create-post              → Omit scheduledTime (creates draft)
2. POST /get-upload-url           → Get pre-signed URL for media
3. PUT {uploadUrl}                → Upload file to S3
4. POST /complete-media/:mediaId  → (optional) finalize/validate the upload early
5. PUT /update-post/:postGroupId  → Set status="scheduled" + scheduledTime
```

> **Do not** attach media via `get-upload-url` to an *already-scheduled* post: attaching media demotes the post back to `draft` (`postGroupDemoted: true`) and you must re-schedule. See [Upload Media](upload-media.md).

This ensures media is fully uploaded before the scheduler processes your post. See [Upload Media](upload-media.md) for details.

## Default Platform Settings

When creating via the API, these defaults are applied automatically. If you provide a `platformSettings` object in the request body, your values are **merged** with these defaults on a per-platform basis — user-provided fields override the corresponding default fields, while any default fields you omit are preserved. See [Default Platform Settings](#default-platform-settings) for the full list.

```json
{
  "tiktok": {
    "viewerSetting": "PUBLIC_TO_EVERYONE",
    "allowComments": false,
    "allowDuet": false,
    "allowStitch": false,
    "commercialContent": false,
    "brandOrganic": false,
    "brandedContent": false,
    "aiGenerated": false
  },
  "instagram": {
    "videoType": "REELS",
    "aiGenerated": false
  },
  "youtube": {
    "privacy": "public",
    "title": "",
    "madeForKids": false,
    "aiGenerated": false,
    "playlist": {
      "id": "",
      "platformId": ""
    }
  },
  "threads": {
    "replyControl": ""
  },
  "twitter": {
    "replyTo": "",
    "quoteTweet": "",
    "aiGenerated": false
  },
  "telegram": {
    "disableNotification": false,
    "disableWebPagePreview": false,
    "protectContent": false
  }
}
```

> **Note:** Only `tiktok`, `instagram`, `youtube`, `threads`, `twitter`, `telegram`, and `linkedin` keys are recognized in `platformSettings`. Other platform keys (e.g., `facebook`, `bluesky`, `mastodon`) are **rejected with `400` / `PLATFORM_SETTING_UNKNOWN`** — they are no longer silently dropped. X accepts `replyTo`, `quoteTweet` and `aiGenerated`; LinkedIn accepts `repostEnabled`, `repostParentUrn`, and `repostVisibility`. For `telegram`, only the three boolean keys shown above (`disableNotification`, `disableWebPagePreview`, `protectContent`) are accepted; any other key inside the telegram object is likewise a `400`, and string values like `"false"` / `"0"` / `"off"` are still coerced to `false`. See [Unknown platformSettings paths](#unknown-platformsettings-paths).

> **YouTube** also accepts `tags`, `categoryId`, `madeForKids`, `aiGenerated`, and a `playlist` object (`{ id, platformId }`) in addition to `privacy`/`title`. A `playlist` can be set directly on `create-post`. Nested objects are validated to their leaves: `playlist` accepts only `id`/`platformId` and `thumbnail` only `mediaId`/`id`/`url`/`path` — any other nested key (e.g. `youtube.thumbnail.mediaID`) returns `400` / `PLATFORM_SETTING_UNKNOWN` rather than silently clearing the value. A custom `thumbnail` **cannot** be set on `create-post` — the thumbnail upload requires a `postGroupId`, so create the post first and set the thumbnail via `update-post`. See [YouTube → Platform-Specific Settings](../platforms/youtube.md#platform-specific-settings) for the full field reference.

> **Instagram** also accepts `coverUrl` (alias: `cover_url`) — a custom cover image for Reels. Provide a **publicly accessible http(s) URL to a JPEG image** (Instagram fetches it server-side at publish time), or [upload a cover file](upload-instagram-cover.md) (JPEG/PNG/WebP up to 8 MB) and use the URL it returns. Non-JPEG or non-http(s) URLs are rejected with `400`. An empty string clears the custom cover. Ignored for Stories and image posts. See [Instagram → Platform-Specific Settings](../platforms/instagram.md#platform-specific-settings).

> **AI-generated content** — `instagram`, `tiktok`, `youtube` and `twitter` accept `aiGenerated` (boolean, default `false`) to self-disclose realistic AI-generated or AI-altered media. See [AI-Generated Content Disclosure](#ai-generated-content-disclosure).

## X Reply and Quote Settings

Use `platformSettings.twitter` to publish as a reply, quote another post, or do both:

```json
{
  "content": "Thanks for the mention — here is the detail you asked for.",
  "platforms": ["twitter-123456789"],
  "scheduledTime": "2027-08-25T14:00:00.000Z",
  "platformSettings": {
    "twitter": {
      "replyTo": "https://x.com/customer/status/1234567890123456789",
      "quoteTweet": "987654321098765432"
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `replyTo` | string | Full `x.com`/`twitter.com` status URL or bare numeric post ID. A single post replies to this target; an auto-thread chains its first post under the target and the remaining parts under one another. Empty string clears the setting. |
| `quoteTweet` | string | Full status URL or bare numeric post ID. The quote is applied to the single post or the first post of a thread. It can be combined with `replyTo` and with media. Empty string clears the setting. |

URLs are normalized to their numeric ID. IDs must contain 1–19 digits; malformed references are rejected at intake.

> **Important X restriction:** on self-serve X API tiers, a programmatic reply or quote is accepted only when the target post's author **mentioned the connected account in that same post**, **quoted one of the account's posts**, or the connected account **authored the target itself**. Enterprise apps are exempt. Use these fields for inbound engagement and resurfacing your own posts, not for replying to arbitrary third-party posts.

Publora cannot reliably prevalidate that relationship. The create/update request can therefore succeed, but X can reject the post later during publication. Publora records that permanent failure as `X_REPLY_NOT_AUTHORIZED`; retrying the same target does not help. Deleted, protected, or otherwise inaccessible targets can instead fail as `X_TARGET_REJECTED`.

## AI-Generated Content Disclosure

Instagram, TikTok, YouTube and X each offer a self-disclosure flag for realistic AI-generated or AI-altered media. Set the optional boolean `aiGenerated` under the matching `platformSettings` key. It defaults to `false`, is accepted on `create-post` and `update-post`, and is forwarded to the platform when the post publishes:

```json
{
  "content": "Concept video rendered with a generative model.",
  "platforms": ["instagram-123456789", "tiktok-123456789", "youtube-UCxxxxxxxx", "twitter-123456789"],
  "scheduledTime": "2027-11-10T14:00:00.000Z",
  "mediaUrls": ["https://cdn.example.com/renders/concept.mp4"],
  "platformSettings": {
    "instagram": { "aiGenerated": true },
    "tiktok": { "viewerSetting": "PUBLIC_TO_EVERYONE", "aiGenerated": true },
    "youtube": { "aiGenerated": true },
    "twitter": { "aiGenerated": true }
  }
}
```

| Platform | Provider flag | When and where it is sent |
|----------|---------------|---------------------------|
| Instagram | `is_ai_generated` — the "AI info" label | On the container that is published: a single image or video, a Reel, a Story, or the parent of a carousel (never carousel children). Instagram does not allow adding or removing the label after publishing. |
| TikTok | `is_aigc` — "Creator labeled as AI-generated" | In `post_info` of a video Direct Post (always present, `false` by default) and at the top level of the photo `content/init` request (only when `true`). |
| YouTube | `status.containsSyntheticMedia` — "Altered or synthetic content" | On the video upload, only when `true`. |
| X | `made_with_ai` — "Made with AI" | Only when the post attaches media, on the single post or the head tweet of a thread. A text-only post is published without it. |

Each platform publishes its own rules on when disclosure is required: Meta for realistic AI-generated or AI-altered video, audio or images; TikTok for realistic AI-generated video or images (a missing label risks removal or loss of For You eligibility); YouTube for realistic AI-generated or AI-altered video or audio, but not for scripts, titles, thumbnails, beauty filters or clearly unrealistic content; X treats it as voluntary in general. Publora forwards the flag as you set it and does not detect AI content.

- Like the other REST booleans, `aiGenerated` accepts the string encodings `"true"` / `"false"` / `"1"` / `"0"` / `"yes"` / `"no"` / `"on"` / `"off"`. MCP `create_post`/`update_post` and the Company API accept JSON booleans only.
- With the default `false` the provider request is unchanged, so existing integrations need no change.
- On `update-post`, an omitted `aiGenerated` keeps its stored value. Because Instagram fixes the label when the container is created, changing `instagram.aiGenerated` once publishing has started returns `409 POST_PUBLISH_IN_PROGRESS`, the same gate as a content edit — see [Update Post → Editing content and targets](./update-post.md#editing-content-and-targets).
- Sending `aiGenerated` under any other platform (for example `telegram`) is an unknown path and returns `400 PLATFORM_SETTING_UNKNOWN`.
- Agency drafts accept the same four paths inside `draft.platformSettings`; `twitter.aiGenerated` is the only X setting the Company API accepts. See [Agency platform settings](../guides/agency-platform-settings.md#ai-generated-content-disclosure).

## LinkedIn Repost Settings

Set `platformSettings.linkedin.repostParentUrn` to schedule a **repost** (reshare) of an existing LinkedIn post instead of a regular post. The group's `content` becomes the reshare commentary shown above the reposted post (the normal LinkedIn 3,000-character content limit applies); empty content is allowed for a plain repost.

```json
{
  "content": "My commentary on this great post.",
  "platforms": ["linkedin-Tz9W5i6ZYG"],
  "scheduledTime": "2027-08-01T14:00:00.000Z",
  "platformSettings": {
    "linkedin": {
      "repostParentUrn": "urn:li:share:7123456789012345678",
      "repostVisibility": "PUBLIC"
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `repostParentUrn` | string | URN of the post to reshare — `urn:li:share:<id>` or `urn:li:ugcPost:<id>` (**not** `urn:li:activity:<id>`). Empty string = normal post (repost off) |
| `repostVisibility` | string | `PUBLIC` (default) or `CONNECTIONS`. Lowercase input is normalized to uppercase. `CONNECTIONS` is only valid for personal accounts — company (organization) pages are rejected at intake (see [the accepted tree](#unknown-platformsettings-paths)) and are always forced to `PUBLIC` at publish time |
| `repostEnabled` | boolean | Optional explicit toggle. `true` requires a non-empty `repostParentUrn`; `false` requires an empty one. When omitted, a non-empty `repostParentUrn` enables the repost |

**Rules:**

- **Media is forbidden on repost groups.** Scheduling a repost group with attached media fails validation with code `MEDIA_TYPE_NOT_SUPPORTED`: *"LinkedIn reposts cannot include media — remove the attached files or turn off the repost setting"*.
- **Publish-time failures:** if the parent post was deleted, made private, or is not reshareable, the scheduled post fails permanently with *"LinkedIn rejected the repost — the original post may have been deleted, made private, or is not reshareable."*

Field-level validation errors (400):

| Error | Cause |
|-------|-------|
| `"platformSettings.linkedin.repostParentUrn must be a LinkedIn post URN like urn:li:share:<id> or urn:li:ugcPost:<id>"` | Invalid URN shape (activity URNs are rejected) |
| `"platformSettings.linkedin.repostVisibility must be one of: PUBLIC, CONNECTIONS"` | Invalid visibility value |
| `"platformSettings.linkedin.repostParentUrn is required when repostEnabled is true"` | `repostEnabled: true` without a parent URN |
| `"platformSettings.linkedin.repostParentUrn must be empty when repostEnabled is false"` | `repostEnabled: false` with a parent URN set |

> **Tip:** To repost **immediately** without scheduling, use the dedicated [LinkedIn Reshare endpoint](linkedin-reshare.md) (`POST /linkedin-reshare`) instead.

## First comment

Post up to three ordered text comments under your own post. Pass `firstComments`:

```json
{
  "content": "Three lessons from our launch week.",
  "platforms": ["linkedin-Tz9W5i6ZYG", "twitter-123456789"],
  "scheduledTime": "2027-03-01T14:00:00.000Z",
  "firstComments": [
    { "text": "Full write-up with the numbers: https://example.com/launch-week", "platforms": ["linkedin"] },
    { "text": "Which lesson resonates?", "platforms": ["linkedin"], "delaySeconds": 60 }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `text` | string | Yes | The comment. Stored verbatim, measured and posted trimmed; whitespace-only text clears the comment. Hard cap 25,000 characters regardless of targets. |
| `platforms` | string[] | No | Platform **types** that get the comment: `linkedin`, `twitter`, `threads`, `bluesky`, `mastodon`. Omit it (or send `[]`) for every supported target. Connection IDs such as `linkedin-abc` are rejected with `400 FIRST_COMMENT_PLATFORM_UNKNOWN`; a type the post is not published to only produces a `FIRST_COMMENT_PLATFORM_NOT_TARGETED` warning. |
| `delaySeconds` | integer | No | Delay after publication for item 0, or after the previous comment posts for later items. 0–86,400 seconds; omitted means 0. Actual delivery is within one scheduler tick of the due time. |

How it behaves:

- **Wave 1 platforms:** LinkedIn (member profiles comment as the person, company Pages as the organization), X, Threads (the connection must grant `threads_manage_replies`), Bluesky, Mastodon. Targets on other platforms are skipped and reported in a `FIRST_COMMENT_UNSUPPORTED_PLATFORMS` warning in the response's `warnings[]`.
- **Length** is validated per applicable platform with that platform's own counting: X 280 weighted characters (25,000 only when *every* targeted X connection is Premium), LinkedIn 1,250, Threads 500 code points, Bluesky 300 graphemes **and** 3,000 UTF-8 bytes, Mastodon 500 with each link counted as 23. Over the limit → `400 FIRST_COMMENT_TOO_LONG` with `platform`, `limit`, `count` and `unit`.
- **Order and failures.** A comment becomes due on a scheduler tick; the next comment waits until the previous one is confirmed `posted`. If one fails, later comments stop. Each comment is attempted at most once per target. A failed comment never changes the published post. Read each outcome in [`get-post` → `posts[].firstCommentResults[]`](./get-post.md#first-comment-result-postsfirstcommentresult).
- **Compatibility.** The old `firstComment: { text, platforms? }` still creates one comment. Send either `firstComment` or `firstComments`; sending both returns `400 FIRST_COMMENT_INVALID` on `firstComments`.
- **Editable** with [`update-post`](./update-post.md) while the post is a draft or scheduled; changing only the time leaves comments untouched. `firstComments: null` or `[]` clears them.

## Examples

### Schedule a text post to X and LinkedIn

#### JavaScript (fetch)

```javascript
const response = await fetch('https://api.publora.com/api/v1/create-post', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-publora-key': 'YOUR_API_KEY'
  },
  body: JSON.stringify({
    content: 'Excited to share our new product launch! 🚀 #launch',
    platforms: ['twitter-123456789', 'linkedin-ABC123'],
    scheduledTime: '2027-03-01T14:00:00.000Z'
  })
});
const data = await response.json();
console.log(data.postGroupId);
```

#### Python (requests)

```python
import requests

response = requests.post(
    'https://api.publora.com/api/v1/create-post',
    headers={
        'Content-Type': 'application/json',
        'x-publora-key': 'YOUR_API_KEY'
    },
    json={
        'content': 'Excited to share our new product launch! 🚀 #launch',
        'platforms': ['twitter-123456789', 'linkedin-ABC123'],
        'scheduledTime': '2027-03-01T14:00:00.000Z'
    }
)
print(response.json()['postGroupId'])
```

#### cURL

```bash
curl -X POST https://api.publora.com/api/v1/create-post \
  -H "Content-Type: application/json" \
  -H "x-publora-key: YOUR_API_KEY" \
  -d '{
    "content": "Excited to share our new product launch! 🚀 #launch",
    "platforms": ["twitter-123456789", "linkedin-ABC123"],
    "scheduledTime": "2027-03-01T14:00:00.000Z"
  }'
```

#### Node.js (axios)

```javascript
const axios = require('axios');

const { data } = await axios.post(
  'https://api.publora.com/api/v1/create-post',
  {
    content: 'Excited to share our new product launch! 🚀 #launch',
    platforms: ['twitter-123456789', 'linkedin-ABC123'],
    scheduledTime: '2027-03-01T14:00:00.000Z'
  },
  { headers: { 'x-publora-key': 'YOUR_API_KEY' } }
);
console.log(data.postGroupId);
```

### Post to all 10 platforms at once

> **Note:** This example shows the platform-ID format and fan-out only. As written it is **text-only** with `scheduledTime` set, so it is **rejected with HTTP 400 `MEDIA_REQUIRED`** — the **Instagram, TikTok, and YouTube** targets require media. To include them, either pass `mediaUrls` in this same call, or create as a draft (omit `scheduledTime`), [upload media](upload-media.md), then schedule. Pinterest is connect-only and is intentionally absent: satisfying its registry media validation does not make it publishable.

```javascript
const response = await fetch('https://api.publora.com/api/v1/create-post', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-publora-key': 'YOUR_API_KEY'
  },
  body: JSON.stringify({
    content: 'Big announcement dropping tomorrow. Stay tuned.',
    platforms: [
      'twitter-111', 'linkedin-222', 'instagram-333',
      'threads-444', 'tiktok-555', 'youtube-666',
      'facebook-777', 'bluesky-888', 'mastodon-999',
      'telegram-000'
    ],
    scheduledTime: '2027-03-01T09:00:00.000Z'
  })
});
```

### Create a draft (no scheduled time)

```python
response = requests.post(
    'https://api.publora.com/api/v1/create-post',
    headers={
        'Content-Type': 'application/json',
        'x-publora-key': 'YOUR_API_KEY'
    },
    json={
        'content': 'Draft post -- will schedule later',
        'platforms': ['twitter-123456789']
    }
)
```

## Errors

Platform IDs use `<lowercase-prefix>-<id>`. The prefix must contain only lowercase ASCII letters. The ID must be non-empty and cannot contain whitespace, `/`, `?`, or `#`; other characters, including colons, are allowed. For example, `bluesky-did:plc:abc123` is a valid target.

| Status | Error | Cause |
|--------|-------|-------|
| 400 | `"Content is required"` | Missing `content` field or content is empty/whitespace-only |
| 400 | `"Platforms are required"` | `platforms` field is missing or null |
| 400 | `"At least one platform is required"` | `platforms` is an empty array |
| 400 | `"Platforms must be an array"` | `platforms` is not an array |
| 400 | `"Invalid platforms JSON format"` | `platforms` contains malformed JSON |
| 400 | `"Invalid platform ID format: <id>"` | Prefix is not lowercase letters, or the ID is empty or contains whitespace, `/`, `?`, or `#` |
| 400 | `"Platforms must not contain duplicates"` | The same connection ID appears more than once in `platforms` |
| 400 | `FUTURE_SCHEDULE_REQUIRED` | The request requires a future schedule. Check `serverTime`, allow for media transfer and choose a later time. |
| 400 | `"requireFutureSchedule must be a boolean"` | Send a JSON boolean. |
| 400 | `"expectedMediaType requires image or video and mediaUrls"` | Supply `mediaUrls` and a supported type. |
| 400 | `"Expected video media. Check the files and requested format."` | A file did not match the requested type. The message names `image` when that was requested. |
| 400 | `"Invalid scheduled time format"` | `scheduledTime` is not a valid ISO 8601 datetime |
| 400 | `"publishNow must be a boolean"` | `code: "INVALID_PUBLISH_NOW"`. `publishNow` is present but not `true` or `false` |
| 400 | `"publishNow cannot be combined with a draft status"` / `"publishNow cannot be combined with an invalid or future scheduledTime"` | `code: "PUBLISH_NOW_CONFLICT"`. See [Publish now](#publish-now) |
| 400 | `"Scheduled time is in the past. Server time is <ISO> UTC."` | `code: "SCHEDULED_TIME_IN_PAST"`, `serverTime: "<ISO>"`. `scheduledTime` is 5+ minutes in the past while strict mode is active; the default transition is scheduled for **2026-08-25** but configuration can override it. |
| 400 | `"Unknown platformSettings path: <path>"` | `code: "PLATFORM_SETTING_UNKNOWN"`, `field: "<exact.path>"`. Unknown platform or nested key; nothing is persisted. See [Unknown platformSettings paths](#unknown-platformsettings-paths) |
| 400 | `"platformSettings.linkedin.*"` validation errors | Invalid LinkedIn repost settings (bad URN shape, bad visibility, `repostEnabled`/`repostParentUrn` mismatch) — see [LinkedIn Repost Settings](#linkedin-repost-settings) |
| 400 | `"LinkedIn company-page reposts cannot use CONNECTIONS visibility; choose PUBLIC"` | `repostVisibility: "CONNECTIONS"` while the scheduled group targets a LinkedIn company-page connection |
| 400 | `"Invalid platformSettings JSON"` | `platformSettings` was provided as a string that could not be parsed as valid JSON |
| 400 | `"firstComment must be an object { text, platforms? }"` | `code: "FIRST_COMMENT_INVALID"`, `field`. `firstComment` was a string, an array, or carried an unknown field — see [First comment](#first-comment) |
| 400 | `FIRST_COMMENT_INVALID` | `firstComments` has more than three entries, an invalid `delaySeconds`, an invalid item shape, or was sent together with `firstComment`; `field` points to the problem |
| 400 | `"Unknown first comment platform \"<value>\": use platform types such as linkedin or twitter, not connection keys"` | `code: "FIRST_COMMENT_PLATFORM_UNKNOWN"`, `field: "firstComment.platforms"`, `allowed: [...]`. A connection ID or unknown type in `firstComment.platforms` |
| 400 | `"First comment is too long for <platform>: <count> <unit>, limit <limit>"` | `code: "FIRST_COMMENT_TOO_LONG"`, `field: "firstComment.text"`, plus `platform`, `limit`, `count`, `unit`. The absolute cap reads `"firstComment.text is too long: <count> characters, limit 25000"` |
| 400 | `"Idempotency-Key request body is too deeply nested"` | `code: "IDEMPOTENCY_BODY_TOO_COMPLEX"`. Body nested more than 200 levels deep while using `Idempotency-Key` |
| 400 | `"mediaUrls must be an array of public https URLs"` | `mediaUrls` is present but not an array |
| 400 | `"mediaUrls supports at most 10 URLs per request"` | More than 10 URLs supplied (also: `"mediaUrls must contain at least one URL when provided"`, `"Every mediaUrls entry must be a non-empty string"`) |
| 400 | `"Media ingestion failed"` | One or more `mediaUrls` could not be downloaded/probed; per-URL detail in the `mediaResults` array |
| 429 | `"Media URL ingestion rate limit reached (60 URLs/hour)…"` | `code: "MEDIA_URL_RATE_LIMITED"`, `retryAfterSec` + `Retry-After` header |
| 400 | `"platformSettings must be an object"` | `platformSettings` is provided but is not a plain object (e.g., array, null, or primitive after JSON parsing) |
| 401 | `"API key is required"` | Missing `x-publora-key` header |
| 401 | `"Invalid API key"` | `x-publora-key` value is incorrect or revoked |
| 401 | `"Invalid API key owner"` | API key exists but its user could not be resolved |
| 403 | `"API access is not enabled for this account"` | The account has `apiAccess` disabled (a custom plan; standard plans including the free Starter plan include API access) |
| 403 | `"MCP access is not enabled for this account"` | Returned when `x-publora-client: mcp` is set but MCP access is not enabled |
| 403 | LimitExceededError (structured) | Plan limit reached (see below) |
| 409 | `"A request with this idempotency key is still in flight"` | `code: "IDEMPOTENCY_IN_FLIGHT"`. An earlier request with the same `Idempotency-Key` has not finished. Retry the identical request shortly. See [Idempotency](#idempotency) |
| 422 | `"Idempotency key was already used with a different request body"` | `code: "IDEMPOTENCY_KEY_CONFLICT"`. The same `Idempotency-Key` was reused with a different body. Generate a fresh key per logical create |
| 500 | `"Failed to create post group"` | Unexpected server error |
| 503 | `"Unable to check Threads permissions. Please try scheduling again shortly."` | `code: "THREADS_PERMISSIONS_UNAVAILABLE"`. Scheduling a Threads chain (a Threads target with more than one part) needed a permission check that Publora could not complete. The body is only `{ code, error }`. Retry in a few seconds; it never means reconnect. See [Threads chain codes](../guides/error-codes.md#at-scheduling). |

> **Publishable media-required platforms (Instagram, TikTok, YouTube):** when `scheduledTime` is set, `create-post` validates media presence and **rejects a media-less post with HTTP 400 `MEDIA_REQUIRED`** (the validator runs with an empty media list). Attach media first — pass `mediaUrls`, or use the draft flow. Pinterest is connect-only and cannot be published even if media validation passes. See [Posts with Media](#posts-with-media) and [Validation](../guides/validation.md). The 400 body shape:
>
> ```json
> {
>   "error": "Validation failed",
>   "validation": {
>     "valid": false,
>     "errors": [
>       {
>         "code": "MEDIA_REQUIRED",
>         "message": "Instagram posts require media",
>         "platform": "instagram",
>         "field": "media",
>         "suggestions": [
>           "Upload an image or video for this platform",
>           "This platform requires media. One-shot fix: POST /api/v1/create-post with mediaUrls (array of public https URLs) plus scheduledTime. Manual flow: create a draft (no scheduledTime), POST /api/v1/get-upload-url once per file, PUT the bytes with the same Content-Type, POST /api/v1/complete-media/:mediaId, then PUT /api/v1/update-post/:postGroupId with status='scheduled'."
>         ],
>         "severity": "error"
>       }
>     ],
>     "warnings": [],
>     "summary": { "errorCount": 1, "warningCount": 0, "affectedPlatforms": ["instagram"] }
>   }
> }
> ```
> (The second `suggestions` entry is the channel-aware recovery hint — MCP callers get the `create_post`/`get_upload_url` tool-name variant.)

### LimitExceededError (403)

When a plan limit is exceeded, the API returns a structured error response. The `error` field contains a short label, while the `message` field contains the full human-readable explanation.

> **Note:** The first time a post limit is exceeded in a given billing month, an email notification is sent to the account owner. This notification is sent only once per month.

```json
{
  "error": "Post limit reached",
  "code": "POST_LIMIT_REACHED",
  "metric": "posts.platform_monthly",
  "message": "Monthly post limit reached. Your Pro plan allows 100 platform posts per month.",
  "limit": 100,
  "used": 100,
  "requested": 2,
  "remaining": 0,
  "periodStart": "2026-03-01T00:00:00.000Z",
  "periodEnd": "2026-04-01T00:00:00.000Z",
  "planName": "Pro"
}
```

> **Note:** Not all fields are present on every error code. For example, `SCHEDULE_HORIZON_REACHED` returns `null` for `used`, `requested`, `remaining`, `periodStart`, and `periodEnd`.

For `RENEWAL_PAYMENT_REQUIRED`, the response includes `metric: "billing.renewal"`, `retryable: false` and `nextAction: "REVIEW_BILLING"`. The `upgradeUrl` opens Billing for the owner. The quota fields (`limit`, `used`, `requested`, `remaining`, `periodStart` and `periodEnd`) are `null`. This applies to Publish Now and new schedules even when there is quota left. Check [Account Context](https://docs.publora.com/endpoints/account-context#renewal-access) before retrying.

Some limit errors include additional context fields:

| Field | Present on | Description |
|-------|-----------|-------------|
| `scheduledTime` | `SCHEDULE_HORIZON_REACHED` | The requested scheduled time that exceeded the horizon |
| `maxScheduledDate` | `SCHEDULE_HORIZON_REACHED` | The furthest date allowed by the current plan |
| `limitScope` | `POST_LIMIT_REACHED` | `"account"` or `"connection"`, matching the plan's monthly-post scope |
| `blockedPlatforms` | `POST_LIMIT_REACHED` | Per-connection `{ platformSelection, used, remaining }` entries; present only for a connection-scoped monthly-post rejection |
| `overLimitBy` | `CONNECTIONS_OVER_LIMIT` | Number of connections over the plan limit |
| `disallowedPlatforms` | `PLATFORM_NOT_AVAILABLE` | Array of platform names not available on the current plan |
| `allowedPlatforms` | `PLATFORM_NOT_AVAILABLE` | Array of platform names available on the current plan |

Possible `code` values:

| Code | Error value | Description |
|------|-------------|-------------|
| `RENEWAL_PAYMENT_REQUIRED` | `"Renewal payment required"` | [Only previously scheduled posts can publish](https://docs.publora.com/endpoints/account-context#renewal-access). Save a draft or ask the billing owner to review Billing. |
| `POST_LIMIT_REACHED` | `"Post limit reached"` | Monthly post limit exceeded |
| `SCHEDULED_POST_LIMIT_REACHED` | `"Scheduled post limit reached"` | Scheduled post limit exceeded |
| `SCHEDULE_HORIZON_REACHED` | `"Schedule horizon reached"` | Scheduling too far in the future for current plan |
| `CONNECTIONS_OVER_LIMIT` | `"Account over channel limit"` | Too many platform connections for current plan |
| `PLATFORM_NOT_AVAILABLE` | `"Platform not available"` | Platform not available on current plan (e.g., a custom plan with restricted `allowedPlatforms`). Metric: `posts.platform_monthly`. |

## Post Statuses

After creation, the post group goes through these states:

```
draft → scheduled → published
                  → failed
                  → partially_published
```

**Post group statuses** (returned in `status` field):
- **draft**: Saved but not scheduled
- **scheduled**: Will be published at `scheduledTime`
- **published**: Successfully posted on all platforms
- **failed**: Failed on all platforms
- **partially_published**: Succeeded on some, failed on others

> **Note:** Individual platform records (ScheduledPost) have their own statuses including `pending` and `processing`, which reflect per-platform delivery state. The post group `status` field above is a rollup and does not include `processing`. A separate `processingStatus` field on the post group tracks whether the post is currently being processed. Possible `processingStatus` values are: `pending`, `processing`, `finished`.

> **Note:** `processingStatus` is internal and is not returned by get-post or list-posts.


---

*[Publora](https://publora.com) is built by [Creative Content Crafts, Inc.](https://cccrafts.ai) Need AI-powered content creation for LinkedIn, Threads, and X? Try [Co.Actor](https://co.actor) — the best AI service for authentic thought leadership at scale.*
