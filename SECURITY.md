# Security

## Reporting a vulnerability

Do not open a public issue for a security problem. Email support@kurokit.com with:

- a short description
- steps to reproduce
- the affected URL or client
- any relevant logs, with tokens and personal data removed

We will reply as soon as possible.

## Tokens and secrets

KuroKit MCP uses a Bearer token. Treat it like a password.

- Never commit a real token to this repository.
- Never paste a token into an AI chat.
- Create and revoke tokens at https://kurokit.com/dashboard/mcp.
- Use the placeholder `PASTE_TOKEN_FROM_DASHBOARD_MCP` in examples.

## Data flow and credentials

- Web-page (`css_scrape`) checks run in the user's browser through the extension using the browser's existing session. Passwords and site session cookies stay in the browser and are not sent to KuroKit; the extension sends the watched region's HTML/text plus check metadata (source URL, hashes, signature, diagnostics, device metadata) to KuroKit.
- Page checks require the browser running, the extension Connected, and the site Allowed. A closed/asleep browser or revoked permission pauses page checks; KuroKit does not silently switch a webpage source to server-side fetching. After reopening with the extension Connected and the site Allowed, the next successful check compares the current page with the last stored baseline and reports the net change since then; intermediate changes while paused are not reconstructed. RSS, official API, and `user_api` sources are server-fetched and unaffected.
- RSS, official API, and custom JSON (`user_api`) sources are fetched by the KuroKit server. `user_api` request credentials are stored server-side in `watched_source_api_keys` (service-role-only, no authenticated RLS/PostgREST access; at-rest column encryption is not applied).
- AI semantic/topic filtering, keyword synonym AI (when literal matching misses), manual watchlist briefs, and scheduled watchlist digest briefs send the relevant changed text/diff and criteria to KuroKit's configured AI provider. Numeric checks and keyword checks without synonym AI do not call an LLM.
- KuroKit stores events, diffs, hashes, sanitized baselines/state summaries, source configuration (including the pick-time textAnchor), and metadata; it does not store full-page HTML archives or screenshot images. Change history is event-based and `getHistoricalDiff` returns up to about 180 days for a monitor; there is no row for every unchanged check and no per-event AI summary or 0-100 importance score.
- MCP tokens may be full access (`mcp`/`mcp:write`) or read-only (`mcp:read`). Read-only tokens are account-wide: they block write tools account-wide with structured code `read_only_token` and cannot be restricted to one watchlist or notification group; legacy tokens without a scope claim remain full access. MCP tokens are bearer credentials and must be treated like passwords.

## Payments

Approve payments only on KuroKit or Stripe pages. Do not send card numbers in an AI chat.
