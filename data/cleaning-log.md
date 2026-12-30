# Cleaning log — crypto market data
- Source: CoinGecko public API `GET /coins/{id}/market_chart?vs_currency=usd&days=365&interval=daily` for bitcoin, ethereum, solana, ripple, dogecoin. Retrieved 2026-12-30 04:37 UTC. Powered by CoinGecko.
- Raw: 366 points per coin (365 daily + current partial point). Converted ms timestamps to UTC dates, de-duplicated by date keeping last point → 365 rows/coin, 1,825 rows total, 2025-12-31–2026-12-30. Last point may be a partial current day.
- Joined market_cap and total_volume arrays on timestamp. No missing prices found; no imputation. No outliers removed (large moves are the subject).
- Derived: daily_return_pct = price/prev−1; log_return = ln(price/prev); running_peak = cumulative max; drawdown_from_peak_pct = price/peak−1; indexed_100 = price/first×100.
- KPIs: period return = last/first−1; annualised volatility = STDEV(log returns)×√365; max drawdown = min(drawdown) with its peak/trough dates; % days down / |move|>3/5/10% over 364 returns; buy-any-day-down = share of entry days (excluding final day) with price above final price; recovery needed = high/end−1.
- Verification: KPI table recomputed independently from the cleaned CSV in the build script; HTML embeds the same computed values.
- Evidence table (`evidence_studies.csv`) is transcribed from cited sources with sample + strength labels; leverage/fee CSVs are arithmetic illustrations, clearly labelled, not observations.
