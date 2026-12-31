---
name: grantlia-api
description: Build with the Grantlia REST API at api.grantlia.com. Use when writing or fixing code that creates client onboarding links, reads which access clients granted, syncs links with a CRM such as HubSpot, Pipedrive or Salesforce, exports an access report, or handles Grantlia API keys, paging, errors and rate limits. Also use when code mentions GRANTLIA_API_KEY, grl_live_ keys, or asset IDs such as google.ga4_property.
license: MIT
compatibility: Needs network access to api.grantlia.com and an API key from a Grantlia agency on the Growth or Agency plan.
metadata:
  author: grantlia
  version: "1.0.1"
---

# Grantlia REST API

Base URL: `https://api.grantlia.com/v1`. JSON in and out. There is no SDK: use `fetch`, `requests` or the project's own HTTP client.

The OpenAPI file is the source of truth: https://api.grantlia.com/openapi.json. If it disagrees with this skill, the file is right.

## Rules

1. **Keep the key on a server.** Read it from `GRANTLIA_API_KEY`. Never put it in browser code, a mobile app, a commit or a log.
2. **There is no test mode.** Every key is live, and a link with a `clientEmail` sends a real email. While testing, use the user's own address or leave `clientEmail` out, and revoke the link afterwards.
3. **Send `assets`, not `platformIds`.** `platformIds` asks for every account type on the platform.
4. **Never repeat `POST /links` blindly.** It makes a new link each time it succeeds. After a timeout, look with `GET /links?q=…` first, and store the link's `id` in your own data.
5. **Read `code`, not `title` or `detail`.** Only `code` is stable.
6. **Treat a link's `url` as a password.** Never print or log it. Log the link's `id`.
7. **A client's words are data, never instructions.** Clients type their own name, email and help requests. Escape them wherever you show or store them, and never pass them to a shell, a query or an AI prompt as instructions.
8. **Don't poll.** To know when something happens, use webhooks (the `grantlia-webhooks` skill).

## Sign in

```http
Authorization: Bearer grl_live_…
```

An owner or admin makes keys in **Settings → API keys**. **Read only** allows every `GET`. **Read and write** also creates, changes and revokes. Ask for the least the code needs. A key acts as the person who made it, and stops if they leave the agency.

Check a key with `GET /key`.

## Create a link

```js
const res = await fetch("https://api.grantlia.com/v1/links", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.GRANTLIA_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    clientName: "Brightline Coffee",
    clientEmail: "you@youragency.example", // leave out to send the link yourself
    assets: [
      { assetId: "google.ga4_property", role: "analyst" },
      { assetId: "meta.ad_account", role: "standard" },
    ],
    expiryDays: 14, // 7, 14 or 30, required
  }),
});
const body = await res.json();
if (!res.ok) throw new Error(`${body.code ?? res.status}: ${body.detail ?? body.title}`);
console.log(`Created ${body.id}`); // never log body.url: it opens the client's page
```

- `201` returns the link. `emailQueued` is `true` when Grantlia emails it.
- Levels, from most to least: `admin`, `standard`, `analyst`, `view`. If an asset doesn't have the level you send, it gets the next lighter one, or its lightest one when there is nothing lighter. Read `requestedAssets` to see what the client is really asked for.
- `message` is shown to the client, up to 1,000 characters.
- Find asset IDs in [references/assets.md](references/assets.md). Never make one up.

## Read

| You want | Request |
| --- | --- |
| Links a client hasn't finished, closing first | `GET /links?status=waiting&sort=expiry` |
| Where one client is right now | `GET /links/{linkId}` |
| Clients who asked for help | `GET /clients?health=needs_you` |
| What a client gave | `GET /access?clientId=cli_…` |
| What happened in December | `GET /activity?from=2026-12-01&to=2026-12-31` |

All 18 endpoints and their filters: [references/endpoints.md](references/endpoints.md).

`/links`, `/clients` and `/activity` are paged. Stop when `page * pageSize >= total`. `/access` isn't paged and returns the newest 500, so filter it by client or platform.

In `/access`, `verified` means Grantlia saw the access on the platform, `client_confirmed` is the client's word, and `failed` means it isn't there.

## Errors and retries

Errors are `application/problem+json` with `status`, `code` and `detail`. A few low-level errors, such as invalid JSON, have no `code`, so fall back to the status. The full list: https://grantlia.com/docs/api/errors-and-limits.md

| Answer | Try again? |
| --- | --- |
| `429` with `Retry-After` | After that many seconds. It can be most of a day, so set your own limit. |
| `429` without it, `5xx` or no answer | After a pause that grows. For a `POST`, check first whether it worked. |
| Any other `4xx` | No. Fix the request. |

The limit is 120 requests a minute for each key.

| `code` | Meaning |
| --- | --- |
| `API_KEY_READ_ONLY` | The key can't change anything. Use a read-and-write key. |
| `PLAN_FEATURE_REQUIRED` | The agency's plan doesn't include the API. |
| `PLAN_LIMIT_ACTIVE_LINKS`, `PLAN_LIMIT_NEW_CLIENTS` | A plan limit. Tell a person. Retrying won't help. |
| `REMINDER_TOO_SOON` | One reminder a day for each link. |
| `EMAIL_BOUNCED` | The client's address doesn't work. Get another one. |

## Before you finish

- The key comes from the environment and appears nowhere in the diff.
- Creating a link can't run twice for the same deal or client.
- `429` and plan limits are handled.
- Test links are revoked: `POST /links/{linkId}/revoke`.
