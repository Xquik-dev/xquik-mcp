# X (Twitter) MCP server by Xquik

Connect AI agents to X (Twitter) with this hosted Twitter MCP server at `https://xquik.com/mcp` to search tweets and posts, read profiles, export followers, monitor accounts, and post after approval.
Public reads need no X developer account and no connected X account. Posting and other writes need a connected X account.

## Connect the Twitter MCP server

Point your MCP client at `https://xquik.com/mcp` over Streamable HTTP with OAuth 2.1 or an Xquik API key.

### One-command install

Install Xquik into Claude Desktop, Cursor, Windsurf, Claude Code, Codex, VS Code, and other MCP clients with 1 command.

```bash
npx -y add-mcp https://xquik.com/mcp --name xquik
```

Add `-g` for a global user configuration, or pass `-a <client>` for 1 client such as `cursor`, `windsurf`, or `claude-desktop`.

### Claude Code Twitter MCP

```bash
claude mcp add --transport http xquik https://xquik.com/mcp
```

### Claude Desktop

Add a custom connector for `https://xquik.com/mcp?app=claude` and finish OAuth 2.1 sign-in.
For local `claude_desktop_config.json` setups, bridge stdio to Xquik with `mcp-remote`.

```json
{
  "mcpServers": {
    "xquik": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://xquik.com/mcp?app=claude"]
    }
  }
}
```

### Cursor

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

### Windsurf

Add Xquik to `~/.config/devin/mcp_config.json` or `~/.codeium/windsurf/mcp_config.json`.

```json
{
  "mcpServers": {
    "xquik": {
      "serverUrl": "https://xquik.com/mcp"
    }
  }
}
```

Open **Windsurf Settings**, select **Cascade**, open **MCP Servers**, enable `xquik`, and finish OAuth 2.1 sign-in.

### Codex

```bash
codex mcp add xquik --url https://xquik.com/mcp
codex mcp login xquik
```

### ChatGPT

Add a custom MCP app at `https://xquik.com/mcp?app=chatgpt` for read-only OAuth 2.1 access, or `https://xquik.com/mcp` for monitors and approved writes. Read the [ChatGPT MCP guide](https://docs.xquik.com/mcp/chatgpt).

### Stdio clients

Clients that accept only stdio servers connect through `mcp-remote` in 1 command.

```bash
npx -y mcp-remote https://xquik.com/mcp
```

Add this entry to a stdio `mcpServers` configuration file and complete OAuth 2.1 in your browser.

```json
{
  "mcpServers": {
    "xquik": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://xquik.com/mcp"]
    }
  }
}
```

For headless API-key access, store your `Authorization` header in a local file and pass `--header-file` to `mcp-remote`. Never commit API keys to a configuration file.

### More clients and sister repository

- **VS Code.** Run `code --add-mcp '{"name":"xquik","type":"http","url":"https://xquik.com/mcp"}'` and authorize with OAuth 2.1.
- **Claude Code plugin.** Run `/plugin install xquik --marketplace Xquik-dev/x-twitter-mcp` to install the MCP server and `xquik-mcp` Skill together.
- **Gemini CLI.** Run `gemini extensions install https://github.com/Xquik-dev/x-twitter-mcp`, then `/mcp auth xquik`.
- **Cline.** Follow [llms-install.md](llms-install.md).
- **API key clients.** Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup), create a key at [dashboard.xquik.com/en/api-keys](https://dashboard.xquik.com/en/api-keys), and read the [MCP setup guide](https://docs.xquik.com/mcp/overview).
- **REST, SDKs, CLI, and Agent Skills.** See the main [Xquik-dev/x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) repository.

## Search X (Twitter) with the X MCP server

Ask your agent in plain words, or call `search` (free) and `execute` (1 credit per delivered tweet).

```js
async () =>
  xquik.request({
    path: "/api/v1/x/tweets/search",
    query: { q: "from:NASA", limit: 2 },
  })
```

This JSON matches the documented `execute` response shape.

```json
{
  "result": {
    "tweets": [
      {
        "id": "2102761519985332442",
        "text": "Meet Messier 106, a spiral galaxy.",
        "like_count": 9775,
        "retweet_count": 1364,
        "author": { "id": "11348282", "username": "NASA" }
      }
    ],
    "has_more": true,
    "next_cursor": "cov_example_cursor"
  }
}
```

Discover operations with `search` before calling `execute` (free, no network call).

```js
async (spec) =>
  Object.keys(spec.paths).filter((path) => path.includes("/x/tweets"))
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

Read the [MCP tools reference](https://docs.xquik.com/mcp/tools) or the [REST API reference](https://docs.xquik.com/api-reference/overview).

## Tools

| Tool | What it does | Cost |
| --- | --- | --- |
| `docs` | Searches the Xquik documentation. | Free |
| `search` | Runs JavaScript your agent writes on Xquik's servers to find an API operation. | Free |
| `execute` | Runs JavaScript your agent writes on Xquik's servers to call the API. | The called route's price |
| `whoami` | Shows the Xquik account this connection uses. | Free |

The default Code Mode endpoint loads these 4 tools in about 2,000 tokens.
Connect `https://xquik.com/mcp?codemode=false` for 1 native MCP tool per OpenAPI operation.
Oversized answers return shortened valid JSON with `truncated`, `result_id`, and CSV `download_url`.
The Claude plugin connects to `https://xquik.com/mcp?app=claude`, where `execute` only reads and `executeWrite` makes changes such as posts and DMs.
With full access, `execute` also exposes private routes for DMs, bookmarks, notifications, and timeline, so ask the user before calling them.
Webhook destination creation and updates (`POST /api/v1/webhooks`, `POST /api/v1/webhooks/telegram`, and `PATCH /api/v1/webhooks/{id}`) stay outside MCP and run in the dashboard or over REST.
The plugin's `xquik-mcp` Skill teaches your agent the tools, costs, and confirmation rules.

## Demo and benchmarks

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This MCP server connects your agent to the Xquik X (Twitter) data API.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.00015 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![X (Twitter) Skill installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fskill-installs.json)](https://xquik.com/en/benchmarks#skill-installs)

- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- 1,700+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1712 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Twitter MCP server pricing

Xquik is the cheapest X (Twitter) data API and X MCP server regardless of rival list prices.
You need no X developer account or subscription, and Xquik and marketplaces carry no free tier.
Xquik bills per unique, delivered, filter-matching result.

### Provider comparison

| Provider | MCP server | Pricing model | Monthly commitment | Status and access |
| --- | --- | --- | --- | --- |
| Xquik | Remote Streamable HTTP at `https://xquik.com/mcp` (4 Code Mode tools in about 2,000 tokens, or `?codemode=false` native tools) | USD 0.00015 per result PAYG, down to USD 0.00012 per result on Business. Cheapest regardless of rival list prices | None (USD 10 PAYG top-up, or plans from USD 20 per month) | Live. No X (Twitter) developer account needed. OAuth 2.1 or API key. Bills per unique, delivered, filter-matching result with 0 credits on empty calls. Includes reads, writes, monitors, and exports |
| Official X API pay-per-use | Hosted Streamable HTTP at `https://api.x.com/mcp` ([X MCP guide](https://docs.x.com/tools/mcp)). Requires an X developer app and OAuth setup | Per-read credit billing on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) | None below Enterprise volume limits | Live. Requires an official X (Twitter) developer account and developer app |
| Official X API Basic (legacy tier) | Deprecated tier (X hosts `https://api.x.com/mcp` for X developer apps) | Fixed monthly bundle | Deprecated monthly tier | Deprecated by X in favor of pay-per-use credits ([Basic notice](https://devcommunity.x.com/t/266305)) |
| Official X API Pro (legacy tier) | Deprecated tier (X hosts `https://api.x.com/mcp` for X developer apps) | Fixed monthly bundle | Deprecated monthly tier | Deprecated by X in favor of pay-per-use credits ([Pro notice](https://devcommunity.x.com/t/273255)) |
| TwitterAPI.io | Previously 12 read-only MCP tools | Discontinued. Formerly billed per tweet with empty-call minimums | Discontinued | Permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`) |

### Xquik plans and credit costs

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.00015 per credit | Credits never expire. |
| Starter plan | USD 20 per month for 140,000 credits | USD 0.000143 per result | Saves 4% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Pro plan | USD 99 per month for 770,000 credits | USD 0.000129 per result | Saves 14% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Business plan | USD 199 per month for 1,670,000 credits | USD 0.00012 per result | Saves 20% versus PAYG. Unused credits carry over and monitor slots are unlimited. |
| Public reads | 1 credit per delivered result | USD 0.00015 PAYG | Tweets, profiles, followers, and replies. X Articles cost 5 credits. AI post analysis costs 2. |
| Trends (`GET /api/v1/x/trends`) | 1 credit per request | USD 0.00015 PAYG | Up to 50 trends per request. |
| Standard writes and DMs | 10 credits per completed call | USD 0.0015 PAYG | DMs, likes, reposts, bookmarks, deletes, and follows. Each fresh X sign-in adds 10 credits, up to 2 sign-ins per write. Xquik refunds a failed sign-in, while a completed sign-in stays charged in `billing.signInCredits` even if X refuses the write. |
| Create post or reply | 30 credits text-only | USD 0.0045 PAYG | Adds 2 credits per started MB of attached media, plus 10 credits per fresh X sign-in, up to 2 sign-ins per write. Xquik refunds a failed sign-in, while a completed sign-in stays charged in `billing.signInCredits` even if X refuses the write. |
| Active account or post monitor | 40 credits per active monitor-hour | USD 0.006 per hour (USD 0.144 a day PAYG) | Stored events and signed webhooks included. Account monitors check every 1 to 3 seconds for accounts that posted within 2 hours and about every 10 seconds for quieter accounts. Post monitors check every 2 to 4 seconds. |
| Active keyword monitor | 60 credits per active monitor-hour | USD 0.009 per hour (USD 0.216 a day PAYG) | Stored events and signed webhooks included. Keyword searches can take an hour or more between checks. |
| Discovery tools, empty, failed, or filtered reads | 0 credits | USD 0 | `docs`, `search`, `whoami`, empty searches, duplicates, and failed reads cost nothing. Completed X sign-ins cost 10 credits each, up to 2 sign-ins per write. Xquik refunds a failed sign-in, while a completed sign-in stays charged in `billing.signInCredits` even if X refuses a write. |

Compare [X (Twitter) API pricing](https://docs.xquik.com/guides/billing) or top up in [billing](https://dashboard.xquik.com/en/billing).

### Migrating from TwitterAPI.io

TwitterAPI.io permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`), taking down its REST API and 12-tool read-only MCP server.
Xquik is the fastest, cheapest TwitterAPI.io alternative regardless of rival list prices, with a remote Twitter MCP and X MCP server at `https://xquik.com/mcp`.
It uses the same `x-api-key` header and `next_cursor` pagination.
Reads cost USD 0.00015 per unique, delivered, filter-matching result, with 0 credits on empty calls.

| Shut-down TwitterAPI.io route | Xquik MCP `execute` path and REST route (`https://xquik.com/api/v1`) |
| --- | --- |
| `GET /twitter/tweet/advanced_search` | `GET /api/v1/x/tweets/search` |
| `GET /twitter/tweets` | `GET /api/v1/x/tweets?ids=...` |
| `GET /twitter/tweet/replies` | `GET /api/v1/x/tweets/{id}/replies` |
| `GET /twitter/user/info` | `GET /api/v1/x/users/{id}` |
| `GET /twitter/user/last_tweets` | `GET /api/v1/x/users/{id}/tweets` |
| `GET /twitter/user/followers` and `/followings` | `GET /api/v1/x/users/{id}/followers` and `/following` |
| `GET /twitter/trends` | `GET /api/v1/x/trends` |
| `GET /twitter/article` | `GET /api/v1/x/articles/{tweetId}` |
| `POST /oapi/tweet_filter/add_rule` | `POST /api/v1/monitors/keywords` (manage webhook destinations through REST `POST /api/v1/webhooks` or the dashboard) |

Follow the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io).

## Guest wallet and MPP accountless access

### Prepaid guest wallets

Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) fund from USD 10 to USD 250 with no Xquik signup, at USD 0.00015 per credit, for eligible paid-read routes such as tweet search, timelines, and followers.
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

Store `api_key` and `Idempotency-Key` as secrets, share only `checkout_url` to complete payment, then poll `GET https://xquik.com/api/v1/guest-wallets/status` with `Authorization: Bearer $XQUIK_GUEST_KEY` until `usable` is `true`.
Guest Wallets exclude writes, monitors, webhooks, extractions, draws, and account management.

### Direct MPP HTTP 402 reads

For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
Direct MPP HTTP 402 covers only the 21 fixed-price `x-payment-info` GET routes in Xquik's OpenAPI spec.

| Group | Direct MPP `GET` routes (21 total) | Price per call |
| --- | --- | --- |
| Tweets (3) | `/api/v1/x/tweets/{id}`, `/api/v1/x/tweets/{id}/embed`, `/api/v1/x/tweets/{id}/translation` | USD 0.00015 |
| Articles (1) | `/api/v1/x/articles/{tweetId}` | USD 0.00075 |
| Profiles, follow checks, and trends (4) | `/api/v1/x/users/{id}`, `/api/v1/x/followers/check`, `/api/v1/x/trends`, `/api/v1/trends` | USD 0.00015 |
| Communities, lists, broadcasts, and Spaces (6) | `/api/v1/x/communities/{id}/info`, `/api/v1/x/communities/{id}/analytics`, `/api/v1/x/lists/{id}`, `/api/v1/x/broadcasts/{id}`, `/api/v1/x/spaces/{id}`, `/api/v1/x/spaces/{id}/replay` | USD 0.00015 |
| Sports (7) | 7 routes under `/api/v1/x/sports/{league}/games` | USD 0.00015 |

Direct MPP does not cover tweet search, user search, or timelines.
Use a prepaid Guest Wallet or an Xquik API key for search and timeline reads.

## X (Twitter) API rate limits

- Standard X (Twitter) API read rate limits allow 500 GET, HEAD, and OPTIONS requests per second per account across all API keys.
- Wait for `Retry-After` or `error.retry_after` after HTTP `429` responses.
- See the [X (Twitter) rate limits guide](https://docs.xquik.com/guides/rate-limits) for read limits and `Retry-After` handling.

## Data & privacy

- This repository runs no local code. It has no hooks, scripts or bundled servers.
- Optional `npx` commands such as `add-mcp` and `mcp-remote` run locally in Node.js and connect to `https://xquik.com/mcp`.
- Your client sends tool inputs to `xquik.com`.
- `docs` queries reach a hosted documentation search service.
- `search`, `execute` and `executeWrite` run your agent's JavaScript on Xquik's servers.
- Tweets, posts & DMs you approve reach X (Twitter).
- Webhook events go to the URLs you set.
- Your client runs OAuth 2.1 and stores the token.
- The Skill makes your agent ask before metered bulk jobs, persistent resources & writes.
- The [privacy policy](https://xquik.com/en/privacy) and [terms](https://xquik.com/en/terms) cover what Xquik stores.

## Questions

### Does X have its own MCP server?

Yes. X hosts an official MCP server at `https://api.x.com/mcp` documented on [docs.x.com/tools/mcp](https://docs.x.com/tools/mcp), which requires an X developer account, developer app, and OAuth setup.
Xquik hosts `https://xquik.com/mcp` over Streamable HTTP with OAuth 2.1 or 1 Xquik API key at USD 0.00015 per result on PAYG, down to USD 0.00012 on Business.

### Do I need an X (Twitter) developer account?

No. Public reads need only an Xquik API key or OAuth 2.1 sign-in.
Posting and other writes need a connected X account.

### What does a call cost?

Discovery tools (`docs`, `search`, and `whoami`) and empty, filtered, or failed reads cost 0 credits.
Public tweet, profile, and follower reads cost 1 credit each at USD 0.00015 on PAYG with a USD 10 minimum top-up, down to USD 0.00012 on Business, with no free tier on Xquik or marketplaces.
Active account and post monitors cost 40 credits per active monitor-hour, active keyword monitors cost 60 credits per active monitor-hour, X Articles cost 5 credits, and AI post analysis costs 2 credits per post.

### Can this Twitter MCP server post tweets and send DMs?

Yes. After you connect an X account in the Xquik dashboard and approve the action, agents can create posts or replies (30 credits text-only, plus 2 credits per started MB of media) and run likes, reposts, follows, bookmarks, or DMs (10 credits each). A write can require up to 2 fresh X sign-ins at 10 credits each. Xquik refunds a failed sign-in, while a completed sign-in stays charged in `billing.signInCredits` even if X refuses the write.
On `https://xquik.com/mcp?app=claude`, writes use `executeWrite` while `execute` stays read-only.

### Which AI clients work with this X (Twitter) MCP server?

Claude Code, Claude Desktop, Cursor, Windsurf, VS Code, Codex, ChatGPT, Gemini CLI, and Cline connect over Streamable HTTP.
Stdio-only MCP clients connect through `npx -y mcp-remote https://xquik.com/mcp`.
Any MCP client that supports OAuth 2.1 or an Xquik API key works.

### Is this the official X API?

No. Xquik runs an independent X (Twitter) API alternative, and this X (Twitter) MCP server calls Xquik's REST API rather than the official X API.

## More Xquik tools

- [X (Twitter) scraper API and MCP server](https://github.com/Xquik-dev/x-twitter-scraper)
- SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp), and [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php)
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli), [X API migration skill](https://github.com/Xquik-dev/x-api), [Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search), [OpenClaw plugin](https://github.com/Xquik-dev/tweetclaw), and [Hermes Agent plugin](https://github.com/Xquik-dev/hermes-tweet)
- Integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik), [VS Code](https://github.com/Xquik-dev/xquik-vscode), and [Raycast](https://github.com/Xquik-dev/xquik-raycast)
- [Xquik docs source](https://github.com/Xquik-dev/xquik-docs), [Xquik home](https://xquik.com), [API overview](https://docs.xquik.com/api-reference/overview), [docs](https://docs.xquik.com), [xquik.com/llms.txt](https://xquik.com/llms.txt), and [docs.xquik.com/llms.txt](https://docs.xquik.com/llms.txt)

## Create a support ticket

After user approval, agents can open an Xquik Support ticket through MCP (`search` plus `execute` or `executeWrite` when available) or through REST with a full-access Xquik API key.

1. Send `POST /api/v1/support/tickets` with `subject` of 1 to 500 characters and `body` of 1 to 10,000 characters. Reuse an optional random UUID `Idempotency-Key` only on identical retries (MCP sets it automatically).
2. Save `publicId`, or `public_id` in MCP, as `{id}` and poll `GET /api/v1/support/tickets/{id}`.
3. Send follow-ups to `POST /api/v1/support/tickets/{id}/messages` with a `body` field.

Include your goal, expected result, steps, endpoint or tool, sanitized inputs, `x-request-id`, run ID, HTTP status, and error body, with all credentials removed.

## Help

- Email [support@xquik.com](mailto:support@xquik.com).
- Read the [MCP docs](https://docs.xquik.com/mcp/overview), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt).

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
