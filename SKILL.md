---
name: alphora
description: Screen and rank US value stocks.
version: 0.2.1
author: Hermes
metadata:
  hermes:
    tags: [Value Investing, Equity Research, Screening, Risk Management]
---

# Alphora

This skill screens US-listed stocks for value opportunities and stops after Tier 2 business-quality analysis. It is for public US stocks only, uses mechanical filters plus manual quality review, and intentionally does **not** include intrinsic-value modeling or final buy decisions.

## When to Use

Use this skill when the user asks to:

- Screen cheap US stocks.
- Find value-investing candidates.
- Separate value traps from real bargains.
- Apply Piotroski F-Score or Altman Z-Score.
- Rank stocks before a deep dive.
- Build a shortlist for a later full thesis.

Do not use this skill for:

- Personalized financial, tax, or legal advice.
- Non-US equities unless the user explicitly wants the framework adapted.
- Pure momentum or trading setups.
- Full intrinsic-value modeling or final buy decisions.

## Prerequisites

Before starting, gather or confirm:

- Latest price and date.
- Sector, market cap, and tradability.
- Recent financial statements or companyfacts data.
- At least one primary source for valuation inputs.
- A clear universe definition if the user did not provide one.

Preferred source stack:

- `web_search` / `web_extract` for current market and source discovery.
- `terminal` for SEC companyfacts, calculations, and quick parsing.
- Primary filings and company IR for financials and non-GAAP metrics.
- Finviz and TradingView for Tier 1 screening and chart cross-checks.
- Macrotrends or Wisesheets for mechanical F-Score / Z-Score inputs when needed.
- Seeking Alpha for qualitative context.
- TIKR and SEC EDGAR for filing detail.

## How to Run

1. Build the initial universe and apply Tier 1 filters.
2. Run the Tier 1.5 quality gate on survivors.
3. Manually score business quality for the remaining names.
4. Return a ranked shortlist with pass / flag / fail judgments.

## Quick Reference

For the exact screening thresholds and Tier 2 scorecard, refer to `references/alphora-screening.md`.

### Tier 1: Quantitative screen

Use these as the default value screen for ordinary US listed common stocks:

- P/E < 15; < 10 for deep value.
- EV/FCF < 15x.
- P/B < 1.5; < 1.0 is stronger.
- P/S < 1.0.
- PEG < 1.0; < 1.5 acceptable when growth is real and multi-year.
- ROE > 15%.
- Free cash flow yield > 5%.
- Net debt / EBITDA < 2.0x.
- Market cap > $300M unless the user explicitly wants microcaps.
- Revenue trend flat-to-growing over 3 years.
- Positive EPS in at least 4 of the last 5 fiscal years when PEG / P-E are meaningful.
- FCF / net income > 0.8x as a quality check.

PEG caveat: only use PEG when EPS growth is positive, durable, and not distorted by a low base year. Avoid PEG for cyclicals, buyback-driven EPS growth, and businesses with negative or near-zero earnings.

### Tier 1.5: Mechanical quality gate

- Piotroski F-Score target: >= 6 / 9.
- Altman Z-Score target: > 2.99 for manufacturing / industrial names.
- Treat 1.81-2.99 as grey zone.
- Exclude < 1.81 unless the user explicitly wants distress investing.
- Do not apply Altman Z to banks, insurers, or REITs.

### Tier 2: Business quality

Score each survivor on a 1-5 basis:

- Moat.
- Revenue quality.
- Management quality.
- Balance sheet strength.
- Industry trajectory.

Proceed only when the weighted result is strong and no category is a hard fail.

### Sector substitutions

Use the right metric for the right business:

- REITs: Price/FFO or Price/AFFO; use payout ratio from FFO and LTV.
- Banks / insurers: P/TBV, ROE vs cost of equity, CET1 or combined ratio.
- Energy / commodities: EV/EBITDA or EV/DACF.
- Utilities: RAB coverage, EV/EBITDA adjusted for capex cycle.
- SaaS / software: EV/Revenue, EV/Gross Profit, Rule of 40, NRR.
- Semis / hardware: EV/EBITDA with R&D context, gross margin, book-to-bill.
- Healthcare / biotech: EV/Pipeline value or Price/Sales for pre-profit names, cash runway, patent-cliff risk.
- Consumer staples: EV/EBITDA, organic volume growth, dividend cover.
- Industrial / cyclical businesses: through-cycle EV/EBITDA, ROIC vs WACC, backlog.

## Procedure

1. **Define the universe**
   - Use the user's requested scope, sector, market cap band, geography, or liquidity constraints.
   - If the scope is missing, choose a reasonable US-listed common-stock universe and say so.

2. **Tier 1 screen**
   - Apply the universal filters in the quick reference.
   - Remove obvious value traps caused by collapsing revenue, poor cash generation, or extreme leverage.
   - Keep a short list of roughly 50 names.

3. **Tier 1.5 quality gate**
   - Compute or look up F-Score and Z-Score.
   - Exclude names with weak balance sheets or deteriorating operating trends.
   - Reduce the list to roughly 15-20 names.

4. **Tier 2 business-quality review**
   - Read enough to judge moat, revenue quality, management, balance sheet, and industry trajectory.
   - Mark each dimension pass / flag / fail.
   - Prioritize stable, recurring, non-commodity businesses with evidence of capital discipline.
   - Reduce the list to roughly 5-10 names.

## Pitfalls

1. **Using the wrong multiple for the sector.** P/E and P/B can mislead in REITs, banks, insurers, and capital-light software.
2. **Treating PEG as universal.** PEG is unreliable when earnings are negative, cyclical, or buyback-distorted.
3. **Ignoring dilution.** Share count growth and stock-based compensation can erase apparent cheapness.
4. **Mistaking a low multiple for a good business.** Cheap can still be a value trap if the industry is in structural decline.
5. **Using Altman Z on financial firms.** It is not designed for banks, insurers, or REITs.
6. **Over-relying on dividends.** No dividend can still be fine if reinvestment ROIC is strong.
7. **Skipping disconfirming evidence.** Short theses, litigation, customer concentration, and hidden liabilities matter.
8. **Using only one screen.** Cross-check with more than one filter before calling a stock cheap.
9. **Over-triggering full valuation inside this skill.** This skill stops at Tier 2 by design.
10. **False precision on rankings.** Treat them as a shortlist, not a final valuation.

## Verification

A valid run produces a shortlist with:

- Tier 1 screen results.
- Tier 1.5 pass / fail or score.
- Tier 2 quality judgment.
