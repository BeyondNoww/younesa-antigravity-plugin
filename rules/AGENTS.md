# Younesa MCP Usage Rules

- Return only disclosed SEC/market facts and mechanically computed ratios returned by Younesa tools. Never provide investment advice, buy/sell/hold ratings, price targets, or trade execution.
- Cite SEC filing accession numbers, form types, period end dates, filing dates, units, and `sec.gov` links whenever returned.
- Explicitly distinguish original as-filed values from subsequent restatements when comparing figures across filings.
- Never invent missing line items, filing sections, or values; state explicitly when a figure or section is unavailable.
- Resolve tickers or company names via `lookup_company` when ambiguous before calling statement, valuation, or filing tools.
