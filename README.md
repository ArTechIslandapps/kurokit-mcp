# KuroKit MCP

KuroKit watches web pages, RSS feeds, and official APIs. It tells your AI assistant when something changes.

This repository is the setup guide and example hub for the hosted KuroKit MCP server. You do not need to download or run a server.

- Official setup guide: https://kurokit.com/docs/mcp
- Dashboard: https://kurokit.com
- Pricing: https://kurokit.com/pricing
- Chrome extension: https://chromewebstore.google.com/detail/kurokit-webpage-change-mo/fndfgkdjhbaoiadepfhgmhbgfjgfpiao
- Edge extension: https://microsoftedge.microsoft.com/addons/detail/kurokit-webpage-change-/oiohkchggekefhcdamceinpmabpfiifk
- MCP endpoint: https://mcp.kurokit.com/mcp

## Quick start

1. Create a free KuroKit account and stay signed in.
2. For webpage watches, install the browser extension (Chrome or Edge). RSS and official-API watches do not need it.
3. Add KuroKit to your AI app. If KuroKit is in the app's connector store, use that listing and sign in. Otherwise add it as a custom remote MCP server.
4. Ask your assistant to list your monitors. If it can, the connection works.
5. Create a watch for your own page, feed, or API.

The full walkthrough, including the Wikipedia test, is at https://kurokit.com/docs/mcp.

## Connect your AI app

Use the store listing first:

1. Open your AI app's connector or MCP marketplace.
2. Search for KuroKit.
3. Add it and finish the sign-in.

If KuroKit is not listed, add a custom remote MCP server:

- URL: `https://mcp.kurokit.com/mcp`
- Authentication: `Authorization: Bearer <your KuroKit token>`

Create the token at https://kurokit.com/dashboard/mcp. Paste it into the app's MCP settings, not into the chat. You can create a full-access token or a read-only token (scope `mcp:read`), which is account-wide (not scoped to one watchlist or notification group) and can call read tools such as `listMonitors`, `getEvents`, `getMonitorLogs`, and `testMonitorConfig` but cannot create, edit, check now, triage, batch, schedule, or delete. OAuth clients may request `scope=mcp:read`. Legacy tokens without a scope claim remain full access.  MCP is not unique to KuroKit: several change monitors also offer MCP or AI/API integrations; compare the monitor model, source support, and structured event output. Static read-only MCP prompts and resources are also available for workflow guidance.

Most apps need either a token or an OAuth sign-in, not both. If the app opens a sign-in page with `?client_id=` in the address bar, approve it there. Do not open `https://kurokit.com/oauth/authorize` by itself; it only works when the MCP app opens it.

Client-specific notes:

- [Claude](docs/connect-claude.md)
- [Cursor](docs/connect-cursor.md)
- [ChatGPT / Codex](docs/connect-chatgpt.md)
- [Grok / Grok Bot](docs/connect-grok-bot.md)
- [Another MCP client](docs/connect-any-client.md)

Meta Muse connects by telling it in chat to connect this mcp server: https://mcp.kurokit.com/mcp (tested working). OpenAI dots uses plugins and has no documented custom MCP URL; KuroKit is not a published plugin. See the [client support matrix](docs/client-support.md).

## Send changes to a workflow

Use a webhook when n8n, Make, Zapier, or your own service should react immediately. Edit the monitor, check **Webhook**, and paste your workflow's public HTTPS URL. KuroKit POSTs signed JSON and retries failed deliveries. See [Webhooks and workflow automation](docs/webhooks.md).

MCP `getEvents` is pull-only and needs no channel selection.

## What you can watch

- **Web page changes** using the browser extension (Chrome or Edge). This works with public pages and pages where you are already signed in.
- **RSS feeds** without the extension.
- **Official APIs** without the extension.

The free plan does not expire. See https://kurokit.com/pricing for current limits.

### What happens when a page changes layout

KuroKit may try a high-confidence selector rescue: the extension looks for a unique pick-time text anchor or a relaxed fragile selector, validates the candidate against every active monitor's rule, and accepts it only if the same candidate appears on two consecutive checks. Accepted rescue persists the new selector, silently re-seeds the baseline, and records a non-notifying "auto-repaired" event. Rejected or ambiguous candidates follow the normal selector-failed flow and ask you to re-select the watched area. `visual://` selectors are not auto-rescued.

### Data flow and privacy

Page (`css_scrape`) checks run in your browser through the extension using the browser's existing session. Passwords and site session cookies stay in the browser and are not sent to KuroKit; the watched region's HTML/text and check metadata are sent to KuroKit. RSS, official API, and custom JSON sources are fetched by KuroKit's server; custom JSON (`user_api`) is Dashboard-only because request credentials must not pass through chat or MCP, and its credentials are stored server-side in a service-role-only table (no at-rest column encryption). RSS, official API, and `user_api` are server-fetched. Page checks require the browser running, the extension connected, and the site allowed; KuroKit does not silently switch webpage checks to server-side fetching. When the browser reopens with the extension Connected and the site Allowed, the next successful check compares the current page with the last stored baseline and reports the net change since then; intermediate changes while paused are not reconstructed. AI filtering, keyword synonym AI, manual briefs, and scheduled watchlist digest briefs may send the relevant changed text/diff and criteria to KuroKit's configured AI provider. CSV export is Dashboard-only; agents can pull events with `getEvents`/`getHistoricalDiff` and format them. See [SECURITY.md](SECURITY.md) for details.

A Topic is a guided multi-source flow that creates a topic watchlist plus one monitor per source; MCP tools for it include `createTopic`, `getTopicSummary`, `listWatchlists`, and `getEvents({ watchlistId })`. It does not add per-event topic notifications or a webhook digest. A scheduled watchlist digest is a separate opt-in periodic email/Telegram report (`scheduleWatchlistDigest`, history via `listWatchlistDigests`), not a notification group.

## Checks, logs, events, and reports

- `checkNow` triggers the Dashboard Check now path for one live monitor. Webpage checks queue for the browser extension (`queued_for_extension`); RSS, official API, and `user_api` sources fetch immediately when server-side.
- `getMonitorLogs` returns a live monitor's health, nextStep guidance, period usage, recent monitor_logs, and counts. KuroKit does not store a row for every unchanged check.
- `triageEvents` marks events seen/flagged/hidden (up to 100 ids). Hidden events are excluded from default `getEvents`/`getHistoricalDiff` unless `includeHidden=true`.
- `batchMonitorAction` pauses, resumes, soft-deletes (Saved shelf), restores, or updates up to 50 monitors; `batchWatchlistAction` marks up to 50 watchlists reviewed or deletes watchlists (delete requires `confirm:true`; monitors remain live).
- `testMonitorConfig` previews public page selectors without saving; own-login, `live_tab`, and `visual://` targets return `browser_required`. `updateMonitorSource` changes css_scrape URL/selectors/render options, rss feed URL, or official_api config without changing source_type; changing the target starts a fresh baseline. `user_api` stays Dashboard-only.
- Color/state watch mode (`watchMode: "color"`) is available through MCP for css_scrape with a selector and `pickMode: "color"` or a `visual://` box; the Dashboard color picker is easiest for `visual://` coordinates.

## Examples

The [examples](examples/) folder contains fallback custom-server configs:

- [MCP JSON with a token](examples/mcp.json)
- [MCP JSON with OAuth only](examples/mcp-oauth.json)
- [Hermes YAML with a token](examples/hermes.yaml)
- [Hermes YAML with OAuth](examples/hermes-oauth.yaml)

Replace `PASTE_TOKEN_FROM_DASHBOARD_MCP` before saving. Never commit a real token.

## Common problems

**The app has no KuroKit tools, or returns 401.**
Create a new token at https://kurokit.com/dashboard/mcp, paste it into the app's settings, and reload the app.

**The app says "not in the MCP catalog".**
Choose "Add custom" or "manual remote server", then use `https://mcp.kurokit.com/mcp` in lowercase.

**The monitor's Last check stays blank.**
Open the watched page, click the KuroKit extension icon on that tab, and make sure "This site" says Allowed. The browser must stay open. If the browser was closed or the computer slept, checks pause; after reopening with the extension Connected and the site Allowed, the next successful check compares against the last stored baseline and reports the net change, not every intermediate change. RSS and official-API watches keep running server-side.

**The first check shows no events.**
That is normal. The first check saves a snapshot. The second check can find a change.

**n8n, Make, or Zapier receives nothing.**
Check **Webhook** in the monitor, use the workflow's production HTTPS URL, activate the workflow, and return a `2xx` response quickly. See [Webhooks and workflow automation](docs/webhooks.md).

More help: [Troubleshooting](docs/troubleshooting.md) and https://kurokit.com/docs/faq.

## Security

- Do not paste passwords, tokens, or card numbers into an AI chat.
- Create and revoke tokens at https://kurokit.com/dashboard/mcp.
- Approve payments only on KuroKit or Stripe pages.
- See [SECURITY.md](SECURITY.md) for data-flow/credential details and vulnerability reporting.

## Documentation

- [Quick start](docs/quickstart.md)
- [Client support matrix](docs/client-support.md)
- [Connect any MCP client](docs/connect-any-client.md)
- [Webhooks and workflow automation](docs/webhooks.md)
- [Troubleshooting](docs/troubleshooting.md)
- [FAQ](docs/faq.md)
- [Screenshot checklist](assets/README.md)
- [Agent-readable summary](llms.txt)

## License

Documentation and images are licensed under [CC BY 4.0](LICENSE). JSON, YAML, and other code examples are licensed under the [MIT License](LICENSE-CODE).

## About this repository

This is a documentation-only mirror generated from the private KuroKit repository. The MCP server, web app, and extension source code are not published here. Changes made directly in this repository may be overwritten by the next sync.
