# LinkedIn Person Lookup

Turn a public LinkedIn profile link (`linkedin.com/in/<name>`) into a ready-to-paste @mention token for a LinkedIn post. The person does not have to be your connection or to have engaged with your content.

LinkedIn resolves people only through an organization, so every lookup runs through a LinkedIn Page you have connected to Publora.

| Account | Endpoint |
|---------|----------|
| Personal account | [`GET /linkedin-person-lookup`](#personal-accounts), through your own Page, 20 lookups per day |
| Agency Workspace | [`POST /company/linkedin-person-lookup`](#agency-workspaces), through a Page of the same Workspace |

MCP clients use [`linkedin_person_lookup`](https://docs.publora.com/mcp/tools-reference#linkedin_person_lookup) for personal accounts and [`company_linkedin_person_lookup`](https://docs.publora.com/mcp/tools-reference#company-tools) for Agency Workspaces. They can also list people who engaged with your Pages through [`linkedin_list_mentionables`](https://docs.publora.com/mcp/tools-reference#linkedin-mentionables-tool).

## Personal Accounts

```
GET https://api.publora.com/api/v1/linkedin-person-lookup
```

### Who Can Use It

- **Plan:** a paid plan or a trial. A managed user is judged by its owner's plan.
- **Page:** the account has a LinkedIn Page connected through Publora's current LinkedIn app.
- **Channel:** the Page itself, or the personal profile of the LinkedIn member who connected that Page. Other profiles in the same account get `403 NOT_PAGE_ADMIN`.

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `x-publora-key` | Yes | Your API key |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platformId` | string | Yes | The LinkedIn channel that will publish the post (format: `linkedin-ABC123`), from [platform connections](platform-connections.md) |
| `profileUrl` | string | Yes | A public profile link, `linkedin.com/in/<name>`. URL-encode it. Links with an internal id (`/in/ACoA…`, `/in/ACwA…`) are refused |

> **Have an `/in/ACoA…` link?** Open it in a browser and copy the public address LinkedIn shows for the profile.

### Response (HTTP 200)

```json
{
  "success": true,
  "person": {
    "id": "Ada_1-x",
    "urn": "urn:li:person:Ada_1-x",
    "name": "Ada Lovelace",
    "mention": "@{urn:li:person:Ada_1-x|Ada Lovelace}"
  },
  "allowance": { "limit": 20, "remaining": 19, "resetAt": "2026-12-10T00:00:00.000Z" }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `person.id` | string | The person's native member id |
| `person.urn` | string | The same id as a person URN |
| `person.name` | string \| null | Name returned by LinkedIn; `null` when LinkedIn does not share it |
| `person.mention` | string \| null | Mention token; paste it into the post text exactly as returned. `null` when LinkedIn does not share a name that fits the mention syntax |
| `allowance.limit` | number | Lookups per UTC day for this LinkedIn account |
| `allowance.remaining` | number | Lookups left today |
| `allowance.resetAt` | string | When the allowance resets (ISO 8601, UTC midnight) |

### Examples

#### cURL

```bash
curl -G "https://api.publora.com/api/v1/linkedin-person-lookup" \
  -H "x-publora-key: YOUR_API_KEY" \
  --data-urlencode "platformId=linkedin-ABC123" \
  --data-urlencode "profileUrl=https://www.linkedin.com/in/ada-lovelace/"
```

#### JavaScript (fetch)

Look the person up, then schedule a post that mentions them from the same channel:

```javascript
const headers = { 'x-publora-key': 'YOUR_API_KEY', 'Content-Type': 'application/json' };
const platformId = 'linkedin-ABC123';

const params = new URLSearchParams({
  platformId,
  profileUrl: 'https://www.linkedin.com/in/ada-lovelace/'
});
const lookup = await fetch(
  `https://api.publora.com/api/v1/linkedin-person-lookup?${params}`,
  { headers }
);
const data = await lookup.json();
if (!lookup.ok) throw new Error(`${data.code || data.error}: ${data.message || data.error}`);
if (!data.person.mention) throw new Error('LinkedIn did not share a usable name');

await fetch('https://api.publora.com/api/v1/create-post', {
  method: 'POST',
  headers,
  body: JSON.stringify({
    content: `Great insights from ${data.person.mention} on building APIs!`,
    platforms: [platformId],
    scheduledTime: '2027-01-15T10:00:00.000Z'
  })
});
```

#### Python (requests)

```python
import requests

response = requests.get(
    'https://api.publora.com/api/v1/linkedin-person-lookup',
    headers={'x-publora-key': 'YOUR_API_KEY'},
    params={
        'platformId': 'linkedin-ABC123',
        'profileUrl': 'https://www.linkedin.com/in/ada-lovelace/'
    }
)
response.raise_for_status()
print(response.json()['person']['mention'])
```

### Daily Allowance

Each LinkedIn account (one member or one Page) has **20 lookups per UTC day**, shared between the API and the Publora editor and across every Publora channel of that LinkedIn account.

- Repeating a lookup within an hour is normally answered from cache and is free.
- A profile LinkedIn did not find (`404 LINKEDIN_PERSON_NOT_FOUND`) counts.
- A LinkedIn rate limit, server error, timeout or network error gives the lookup back.

When the allowance is spent, the response is `429 LINKEDIN_RATE_LIMITED` with an `allowance` object and a `Retry-After` header (seconds until UTC midnight).

### Errors

Lookup errors have the shape `{ "error": "<CODE>", "message": "<text>" }`:

| Status | `error` | Cause and fix |
|--------|---------|---------------|
| 400 | `LINKEDIN_PROFILE_URL_INVALID` | `profileUrl` is missing or is not a `linkedin.com/in/<name>` link |
| 400 | `OPAQUE_PROFILE_URL` | The link holds an internal id (`/in/ACoA…`). Use the public link |
| 400 | `LINKEDIN_LOOKUP_CHANNEL_REQUIRED` | `platformId` is missing |
| 402 | `CHANNEL_CAPACITY_PAYMENT_PENDING` | Channel activation is awaiting payment |
| 403 | `PAID_PLAN_REQUIRED` | The account is on a free plan |
| 403 | `NO_PAGE_AVAILABLE` | Connect your LinkedIn Page |
| 403 | `NOT_PAGE_ADMIN` | Another LinkedIn member connected the Page. Use that member's profile, or the Page itself |
| 403 | `PAGE_RECONNECT_REQUIRED` | The Page must be reconnected by a Page admin |
| 403 | `CHANNEL_RECONNECT_REQUIRED` | The channel in `platformId` uses the old LinkedIn app. Reconnect it |
| 403 | `CONNECTION_READ_ONLY` | The channel is connected for analytics only. Reconnect it with publishing access |
| 404 | `LINKEDIN_CONNECTION_NOT_FOUND` | No LinkedIn channel with that `platformId` |
| 404 | `LINKEDIN_PERSON_NOT_FOUND` | LinkedIn did not find the profile: the link may be outdated, or hidden by privacy settings |
| 429 | `LINKEDIN_RATE_LIMITED` | The daily allowance is spent (the response includes `allowance`), or LinkedIn limited the request. Honor `Retry-After` when present |
| 502, or LinkedIn's own 5xx status | `LINKEDIN_TEMPORARILY_UNAVAILABLE` | LinkedIn failed or could not be reached, or the lookup could not be completed. A failed LinkedIn request gives the lookup back. Retry later |
| 503 with `Retry-After: 60` | `LINKEDIN_TEMPORARILY_UNAVAILABLE` | The allowance could not be checked. LinkedIn is not called and the lookup is not charged |
| 504 | `LINKEDIN_REQUEST_TIMEOUT` | The request deadline passed. A lookup that timed out waiting for LinkedIn is given back. Retry with backoff |

A lookup error sent with a `Retry-After` header repeats its value as `retryAfter` in the body. Other LinkedIn failures use the same shape, for example `401 LINKEDIN_TOKEN_EXPIRED` when the channel must be reconnected. [API key errors](../guides/error-codes.md) keep their usual shape. A read-only connection is refused with `"code": "MCP_READ_ONLY"`.

## Agency Workspaces

```
POST https://api.publora.com/api/v1/company/linkedin-person-lookup
```

Send your own `x-publora-key` and the selected `X-Publora-Workspace-Id`. All fields go in the JSON body:

```bash
curl -X POST "https://api.publora.com/api/v1/company/linkedin-person-lookup" \
  -H "x-publora-key: YOUR_API_KEY" \
  -H "X-Publora-Workspace-Id: YOUR_WORKSPACE_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "connectionId": "64b000000000000000000301",
    "profileUrl": "https://www.linkedin.com/in/jane-doe/"
  }'
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `connectionId` | string | Yes | The LinkedIn profile or Page that will publish: its database ID from Company `/connections`, not a `linkedin-…` platform ID |
| `profileUrl` | string | Yes | A public profile link, `linkedin.com/in/<name>` |

The result is wrapped in `data`:

```json
{
  "success": true,
  "data": {
    "person": {
      "id": "Dk968RHxiO",
      "urn": "urn:li:person:Dk968RHxiO",
      "name": "Jane Doe",
      "mention": "@{urn:li:person:Dk968RHxiO|Jane Doe}"
    }
  }
}
```

Differences from personal accounts:

- **Any Page of the Workspace works.** Publora uses the publishing Page itself, then a Page connected by the same LinkedIn member, then the most recently connected Page. Pages of other Workspaces are never used. `NOT_PAGE_ADMIN` does not apply.
- **No Publora daily allowance.** LinkedIn's own API quotas still apply, and there is no `allowance` in the response.
- **A found person can be mentioned from every LinkedIn channel of that Workspace** connected through the current LinkedIn app.
- **Errors** have the shape `{ "success": false, "code": "<CODE>", "message": "<text>" }`. `LINKEDIN_PROFILE_URL_INVALID`, `OPAQUE_PROFILE_URL`, `NO_PAGE_AVAILABLE`, `PAGE_RECONNECT_REQUIRED`, `CHANNEL_RECONNECT_REQUIRED`, `CONNECTION_READ_ONLY` and `LINKEDIN_PERSON_NOT_FOUND` have the same meaning as above. Agency also returns `402 COMPANY_BILLING_REQUIRED` (resolve the Workspace or channel payment), `403 AGENCY_CORE_ACCESS_DENIED` and `404 AGENCY_CORE_CONNECTION_NOT_FOUND`.

See the [Agency quickstart](../guides/agency-quickstart.md) for Workspace IDs and the publishing flow.

## Checks When Publishing

Publora checks person mentions when a LinkedIn post is scheduled and again right before it is sent. In a personal account, a person found by this lookup can be mentioned only from a connected Page, or from the profile of the LinkedIn member who connected one. If no such Page is usable when the post is due, a post already scheduled from that profile will not be sent.

| Code | Meaning |
|------|---------|
| `LINKEDIN_MENTION_RESELECT_REQUIRED` | This account or Workspace has not looked the person up. Repeat the lookup and replace the mention |
| `NO_PAGE_AVAILABLE` | No connected Page |
| `NOT_PAGE_ADMIN` | Personal accounts only: the channel does not belong to the member who connected the Page |
| `CHANNEL_RECONNECT_REQUIRED` | The channel uses the old LinkedIn app |

For personal accounts, scheduling returns `400` with the code in `validation.errors[].code`. People captured in your [mentionables directory](linkedin-mentionables.md) through comments and reactions do not need a Page, and neither does mentioning yourself.

Use the token in **post text**. In a personal account, comments keep their earlier mention check (`LINKEDIN_MENTION_RESELECT_REQUIRED`) and need no Page. In Agency Workspaces, on-demand comments get the same checks as posts, and the token does not work in first comments.

## Related

- [LinkedIn Mentions Guide](../guides/linkedin-mentions.md) — mention syntax, id types, name matching
- [LinkedIn Mentionables](linkedin-mentionables.md) — people who engaged with your Pages
- [Create Post](create-post.md) — schedule the post with the mention

---

*[Publora](https://publora.com) is built by [Creative Content Crafts, Inc.](https://cccrafts.ai) Need AI-powered content creation for LinkedIn, Threads, and X? Try [Co.Actor](https://co.actor) — the best AI service for authentic thought leadership at scale.*
