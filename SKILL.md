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

This skill screens US-listed stocks for value opportunities and also supports a separate upside-asymmetry lane for mispriced names where the edge comes from an inflection, catalyst, or rerating rather than obvious cheapness alone. It is for public US stocks only, uses mechanical filters plus manual quality review, and intentionally does **not** include intrinsic-value modeling or final buy decisions.

## When to Use

Use this skill when the user asks to:

- Screen cheap US stocks.
- Find value-investing candidates.
- Separate value traps from real bargains.
- Apply Piotroski F-Score or Altman Z-Score.
- Rank stocks before a deep dive.
- Build a shortlist for a later full thesis.
- Find mispriced US stocks where upside comes from an inflection, catalyst, or re-rating rather than obvious cheapness alone.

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

Use one of two lanes depending on the user's goal:

### Lane 1: Classic value
1. Build the initial universe and apply Tier 1 filters.
2. Run the Tier 1.5 quality gate on survivors.
3. Manually score business quality for the remaining names.
4. Return a ranked shortlist with pass / flag / fail judgments.

### Lane 2: Hidden-gem / upside-asymmetry
1. Start with a broader universe than the strict value lane.
2. Apply a light survival screen to remove only obvious junk:
   - Real operating business with revenue or a credible commercial base.
   - Sufficient liquidity / tradability to be investable.
   - No immediate distress, insolvency, or emergency financing risk.
   - No severe balance-sheet or dilution overhang that likely prevents the catalyst from playing out.
   - No obvious terminal decline, accounting red flags, or broken business model.
3. Run the Tier 1.75 upside-asymmetry overlay.
4. Manually score business quality for the remaining names using the Tier 2 moat / revenue quality / management quality / balance-sheet / industry-trajectory scorecard.
5. Return a ranked shortlist with pass / flag / fail judgments.

## Quick Reference

For the exact screening thresholds and Tier 2 scorecard, refer to `references/alphora-screening.md`.

For a durable implementation note on pulling live Finviz rows, pagination, and yfinance field mappings used in this session, see `references/live-screening-workflow.md`.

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

### Technology and AI Sector Screening Notes

When screening tech stocks, standard value filters (P/E < 15, P/B < 1.5) are usually too restrictive because technology often commands premium valuations. For **AI-exposure** screens, use a broader universe and expect many quality names to fail classic value tests by design.

**Tech / AI-Sector Tier 1 Filters:**
- P/E < 35 (instead of <15) — only as a secondary check
- EV/Revenue < 8 as a practical starting point for software / platform names
- EV/EBITDA < 15 for hardware / semis / infrastructure
- ROE > 15% where equity is meaningful
- FCF Yield > 3% (or compute manually if the field is missing)
- Revenue Growth > 0% (non-negotiable for AI-growth screens)
- Market Cap > $300M

**Universe construction for AI exposure:**
Use broad buckets rather than a single theme list:
- Semiconductors and AI infrastructure
- Networking / datacenter equipment
- Cloud / database / enterprise software with AI monetization
- Productivity / design / workflow software with embedded AI
- Select hardware names with meaningful AI PC / datacenter exposure

**Manual FCF / market-cap calculation:**
When quote APIs are incomplete, combine SEC company facts with a live market-price endpoint.
```
FCF = Operating Cash Flow - Capital Expenditure
FCF Yield = FCF / Market Cap
Market Cap = Current Price × Shares Outstanding
```
Use SEC companyfacts for operating cash flow, capex, equity, debt, and shares outstanding; use a live quote/chart endpoint for price.

**Why traditional value metrics fail on tech:**
- High P/E: tech investors price in future growth; focus on revenue growth quality
- Low P/B is often meaningless: tech is asset-light; use EV/Revenue or gross margin strength
- FCF matters more than earnings: tech companies can have negative GAAP earnings but strong cash flow

**Screening interpretation:**
- Many obvious AI winners will fail value filters by design.
- That is not a bug; it helps separate cheap-but-weak names from fair-priced quality and expensive compounders.
- Do not treat “AI exposure” as a moat by itself.

For a concise session note on the AI-tech variant, see `references/ai-technology-screening.md`.
For lane selection and scoring thresholds, see `references/alphora-screening.md`.

## Hidden-Gem / Upside-Asymmetry Overlay

Use this overlay when the user wants stocks with upside potential even if they are not the cheapest on trailing fundamentals.

Look for these signals:

- Revenue or bookings inflecting upward after a weak period.
- A specific catalyst in the next 6-18 months.
- Guidance, backlog, retention, or pipeline improving faster than expected.
- Operating leverage: margins or FCF improving faster than revenue.
- A visible expectation gap: the market is still pricing in stagnation or decline.
- Upward earnings revisions or guidance raises.
- Balance-sheet runway long enough to reach the catalyst.
- Management credibility and evidence of execution.
- Relative strength / price confirmation after fundamentals improve.
- Undercoverage or misunderstanding by the market.

Score each candidate on a 100-point weighted scale:

| Dimension | Weight | What a 5 looks like |
|---|---:|---|
| Fundamental inflection | 20 | Clear re-acceleration in revenue, bookings, retention, or backlog |
| Catalyst clarity | 15 | Specific event or roadmap milestone within 6-18 months |
| Expectation gap | 15 | Market is still pricing stagnation or decline despite improving evidence |
| Operating leverage | 15 | Margins / FCF improving faster than revenue |
| Asymmetric upside | 15 | Meaningful rerating or earnings-power expansion if the thesis works |
| Growth quality | 10 | Recurring revenue, pricing power, durable retention, high gross margin |
| Balance sheet safety | 5 | Enough runway to execute without distress or forced dilution |
| Management credibility | 5 | Consistent execution, disciplined communication, and capital allocation |

### Hidden-gem decision rules

- **80+**: strong hidden-gem candidate.
- **65-79**: worth deeper work / watchlist.
- **Below 65**: usually too speculative or too weak.
- **Hard fails:** catalyst clarity < 3, balance sheet safety < 3, or management credibility < 3 unless the user explicitly wants distressed / turnaround speculation.

This overlay does not replace Tier 1 value discipline; it broadens the search so the screen can catch both cheap stocks and credible rerating candidates.

## Procedure

1. **Define the universe**
   - Use the user's requested scope, sector, market cap band, geography, or liquidity constraints.
   - If the scope is missing, choose a reasonable US-listed common-stock universe and say so.

2. **Choose the lane**
   - Use the classic value lane when the user wants cheap stocks, margin of safety, or value-trap avoidance.
   - Use the hidden-gem / upside-asymmetry lane when the user wants rerating candidates, roadmap-driven upside, or names that are improving even if they are not obviously cheap.

3. **Tier 1 screen**
   - Apply the universal filters in the quick reference.
   - Remove obvious value traps caused by collapsing revenue, poor cash generation, or extreme leverage.
   - Exclude funds, trusts, ETFs, and closed-end funds when the user asks for operating cheap stocks.
   - Use sector-aware metrics: for banks / insurers / REIT-like financials prioritize P/B, ROE, and leverage instead of forcing P/E or EV/FCF.
   - Keep a short list of roughly 50 names.

4. **Tier 1.5 quality gate**
   - Compute or look up F-Score and Z-Score.
   - Exclude names with weak balance sheets or deteriorating operating trends.
   - Reduce the list to roughly 15-20 names.

5. **Tier 1.75 upside-asymmetry overlay**
   - Apply when the user wants hidden gems, roadmap-driven upside, or catalyst-led rerating candidates.
   - Keep names that are not obviously cheap if the business shows an improving setup, credible catalyst, and acceptable downside.
   - Score the list on inflection, catalyst clarity, expectation gap, growth quality, operating leverage, balance sheet safety, management credibility, and asymmetric upside.
   - Reduce the list to roughly 10-15 names.

6. **Tier 2 business-quality review**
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
11. **Letting the value filter exclude real rerating candidates.** If a stock has a strong inflection, catalyst, and expectation gap, it may deserve a separate upside-asymmetry pass even when trailing multiples are not low.

## Verification

A valid run produces a shortlist with:

- Tier 1 screen results.
- Tier 1.5 pass / fail or score.
- Tier 2 quality judgment.
