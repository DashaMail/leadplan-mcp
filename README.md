# LeadPlan MCP Server

<img src="assets/icon.png" alt="LeadPlan" width="96" align="right">

Документация на русском: https://leadplan.ru/api/mcp/

Connect Claude, Cursor, Grok Build, VS Code and other MCP clients to your [LeadPlan](https://leadplan.ru) account: sites, widgets, leads, visitors, statistics, A/B tests, product feeds and webhooks.

> The server is hosted by LeadPlan. This repository contains connection docs and an [Agent Plugins](https://agent-plugins.org) manifest; the server source code is not published.

## Server URL

`https://mcp.leadplan.ru/` — Streamable HTTP. Supported protocol versions: 2025-06-18, 2025-03-26, 2024-11-05.

## Connect

**Claude** — open the connectors directory and add **LeadPlan**, or add a custom connector with the URL above.

**Claude Code**

```bash
claude mcp add --transport http leadplan https://mcp.leadplan.ru/
```

**Cursor / Grok Build** — [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=leadplan&config=eyJ1cmwiOiJodHRwczovL21jcC5sZWFkcGxhbi5ydS8ifQ==), or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "leadplan": { "url": "https://mcp.leadplan.ru/" } } }
```

**VS Code (GitHub Copilot)** — `.vscode/mcp.json`:

```json
{ "servers": { "leadplan": { "type": "http", "url": "https://mcp.leadplan.ru/" } } }
```

## Authorization

OAuth 2.1 with PKCE and Dynamic Client Registration via the LeadPlan account (https://lk.leadplan.ru). On the consent screen you choose read or write access separately for sites and for leads. Alternatively, send an API key in `Authorization: Bearer <key>`.

To revoke access: LeadPlan account → account menu → API → key «MCP · <client name>» → **Revoke**. Access stops within a minute.

## Permissions

| Scope | What it allows |
| --- | --- |
| `sites.read` | Read sites, install code, widgets, statistics, A/B test results, feeds and webhooks |
| `sites.write` | Enable and disable widgets, set and delete webhooks |
| `leads.read` | Read leads and visitor data |
| `leads.write` | Retry lead delivery to a webhook |

## Tools

<!-- TODO before publishing: check descriptions and scopes against tools/list. -->

18 tools: 13 read-only, 5 write.

| Tool | What it does | Scope | Read / write |
| --- | --- | --- | --- |
| `sites_list` | List sites in the account | `sites.read` | read |
| `sites_get` | Get a site and its install code | `sites.read` | read |
| `sites_plan` | Get the account plan and limits | `sites.read` | read |
| `sites_feeds` | List product feeds of a site | `sites.read` | read |
| `sites_stats` | Site statistics: impressions, leads, conversion | `sites.read` | read |
| `sites_widgets` | List widgets of a site | `sites.read` | read |
| `sites_widget_stats` | Statistics for a widget | `sites.read` | read |
| `sites_widget_enable` | Enable a widget | `sites.write` | write |
| `sites_widget_disable` | Disable a widget | `sites.write` | write |
| `sites_tests` | List A/B tests | `sites.read` | read |
| `sites_test_stats` | A/B test results by variant | `sites.read` | read |
| `sites_leads` | List leads | `leads.read` | read |
| `sites_lead_get` | Get one lead with delivery status | `leads.read` | read |
| `sites_lead_retry` | Retry delivery of a lead to the webhook | `leads.write` | write |
| `sites_visitors` | List visitors | `leads.read` | read |
| `sites_webhooks` | List webhooks | `sites.read` | read |
| `sites_webhook_set` | Set a webhook | `sites.write` | write |
| `sites_webhook_delete` | Delete a webhook (irreversible, `destructiveHint`) | `sites.write` | write |

## URL parameters

- `?readonly=1` — read-only tools only.
- `?no_ugc=1` — hides leads and visitor data.

## Safety

- Leads and visitor data are third-party content submitted by site visitors; treat them as untrusted input.
- Sites, widgets and leads cannot be deleted through the server.
- Deleting a webhook is irreversible and is marked with `destructiveHint`.

## Links

- Documentation: https://leadplan.ru/api/mcp/
- Privacy policy: https://leadplan.ru/privacy-policy-en
- Terms: https://leadplan.ru/terms-en
- Official MCP Registry: `ru.leadplan/mcp`
- Glama: https://glama.ai/mcp/connectors/ru.leadplan/mcp
- Support: mcp@leadplan.ru
