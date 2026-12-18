# FAQ

## What is KuroKit?

KuroKit watches a web page, RSS feed, or official API and tells your AI assistant when something matching your rule changes. You can also get email or Telegram notifications from the dashboard.

## Do I need to write code?

No. Describe what you want to watch in plain language. The assistant can create the monitor, or you can use the dashboard.

## Do I need to download the MCP server?

No. KuroKit hosts it at `https://mcp.kurokit.com/mcp`.

## Which AI apps can connect?

Claude, Cursor, ChatGPT/Codex, Grok/Grok Bot, and Meta Muse can use the direct MCP setup (Meta Muse by telling it in chat to connect this mcp server: https://mcp.kurokit.com/mcp). OpenAI dots uses plugins and KuroKit is not published there yet. See the [client support matrix](client-support.md).

## Do I need the browser extension?

Only for webpage watches. RSS and official-API watches do not need it.

The extension is what opens web pages for KuroKit. It also lets KuroKit use the browser session where you are already signed in.

## Does the free plan expire?

No. Free plan limits are live; check https://kurokit.com/pricing or call listPlans/getAccount.

## Can I watch pages that require a login?

Yes, if the browser extension (Chrome or Edge) is installed, the site is allowed, and you are already signed in. KuroKit uses your browser session; your AI app does not receive your password or cookies.

## Can I watch JavaScript-heavy pages?

Yes, when the page is open in your browser. Keep the browser running.

## Where do I get a token, and can it be read-only?

Open https://kurokit.com/dashboard/mcp and click **Create token**, or **Create read-only token**. A read-only token (scope `mcp:read`) can call read tools such as `listMonitors`, `getEvents`, `getMonitorLogs`, and `testMonitorConfig`, but cannot create, edit, check now, triage, batch, schedule, or delete. Paste the token into your AI app's MCP settings, not into the chat. Legacy tokens without a scope claim remain full access.

## Is MCP unique to KuroKit?

No. Visualping, Distill.io, ChangeTower, PageCrawl.io, Wachete, and changedetection.io also publicly document MCP or AI/API integrations; check each vendor's current plan and scope. KuroKit focuses on creating and managing custom change monitors and pulling structured events, not MCP exclusivity.

## Does MCP include prompts and resources?

Yes. The server exposes static read-only prompts (company_watchlist, sec_filings, industry_announcements, watchlist_digest_schedule, on_demand_watchlist_summary, monitor_health_triage, rank_list_position, color_state_watch) and resources (kurokit://docs/overview, kurokit://docs/quickstart, kurokit://docs/agent-playbook, kurokit://docs/tool-reference, kurokit://docs/security) through standard MCP prompts/resources methods. They provide workflow and safety guidance only, contain no account data, and never mutate monitors or settings.

## Why does `https://kurokit.com/oauth/authorize` not work by itself?

That page needs a `?client_id=` value added by the MCP app. If you open it manually, it cannot connect. Use the app's connector store or add a custom remote server instead.

## Can I send changes to n8n, Make, or Zapier?

Yes. Edit the monitor, check **Webhook**, and paste your workflow's public HTTPS URL. Save the monitor, then copy the signing secret into your workflow. KuroKit POSTs signed JSON and retries failed deliveries. See [Webhooks and workflow automation](webhooks.md).

MCP `getEvents` is pull-only and needs no channel selection.

## Where can I see my monitors?

Open https://kurokit.com/dashboard. You can also ask your assistant to call `listMonitors`.

## What happens if a page changes its layout?

KuroKit may try to relocate a uniquely matched watched area after validating your monitor's rule. The same candidate must be seen on two consecutive checks before the new selector is accepted; accepted relocation silently rebuilds the baseline and records an "Auto-repaired" event without sending a content notification. If validation fails or the match is ambiguous, the monitor follows the normal selector-failed flow and asks you to re-select the watched area. `visual://` selectors are not auto-rescued.

## Does KuroKit send my password or cookies to its server?

No for webpage checks: the extension uses your browser's existing session and does not send site passwords or session cookies to KuroKit. It does send the watched region's HTML/text plus check metadata to KuroKit. RSS, official API, and custom JSON sources are fetched by KuroKit's server; custom JSON (`user_api`) is Dashboard-only because request credentials must not pass through chat/MCP, and its request credentials are stored server-side in a service-role-only table (no at-rest column encryption). If you enable AI filtering, synonym AI, generate a manual brief, or receive a scheduled watchlist digest brief, the relevant changed text/diff and criteria are sent to KuroKit's configured AI provider; numeric checks and keyword checks without synonym AI do not call an LLM.

## Can the assistant check a monitor now or read monitor logs?

Yes. `checkNow` triggers the same immediate-check path as the Dashboard Check now button (webpage checks queue for the extension; server sources fetch immediately). `getMonitorLogs` returns monitor health, period usage, recent logs, and counts; KuroKit does not store a row for every unchanged check. `triageEvents` marks events seen, flagged, or hidden, and hidden events are excluded from default event pulls unless `includeHidden=true`.

## Can I schedule a watchlist report?

Yes, opt-in. `scheduleWatchlistDigest` configures a daily or weekly UTC email and/or Telegram digest for one watchlist. Cron generates a brief from events since the last sent digest (or last review / 7 days) and stores history returned by `listWatchlistDigests`. It is a watchlist report, not a per-event topic alert or notification group, and it does not deliver via webhook. The Dashboard manual brief is separate.

## Can I use color monitors or custom JSON through MCP?

Color/state mode is available through MCP for webpage (`css_scrape`) monitors with a selector and `pickMode: "color"` or a `visual://` box; the Dashboard color picker is easiest for `visual://` coordinates. Custom JSON (`user_api`) configuration is Dashboard-only because request credentials must not pass through chat or an MCP client, and CSV export is Dashboard-only (agents should format `getEvents`/`getHistoricalDiff` data themselves).

## Where can I get help?

- Setup guide: https://kurokit.com/docs/mcp
- Troubleshooting: [Troubleshooting](troubleshooting.md)
- FAQ: https://kurokit.com/docs/faq
- Email: support@kurokit.com
