# Uber Eats MCP

A personal [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) integration for exploring conversational food ordering in Claude Code and Cursor.

Ask an assistant to find restaurants, compare menu options, prepare a cart and show the checkout summary. The assistant's instructions call for your explicit confirmation before placing an order or changing your delivery address.

**Unofficial project.** This is not an Uber product or an official Uber API integration, and is not affiliated with or endorsed by Uber Technologies, Inc.

## Features

- **Restaurant and menu search:** browse nearby stores, prices, item details and customization options.
- **Cart and checkout:** add or remove items, review totals, delivery details, payment methods, tips and available savings.
- **Order management:** view active and past orders and prepare a repeat order.
- **Personalization:** save food preferences and favorites, build a taste profile and request recommendations.

The server runs locally over **stdio** and exposes tools to an MCP-compatible assistant. It is not an editor extension.

## How it works

The implementation combines Python, FastMCP, HTTP requests and Playwright. You sign in through a local Chromium window; the server saves session credentials locally and reuses that session for website requests. Playwright also supports address selection and an ordering fallback.

The HTTP integration uses **undocumented endpoints used by the Uber Eats website**, rather than a supported public API. Compatibility depends on the website and can change without notice. Tool definitions and assistant workflow instructions live in [`src/uber_eats_mcp/server.py`](src/uber_eats_mcp/server.py).

## Quick start

Requires **Python 3.12+**, [uv](https://docs.astral.sh/uv/getting-started/installation/) and Chromium for Playwright.

```bash
git clone https://github.com/matiasconcha11/uber_eats_mcp.git
cd uber_eats_mcp
uv sync
uv run playwright install chromium
```

Add the following entry to your client's existing `mcpServers` configuration, replacing the path with the absolute path to your clone:

```json
{
  "mcpServers": {
    "uber-eats": {
      "command": "uv",
      "args": ["run", "--directory", "/absolute/path/to/uber_eats_mcp", "uber-eats-mcp"]
    }
  }
}
```

- **Claude Code:** use the project's `.mcp.json`, or your configured user-level MCP settings.
- **Cursor:** use MCP settings or a project-local `.cursor/mcp.json`.

Merge the entry into your existing configuration, then reconnect the MCP server. Ensure `uv` is available on your client's `PATH`.

To launch the server directly from the repository:

```bash
uv run uber-eats-mcp
```

## Example workflow

1. Sign in with `uber_eats_login`.
2. Review your address with `uber_eats_get_address` and, optionally, preferences with `uber_eats_get_preferences`.
3. Find restaurants with `uber_eats_search` or `uber_eats_nearby_restaurants`.
4. Read a menu with `uber_eats_restaurant_menu` and check item customizations before adding them.
5. Build the cart with `uber_eats_add_to_cart`, supplying the restaurant URL.
6. Review `uber_eats_view_cart` and `uber_eats_checkout_preview`, including the total, delivery address and payment method.
7. After your explicit confirmation, the assistant calls `uber_eats_place_order`.
8. Check progress with `uber_eats_track_active_orders`.

The confirmation step is part of the assistant's instructions; review your client's behavior and the checkout details before ordering.

## Local session and diagnostics

The integration stores these files in your home directory:

| File | Purpose |
|------|---------|
| `~/.ubereats-session.json` | Browser session state, including cookies. |
| `~/.ubereats-config.json` | Session configuration and authentication values. |
| `~/.ubereats-preferences.json` | Saved food preferences and personalization history. |
| `~/.ubereats-mcp-login-trace.jsonl` | Login diagnostics. |
| `~/.ubereats-mcp-api-log.jsonl` | HTTP call diagnostics: endpoint, URL and status. |

Treat session/configuration files as credentials. Do not commit or share them. Review diagnostic files before sharing them, since URLs and other metadata can contain account-related information.

If a session expires, sign in again. If login is interrupted, session/configuration backups may remain as `*.prelogin.bak`; a successful retry restores them automatically.

Only run one interactive browser flow at a time. Concurrent login or address-selection flows can close each other's browser session.

### Configuration

| Variable | Purpose |
|----------|---------|
| `UBEREATS_WEB_LOCALE` | Website country/language path; defaults to `cl-en`. Examples: `us-en`, `mx-en`, or an empty value for the root website. |
| `UBEREATS_BROWSER_VIEWPORT` | Optional headed browser viewport, such as `1100x800`. |
| `UBEREATS_LOGIN_TRACE` | Set to `0` to disable login diagnostics. |
| `UBEREATS_LOG_API_CALLS` | Set to `0` to disable HTTP call diagnostics. |
| `UBEREATS_API_CALL_LOG` | Override the HTTP diagnostic file path. |

## Project status and use

This is an experimental integration, provided as-is. Use your own account, review the applicable service terms and verify the order details before confirming a purchase. Avoid bulk requests or other activity that places unnecessary load on the service.

Uber Eats and associated trademarks belong to Uber Technologies, Inc.
