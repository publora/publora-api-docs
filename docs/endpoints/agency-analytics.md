# Agency Workspace analytics

Read metrics for one client channel at a time. Start with the [Agency quickstart](https://docs.publora.com/guides/agency-quickstart) to choose the Workspace. Check `capabilities.canViewAnalytics` for that Workspace. A channel connected for analytics only can still serve reads.

## Choose the channel and posts

1. Use your own `x-publora-key` and the selected `X-Publora-Workspace-Id` on each request. The base URL is `https://api.publora.com/api/v1`.
2. From `GET /company/connections`, copy the channel's `data.items[].id` into `connectionId`. This is a 24-character hexadecimal ID. Save the channel's `platform` for MCP.
3. For posts published in the Workspace, read `GET /company/post-groups/{postGroupId}`. Copy the native `postedId` strings from published entries in `data.posts[]` for that channel. Use the published media ID for Instagram and Threads, the 11-character video ID for YouTube, the status ID for Mastodon or the AT-URI for Bluesky. For a thread, use the root post.

## REST requests

Send a JSON body with `Content-Type: application/json`. These POST operations read data. They take no query parameters or idempotency key. Publora resolves the platform from the Workspace connection.

| Endpoint | Required JSON fields | Result |
| --- | --- | --- |
| `POST /company/post-statistics` | `connectionId`, `postedIds` (1–50 strings, each up to 512 characters) | One result per distinct native post ID |
| `POST /company/profile-statistics` | `connectionId` | Current profile counters |
| `POST /company/account-insights` | `connectionId` | Metrics for a period. Optional numeric `windowDays` defaults to 30. |

| Platform | Example post metrics | Account windows in days |
| --- | --- | --- |
| Instagram | Views, reach, saves, shares | 7, 30, 90 |
| YouTube | Views, likes, comments, dislikes | 7, 30, 90 |
| Threads | Views, replies, reposts, quotes | 7, 30 |
| Mastodon | Favourites, replies, boosts | Profile snapshot only |
| Bluesky | Likes, replies, reposts, bookmarks | Profile snapshot only |

For example, to read one Instagram post, set `WORKSPACE_ID`, `CONNECTION_ID` and `POSTED_ID` from the responses above.

```bash
curl -sS https://api.publora.com/api/v1/company/post-statistics \
  -H "x-publora-key: $PUBLORA_API_KEY" \
  -H "X-Publora-Workspace-Id: $WORKSPACE_ID" \
  -H "Content-Type: application/json" \
  -d "{\"connectionId\":\"$CONNECTION_ID\",\"postedIds\":[\"$POSTED_ID\"]}"
```

### Read the response

For the five platforms above, check the top-level fields alongside `success`. A successful request can still have missing data. A `null` counter means unavailable. Preserve a reported zero.

- **Posts** — Match each `results[]` entry by `platform`, `platformId` and `postedId`. Read `metrics`, `issue` and any `metricIssues`. The response also includes `stats` keyed by native ID and may include connection-level `issues` or `rateLimited`. A post without a matching published record for that Workspace and channel returns `metrics: null` and `issue: "NO_DATA"`.
- **Profile** — Read `profile`, `cached` and `fetchedAt`. When `profile` is null, inspect `unavailable`, `issue` and `rateLimited`. YouTube can hide subscriber counts.
- **Period** — Read `range`, `metrics`, `issue`, `cached` and `fetchedAt`. Each metric has a `value` and may have its own `issue`. Instagram uses UTC and Threads uses Pacific time. Both exclude the `until` timestamp. YouTube includes both dates in Pacific time. Use the returned `reportingTimezone` when present. YouTube's optional `coverage` describes dates with reported activity. It cannot establish that a report is complete.

An example response for a Bluesky profile follows.

```json
{
  "success": true,
  "profile": { "followers": 42, "following": 16, "posts": 9 },
  "cached": false,
  "fetchedAt": "2026-12-20T16:00:00.000Z"
}
```

### LinkedIn

Use the same Workspace headers and `connectionId` with LinkedIn's dedicated POST routes. LinkedIn returns metrics inside `data`.

**Post metrics.** Send `connectionId` and `postedIds` to `POST /company/linkedin-post-statistics/batch`. Supply 1–50 share or ugcPost URNs, or numeric share IDs as strings. Full-access REST also accepts historical posts from the authorized LinkedIn channel, even if the Workspace has no matching published post. This applies to both the batch and single-post endpoints.

```json
{
  "connectionId": "670000000000000000000002",
  "postedIds": ["urn:li:share:123", "urn:li:ugcPost:456"]
}
```

An HTTP 200 batch can contain failures. Inspect `success` and `status` on each `data.results[]` entry before using its `metrics`. For LinkedIn post metrics, the Workspace UI and Company MCP require a matching published post on the selected Workspace channel. An unknown URN or a post from another Workspace returns `status: 404` and `code: "LINKEDIN_NOT_FOUND"` for that item.

**Profile summary.** Send `connectionId` to `POST /company/linkedin-profile-summary`. To request a period over REST, add `dateRange` with `start` and `end` calendar dates. The exclusive end must be later than the start. LinkedIn limits Company Page reports to an end no later than yesterday at midnight UTC.

```json
{
  "connectionId": "670000000000000000000002",
  "dateRange": {
    "start": { "year": 2026, "month": 9, "day": 1 },
    "end": { "year": 2026, "month": 9, "day": 8 }
  }
}
```

Read `data.profile` for both REST and MCP. Company Page summaries can include `data.profile.pageViews` and `data.profile.followers.demographics` when available. An HTTP 200 response with `success: false` and `code: "LINKEDIN_PARTIAL_RESULT"` still contains usable metrics. Check `data.partialData` and `data.errors`. In this example, the follower count is unavailable and the post totals remain usable.

```json
{
  "success": false,
  "code": "LINKEDIN_PARTIAL_RESULT",
  "message": "Some LinkedIn metrics are unavailable.",
  "data": {
    "partialData": true,
    "profile": {
      "followers": { "total": null, "periodGrowth": 8 },
      "posts": {
        "totalImpressions": 1200,
        "totalMembersReached": 900,
        "totalReactions": 18,
        "totalComments": 4,
        "totalReshares": 2
      }
    },
    "errors": [
      { "metric": "followersLifetime", "error": "Failed to fetch follower count", "code": "LINKEDIN_ACCESS_DENIED" }
    ]
  }
}
```

LinkedIn also has separate `/company/linkedin-post-statistics`, `/company/linkedin-account-statistics` and `/company/linkedin-followers` routes.

## MCP

Use the [general server](https://docs.publora.com/mcp/client-setup) and select the Workspace with `company_list_contexts`. Take the channel's `id` and `platform` from `company_list_channels` and the native post IDs from `company_get_post`.

- `company_post_stats` takes `workspaceId`, `connectionId`, `platform` and `postedIds`. Use up to 10 URNs for LinkedIn or 50 native IDs for the other five platforms.
- `company_profile_stats` takes `workspaceId`, `connectionId` and `platform`. Omit `windowDays` for a profile snapshot or LinkedIn summary. LinkedIn accepts `windowDays` of 7, 30 or 90 for a period summary. For other platforms, use the windows in the table above.

LinkedIn Company Page activity has a reporting delay. The requested range ends at midnight UTC today, but the latest available end is midnight UTC yesterday (exclusive). The start stays fixed. A 7-day request therefore covers 6 complete days. The response omits the effective dates. Account for the shorter period when labeling totals. Current follower counts are separate from period growth.

For example, pass these arguments to `company_profile_stats` for a seven-day report. Replace both IDs with the selected Workspace and channel.

```json
{
  "workspaceId": "670000000000000000000001",
  "connectionId": "670000000000000000000002",
  "platform": "threads",
  "windowDays": 7
}
```

## Permissions and retries

| Response or issue | Action |
| --- | --- |
| HTTP 400 | Check the JSON fields, ID format, batch size and supported window. |
| HTTP 401 with `LINKEDIN_TOKEN_EXPIRED` or `LINKEDIN_RECONNECT_REQUIRED` | Reconnect the LinkedIn channel through the Workspace link. Keep your Publora API key. |
| Other HTTP 401 or 403 | Check the error code, your API key and the selected Workspace's analytics permission. |
| HTTP 404 for the request | List the channels in that Workspace again. Replace a stale connection ID. |
| `APP_REVIEW_PENDING` | Insights are unavailable for this connection. Repeated requests cannot enable them. |
| `AUTH_REVOKED` | Reconnect the same channel through the Workspace connection link. |
| `PERMISSION_REQUIRED` | For Instagram or Threads, reconnect only if the link can request insights consent. If the consent option is disabled, contact support. Repeating the connection cannot add a missing scope. |
| `TOKEN_REFRESH_REQUIRED` | A read-only client cannot renew an expired YouTube token. Open the channel's analytics in Publora, then retry. |
| `API_NOT_ENABLED` | Contact support to check provider API availability. |
| `REPORT_PERMISSION_REQUIRED` | Check YouTube reporting consent. Profile and video statistics may still be available. |
| `RATE_LIMITED` or `rateLimited: true` | Pause requests. Observe `retryAt` when present. |
| `FETCH_FAILED`, HTTP 503 or 504 | Retry the read later. Preserve any successful results. |

Instagram and Threads connection links follow the same insights consent policy as personal connections. When enabled, approve `instagram_business_manage_insights` or `threads_manage_insights` respectively. An older grant may allow publishing while lacking analytics access.
