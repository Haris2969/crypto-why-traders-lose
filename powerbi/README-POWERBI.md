# Power BI (Business Intelligence) Desktop build guide

Publisher: Haris Ali Paracha · H. Consultation · Education only — not financial advice. Analysis rule: insights use only data shown on the dashboard; every Key Findings bullet cites a visible number. Abbreviations are expanded at first use on each preview page, with a glossary strip on every page (full glossary in `../README.md`). — Why Do Traders Lose Money? (Crypto Evidence Terminal)

This pack rebuilds the report in Power BI Desktop from the verified CSVs. No `.pbix` is
included — a genuine PBIX cannot be authored reliably outside Desktop, and a fake binary
would be dishonest. The PNGs in `preview/` are **report design previews rendered from this
build pack, not Power BI Desktop screenshots**. Build time: ~15–25 minutes.

Design targets: `preview/page1-overview.png`, `preview/page2-analysis.png`,
`preview/page3-insights.png`, model: `preview/model-diagram.png`.
Theme: trading terminal — background `#04070A`, panel `#0D151F`, grid `#1C2A38`,
green `#00E68C` (gains), red `#FF3B5C` (losses), amber `#FFB020`, cyan `#22D3EE`,
monospace (Consolas) KPI numerals.

Verified numbers the finished report must reproduce (Bitcoin (BTC), 31 December 2025–30 December 2026):
period return **−45.8%** ($88,364 → $47,887), maximum drawdown **−55.6%** (peak 15 January 2026 →
trough 6 December 2026), annualised volatility **50.1%**, worst day **−14.2%**,
buy-any-day-hold underwater **95.1%**, recovery to high **+102.4%**; Bank for International Settlements (BIS) evidence
**73–81%** likely lost, median **−$431 of $900**. Full Key Performance Indicator (KPI) table: `../data/crypto_kpi_summary.csv`.

## 1. Create the file and import the theme

1. Open Power BI Desktop → **Blank report**. Save as `crypto-why-traders-lose.pbix`.
2. **View** ribbon → **Themes** dropdown → **Browse for themes…** → select
   `crypto-theme.json` (in this folder) → **Open**. The canvas turns near-black
   (`#04070A`); that confirms the theme loaded.
3. **File → Options and settings → Options → Current file → Report settings**: leave
   defaults. Set each page (Format pane → Canvas settings) to **16:9 (1280 × 720)** to
   match the previews.

## 2. Import the Comma-Separated Values (CSV) files (Power Query)

Home → **Transform data** opens Power Query. For each query below use
**Home → New Source → File → Text/CSV**, pick the file, then **Transform Data**
(not Load) so you can rename/type it first. Paths are relative to this folder.

### 2a. `FactDailyPrice` ← `../data/crypto_daily_prices_cleaned.csv` (1,825 rows)

1. Rename the query (right pane → Name) to `FactDailyPrice`.
2. Set column types (select columns → Transform → Data Type):
   - `date` → **Date**
   - `coin_id`, `symbol`, `coin_name` → **Text**
   - `price_usd`, `market_cap_usd`, `volume_usd`, `daily_return_pct`, `log_return`,
     `running_peak_usd`, `drawdown_from_peak_pct`, `indexed_100` → **Decimal Number**
3. Keep all 12 columns. First row per coin has blank `daily_return_pct`/`log_return` —
   leave the blanks; the DAX measures exclude them.

### 2b. `DimCoin` (duplicate of the fact)

1. Right-click `FactDailyPrice` → **Duplicate**. Rename to `DimCoin`.
2. Select `coin_id`, `symbol`, `coin_name` → **Remove Other Columns**.
3. **Home → Remove Rows → Remove Duplicates** → exactly **5 rows** (BTC, ETH, SOL, XRP, DOGE).

### 2c. `DimDate` (generated, 365 rows)

1. **Home → New Source → Blank Query**. Rename to `DimDate`.
2. **Home → Advanced Editor**, replace everything with:

   ```powerquery
   let
       Dates = List.Dates(#date(2025, 12, 31), 365, #duration(1, 0, 0, 0)),
       T = Table.FromList(Dates, Splitter.SplitByNothing(), {"date"}),
       Typed = Table.TransformColumnTypes(T, {{"date", type date}}),
       Y = Table.AddColumn(Typed, "year", each Date.Year([date]), Int64.Type),
       M = Table.AddColumn(Y, "month", each Date.Month([date]), Int64.Type),
       MN = Table.AddColumn(M, "month_name", each Date.MonthName([date]), type text),
       WD = Table.AddColumn(MN, "weekday", each Date.DayOfWeekName([date]), type text),
       WE = Table.AddColumn(WD, "is_weekend", each Date.DayOfWeek([date], Day.Monday) >= 5, type logical)
   in
       WE
   ```

3. **Done**. (365 rows = 31 Dec 2025–30 Dec 2026, matching the price data exactly.)

### 2d. `FactEvidenceClaim` ← `../data/evidence_studies.csv` (9 rows)

1. New Source → Text/CSV → `../data/evidence_studies.csv` → Transform Data.
2. Rename to `FactEvidenceClaim`. Types: `year` → Text (it contains ranges/notes),
   everything else Text. Keep `source, year, sample, finding, mechanism,
   evidence_strength, url`.

### 2e. `DimEvidence` (duplicate of the evidence fact)

1. Right-click `FactEvidenceClaim` → **Duplicate**. Rename to `DimEvidence`.
2. Keep only `source`, `year`, `mechanism`, `evidence_strength` (Remove Other Columns).
3. Remove Duplicates → **9 rows**.

Optional reference tables (not needed by the visuals, useful for checking):
`../data/ranked_reasons.csv` (the 6 ranked reasons shown on page 3),
`../data/leverage_arithmetic.csv`, `../data/fee_drag_illustration.csv` — import as-is
if you want the what-if outputs cross-checked against precomputed values.

4. **Home → Close & Apply**.

## 3. Relationships (Model view)

Create exactly these three, all **one-to-many (1 → \*)**, **single** cross-filter
direction (dimension filters fact), **Make this relationship active** checked:

| From (one side) | To (many side) |
|---|---|
| `DimDate[date]` | `FactDailyPrice[date]` |
| `DimCoin[coin_id]` | `FactDailyPrice[coin_id]` |
| `DimEvidence[source]` | `FactEvidenceClaim[source]` |

**Do not** create any relationship between the evidence tables and `FactDailyPrice`.
That disconnection is deliberate: study claims (Layer A) must never join to market
prices, so an evidence finding can never be averaged into a market KPI. See
`preview/model-diagram.png`.

Then: select `DimDate` → **Table tools → Mark as date table** → date column `date` → OK.
Hide the key columns from report view (`FactDailyPrice[date]`, `FactDailyPrice[coin_id]`,
`FactEvidenceClaim[source]`) so authors pick dimensions, not fact keys.

## 4. What-if parameters (create before pasting the last two measures)

Modeling → **New parameter → Numeric range**. Create three; tick
**Add slicer to this page** for each (you will move the slicers to the what-if visuals
later). Desktop auto-creates a `[<Name> Value]` measure for each — the DAX in step 5
depends on those exact names, so name them exactly:

| Parameter name | Type | Minimum | Maximum | Increment | Default |
|---|---|---|---|---|---|
| `Leverage` | Whole number | 1 | 100 | 1 | 10 |
| `TradesPerYear` | Whole number | 1 | 1000 | 1 | 250 |
| `FeePct` | Decimal number | 0.01 | 1 | 0.01 | 0.10 |

Sanity values: Leverage 20 → wipeout move **5%**; FeePct 0.10 × TradesPerYear 250 →
annual fee drag **≈22.1%** (matches `../data/fee_drag_illustration.csv`).

## 5. Data Analysis Expressions (DAX) measures (13)

1. Home → **Enter data** → create an empty table named `_Measures` (one dummy column,
   then delete the column) — or put measures on `FactDailyPrice`. A dedicated
   `_Measures` table keeps the field list clean.
2. Open `dax-measures.dax` (this folder). For each of the **13 measures**, use
   **Modeling → New measure**, paste the full `Name = …` line(s), press Enter.
   Paste them in file order — later measures reference earlier ones
   (`Period Return %` uses `[Start Price]`/`[End Price]`; the last two use the
   what-if `[… Value]` measures from step 4).

   `End Price` · `Start Price` · `Period Return %` · `Annualised Volatility %` ·
   `Max Drawdown %` · `Pct Days Down` · `Pct Days Abs Move GT 5` · `Worst Day %` ·
   `Best Day %` · `Recovery Needed %` · `Buy Any Day Down %` ·
   `Leverage Wipeout Move %` · `Annual Fee Drag %`

3. Format (Measure tools → Format): `End Price`/`Start Price` → Currency, 0 decimals;
   every `%` measure and `Pct Days …` → **Percentage, 1 decimal place**.
   Note `Max Drawdown %`, `Worst Day %`, `Best Day %` divide by 100 in DAX because the
   CSV stores percent points (e.g. −55.58), while the ratio measures return fractions.
4. Quick check with no slicer selection except Coin = BTC: Period Return **−45.8%**,
   Max Drawdown **−55.6%**, Annualised Volatility **50.1%**, Buy Any Day Down **95.1%**.
   If volatility shows ~2.6%, the √365 annualisation was lost — re-paste that measure.

## 6. Build the three pages (match the previews)

General: page size 16:9; title text boxes top-left; footer text box on every page:
*"Power BI report design preview — rendered from build pack, not Power BI Desktop
screenshot"* is only for the preview PNGs — in the real report use:
*"H. Consultation · Haris Ali Paracha · Education only — not financial advice ·
Market data: CoinGecko (computed) · Evidence: BIS, ESMA, Barber & Odean, Chague et al.,
Odean, FCA"*. Card visuals get the theme's panel background/border automatically;
set KPI value font Consolas, category label Consolas 11, and colour loss values
`#FF3B5C`, warnings `#FFB020`, gains `#00E68C` (Format → Callout value → Color,
or conditional formatting rules on the measure).

### Page 1 — Overview (`preview/page1-overview.png`)

1. Title: **Why do traders lose money?** ("lose money?" in `#FF3B5C` — two text boxes
   or rich-text runs). Subtitle with window/rows as in the preview.
2. **Slicer** on `DimCoin[symbol]`, Format → Slicer settings → Style **Tile**,
   single-select, default **BTC** selected. Place top-right.
3. Formula banner (text box, centred, amber border): 
   `LOSS ≈ late entry × overtrading × leverage × volatility` + the one-line explainer.
4. Four **Card** visuals in a row: `[Period Return %]`, `[Max Drawdown %]`,
   `[Annualised Volatility %]`, and a text card for the BIS evidence
   (**73–81%** likely lost; median −$431 of $900 — this is a study claim, so it is a
   text box, never a measure over prices).
5. **Line chart**: X = `DimDate[date]`, Y = Average of `FactDailyPrice[indexed_100]`
   (one coin selected, so average = the coin's series), line `#FF3B5C`, area fill on,
   Y-axis 40–115. Title: "Indexed to 100 · 31 Dec 2025 = 100".
6. Right panel cards: `[Buy Any Day Down %]`, `[Recovery Needed %]`, `[Pct Days Down]`,
   `[Pct Days Abs Move GT 5]`.

### Page 2 — Analysis (`preview/page2-analysis.png`)

1. Title: **Every coin fell. Alts fell harder.** No coin slicer on this page
   (all five coins side by side) — or add one and leave it unselected.
2. **Table**: rows `DimCoin[symbol]`, `DimCoin[coin_name]`; values
   `[Period Return %]`, `[Max Drawdown %]`, `[Annualised Volatility %]`,
   `[Worst Day %]`, `[Recovery Needed %]`, `[Buy Any Day Down %]`.
   Conditional formatting (Format → Cell elements → Font color): returns/drawdown/
   worst day red scale, volatility amber, recovery green. Sort by Period Return ascending
   is wrong here — keep BTC→DOGE order via Sort by column on `symbol` if needed, or sort
   by `[Period Return %]` descending (BTC first, DOGE last, as in the preview).
3. **Clustered bar chart**: Y = `DimCoin[symbol]`, X = `[Period Return %]` and
   `[Max Drawdown %]` (two series: `#FF3B5C` and dark red `#7A1E33`), data labels on,
   X-axis reversed/not — bars extend left for negatives; set axis to show −75%…0%.
4. **Line chart** (full width): X = `DimDate[date]`, Y = Minimum… no — Y = Average of
   `FactDailyPrice[drawdown_from_peak_pct]`, **Legend = `DimCoin[symbol]`**,
   series colours BTC `#FFB020`, ETH `#22D3EE`, SOL `#00E68C`, XRP `#C084FC`,
   DOGE `#FF3B5C`. Y-axis −75…5. Title: "Drawdown from running peak (%) — all five coins".
5. Key Findings text box: "A −55.6% drawdown needs +125% from the trough just to break even, and returns across the five coins ranged from −45.8% to −62.7% — several large coins fell together, so spreading across them did not prevent loss in this window."

### Page 3 — Insights (`preview/page3-insights.png`)

1. Title: **Six reasons, ranked by evidence**.
2. **Table** from `ranked_reasons.csv` (import it if you skipped it in step 2):
   `rank`, `reason`, `headline_evidence`, `evidence_strength`, `source`.
   Sort by `rank` ascending. Conditional font colour on `evidence_strength`:
   contains "Strong" → `#00E68C`, "Moderate" → `#FFB020`, otherwise `#22D3EE`.
   Alternatively build it from `FactEvidenceClaim` with slicers on
   `DimEvidence[mechanism]` and `DimEvidence[evidence_strength]`.
3. Right panel text box — **Key Findings / Analysis** (four bullets as in the preview, each finding → evidence → implication; no survivor group was measured, so none is claimed) plus the honest-limits box. Keep the education/not-advice line and the Publisher line.
4. Optional what-if strip (from the wider v2 plan): the three parameter slicers from
   step 4 with cards `[Leverage Wipeout Move %]` and `[Annual Fee Drag %]`, labelled
   "arithmetic only — real liquidation occurs earlier (maintenance margin, fees,
   funding, slippage excluded)".

## 7. Verify before sharing

- [ ] Bitcoin (BTC) selected on page 1: −45.8% / −55.6% / 50.1% / 95.1% / +102.4% as above.
- [ ] Page 2 table matches `../data/crypto_kpi_summary.csv` for all five coins
      (Dogecoin (DOGE) −62.7%, maximum drawdown −71.0%, volatility 67.4% is the extreme row).
- [ ] Evidence tables have **no** relationship line to `FactDailyPrice` in Model view.
- [ ] Every study number on page 3 carries its strength label and source; no portfolio
      project is presented as paid client work; "not financial advice" footer present.
- [ ] Refresh note: market data was retrieved 2026-12-30 04:37 Coordinated Universal Time (UTC) from CoinGecko
      (`market_chart?vs_currency=usd&days=365&interval=daily`, powered by CoinGecko).
      To refresh, re-pull per coin and re-apply the cleaning in `../data/cleaning-log.md`,
      then Home → Refresh. The last daily point may be partial.

## Files in this pack

| File | Purpose |
|---|---|
| `crypto-theme.json` | Importable Power BI theme (step 1) |
| `dax-measures.dax` | The 13 measures (step 5) |
| `star-schema.md` | Model design notes |
| `power-query-steps.md` | Short-form import steps (this README is the full version) |
| `preview/*.png` | Page + model design previews (1280 × 720, not Desktop screenshots) |
| `preview/html/*.html` | Source used to render the previews |
| `../data/*.csv`, `../data/kpi_summary.json` | Verified source data |

## Chart-first rebuild
4 chart-first preview pages; see dax-measures.dax additions. Publisher: Haris Ali Paracha.

## 10/10 upgrade
`dax-measures.dax` now carries 31 `_Measures` measures: added Return 30D/90D/180D %, Rolling 30D Volatility %, Current Drawdown %, Days Down, Sharpe-like (0% Rf), Historical VaR 5 %, Correlation with BTC, Data Rows, Missing Prices. Publisher: Haris Ali Paracha. Education only — not financial advice.
