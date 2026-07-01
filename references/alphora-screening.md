# Alphora Screening Reference

This reference contains the exact screening and Tier 2 thresholds used by the `alphora` skill.

## Tier 1 — Quantitative screen

### Universal filters

| Metric | Target | Notes |
|---|---:|---|
| P/E | < 15 | < 10 for deep value |
| EV/FCF | < 15x | Better than P/E for many capital structures |
| P/B | < 1.5 | < 1.0 is ideal when tangible book is meaningful |
| P/S | < 1.0 | Use mainly as a floor, not a full thesis |
| PEG | < 1.0 | < 1.5 can still work if growth is real and durable |
| ROE | > 15% | Capital efficiency check |
| FCF yield | > 5% | Cash generation floor |
| Net debt / EBITDA | < 2.0x | Leverage screen |
| Market cap | > $300M | Adjust for liquidity needs |

### Revenue and earnings quality filters

- Revenue trend: flat-to-growing over 3 years.
- EPS: positive in at least 4 of the last 5 fiscal years when P/E or PEG is used.
- FCF / net income: > 0.8x.

### Dividend yield is supplementary

| Signal | Interpretation |
|---|---|
| Yield > 3% with payout < 70% | Healthy cash return |
| Yield > 3% with payout > 85% | Risk of cut |
| Yield > 6% | Check for a trap; verify FCF coverage |
| No dividend, high FCF yield | Reinvestment-led compounder |
| No dividend, low FCF yield | Investigate cash use before proceeding |

### PEG caveats

Use PEG only when EPS growth is positive, multi-year, and not distorted by a low base year. Avoid PEG for cyclicals, buyback-driven EPS growth, and negative / near-zero earnings.

## Tier 1.75 — Hidden-gem / upside-asymmetry overlay

Use this overlay when the user wants rerating candidates, roadmap-driven upside, or stocks that may not be cheap on trailing metrics but still have strong upside potential. Treat it as a parallel lane, not just a late-stage filter after the strict value screen.

### Positive signals

- Revenue, bookings, or guidance inflecting upward after a weak period.
- A catalyst in the next 6-18 months that can force a re-rating.
- Expectations that are still too low relative to execution.
- Upward earnings revisions or guidance raises.
- Operating leverage: margins or FCF improving faster than revenue.
- Balance-sheet runway long enough to reach the catalyst.
- Management credibility and evidence of execution.
- Relative strength or price confirmation after fundamentals improve.
- Undercoverage or market misunderstanding.

### Scorecard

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

This overlay broadens the search; it does not replace the value screen.

## Tier 1.5 — Quality gate

### Piotroski F-Score

Target: >= 6 / 9.

**Profitability:**
1. ROA > 0
2. Operating cash flow > 0
3. ROA higher than prior year
4. Operating cash flow / total assets > ROA

**Leverage / liquidity:**
5. Long-term debt ratio lower than prior year
6. Current ratio higher than prior year
7. No new shares issued in the past year

**Operating efficiency:**
8. Gross margin higher than prior year
9. Asset turnover higher than prior year

### Altman Z-Score

| Z-Score | Interpretation |
|---|---|
| > 2.99 | Safe zone |
| 1.81–2.99 | Grey zone |
| < 1.81 | Distress zone |

Do not use Altman Z for banks, insurers, or REITs.

## Tier 2 — Business quality scorecard

Score each dimension 1-5. Use this scorecard for both the classic value lane and the hidden-gem lane:

| Dimension | What to look for |
|---|---|
| Moat | Brand, network effects, switching costs, cost advantage, regulation |
| Revenue quality | Recurring revenue, diversified customers, pricing power, visibility |
| Management quality | Capital allocation, insider ownership, pay structure, communication quality |
| Balance sheet | Net cash / low net debt, manageable liabilities, no major hidden risks |
| Industry trajectory | Growing / stable industry, not a structurally dying category |

A single 1 is a hard warning even if the weighted total looks acceptable.
