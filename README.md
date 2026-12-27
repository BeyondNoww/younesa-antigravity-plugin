# Younesa — US Stocks & SEC EDGAR

Research NYSE- and Nasdaq-listed US companies directly inside Antigravity using sourced SEC EDGAR filings, XBRL financial statements, point-in-time restatements, ownership disclosures, and macroeconomic data.

## What You Get (25 Read-Only Tools)

- **SEC EDGAR filings & narrative sections:** List 10-K, 10-Q, 8-K, S-1, 20-F, earnings releases, and IPO filings, and read full filing sections (such as Item 1 business overview, Item 1A risk factors, and Item 7 MD&A).
- **Financial statements & XBRL:** Standardized and as-printed XBRL income statements, balance sheets, and cash flow statements, raw reported XBRL facts, segment revenue breakdowns, debt maturities, and point-in-time restatements distinguishing original as-filed values from later restated figures.
- **Ratios, valuation & market data:** Mechanical financial ratios, valuation multiples and history (P/E, EV/EBITDA, market cap), historical stock prices, price returns, corporate actions (dividends and splits), and a built-in stock screener.
- **Ownership & insider filings:** Form 4 insider trades, Form 144 planned insider sales, Form 13F institutional holdings, N-PORT fund holdings, and Schedule 13D/13G large shareholders.
- **Macro & alternative data:** US FRED macroeconomic series (CPI, inflation, Fed Funds, interest rates) and GPU rental prices.

## Authentication

Younesa connects over **Streamable HTTP** (`https://mcp.younesa.com/mcp`) using browser-based **OAuth** (WorkOS AuthKit, shared with DalalOS). Sign in with your Younesa account when prompted—no manual API keys or local configuration are required.

## Data Caveats & Boundaries

- **Direct SEC provenance:** Every financial figure cites its SEC filing accession number, filing date, and direct `sec.gov` link when available, distinguishing original as-filed values from subsequent restatements.
- **Read-only research data:** All 25 tools are read-only and return raw disclosed facts and mechanically computed ratios. Missing figures or sections are stated explicitly rather than invented.
- **No advice or execution:** Younesa does not place trades, connect to brokerages, provide investment advice, or issue buy/sell/hold ratings or target prices.

## Example Prompts

- Show Apple (AAPL) latest 10-K income statement, balance sheet, and cash flow with SEC accession numbers
- Screen US stocks on NYSE and Nasdaq by financial ratios and pull P/E and EV/EBITDA valuation history for the top matches
- Summarize recent Form 4 insider trading and Form 13F institutional holdings for Nvidia (NVDA) with sec.gov links

## Links

- Website: https://younesa.com
- Privacy Policy: https://younesa.com/privacy/
- Terms of Service: https://younesa.com/terms/
- Support: hello@younesa.com
