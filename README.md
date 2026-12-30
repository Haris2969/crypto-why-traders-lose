# Why Do Traders Lose Money? — Crypto, in charts (interactive portfolio dashboard, PREVIEW ONLY)

**H. Consultation** · Publisher: **Haris Ali Paracha** — Business Analyst | Data Analyst | Power BI Developer
**Not published.** Local: `crypto-why-traders-lose.html` (= `index.html`). Screenshots: `dashboard-screenshot.png`, `dashboard-screenshot-mobile.png`.
**Education only — not financial advice.**

## Case study
- **Question:** Why do most retail traders lose — and can each reason be tied to a verifiable number?
- **Method:** CoinGecko daily prices (365d × 5 coins = 1,825 coin-days; 0 missing, 0 duplicates); returns,
  drawdown, recovery, volatility, rolling volatility, correlation, VaR and Sharpe-like ratio computed from
  prices. Study evidence kept in a separate, labelled layer — never averaged into market KPIs.
- **Tools:** Power BI / DAX (PBIP semantic model), Excel live formulas, CSV modelling, interactive HTML.
- **Takeaway:** Losses are structural: late entry, correlated falls (0.80–0.90 vs BTC), recovery asymmetry,
  fees and leverage each take a measurable cut.

## Interactivity (16 charts)
Sticky slicers — coin (All/BTC/ETH/SOL/XRP/DOGE) × timeframe (30/90/180/365d) × explorer metric
(indexed price / drawdown / daily returns) — recalculate KPIs, scoreboard and every market chart for the
selected window (drawdown/underwater computed inside the window). Exact-value hover/tap tooltips on all
charts, animated transitions (reduced-motion respected), fee/leverage calculators, mobile verified 390px.
Charts: 1 explorer · 2 return+$1,000 · 3 drawdown · 4 underwater · 5 fall vs recovery · 6 days >20% below
peak · 7 volatility · 8 daily-move histogram · 9 rolling 30d volatility · 10 correlation with BTC ·
11 return by lookback · 12 study evidence · 13 trading activity · 14 disposition effect · 15 fee drag ·
16 leverage wipeout.

## Key findings (tight)
1. Late entry: 73–81% likely lost (BIS); median −$431 of $900.
2. Holding did not rescue: Bitcoin −45.8%, $1,000→$542, 95.1% entry days underwater.
3. Five coins ≠ protection: all −45.8% to −62.7%; underwater 95.1–98.6%; correlation vs BTC 0.80–0.90.
4. Deep falls compound: −55.6% needs +125%; Dogecoin −71.0% needs +245%.
5. Leverage: 74–89% of Contract for Difference (CFD) accounts lost; 20× wiped by −5%; Bitcoin fell >5% on 11/364 days.
6. Trading often costs: 11.4%/yr most active vs 18.5% least active (shares); 0.10% fee × 250 ≈ 22.1%/yr.
7. Risk stayed high: rolling 30d volatility ended 75.5–92.3% across the five coins.

## Calculations (formula → Bitcoin result)
| Measure | Formula | Result |
|---|---|---|
| Period return | end ÷ start − 1 | −45.8% |
| $1,000 outcome | 1000 × (1 + return) | $542 |
| Maximum drawdown | lowest (price ÷ running peak − 1) | −55.6% |
| Recovery from trough | 1 ÷ (1 − fall) − 1 | +125% |
| Recovery to window high | high ÷ end − 1 | +102.4% |
| Rolling 30d volatility | st. dev. last 30 log returns × √365 | 90.5% at end |
| Correlation vs BTC | Pearson r of daily returns | 0.80–0.90 (alts) |
| Historical VaR 5% | 5th percentile of daily returns | −3.9% |
| Sharpe-like (0% risk-free) | mean ÷ st. dev. log returns × √365 | −1.23 |
| Underwater days | entry days above end price ÷ all | 95.1% |
| Volatility | st. dev. daily log returns × √365 | 50.1% |
| Fee drag | 1 − (1 − fee)^trades | 22.1% at 0.10%, 250/yr |
| Leverage wipeout | 100% ÷ leverage | 5% at 20× |

Data: CoinGecko daily prices, Bitcoin (BTC)/Ethereum (ETH)/Solana (SOL)/XRP/Dogecoin (DOGE),
31 Dec 2025–30 Dec 2026, retrieved 30 Dec 2026 (Coordinated Universal Time (UTC)), computed here; `data/` CSVs (source unchanged; derived `advanced_metrics.csv` + `rolling_30d_volatility.csv` added). BTC lookbacks: 30d −20.1% · 90d −42.7% · 180d −22.1%.
Studies: BIS WP1049/Bulletin 69 (modelled) · ESMA/European Union (EU) 2018 (CFD) · Barber & Odean 2000 (shares) ·
Chague et al. 2020 (Brazilian futures) · Odean 1998 (shares) · FCA 2026 (United Kingdom (UK) survey).
Related-market evidence is labelled, never presented as crypto-spot measurement.

## Files
HTML (16 interactive charts) · Excel workbook (14 sheets: `Charts_Calculations` 7 native charts,
`Advanced_Calculations` live SUMIFS lookbacks + 2 charts, `Rolling_Volatility` 335 pts/coin + chart,
`Data_Quality`) · `powerbi/` DAX (31 `_Measures` + Study % + 3 what-if) + theme + 4 preview pages ·
`powerbi-pbip/` PBIP: 4 pages, 36 visuals, 11 new measures (lookbacks, rolling vol, correlation, VaR,
Sharpe-like, data-quality counts) · `CryptoWhyTradersLose-PBIP.zip` re-zipped.
Glossary (small print on dashboard): BTC/ETH/SOL/XRP/DOGE, BIS, ESMA, EU, FCA, CFD, Fear Of Missing Out (FOMO),
drawdown, underwater, leverage, margin, liquidation, spot, altcoins, median, volatility, indexed 100, correlation, VaR, DAX.

## Limits
BIS modelled, not account records; CFD/share/futures = mechanism evidence; one down year; five large surviving
coins (survivorship bias); daily prices hide intraday liquidation; fees/taxes excluded from market figures.

## Validation
KPIs recomputed independently from the cleaned CSV and cross-checked HTML/Excel/DAX; Excel lookback
formulas recalculated headlessly (LibreOffice) and matched Python; PBIP JSON + visual query references
validated 0 errors (Power BI Desktop first-open is the final check — Desktop cannot run here); desktop +
mobile screenshots regenerated and visually checked; muted-text contrast raised (#b7cbdc on #0a141f).


## Live dashboard

▶ https://haris2969.github.io/haris-ali-paracha-portfolio/crypto-why-traders-lose.html

Publisher: Haris Ali Paracha. Portfolio project using public data — not client work.
