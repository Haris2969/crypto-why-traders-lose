# Why Do Traders Lose Money? — Crypto Market Analysis

An interactive Power BI dashboard that analyses why most retail crypto traders lose money, tying every reason to a verifiable number: market prices, drawdowns, fees, leverage and published study evidence. **Education only — not financial advice.**

![Overview](Screenshots/1.OVERVIEW.svg)

**▶ Live dashboard:** https://haris2969.github.io/haris-ali-paracha-portfolio/crypto-why-traders-lose.html

## Project Objective

The objective of this project is to explain, with data, why retail traders lose: late entry after price rises, correlated market falls, recovery asymmetry after deep drawdowns, trading costs and leverage.

## Dashboard Preview

| Overview | Insights |
|---|---|
| ![Overview](Screenshots/1.OVERVIEW.svg) | ![Insights](powerbi/preview/page3-insights.png) |

Power BI report page previews (design previews, not Power BI Desktop screenshots) are in `powerbi/preview/`.

## Project Overview

CoinGecko daily prices for 5 large coins over 365 days (1,825 coin-days, 31 Dec 2025–30 Dec 2026), 16 interactive charts, coin × timeframe slicers that recalculate every KPI, fee/leverage calculators and a labelled study-evidence layer kept separate from market KPIs.

| Dashboard Page | Description |
|---|---|
| **Overview** | LOSS formula, headline KPIs, coin/timeframe slicers |
| **Analysis** | Price, drawdown, underwater, volatility, correlation charts |
| **Insights** | Ranked reasons traders lose, with evidence strength |
| **Calculations** | Every formula with its Bitcoin result |

## Business Questions

1. What share of retail crypto users actually lose money?
2. Does holding, or spreading across large coins, prevent losses?
3. How hard is recovery after a deep fall?
4. How do fees and leverage turn volatility into account damage?

## Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Retail crypto users likely lost (BIS study) | 73–81% |
| Bitcoin 365-day return | −45.8% ($1,000 → ~$542) |
| Bitcoin maximum drawdown | −55.6% (needs +125% to recover) |
| Entry days underwater if held | 95.1% |
| Correlation of altcoins with Bitcoin | 0.80–0.90 |
| Fee drag at 0.10% × 250 trades/year | ≈22.1% of capital |

## Key Findings

### 1. Late Entry
73–81% of retail crypto users likely lost (Bank for International Settlements); the median simulated investor lost $431 of $900.

### 2. Holding Did Not Rescue Buyers
Bitcoin fell 45.8% in the window; 95.1% of entry days were underwater if held to the end.

### 3. Five Coins ≠ Protection
All five coins fell (−45.8% to −62.7%) with 0.80–0.90 correlation to Bitcoin.

### 4. Deep Falls Are Hard to Recover
A −55.6% drawdown needs +125% just to break even; Dogecoin's −71.0% needs about +245%.

### 5. Leverage and Fees Compound the Damage
74–89% of retail CFD (contract for difference) accounts lost; at 20× leverage a 5% fall wipes margin. Frequent trading adds a measurable fee hurdle.

## Business Recommendations

- Treat position size and entry timing as risk controls, not afterthoughts.
- Assume large coins fall together; diversification inside crypto is limited.
- Avoid leverage that a normal daily move can wipe out.
- Count fees as a return hurdle before trading frequently.

## Known Issues and Next Steps

| # | Issue | Evidence | Suggested Improvement |
|---|---|---|---|
| 1 | Study evidence is modelled, not account records | BIS estimate, related-market studies labelled | Add account-level data if ever available |
| 2 | One down year, five surviving coins | Survivorship bias | Extend window and coin set |
| 3 | Daily prices hide intraday liquidation | No intraday data | Add intraday series |

## Tools & Technologies

- **Microsoft Power BI Desktop:** Dashboard development and interactive visualisations (PBIP project, 35 DAX measures).
- **DAX:** Returns, drawdown, recovery, volatility, correlation, VaR and fee-drag measures.
- **Power Query and Data Model:** Star schema in `powerbi/star-schema.md`.
- **Excel:** Workbook with 14 sheets and live formulas.
- **Git and GitHub:** Version control, project management, and documentation.

## Repository Structure

```text
crypto-why-traders-lose/
│
├── README.md
├── index.html (live dashboard)
│
├── PowerBI/
│   └── README.md (how to open the PBIP project / zip)
├── powerbi-pbip/ (Power BI project — open in Power BI Desktop)
├── powerbi/ (theme, DAX, Power Query steps, page previews)
├── data/ (CoinGecko prices + study evidence CSVs)
│
├── Documentation/
│   └── Case-Study.md
├── Screenshots/
│   └── 1.OVERVIEW.svg
└── live-dashboard/
    └── index.html
```

## How to Use

1. Open the live dashboard link above, or download `CryptoWhyTradersLose-PBIP.zip` from this repository.
2. Install and open [Microsoft Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. Unzip and open the `.pbip` project file, then Refresh. Save As → `.pbix` if you need a PBIX.
4. Use the coin/timeframe slicers to recalculate KPIs for any window.
5. Excel alternative: open `crypto-why-traders-lose-workbook.xlsx`.

## Project Documentation

- [Case Study](Documentation/Case-Study.md)
- [Power BI Guide](PowerBI/README.md)

*Portfolio project using public data — not a paid client engagement. Publisher: Haris Ali Paracha. Education only — not financial advice.*

---

**Project:** Why Do Traders Lose Money? — Crypto Market Analysis  
**Tool:** Microsoft Power BI  
**Author:** Haris Ali Paracha  
**GitHub:** [Haris2969](https://github.com/Haris2969)
