---
name: us-sec-equity-research
description: Research US NYSE/Nasdaq stocks and SEC EDGAR filings with Younesa MCP tools—covering XBRL financials, restatements, ratios, valuation history, filing sections, ownership disclosures, screening, and macro context with sec.gov citations.
---

# US SEC Equity Research (Younesa)

Follow this structured, fact-only workflow when researching a US listed company, reading SEC filings, or screening NYSE/Nasdaq equities with Younesa tools.

## 1. Resolve the Issuer

- Call `lookup_company` to confirm the exact ticker, CIK, exchange, and issuer metadata whenever given a company name or ambiguous ticker.

## 2. Financial Statements, Segments & XBRL Facts

- Call `get_financial_statement` for standardized income statement, balance sheet, and cash flow statements, or `get_printed_statement` for the as-printed filing layout.
- Use `get_reported_facts` to inspect raw as-reported XBRL tags across filings and distinguish original as-filed figures from later restatements.
- Call `get_segments` for segment revenue breakdowns and `get_debt_maturities` for debt maturity schedules when relevant.

## 3. Ratios, Valuation & Market Data

- Call `get_financial_ratios` for mechanically computed financial ratios.
- Call `get_valuation` and `get_valuation_history` for current and historical valuation multiples (such as P/E, EV/EBITDA, and market cap).
- Use `get_price_history`, `get_price_returns`, and `get_corporate_actions` for historical prices, returns, dividends, and stock splits.

## 4. SEC Filings & Narrative Sections

- Call `list_filings` to browse recent 10-K, 10-Q, 8-K, S-1, or 20-F filings, `list_earnings_filings` for earnings releases, and `list_ipo_filings` for IPO filings.
- Call `get_filing_section` to read specific filing sections (such as Item 1, Item 1A Risk Factors, or Item 7 MD&A) directly from the filing.

## 5. Insider & Institutional Ownership

- Call `get_insider_trades` (Form 4) and `get_planned_insider_sales` (Form 144) for insider activity.
- Call `get_institutional_holdings` (Form 13F), `get_fund_holdings` (N-PORT), and `get_large_shareholders` (Schedule 13D/13G) for ownership disclosures.

## 6. Screening & Macro Context

- Call `screen_companies` to screen NYSE and Nasdaq equities by mechanical ratios and filing criteria.
- Call `search_economic_series` and `get_economic_data` for US FRED macroeconomic data (CPI, inflation, Fed Funds, interest rates), or `get_gpu_rental_prices` when AI compute pricing is relevant.

## Output Checklist

- Every figure cites its SEC accession number, form type, period end date, filing date, units, and `sec.gov` link when available.
- Original as-filed values are clearly distinguished from subsequent restatements.
- Missing line items or unavailable filing sections are stated plainly without guessing.
- No investment advice, ratings, target prices, or buy/sell/hold recommendations.
