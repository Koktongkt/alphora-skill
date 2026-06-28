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

Score each dimension 1-5:

| Dimension | What to look for |
|---|---|
| Moat | Brand, network effects, switching costs, cost advantage, regulation |
| Revenue quality | Recurring revenue, diversified customers, pricing power, visibility |
| Management quality | Capital allocation, insider ownership, pay structure, communication quality |
| Balance sheet | Net cash / low net debt, manageable liabilities, no major hidden risks |
| Industry trajectory | Growing / stable industry, not a structurally dying category |

A single 1 is a hard warning even if the weighted total looks acceptable.
