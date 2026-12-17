# EvidInvest MCP

**SEC filings and financial data for AI agents. Free to start, from $10, no subscription.**
SEC filings & earnings-transcript search, company financials, DCF/WACC/CAGR
valuation, 13F holdings, portfolio optimization, and SEC 10-K supply-chain intelligence.

Public docs, connection info, prompt skills, and sample apps for the **EvidInvest MCP** ecosystem.

This repo is intentionally **public**.
It is for:
- connection/setup guidance for different MCP clients
- reusable skill/prompt files
- examples you can paste into AI tools
- public sample apps built on top of EvidInvest MCP

> The actual MCP server logic and infra live in EvidInvest's **private infra repo**. This public repo is for usage, docs, and samples.

## Repo layout

- `skills/` — reusable workflow guides / prompt skills
- `examples/` — short copy-paste prompt examples
- `samples/` — runnable sample apps
- `claude-plugin.json` — example MCP config artifact for supported desktop/editor workflows

## Hosted MCP gateway

Current hosted gateway:
- **Endpoint:** `https://mcp.evidinvest.com/mcp`
- **Transport:** `streamable-http`
- **Auth:** OAuth sign-in (Claude, ChatGPT and other clients that support remote connectors), or an API key sent as `Authorization: Bearer evid_sk_...`

Use the full endpoint URL including `/mcp`.

### Claude (claude.ai / desktop)

1. Open Customize → Connectors, click + Add, then Add custom connector.
2. Paste `https://mcp.evidinvest.com/mcp`, leave the sign-in method on OAuth, then Add and Connect.
3. Sign in or create a free EvidInvest account in the window that opens, then approve access.
4. Ask a question, for example: "Use EvidInvest to show Apple's last four quarterly income statements with the filing citations."

### ChatGPT

1. Open Plugins, select the plus button, then Add custom MCP server. (Menus vary by plan; look for the option to add a custom MCP server or connector.)
2. Enter `https://mcp.evidinvest.com/mcp` and choose OAuth.
3. Sign in or create a free EvidInvest account, then approve access.

Full steps: https://evidinvest.com/mcp

### API key (Claude Code, Cursor, scripts)

Get an API key at:
- **https://evidinvest.com/developers**

## Connection notes

Different MCP clients support different config formats and transports.
Use this repo as the source of truth for:
- hosted endpoint
- auth expectations
- skills/examples
- sample apps

The included `claude-plugin.json` is an example configuration artifact, but always verify the current format your client expects.

## What EvidInvest MCP gives you

Tool categories (the server's `tools/list` is the current catalogue):

| Category | Examples |
|----------|---------|
| **Financial Data** | Company profile, income statement, balance sheet, cash flow, growth rates, PE ratios |
| **Market Data** | Current price, historical prices, enterprise value, peers, multiples, dividends |
| **Calculations** | WACC, DCF, margin of safety, comparables, DDM |
| **Valuations** | Company snapshot, fair value range, reverse DCF, stock comparison, CAGR matrix, growth trajectory |
| **Portfolio Analytics** | MPT optimization (Max Sharpe / Min Variance), risk decomposition (VaR, CVaR) |
| **Portfolio Management** | Create/list/delete stock lists, add/remove symbols, watchlist toggle |
| **SEC Intelligence** | Supply chain mapping, risk extraction, chokepoint detection from 10-K/20-F filings |

### Portfolio Management
Manage your stock lists, watchlists, and portfolio lists without the UI:
- `list_user_stock_lists` — list all your lists with symbols and counts
- `create_user_stock_list` — create a stock list, watchlist, or portfolio list
- `add_symbols_to_user_list` / `remove_symbols_from_user_list` — manage symbols
- `get_list_items` — get all symbols in a list
- `get_watchlist_status` — check watchlist status for a set of symbols
- `set_user_list_watched` — toggle watchlist tracking
- `delete_user_stock_list` — delete a non-system list

### SEC Intelligence (new)
Extract structured data from SEC 10-K and 20-F filings — supply chains, risk factors, competitive moats, and more:
- `sec_get_profile` — products, customers, suppliers, strategic priorities, competitive moat
- `sec_get_supply_chain` — supply chain edges with relationship type and filing evidence quotes
- `sec_get_risks` — risk factors and concentration risks from Item 1A
- `sec_find_chokepoints` — identify critical supply chain dependencies and single points of failure
- `sec_search` — search the SEC supply chain database by company, tier, or relationship
- `sec_compare` — side-by-side SEC profile comparison between two companies

## Skills

The `skills/` folder contains reusable prompt/workflow guides:

- [Stock Evaluation](skills/stock-evaluation.md)
- [Portfolio Optimization](skills/portfolio-optimization.md)
- [Portfolio Self-Evaluation](skills/portfolio-self-evaluation.md)
- [Portfolio Tracking](skills/portfolio-tracking.md) — manage lists + optimize together
- [Earnings Research](skills/earnings-research.md)

## Examples

The `examples/` folder contains lighter-weight copy/paste prompts:

- [Portfolio Optimizer](examples/portfolio-optimizer.md)
- [Earnings Research](examples/earnings-research.md)
- [Sector Screener](examples/sector-screener.md)

## Sample apps

### `samples/mag7-dashboard-nextjs`

A public Next.js sample app that compares the Magnificent 7 using live EvidInvest MCP data.

It is meant to show how a developer can:
- connect to the hosted EvidInvest MCP gateway
- use a real MCP API key
- render a useful stock-comparison UI locally
- build demo/social artifacts from a real sample app instead of mock marketing copy

See the sample README for local setup instructions.

## Getting Started

1. In Claude or ChatGPT, add `https://mcp.evidinvest.com/mcp` as a connector and sign in (steps above). No API key needed.
2. For other clients, sign up at **https://evidinvest.com/developers** for an API key and connect to `https://mcp.evidinvest.com/mcp` with `Authorization: Bearer evid_sk_...`, or use the npm proxy package `@evidinvest/mcp-server`.
3. Accounts are free to start; add a credit pack when you need more (see below).

## Pricing

Free to start, credit packs from $10, no subscription. Current packs and your balance are at **https://evidinvest.com/developers**.

If a call is refused because the account has no credits left, the error message links to the same page.

EvidInvest is operated by EBD Sweden AB (Sweden), the seller and merchant of record.

## License

MIT — see [LICENSE](LICENSE)
