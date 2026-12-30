# Power Query steps
1. Get Data → Text/CSV → `data/crypto_daily_prices_cleaned.csv` → Transform. Set types: date (Date), price/market_cap/volume (Decimal), returns/drawdown/indexed (Decimal). Rename query `FactDailyPrice`.
2. Duplicate → keep coin_id/symbol/coin_name → Remove Duplicates → `DimCoin`.
3. New blank query for DimDate: `= List.Dates(#date(2025,12,31), 365, #duration(1,0,0,0))` → To Table → add Year/Month/MonthName/Weekday columns → mark as date table in Model view.
4. Get Data → `data/evidence_studies.csv` → `FactEvidenceClaim` (keep disconnected; no relationship to prices).
5. Relationships: DimDate[date] 1→* FactDailyPrice[date]; DimCoin[coin_id] 1→* FactDailyPrice[coin_id]. Single direction.
6. Paste measures from `dax-measures.dax`; add What-if parameters Leverage (1–100), TradesPerYear (1–1000), FeePct (0.01–1).
7. Refresh note: to refresh market data, re-pull CoinGecko `market_chart?vs_currency=usd&days=365&interval=daily` per coin (Web connector + Json.Document) and re-apply the cleaning steps in `data/cleaning-log.md`. Powered by CoinGecko.
