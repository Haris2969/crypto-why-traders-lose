# Star schema — Why Do Traders Lose Money?
```
                 DimDate (date, year, month, month_name, weekday, is_weekend)
                      |
DimCoin (coin_id, symbol, coin_name) — FactDailyPrice (date FK, coin FK, price_usd, market_cap_usd, volume_usd, daily_return_pct, log_return, drawdown_from_peak_pct, indexed_100)
                      |
DimEvidence (source, year, mechanism, evidence_strength) — FactEvidenceClaim (source FK, finding, sample, url)  [separate fact: Layer A never joins to prices]
```
- Grain: one row per coin per day (1,825 rows). DimDate marked as date table; single-direction filters Dim→Fact.
- Layer A evidence is a disconnected reference fact (no relationship to FactDailyPrice) to prevent mixing study claims with market KPIs — use it on the Evidence page with slicers on mechanism/strength.
- Pages: 1) Overview (KPI cards + indexed line), 2) Drawdown & volatility, 3) Evidence (table/cards), 4) Leverage & fees (what-if parameters), 5) Sources & limits.
- Theme v2 (trading terminal): bg #04070A, panel #0D151F, grid #1C2A38, green #00E68C (gains), red #FF3B5C (losses), amber #FFB020, cyan #22D3EE, monospace KPI numerals. Distinct from hotel/global/amazon and cricket/KPK redos.
- Pages v2: 1) Hook (formula + 4 KPI cards), 2) Market (candlestick-style weekly bars, indexed + drawdown), 3) Ranked reasons (evidence table with strength badges), 4) Leverage & fee what-ifs, 5) Survivors + sources/limits.
