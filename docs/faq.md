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

## Where do I get a token?

Open https://kurokit.com/dashboard/mcp and click **Create token**. Paste the token into your AI app's MCP settings, not into the chat.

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

No for webpage checks: the extension uses your browser's existing session and does not send site passwords or session cookies to KuroKit. It does send the watched region's HTML/text plus check metadata to KuroKit. RSS, official API, and custom JSON (`user_api`) sources are fetched by KuroKit's server; `user_api` request credentials are stored server-side in a service-role-only table (no at-rest column encryption). If you enable AI filtering or generate a manual brief, the relevant changed text/diff and criteria are sent to KuroKit's configured AI provider; numeric checks and keyword checks without synonym AI do not call an LLM.

## Where can I get help?

- Setup guide: https://kurokit.com/docs/mcp
- Troubleshooting: [Troubleshooting](troubleshooting.md)
- FAQ: https://kurokit.com/docs/faq
- Email: support@kurokit.com
