# ZeroTerm — Zero-JS Financial Data Terminal & Remote MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-zeroterm-fd1e9b20/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-zeroterm-fd1e9b20)

Canonical site: [https://www.zeroterm.com](https://www.zeroterm.com)

ZeroTerm is an independent, **zero-JavaScript** (`0 KB` client JS, `Content-Security-Policy: script-src 'none'`), zero-runtime-dependency financial data terminal and **24-tool Remote MCP server** running on Cloudflare Workers. Public pages serve deterministic edge-computed analytics from precomputed R2 snapshots (`<= 2` R2 reads/request, zero hot-path D1 queries), paired with a stateless 4-provider Bring-Your-Own-Key (BYOK) live equities & options plane (`/live/*`).

## Machine-Readable Endpoints & Discovery
- **Remote MCP Endpoint:** `POST https://www.zeroterm.com/mcp` (Protocol `2025-03-26`, `v2.0.0`, Streamable HTTP + JSON-RPC 2.0 `initialize`, `ping`, `tools/list`, `tools/call`)
- **MCP Server Card:** `https://www.zeroterm.com/.well-known/mcp/server-card.json`
- **Instant Search API:** `https://www.zeroterm.com/.well-known/search?q={query}`
- **OpenAPI 3.1 Spec:** `https://www.zeroterm.com/openapi.json`
- **Agent Skill:** `https://www.zeroterm.com/skill.md` (byte-synced with [`skills/zeroterm/SKILL.md`](./skills/zeroterm/SKILL.md))
- **LLM Reference:** `https://www.zeroterm.com/llms.txt` (`https://www.zeroterm.com/llms-full.txt`)
- **Sharded Sitemaps:** `https://www.zeroterm.com/sitemap.xml` (`/sitemaps/{core,anchors,archive,etfs-markets,tickers}.xml`)

## Data Architecture & Provenance
ZeroTerm strictly separates public precomputed snapshots from private user BYOK live sessions:
- **Official Government & Macro Feeds:** SEC EDGAR (`data.sec.gov` — XBRL Company Facts, Form 8-K material catalysts, Form 4 open-market insider trades, Form N-PORT ETF holdings), US Treasury (`home.treasury.gov` — 27-year Daily Par Yield Curves 1M–30Y), and Federal Reserve FRED API v1 (`fred.stlouisfed.org` — VIX, Fed Funds, HY OAS).
- **Twelve Data Venture Market Plane:** Split-adjusted EOD & intraday OHLCV equity bars, 30 global stock indices, 18 commodities, 24 sovereign 10Y bonds, 65 crypto pairs, 66 forex pairs, 5-feed cross-asset movers, IPO calendar, dividends, and stock splits (`api.twelvedata.com`). [Data provided by Twelve Data](https://twelvedata.com).
- **Honest Fallback Labeling:** Any unauthenticated showcase without bound commercial EOD bars is explicitly labeled `DEMO TAPE` or `MODEL` and never implies live exchange prints.
- **Stateless 4-Provider BYOK Live Plane (`/live/*`):** Connect user-owned credentials for **Massive**, **Alpaca** (with automatic 403 SIP-to-IEX fallback), **Finnhub**, or **Tradier**. Browser sessions encrypt keys with WebCrypto **AES-256-GCM** (random 96-bit IV, AAD `zeroterm:byok:v1`) into an `HttpOnly; Secure; SameSite=Strict; Path=/live` cookie (`zt_byok`) with zero D1, R2, KV, or log persistence.

## Live Studios & Public Surfaces (37 Studios + `.md` Mirrors)
Every public studio, ticker subtab, historical checkpoint, and trust page exposes a 1:1 YAML-frontmatter Markdown mirror (`text/markdown; charset=utf-8`, weak `ETag`/`304`, `<link rel="alternate" type="text/markdown">`):

- **Equities, Quant & Screening:** `/` (`Screener Terminal`), `/screener` (`Equities & SEC Screener`), `/factors` (`4-Factor Institutional Quant Studio (Quality · Growth · Low-Vol · Catalyst)`), `/breadth` (`Market Breadth & Sector Internals Studio`), `/cashflow` (`Balance Sheet Fortress & Free Cash Flow Studio`), `/sectors` (`11-Sector GICS SPDR Relative Rotation (RRG) Studio`), `/sector-rotation` (`GICS Sector Rotation, Relative Strength & Macro Cycle Studio`), `/heatmap` (`US Equity Market-Cap Heatmap Studio`), `/portfolio` (`Portfolio X-Ray & Risk-Parity Allocation Studio`), `/etfs` (`US ETF Holdings & Concentration Studio`), `/exposure` (`Reverse ETF Exposure & Co-Ownership Studio`), `/intraday` (`US Real-Time & Intraday Pulse (Marquee Tickers)`), `/exchanges` (`Global 70+ Stock Exchanges & Live Market Clock`)
- **Cross-Asset Global Markets:** `/markets` (`Global Markets Hub (Indices · Commodities · Bonds)`), `/indices` (`Global Stock Market Indices Studio`), `/commodities` (`18 Commodities Spot & Historical Charts Studio`), `/bonds` (`Global Sovereign Bonds & Rates Studio`), `/crypto` (`Crypto Market Terminal (65 Pairs)`), `/forex` (`Forex Market Terminal (66 Global FX Pairs)`), `/movers` (`5-Feed Cross-Asset Market Movers Studio`), `/ipos` (`US & Global IPO Calendar Studio`)
- **SEC Filings, Catalysts & Corporate Actions:** `/sec-8k` (`SEC Form 8-K Material Event Wire`), `/insiders` (`SEC Form 4 Insider Transactions Wire`), `/insider-clusters` (`SEC Form 4 Insider Cluster Buying & Executive Conviction Studio`), `/earnings` (`SEC Form 8-K Earnings Radar & PEAD Drift Studio`), `/catalysts` (`Macro & SEC Catalyst Radar Studio`), `/dividends` (`US Dividend Calendar & Payout Archive`), `/dividend-safety` (`Dividend Safety, FCF Payout Coverage & Yield-Trap Studio`), `/splits` (`US Stock Splits Archive & Post-Split Bridge`)
- **Macro, Rates, Calculators & Research:** `/macro` (`US Treasury & FRED Macro Desk`), `/yield-curve` (`US Treasury Par Yield Curve Studio`), `/volatility` (`Volatility Regime & Tail-Risk Monitor (VIX · HY OAS · Real RV20)`), `/correlations` (`Cross-Asset Macro & Commodity Correlations Studio`), `/calculators` (`Quantitative Options & Sizing Calculators`), `/research` (`Empirical SEC/Macro Research Studies`), `/guides` (`Technical & BYOK Practitioner Guides`), `/glossary` (`Quantitative Finance & SEC Glossary`)

Append `.md` to any studio or ticker path (e.g., `/index.md`, `/factors.md`, `/breadth.md`, `/volatility.md`, `/cashflow.md`, `/insider-clusters.md`, `/dividend-safety.md`, `/sector-rotation.md`, `/t/AAPL.md`, `/t/AAPL/drawdowns.md`, `/methodology.md`, `/security.md`) for clean LLM-ready Markdown.

## Tools (24 MCP Tools)
- **20 Free Public Tools (No API Key Needed):** `screen_equities_sec`, `get_company_profile_sec`, `get_sec_filings_and_8k`, `get_insider_trades_form4`, `get_macro_yield_curve`, `compute_options_greeks_and_em`, `get_etf_holdings_and_exposure`, `get_global_markets_snapshot`, `get_market_outcome_bridges`, `get_macro_correlations`, `get_sector_rotation`, `analyze_portfolio_xray`, `get_stock_etf_exposure`, `get_factor_leaders`, `get_market_breadth`, `get_volatility_regime`, `get_cashflow_fortresses`, `get_insider_cluster_buys`, `get_dividend_safety`, `get_sector_rotation_studio`.
- **4 Stateless BYOK Header-Passthrough Tools:** `get_live_quote_snapshot`, `get_live_options_chain`, `screen_live_movers_byok`, `get_live_bars_and_volatility` (via `X-ZeroTerm-Provider` & `X-ZeroTerm-Api-Key` headers, plus optional `X-ZeroTerm-Api-Secret` for Alpaca, `X-ZeroTerm-Sandbox: true` for Tradier, or `X-ZeroTerm-Feed` (`iex` | `sip`) for Alpaca; zero storage).

## Repository Manifests
- [`server.json`](./server.json) — Official MCP Registry manifest (`2025-12-11` schema, `com.zeroterm/zeroterm` `v2.0.0`)
- [`glama.json`](./glama.json) — Glama MCP directory manifest
- [`skills/zeroterm/SKILL.md`](./skills/zeroterm/SKILL.md) — Agent Skill specification (`24 MCP Tools`, byte-synced with `/skill.md`)
- [`LICENSE`](./LICENSE) — MIT License

## Disclaimer
ZeroTerm.com is an independent, zero-JavaScript financial data interface and Bring-Your-Own-Key (BYOK) market screener terminal. Public pages display official government filings and macroeconomic releases (SEC EDGAR, US Treasury, and Federal Reserve) alongside clearly labeled illustrative demo market fixtures; live equities and options data are fetched exclusively via the user's own third-party API credentials (Massive, Alpaca, Finnhub, or Tradier) without redistribution. All analytics, Greeks, volatility metrics, and screener outputs are provided for informational and research purposes only and do not constitute investment, trading, tax, or legal advice.

[Data provided by Twelve Data](https://twelvedata.com).

## License
MIT
