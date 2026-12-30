# Crypto — Why Traders Lose — Power BI Project (PBIP)

## How to open (Windows, Power BI Desktop)
1. Unzip `CryptoWhyTradersLose-PBIP.zip` anywhere (keep the folder structure; short path is best, e.g. `C:\HConsultation\`).
2. Double-click **`CryptoWhyTradersLose.pbip`** — Power BI Desktop opens the report + semantic model together.
   (If double-click does not work: Desktop → File → Open → select the `.pbip` file.
   Recent Desktop versions open PBIP directly; on older builds enable
   File → Options and settings → Options → Preview features → *Power BI Project (.pbip) save option* and the PBIR/TMDL options, then reopen.)
3. Click **Home → Refresh** once. The data is **embedded** in the model (M `#table` partitions),
   so there is no CSV path to fix and no credentials are needed.
4. Check the sanity numbers below, tweak anything you like, then
   **File → Save as → Power BI file (.pbix)** to get your real `.pbix` with data.
   Keep the PBIP folder too — it is the source-control-friendly version of the same report.

## Honest labels
- This is a genuine Power BI Project (PBIP: TMDL semantic model + PBIR report + custom theme),
  generated as text files and validated with Microsoft's `powerbi-report-author` CLI (0 errors).
  It has **not** been opened in Power BI Desktop in the build environment (Linux, no Desktop),
  so first open on your machine is the final check.
- The PNGs in `preview/` are the existing **design previews** for these pages — they match the
  PBIP pages but are **not Power BI Desktop screenshots**.
- Publisher: Haris Ali Paracha · H. Consultation. Nothing here is published live.

## Refreshing with newer data later
The embedded snapshot is dated below. To repoint a table at a CSV instead:
Transform data → select the table → Advanced Editor → replace the partition query with
`Csv.Document(File.Contents("C:\path\to\file.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.Csv])`
plus Promote Headers + type steps (see the build pack's power-query steps), keeping column names identical.

## Model
FactDailyPrice (**1,825 coin-days embedded**, 31 Dec 2025–30 Dec 2026, 5 coins; price/return/drawdown/indexed
columns kept, market-cap/volume/running-peak dropped to keep the file lean) · DimCoin · DimDate (generated) ·
FactEvidenceClaim (9 studies, deliberately disconnected from prices) · RankedReasons ·
what-if tables Leverage / TradesPerYear / FeePct (defaults 10× / 250 / 0.10% via COALESCE) ·
_Measures (**15 DAX measures** incl. the 13 from the pack). Theme: trading terminal, embedded.
Pages: Overview · Analysis · Insights (1280×720). Education only — not financial advice.

Sanity check (Coin = BTC on Overview): Period Return **−45.8%** · Max Drawdown **−55.6%** ·
Annualised Volatility **50.1%** · Buy Any Day Down **95.1%**. If the coin slicer shows nothing selected, click BTC.

## Chart-first rebuild
New Calculations page (6 charts: underwater, recovery, volatility, days >20% below peak, study evidence, leverage wipeout); report charts 3 → 9. New measures: Recovery From Trough %, $1000 End Value, Days Below Peak 20, Days Fall GT 5, Wipeout Move Chart %, Fee Drag Chart %; new StudyEvidence table + Study % measure. Preview PNGs regenerated (design previews, not Desktop screenshots). Publisher: Haris Ali Paracha. Education only — not financial advice. Not published.

## 10/10 upgrade
11 measures added to `_Measures` (31 total there; + Study % + 3 what-if = 35): lookback returns, rolling 30d volatility, current drawdown, days down, Sharpe-like, historical VaR 5%, correlation with BTC, data-quality counts. Pages/visuals unchanged (4 pages, 36 visuals); preview PNGs remain design previews of those pages. Validated: all JSON parses, every visual queryRef resolves to a model object (0 errors). Re-zipped. Publisher: Haris Ali Paracha. Education only — not financial advice. Not published.
