---
name: cloudflare-workers-deploy
description: >-
  Create a limited Cloudflare API token for Workers deploys in the dashboard
  and use it with wrangler. Use when a wrangler or opennextjs-cloudflare
  deploy needs CLOUDFLARE_API_TOKEN, when creating or scoping an API token
  with the "Edit Cloudflare Workers" template, when driving the dashboard's
  API Tokens pages in a browser, when setting Worker secrets without a
  prompt, or when reading per-request CPU and wall time from wrangler tail.
---

# Cloudflare Workers: deploy token and wrangler

Verified on 2026-11-29 with a free-plan account and wrangler 4.169.1, by
driving the dashboard in a browser over the Chrome DevTools Protocol (CDP).
Nothing beyond what is written here was tested. The dashboard changes often:
re-check the names. For the Tunnels pages of the same dashboard, see the
[cloudflare-tunnel](../cloudflare-tunnel/SKILL.md) skill.

## Creating a limited API token

- Page: `https://dash.cloudflare.com/profile/api-tokens` → **Create token**.
  Form: *Token name*, *Policies* (templates, including "Edit Cloudflare
  Workers"), *Token expiration* (No expiration, 7 days, 30 days, 90 days,
  1 year, Custom), *Client IP address filtering*, **Continue to summary**.
- The "Edit Cloudflare Workers" template adds three policies:
  - Zone: Workers Routes Write.
  - Account: Workers Scripts, KV, R2, Pages, Tail, Builds, Agents,
    Observability and Containers, and Account Settings Read.
  - User: User Details Read, Memberships Read.
- **Continue to summary** opens the editor of a policy that has no resource
  chosen, instead of the summary. For a workers.dev deploy, delete the Zone
  policy (*Delete policy*). In the Account policy, choose the account in the
  *Account* combobox; its options are "All accounts" and the account.
- **Create Token** shows the token once.
- Check the token with
  `GET https://api.cloudflare.com/client/v4/user/tokens/verify` and the
  header `Authorization: Bearer <token>`.

## Driving the form over CDP

- The *Account* combobox ignores a plain `.click()`. Dispatch `pointerdown`,
  `mousedown`, `pointerup`, `mouseup` and `click` MouseEvents on the combobox
  input, then the same on the wanted `[role=option]`.
- After **Create Token**, the token is readable from the `pre` element that
  holds the example curl command: it is the word after `Bearer`. Store it
  without printing it.

## Using the token with wrangler

- With `CLOUDFLARE_API_TOKEN` set, `wrangler deploy`, run through
  `opennextjs-cloudflare deploy`, worked without the Zone policy and found
  the single account by itself.
- `wrangler secret put NAME` reads the value from stdin.
- `wrangler secret bulk <file.json>` sets several secrets.
- `wrangler tail --format json` events carry `cpuTime` and `wallTime` for
  each request.
- Untested: a deploy to a route on a zone, a setup with more than one
  account, and a token without the User policy.
