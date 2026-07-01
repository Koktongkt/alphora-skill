# Alphora Live Screening Workflow Notes

This note captures a durable implementation pattern discovered while running a live cheap-stock screen.

## Practical screen setup

- Start with Finviz screener sorted by low P/E and mid/large-cap universe:
  - `https://finviz.com/screener.ashx?v=111&f=cap_midover&o=pe`
- Paginate with `r=` in steps of 20:
  - `r=1`, `r=21`, `r=41`, `r=61`, ...
- The result rows are rendered as:
  - `tr.styled-row`
- Each row can be parsed from HTML and the visible cells extracted from `<td>` tags.

## Useful field mapping from Finviz rows

Common visible columns in the `v=111` overview view include:

- Ticker
- Company
- Sector
- Industry
- Country
- Market cap
- P/E
- Price
- Daily change
- Volume

## Filtering guidance

- Exclude funds, trusts, ETFs, and closed-end funds when the user wants operating companies.
- Use sector-aware screening:
  - Financials / insurers / reinsurers: prioritize P/B, ROE, leverage, and cash generation.
  - Industrial / non-financial names: P/E, P/B, P/S, FCF yield, and leverage all matter.
- Treat very high FCF yield as a reason to inspect for one-time gains, cyclicality, or balance-sheet distortion rather than assuming it is automatically cheap.

## yfinance / data-mapping notes

For a quick quality gate, the following fields were useful:

- `Ticker.info`
  - `marketCap`
  - `trailingPE`
  - `priceToBook`
  - `priceToSalesTrailing12Months`
  - `freeCashflow`
  - `returnOnEquity`
  - `debtToEquity`
  - `sector`
  - `industry`
- `Ticker.financials`
  - `Total Revenue`
  - `Gross Profit`
  - `EBIT`
  - `Net Income From Continuing Operation Net Minority Interest`
- `Ticker.balance_sheet`
  - `Total Assets`
  - `Total Current Assets`
  - `Total Current Liabilities`
  - `Long Term Debt`
  - `Ordinary Shares Number`
  - `Share Issued`
- `Ticker.cashflow`
  - `Operating Cash Flow`

## Piotroski-style quick check

A lightweight 9-point check can be approximated from yfinance data:

1. ROA > 0
2. Operating cash flow > 0
3. ROA higher than prior year
4. CFO / assets > ROA
5. Long-term debt ratio lower than prior year
6. Current ratio higher than prior year
7. No new shares issued
8. Gross margin higher than prior year
9. Asset turnover higher than prior year

## Implementation tip

If direct screener exports are awkward, parse the HTML rows from Finviz instead of relying on a GUI. For the current workflow, a broad low-PE universe plus local filtering was enough to produce a usable shortlist.
