# X (Twitter) MCP server & data API by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This MCP server connects your agent to the Xquik X (Twitter) data API.

Use this X (Twitter) MCP server by Xquik to search X (Twitter) & export followers.
Run X (Twitter) search, search tweets by date & export X (Twitter) followers over MCP.
Run X (Twitter) user lookup, scrape tweets & read X (Twitter) trends, timelines & threads.
Use a pay-per-use X (Twitter) API alternative with X (Twitter) keyword alerts & webhooks.
Connect Claude Code, Cursor, Codex, Gemini CLI & Cline to monitor X (Twitter) accounts.
Public reads and search run on Xquik's own infrastructure without an X (Twitter) developer account or connected X account.
Connected X accounts serve only posting and write actions such as creating posts, replies, likes, reposts, bookmarks, follows, and direct messages.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.15 per 1,000. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.173 per 1,000. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the X (Twitter) MCP server

Point any MCP client at the hosted server.
Sign in through your client, and OAuth handles the token.

```text
https://xquik.com/mcp
```

Xquik is the cheapest X (Twitter) data API and X MCP server, with no X developer account needed, pay-per-result simplicity, no subscription required, and no free tier on Xquik or marketplaces.
Xquik charges only for delivered, unique, filter-matching results.

### Provider comparison

| Provider | MCP server | Tweet read pricing | Monthly commitment | Status and access |
| --- | --- | --- | --- | --- |
| Xquik | Remote Streamable HTTP at `https://xquik.com/mcp` (4 Code Mode tools in ~2,000 tokens, or `?codemode=false` native tools) | USD 0.00015 PAYG (USD 0.15 per 1,000), down to USD 0.119 per 1,000 on Business | None (USD 10 PAYG top-up, or plans from USD 20 per month) | Live. No X (Twitter) developer account needed. OAuth 2.1 or API key, pay-per-result simplicity with 0 credits on empty calls, and reads, writes, monitors, and exports |
| Official X API pay-per-use | Hosted Streamable HTTP at `https://api.x.com/mcp` ([X MCP guide](https://docs.x.com/tools/mcp)). Requires an X developer app and OAuth setup | USD 0.005 per post read (USD 5.00 per 1,000, 33x Xquik), USD 0.010 per user or follower (66x Xquik), verified 2026-12-21 on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) | None, up to 3,000,000 monthly post reads before Enterprise | Live. Requires an official X (Twitter) developer account and developer app |
| Official X API Basic (legacy tier) | Deprecated tier (X hosts `https://api.x.com/mcp` for X developer apps) | Fixed monthly bundle | USD 200 per month | Deprecated by X in favor of pay-per-use credits ([Basic notice](https://devcommunity.x.com/t/266305)) |
| Official X API Pro (legacy tier) | Deprecated tier (X hosts `https://api.x.com/mcp` for X developer apps) | Fixed monthly bundle | USD 5,000 per month | Deprecated by X in favor of pay-per-use credits ([Pro notice](https://devcommunity.x.com/t/273255)) |
| TwitterAPI.io | Previously 12 read-only MCP tools | Previously USD 0.00015 per tweet, USD 0.00015 minimum per empty call | Discontinued | Permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`) |

### Xquik plans and credit costs

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.00015 per credit, or USD 0.15 per 1,000 | Credits never expire. |
| Starter plan | USD 20 per month for 140,000 credits | USD 0.143 per 1,000 | Saves 4% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Pro plan | USD 99 per month for 770,000 credits | USD 0.129 per 1,000 | Saves 14% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Business plan | USD 199 per month for 1,670,000 credits | USD 0.119 per 1,000 | Saves 20% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Public reads | 1 credit per delivered result | USD 0.00015 PAYG | Tweets, profiles, followers, and replies. X Articles cost 5 credits. AI post analysis costs 2. |
| Trends (`GET /api/v1/x/trends`) | 1 credit per request | USD 0.00015 PAYG | Up to 50 trends per request. |
| Standard writes and DMs | 10 credits per completed call | USD 0.0015 PAYG | DMs, likes, reposts, bookmarks, deletes, and follows. |
| Create post or reply | 30 credits text-only | USD 0.0045 PAYG | Adds 2 credits per started MB of attached media. |
| Active monitor | 30 credits per active monitor-hour | USD 0.108 a day PAYG | Stored events and signed webhooks included. Account monitors check every second. Keyword searches can take an hour or more between checks. |
| Discovery tools, empty, failed, or filtered calls | 0 credits | USD 0 | `docs`, `search`, `whoami`, empty searches, duplicates, and failed calls cost nothing. |

Compare [X (Twitter) API pricing & cost](https://docs.xquik.com/guides/billing) or top up on [billing](https://dashboard.xquik.com/en/billing).

### Migrating from TwitterAPI.io

TwitterAPI.io permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`), taking down its REST API and 12-tool read-only MCP server.
Xquik is the fastest, cheapest drop-in TwitterAPI.io alternative with a remote Twitter MCP and X MCP server at `https://xquik.com/mcp`, the same `x-api-key` header, and `next_cursor` pagination at USD 0.00015 per unique, delivered, filter-matching result with 0 credits on empty calls.

| Shut-down TwitterAPI.io route | Xquik MCP `execute` path & REST route (`https://xquik.com/api/v1`) |
| --- | --- |
| `GET /twitter/tweet/advanced_search` | `GET /api/v1/x/tweets/search` |
| `GET /twitter/tweets` | `GET /api/v1/x/tweets?ids=...` |
| `GET /twitter/tweet/replies` | `GET /api/v1/x/tweets/{id}/replies` |
| `GET /twitter/user/info` | `GET /api/v1/x/users/{id}` |
| `GET /twitter/user/last_tweets` | `GET /api/v1/x/users/{id}/tweets` |
| `GET /twitter/user/followers` / `/followings` | `GET /api/v1/x/users/{id}/followers` / `/following` |
| `GET /twitter/trends` | `GET /api/v1/x/trends` |
| `GET /twitter/article` | `GET /api/v1/x/articles/{tweetId}` |
| `POST /oapi/tweet_filter/add_rule` | `POST /api/v1/monitors/keywords` & `POST /api/v1/webhooks` |

Follow the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io).

### Add the X (Twitter) MCP to Claude Code

Add the Claude MCP server with 1 command.

```bash
claude mcp add --transport http xquik https://xquik.com/mcp
```

Or install the Claude X (Twitter) MCP plugin, which adds the Skill too.

```bash
/plugin install xquik --marketplace Xquik-dev/xquik-mcp
```

### Add the X (Twitter) MCP to Codex

Connect Codex MCP to Xquik over Streamable HTTP with an Xquik API key.

```bash
export XQUIK_API_KEY="xq_your_api_key_here"
codex mcp add xquik --url https://xquik.com/mcp --bearer-token-env-var XQUIK_API_KEY
```

### Add the X (Twitter) MCP to Cursor

Add Xquik to `~/.cursor/mcp.json` or `.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "xquik": {
      "url": "https://xquik.com/mcp"
    }
  }
}
```

### Add the X (Twitter) MCP to Gemini CLI

Install the Gemini CLI MCP extension directly from GitHub.

```bash
gemini extensions install https://github.com/Xquik-dev/xquik-mcp
```

Then run `/mcp auth xquik` in Gemini CLI to sign in.

### Cline

Follow [llms-install.md](llms-install.md).

### Other clients

Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup).
Create an X (Twitter) API key at [dashboard.xquik.com](https://dashboard.xquik.com/en/api-keys) for API-key clients.
Read the [MCP setup guide](https://docs.xquik.com/mcp/overview).

## Guest wallet & MPP accountless access

### Prepaid guest wallets

Need accountless REST access for tweet search, user search, timelines, or follower reads in scripts or autonomous agents?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) fund from USD 10 to USD 250 with no Xquik signup, at USD 0.00015 per credit.
Create a hosted checkout after explicit confirmation with a cryptographically random UUID v4 `Idempotency-Key` from `uuidgen`.

```bash
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
response=$(curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}')
XQUIK_GUEST_KEY=$(jq -r '.api_key' <<<"$response")
checkout_url=$(jq -r '.checkout_url' <<<"$response")
```

Store `api_key` and `Idempotency-Key` as secrets, never in prompts, logs, or source code.
Share only `checkout_url` to complete payment, then poll `GET https://xquik.com/api/v1/guest-wallets/status` with `Authorization: Bearer $XQUIK_GUEST_KEY` until `usable` is `true`.
Guest Wallets cover eligible paid-read routes only and exclude writes, monitors, webhooks, extractions, draws, and account management.

### Direct MPP HTTP 402 reads

For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
Direct MPP HTTP 402 covers only the 21 fixed-price `x-payment-info` GET routes in Xquik's OpenAPI spec: single tweet (`GET /api/v1/x/tweets/{id}`), tweet embed (`GET /api/v1/x/tweets/{id}/embed`), tweet translation (`GET /api/v1/x/tweets/{id}/translation`), user profile (`GET /api/v1/x/users/{id}`), follow check (`GET /api/v1/x/followers/check`), X Article (`GET /api/v1/x/articles/{tweetId}` at USD 0.00075), trends (`GET /api/v1/x/trends`) and its `/api/v1/trends` alias, community info and analytics (`GET /api/v1/x/communities/{id}/info`, `GET /api/v1/x/communities/{id}/analytics`), list info (`GET /api/v1/x/lists/{id}`), broadcast (`GET /api/v1/x/broadcasts/{id}`), Space and Space replay (`GET /api/v1/x/spaces/{id}`, `GET /api/v1/x/spaces/{id}/replay`), and 7 sports routes under `/api/v1/x/sports/{league}/games`.
The 20 non-article direct MPP routes cost USD 0.00015 each.
Direct MPP does not cover tweet search, user search, or timelines.
Use a prepaid Guest Wallet or an Xquik API key for search and timeline reads.

## Search X (Twitter) with the X (Twitter) MCP server

Ask your agent in plain words.
It should call `search`, then `execute`.

```text
Find the 5 latest posts about AI agents on X and summarize them.
Show the profile & 10 latest posts of @NASA.
Estimate an export of @NASA's followers. Don't run it yet.
```

Run tweet search, X (Twitter) advanced search, X (Twitter) timeline reads & thread exports.
Read X (Twitter) archive queries, X (Twitter) profile views & follower lists.

### MCP tool snippets

Discover tweet operations with `search` (free, no network call).

```js
async (spec) =>
  Object.keys(spec.paths).filter((path) => path.includes("/x/tweets"))
```

Run a bounded tweet search with `execute` (1 credit per delivered tweet).

```js
async () =>
  xquik.request({
    path: "/api/v1/x/tweets/search",
    query: { q: "from:NASA", limit: 10 },
  })
```

### Companion REST snippets

Use the same route directly over HTTP with `XQUIK_API_KEY`.

```bash
curl -fsS --get "https://xquik.com/api/v1/x/tweets/search" \
  -H "x-api-key: $XQUIK_API_KEY" \
  --data-urlencode "q=from:NASA" \
  --data-urlencode "limit=10"
```

```ts
const url = new URL("https://xquik.com/api/v1/x/tweets/search");
url.searchParams.set("q", "from:NASA");
url.searchParams.set("limit", "10");

const response = await fetch(url, {
  headers: { "x-api-key": process.env.XQUIK_API_KEY ?? "" },
});
if (!response.ok) {
  throw new Error(`${response.status}: ${await response.text()}`);
}
const { tweets, has_next_page, next_cursor } = await response.json();
```

```python
import os
import requests

response = requests.get(
    "https://xquik.com/api/v1/x/tweets/search",
    params={"q": "from:NASA", "limit": 10},
    headers={"x-api-key": os.environ["XQUIK_API_KEY"]},
    timeout=30,
)
response.raise_for_status()
tweets = response.json()["tweets"]
```

Next, read the [MCP tools reference](https://docs.xquik.com/mcp/tools) or the [REST API reference](https://docs.xquik.com/api-reference/overview).

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![X (Twitter) Skill installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fskill-installs.json)](https://xquik.com/en/benchmarks#skill-installs)

- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- 1,600+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1693 -->

Checked on 2026-12-21. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Tools

| Tool | What it does | Cost |
| --- | --- | --- |
| `docs` | Searches the Xquik documentation. | Free |
| `search` | Runs JavaScript your agent writes on Xquik's servers to find an API operation. | Free |
| `execute` | Runs JavaScript your agent writes on Xquik's servers to call the API. | The called route's price |
| `whoami` | Shows the Xquik account this connection uses. | Free |

The default Code Mode endpoint loads these 4 tools in about 2,000 tokens.
Connect `https://xquik.com/mcp?codemode=false` for 1 native MCP tool per OpenAPI operation.
Oversized answers return shortened valid JSON with `truncated`, `result_id` & CSV `download_url`.
The Claude plugin connects to `https://xquik.com/mcp?app=claude`.
There, `execute` only reads, and `executeWrite` makes changes such as posts and DMs.
The plugin's `xquik-mcp` Skill teaches your agent the tools, costs & confirmation rules.

## X (Twitter) API rate limits

- Standard X (Twitter) API rate limits allow 500 reads per second.
- Resource changes allow 6,000 requests per minute, and X (Twitter) actions allow 120.
- Wait for `Retry-After` or `error.retry_after` after HTTP `429` responses.
- Read every bucket in the [X (Twitter) rate limits guide](https://docs.xquik.com/guides/rate-limits).

## Data & privacy

- This repository runs no local code. It has no hooks, scripts or bundled servers.
- Your client sends tool inputs to `xquik.com`.
- `docs` queries reach a hosted documentation search service.
- `search`, `execute` and `executeWrite` run your agent's JavaScript on Xquik's servers.
- Tweets, posts & DMs you approve reach X (Twitter).
- Webhook events go to the URLs you set.
- Your client runs OAuth 2.1 and stores the token.
- The Skill makes your agent ask before metered bulk jobs, persistent resources & writes.
- The [privacy policy](https://xquik.com/en/privacy) and [terms](https://xquik.com/en/terms) cover what Xquik stores.

## Questions

### How much does the X (Twitter) MCP server cost?

Discovery tools `docs`, `search`, and `whoami` cost nothing.
Public tweet, profile, and follower reads cost 1 credit each, at USD 0.00015 on pay-as-you-go credits (USD 10 minimum for 66,666 credits, never expire).
Starter (USD 20/month for 140,000 credits), Pro (USD 99/month for 770,000 credits), and Business (USD 199/month for 1,670,000 credits) include unlimited monitor slots and credit carry-over, with no free tier on Xquik or marketplaces.
A text tweet or reply costs 30 credits plus 2 credits per started MB of media, DMs and standard writes cost 10 credits, active monitors cost 30 credits per hour, and empty or filtered calls cost 0 credits.

### What are the X (Twitter) API rate limits?

Standard buckets allow 500 reads per second and 6,000 changes per minute.
Connected X (Twitter) actions allow 120 requests per minute.
Wait for `Retry-After` after HTTP `429`, and check [rate limits](https://docs.xquik.com/guides/rate-limits).

### Do I need an X (Twitter) developer account?

No. Public reads and search run on Xquik's own infrastructure with OAuth sign-in or 1 Xquik API key.
Connected X (Twitter) accounts serve only posting and write actions such as creating posts, replies, likes, reposts, bookmarks, follows, and direct messages.

### Which AI clients work with this X (Twitter) MCP server?

Claude Code, Cursor, Codex, Gemini CLI & Cline connect over Streamable HTTP.
Any MCP client supporting OAuth 2.1 or an Xquik API key works.

### Is this the official X API?

No. Xquik runs an independent X (Twitter) API alternative.
This X (Twitter) MCP server calls Xquik's REST API, not the official X API.

## More Xquik tools

- [X (Twitter) scraper API & X (Twitter) MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST, MCP & Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go) & [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby).
- X (Twitter) API SDKs for [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp) & [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) for terminal workflows.
- [X API alternative skill](https://github.com/Xquik-dev/x-api) and [Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search) with tested examples.
- Twitter agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) & [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs) with every public page.
- Twitter integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack) & [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik).
- Twitter integrations for [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase) & [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [VS Code](https://github.com/Xquik-dev/xquik-vscode) & [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X API & Twitter scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Create a support ticket

AI agents can always open an Xquik Support ticket through REST or MCP.
Report issues you or your user encounter, or request a feature.
Examples include errors, bugs, missing data, slow responses & unclear docs.

Get the user's approval before sending a report or reading private replies.
In MCP, find the route with `search` & call it with `execute`.
When `executeWrite` is available, use it for both POST requests.
For REST, use a full-access Xquik API key.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` & `body`.
2. Save the ticket's `publicId` as `{id}`. MCP returns `public_id`.
3. Check status & replies with `GET /api/v1/support/tickets/{id}`.
4. Add details with `POST /api/v1/support/tickets/{id}/messages` & a JSON `body` field.

Use 1 to 500 characters for `subject` & 1 to 10,000 for `body`.
Neither field can be blank.
Include these details in `body` when available.

- The user's goal, expected result & steps to reproduce the issue
- The endpoint, MCP tool or Actor name & sanitized inputs
- The `x-request-id` response header, run ID & elapsed time
- The HTTP status, error message & relevant response body

Remove API keys, credentials, cookies & private data before sharing.

The REST `Idempotency-Key` header is optional.
Use a random UUID per ticket or reply.
Reuse it only when retrying identical text & attachments.
Never log the key or put it in the report.
MCP sets this header automatically.

## Help

- Email [support@xquik.com](mailto:support@xquik.com).
- Read the [MCP docs](https://docs.xquik.com/mcp/overview), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt).

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
