# Dataset/oil_price_candidates (2026-10-28)

Official monthly Brent crude oil series, downloaded on 2026-10-28 to identify the source of `OIL_PRICE` by exact matching. Not a model input; no data file of the project was changed. Times are UTC (local time UTC+05:30).

## Downloads

| File | Publisher and series | URL | Downloaded (UTC) | Bytes | SHA-256 |
|---|---|---|---|---|---|
| `WorldBank_PinkSheet_CMO-Historical-Data-Monthly_downloaded_2026-10-28.xlsx` | World Bank Commodity Price Data (The Pink Sheet), sheet "Monthly Prices", column "Crude oil, Brent" ($/bbl); file header "Updated on October 02, 2026"; 1960-01 to 2026-09 | https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx (linked as the monthly historical data from https://www.worldbank.org/en/research/commodity-markets) | 2026-10-28 04:34:33 | 586,099 | `ea1c350827878ea3bbe30e3cda16a13fd3bd5b409b8458940dc94a36b5a33154` |
| `IMF_PCPS_POILBRE_USD_monthly_downloaded_2026-10-28.csv` | IMF Primary Commodity Price System (PCPS), indicator POILBRE (Brent), USD, monthly, world (G001); IMF update stamp 2026-10-06; 1992-01 to 2026-09. FRED republishes this IMF series as POILBREUSDM | https://api.imf.org/external/sdmx/2.1/data/IMF.RES,PCPS,latest/G001.POILBRE.USD.M (header `Accept: application/vnd.sdmx.data+csv;version=1.0.0`) | 2026-10-28 04:40:11 | 614,442 | `f52ca5ae549094a0ee7af40668d58aa9e4eb72ae9bfe57f7e0fb34c9b308eb86` |
| `EIA_RBRTE_Brent_spot_monthly_downloaded_2026-10-28.xls` | U.S. Energy Information Administration, "Europe Brent Spot Price FOB (Dollars per Barrel)", source key RBRTE, monthly; 1987-05 to 2026-09. FRED republishes this EIA series as MCOILBRENTEU | https://www.eia.gov/dnav/pet/hist_xls/RBRTEm.xls | 2026-10-28 04:39:24 | 55,296 | `5881bc058aa7d641dc41ef254f6991e101c952e112284f0eb5a994514b401cb7` |

**FRED copies not downloaded.** The FRED download endpoints refused every automated request from this machine on 2026-10-28 between 04:29 and 04:40 UTC (connection reset or time-out; the FRED home page itself answered): `https://fred.stlouisfed.org/graph/fredgraph.csv?id=POILBREUSDM` and `?id=MCOILBRENTEU`, the same over HTTP/1.1 and plain HTTP, `fredgraph.xlsx`, `/data/<id>.txt`, `/series/<id>/downloaddata/<id>.csv` and the ALFRED equivalent. The two FRED series were therefore taken from their publishers (IMF and EIA) instead. That the FRED copies equal the publisher series is assumed, not checked. The FRED CSVs can be saved from a browser into this folder and compared in the same way.

## Matching against OIL_PRICE

Stored series: `OIL_PRICE` of `Dataset/Modelling_Dataset_2010_2026_JAAF.xlsx`, 2010-01 to 2026-05 (197 months; identical in dataset version 2 and in the master file). Stored precision 2 decimals (184 values show 2 decimals; the others are 2-decimal values with trailing zeros). A month is an exact match when the candidate, rounded half-up to 2 decimals, equals the stored value.

| Candidate | Months compared | Exact matches | Within 0.01 | Maximum absolute difference (USD/bbl) | Mean absolute difference |
|---|---|---|---|---|---|
| World Bank Pink Sheet, "Crude oil, Brent" | 197 | 0 | 0 | 26.46 (2026-03: stored 77.24, series 103.70) | 3.26 |
| IMF PCPS POILBRE, USD (FRED POILBREUSDM) | 197 | 0 | 0 | 22.17 (2026-03: stored 77.24, series 99.41) | 3.41 |
| EIA RBRTE, monthly (FRED MCOILBRENTEU) | 197 | 0 | 0 | 25.89 (2026-03: stored 77.24, series 103.13) | 3.24 |

None matches. By sub-period, the largest absolute differences are 12.14 / 19.52 / 10.31 / 26.46 (World Bank), 11.96 / 18.57 / 13.96 / 22.17 (IMF) and 12.14 / 20.51 / 9.65 / 25.89 (EIA) for 2010–2015 / 2016–2021 / 2022–2025 / 2026-01 to 2026-05. Comparing each stored month with the series one month earlier or later also gives 0 exact matches. The other crude columns of the Pink Sheet do not match either (average of Brent, Dubai and WTI: 0 of 197, maximum 20.32; Dubai: 0, maximum 29.18; WTI: 0, maximum 30.83).

**Record (2026-10-28):** Official source not identified; values used as collected; closest official series: EIA Europe Brent Spot Price FOB, monthly (RBRTE; republished by FRED as MCOILBRENTEU), maximum difference 25.89 USD/bbl (closest by mean absolute difference, 3.24 USD/bbl; the IMF series has the smallest maximum difference, 22.17, and a mean of 3.41).
