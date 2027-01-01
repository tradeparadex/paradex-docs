# Options multi-asset documentation

## Pattern

Options instrument config pages live in `fern/pages/instruments-guide/dated-options/` with one `.mdx` file per asset (e.g. `btc-usd.mdx`, `eth-usd.mdx`, `hype-usd.mdx`, `sol-usd.mdx`, `zec-usd.mdx`, `us500-usd.mdx`). Each page follows the same table layout — product type, symbol format, base/quote/settlement currencies, settlement time, tick sizes, order limits, band factors.

The `Settlement time` row sits right after `Settlement currency`: `08:00 UTC` for crypto underlyings (BTC, ETH, HYPE, NEAR, SOL, ZEC). TradFi underlyings expire at their reference TradFi option's expiry, fixed in ET, written as `<ET> ET (<winter UTC> UTC, <summer UTC> UTC during US daylight saving time)`: 16:00 ET for US500, US100 and single stocks (ANT, META, MSTR, MU, NET, NVDA, SPCX), 14:30 ET for CL, 13:30 ET for XAU. The per underlying table is in `expiries-and-listing.mdx`; the source of truth is mono `pkg/market_asset/market/testdata/option_expiry_et.json` (US equities not listed there take 16:00 ET). The same time appears in each page's "Settlement price" bullet. Add the row and a line in that table when creating a new TradFi options page.

Sidebar entries for options are under `- section: Options` inside the Instruments Guide in `fern/docs.yml`.

## Per-asset parameter tables

Several pages use `<Tabs>` with one tab per asset (BTC, ETH, HYPE, SOL, ZEC, US500) when parameters differ per underlying. Crypto underlyings come first, TradFi (US500) last:

| Page | Section |
|---|---|
| `fern/pages/dated-options/margin-requirements.mdx` | Cross margin parameters |
| `fern/pages/risk-system/portfolio-margin.mdx` | SCAN scenario tables, Min-delta coefficients, Parameters table |

When adding a new options underlying, update the instrument config page, sidebar, margin requirements and portfolio margin. `expiries-and-listing.mdx` needs only a row in the settlement time table: strike listing is described once, by delta zone, with no per asset tabs.

## US500 specifics

- CL (Crude Oil) options were delisted when US500 options launched (with a redirect from `/trading/instruments-guide/options/cl-options` to `/trading/dated-options`), then relisted in PR #1423 (`cl-usd.mdx`). The stale redirect was removed when the CL index/settlement section was added; a redirect for a live page shadows it. CL uses the same weighted-median oracle as XAU minus Stork (Pyth, Hyperliquid, Lighter, OKX, Bybit 24/7; Binance open hours; Closing/Internal Price closing hours; total 5.7 in both states), with sources tracking the front-month WTI future.
- US500 margin parameters (cross margin and portfolio margin: SCAN scenarios, min-delta coefficients, `MIN_VOL_SHOCK_UP`) match BTC identically.
- US500 strike step sizes use the standard 4 time buckets: $25/$25/$50, $50/$50/$100, $50/$100/$250, $100/$250/$500 (ATM/Outer/Wings).
- US500 contract spec: 0.01 US500 order size increment, 100 US500 max order size, 200 US500 position limit, 40% spot and IV band factors.
- TradFi options (US500, US100, XAU) are priced off the Paradex Spot Oracle Price of the same underlying as the perp and settle at its 30-minute TWAP ending at expiry; the intro sentence of each page states both. Each instrument page has an "Index and settlement price" section listing sources, scores and open/closing hour weights (source: team spreadsheet "Paradex TradFi spot index price"). Equity indices (US500, US100) use only Pyth, Hyperliquid and Lighter as external sources (scores 1/1/0.7, all 24/7) plus Closing Price and Internal Price (0.5 each) in closing hours; XAU uses the full set (Pyth, Stork, Hyperliquid, Lighter, OKX, Bybit, Binance). The equity index case is also in the "Equity Indices Pricing" section of `fern/pages/trading/real-world-assets.mdx` (slug `/trading/tradfi-markets`).
- TradFi option pages state market hours per asset: US500/US100 follow the CME equity index futures session and XAU the CME commodity session (both Sunday 6 PM to Friday 5 PM ET, daily 5-6 PM ET break), matching `CalendarFor` in mono `pkg/market_asset/market/calendars.go`. Single stocks use the 24/5 equities session instead. Each page also carries a worked weighted-median example for open and closing hours.
- The live URL for the US500 perp page is `/trading/instruments-guide/futures/trad-fi/us500-usd-perp` (`fern/docs.yml` pins `slug: trad-fi` on the TradFi section so the dead-link check, which slugifies `TradFi` as `tradfi`, agrees with Fern).

## META specifics (first single-stock dated option)

- META (`meta-usd.mdx`, added 2026-10-01) is the first single-stock underlying to get a dated-options page — prior TradFi pages were all indices/commodities (US500, US100, XAU, CL). Its internal market config (`external_data_mapping`) references an OPRA options feed and an ESSVI vol-surface publisher, which has no public doc equivalent — confirmed with the user before writing the public-facing section that single stocks should still be documented using the same weighted-median Spot Oracle Price model as other TradFi underlyings, just with the full generic source set.
- META uses the **generic** "Source scores"/"Source weights by market state" table already at the top of `fern/pages/trading/real-world-assets.mdx` verbatim: Pyth (3, open hours only — stocks/FX score differs from the commodities/equity-index score of 1), Stork (2, open hours), Binance (1, open hours), Bybit/Hyperliquid/OKX (1 each, 24/7), Lighter (0.7, 24/7), Closing Price/Internal Price (0.5 each, closing hours). Total 9.7 open / 4.7 closing — matches the generic table exactly, so that table doubles as the single-stock default; don't assume it's commodity/index-specific.
- META market hours use the **equities (single stock)** session — 24/5, Sunday 8 PM ET to Friday 8 PM ET including pre/post-market and overnight — not the CME 23/5 session used by XAU/CL/US500/US100.
- Confirmed Pyth, Stork, Binance, Bybit, Hyperliquid, OKX and Lighter all actually list META price feeds/perpetuals via web search before writing source links — don't assume a crypto venue covers a given stock just because it covers others; verify per-symbol, since not every venue lists every "Magnificent 7" name.
- META margin params are its own (not copied from BTC/US500): cross-margin Long/Short ITM/OTM 50/35/25% (IMR), min-delta Unhedged/Hedged 0.3%/0.15% (same bucket as HYPE/SOL), `MIN_VOL_SHOCK_UP` 60% (same bucket as HYPE/SOL), strike steps $2.5/$2.5/$5 → $10/$25/$50 across the 4 time buckets.

## SPCX specifics (SpaceX, second single-stock dated option)

- SPCX (`spcx-usd.mdx`, added 2026-10-01) follows the META page exactly: generic single-stock source table (9.7 open / 4.7 closing), equities 24/5 session, same cross-margin fractions (50/35/25% IMR), min-delta 0.3%/0.15%, `MIN_VOL_SHOCK_UP` 60%. Fastest path for the next single stock is to copy `meta-usd.mdx`, swap the symbol, and change only the contract table, example prices and venue links.
- SPCX's own values: 0.001 USD tick, 1 SPCX size increment, 2,500 max order, 25,000 position limit, strike steps $0.5/$0.5/$1 → $2/$5/$10, SCAN spot shocks ±35/26.25/17.5/8.75%.
- Source coverage verified on 2026-10-01: Pyth (`hermes.pyth.network/v2/price_feeds?query=SPCX&asset_type=equity` returns `Equity.US.SPCX/USD`), Stork (`data.stork.network/assets/SPCXUSD` returns 200), plus Binance/Bybit SPCXUSDT, OKX SPCX-USDT-SWAP, Hyperliquid `xyz:SPCX` and Lighter. The Hermes query is a quick way to check Pyth coverage for a stock.
- The live `portfolio-margin-config` endpoint is the source of truth for Scenario tabs and min-delta rows. On 2026-10-02 the META, US100 and XAU tabs had drifted from it and were regenerated from the endpoint. META now uses the HYPE ladder (±28/21/14/7%, tails 21.21/42.42/28/14/3.5/1.56/0.88/0.56%). US100 and XAU are asymmetric: +14/+10.5/+8/+4% up, −4/−8/−12/−16% down, with tails 18/36/24/12/6/4/3/2.4%. SPCX isn't on the endpoint yet, so its tab comes from the SQL; re-check it after launch.

## MU and MSTR specifics (third and fourth single-stock dated options)

- MU (`mu-usd.mdx`) and MSTR (`mstr-usd.mdx`), added 2026-10-06, copy `spcx-usd.mdx`: generic single-stock source table (9.7 open / 4.7 closing), equities 24/5 session. Source coverage verified on 2026-10-06 through the Pyth Hermes query, Stork `/assets/{MU,MSTR}USD` (200), the Binance/Bybit `*USDT` tickers, OKX `*-USDT-SWAP`, Hyperliquid `xyz:` meta and the Lighter `orderBooks` API.
- Both are in the **90%** `MIN_VOL_SHOCK_UP` bucket (with ZEC/CL), and their SCAN vol shocks are +96% / -52.8%, not the +64% / -35.2% used by META/SPCX.
- MU: 0.01 USD tick, 0.1 MU size increment, 250 max order, 2,500 position limit. Cross margin IMR Long ITM/Short ITM/Short OTM 80/60/40%. Min-delta 5% / 2.5%, ten times higher than any other asset. The value looks like a typo, but the live endpoint (`0.05` / `0.025`) confirms it. Strike steps $5/$5/$10 → $20/$50/$100. Spot shocks ±59/44.25/29.5/14.75%.
- MSTR: 0.001 USD tick, 1 MSTR size increment, 2,500 max order, 25,000 position limit. Cross margin 55/40/27.5%. Min-delta 0.5% / 0.25% (same as ZEC/CL). Strike steps $2.5/$2.5/$5, $2.5/$2.5/$5, $5/$5/$10, $10/$10/$20. Spot shocks ±38/28.5/19/9.5%.
- On 2026-10-06 the US100 and XAU Scenario tabs had drifted again and were regenerated from the endpoint. Both now use the symmetric BTC/US500 ladder (±14/10.5/7/3.5%) with tails 10.61/21.21/14/7/1.75/0.78/0.44/0.28%. The asymmetric ladder recorded under SPCX on 2026-10-02 is out of date.

## NVDA specifics (fifth single-stock dated option)

- NVDA (`nvda-usd.mdx`, added 2026-11-13) copies `meta-usd.mdx`: generic single-stock source table (9.7 open / 4.7 closing), equities 24/5 session, 16:00 ET settlement. All seven external sources verified for NVDA on 2026-11-13 (Pyth Hermes, Stork, Binance/Bybit `NVDAUSDT`, OKX `NVDA-USDT-SWAP`, Hyperliquid `xyz:NVDA`, Lighter). NVDA trades around $167.
- NVDA values: 0.001 USD tick, 1 NVDA size increment, 20 USD min order, 2,000 max order, 20,000 position limit, 150 open orders, 50% spot/IV bands. Cross margin 50/35/25% (same as META/SPCX). Min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%. SCAN spot shocks ±33/24.75/16.5/8.25% (a 1.1x scale of the HYPE/META ladder), vol +64%/-35.2%, tails 25/50/33/16.5/4.13/1.83/1.03/0.66%.
- The listing SQL had `strike_steps = '{}'` (the market uses `delta_strikes` and an eSSVI publisher with autolist), so NVDA lists by delta zone.
- NVDA wasn't on the live `portfolio-margin-config` endpoint at writing, so its SCAN tab comes from the SQL; re-check after launch.
- The `.claude/skills/add-dated-option` skill captures this workflow.

## ANT specifics (sixth single-stock dated option)

- ANT (Anthropic, `ant-usd.mdx`, added 2026-11-24) copies `nvda-usd.mdx` with **OKX dropped**: OKX has no `ANT-USDT-SWAP`. Pyth (`Equity.US.ANT/USD`), Stork, Binance/Bybit `ANTUSDT`, Hyperliquid `xyz:ANT` and Lighter all list it. Totals are therefore **8.7 open / 3.7 closing**, not the generic 9.7 / 4.7. ANT trades around $85.6. The ANT perp page already existed.
- Values: 0.001 USD tick, 1 ANT increment, 20 USD min order, 5,000 max order, 50,000 position limit, 150 open orders, 50% bands. Cross margin 50/35/25% (IMR), min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%. SCAN uses the NEAR ladder (±32/24/16/8%, tails 24.24/48.48/32/16/4/1.78/1/0.64%); ANT was already on the live endpoint and matched the SQL.
- The SQL had `strike_steps = '{}'` and the user said to skip strikes, so ANT has no strike step tab in `expiries-and-listing.mdx`.

## NET specifics (seventh single-stock dated option)

- NET (Cloudflare, `net-usd.mdx`, added 2026-12-04) copies `nvda-usd.mdx` with **Stork dropped**: Stork has no NET feed (the user confirmed; its `/assets/` pages return 200 for any symbol, so that URL check proves nothing). Sources: Block Scholes, Binance, Hyperliquid, OKX, Lighter, plus Closing/Internal Price in closing hours. Totals **4.7 open / 5.7 closing**. Pyth, Binance, Bybit, OKX, Hyperliquid and Lighter list NET; the Pyth Hermes `query=NET` also returns ANET (Arista) first, so match on `display_symbol` exactly. NET trades around $361.
- Values: 0.01 USD tick, 0.1 NET increment, 20 USD min order, 1,000 max order, 10,000 position limit, 150 open orders, 50% bands. Cross margin 55/40/27.5% (same as MSTR). Min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%. SCAN spot shocks ±39/29.25/19.5/9.75%, vol +96%/-52.8%, tails 29.55/59.09/39/19.5/4.88/2.17/1.22/0.78%. NET was already on the live endpoint and matched the SQL.
- `strike_steps = '{}'` again, so no strike step tab in `expiries-and-listing.mdx`.

## NEAR specifics (crypto dated option)

- NEAR (`near-usd.mdx`, added 2026-10-07) copies the short crypto template (`sol-usd.mdx`/`hype-usd.mdx`/`zec-usd.mdx`): contract table plus margin links, no "Index and settlement price" section. NEAR sits alphabetically among the crypto tabs (after HYPE, before SOL) on every per-asset page and in `fern/docs.yml`.
- NEAR values: 0.0001 USD tick, 10 NEAR size increment, 50,000 max order, 500,000 position limit, 50% spot and IV band factors. Cross margin IMR Long ITM/Short ITM/Short OTM 50/35/25% (same as META/SPCX). Min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60% (HYPE/SOL bucket). Strike steps $0.1/$0.1/$0.2, $0.2/$0.2/$0.4, $0.2/$0.4/$1, $0.4/$1/$2. SCAN spot shocks ±32/24/16/8%, vol +64%/-35.2%, tails 24.24/48.48/32/16/4/1.78/1/0.64%.
- NEAR was already on the live `portfolio-margin-config` endpoint when the docs were written, and it matched the SQL. On 2026-10-07 every existing Scenario tab and min-delta row matched the endpoint, with no drift.

- Strike listing on `expiries-and-listing.mdx` (rewritten 2026-12-07) documents only the delta zone method (mono `market-deployer-v2/marketcoverage/delta_strikes.go`): fixed strike counts per zone (8 ATM, then 8 outer, 3 wing, 1 tail per side), steps rounded to 1/2/5 x 10^n with a floor of 1.5% x spot x ATM IV, set once per expiry and reset only past a 2.5x drift. The per asset `strike_steps` tabs were removed on purpose, since bases are migrating off that method; do not add them back. Prod runs the listing every hour (`STRIKE_COVERAGE_HOURS_UTC` in mono `infra/helm/paradex/environments/prod-backend.yaml`).

## STRK specifics (crypto dated option)

- STRK (`strk-usd.mdx`, added 2026-12-07) copies the short crypto template (`sol-usd.mdx`): contract table plus margin links. It sits between SOL and ZEC on every per-asset page and in `fern/docs.yml`. The STRK perp page already existed.
- Values: 0.00001 USD tick, 10 STRK increment, 20 USD min order, 5,000,000 max order, 50,000,000 position limit, 150 open orders, 50% bands. Cross margin 50/35/25% (IMR), same as NEAR. Min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%. SCAN uses the HYPE/META ladder (±35/26.25/17.5/8.75%, vol +64%/-35.2%, tails 26.52/53.03/35/17.5/4.38/1.94/1.09/0.7%). STRK was already on the live endpoint and matched the SQL.
- `strike_steps = '{}'` again, so no strike step tab in `expiries-and-listing.mdx`.
- The `fern` CLI wasn't on PATH in this environment, so `fern check` was not run; `vale` passed on the new page.

## LLY and TSLA specifics (eighth and ninth single-stock dated options)

- LLY (`lly-usd.mdx`) and TSLA (`tsla-usd.mdx`), added 2026-12-09 from the 16 underlying `prod_options_all.sql` batch (the other 14 were skipped on purpose; AAPL, AMD, AMZN, COIN, CRWD, DELL, DRAM, GOOGL, HOOD, MRNA, MRVL, MSFT, PLTR, SNDK are already on the live margin endpoint). Both copy `net-usd.mdx`.
- Oracle sources: LLY comes from the user's perp listing SQL (`market_mapping`: Binance, Bybit, OKX, Hyperliquid, Block Scholes spot, Stork `LLY_24_5`, no Lighter; Bybit left out of the page, as on NVDA). TSLA (confirmed by the user): Stork and Block Scholes spot, perps on OKX, Bybit, Hyperliquid, Lighter and Binance. Its page uses the NVDA source set (Bybit left out). Venue checks on 2026-12-09: TSLA is on Binance, Bybit, OKX, Hyperliquid (`xyz:TSLA`) and Lighter; LLY is on the same but **not Lighter**. Pyth returns both symbols but has no open hours feed for them (see tradfi-oracle-sources). Totals: TSLA 6.7 open (Stork 2) / 5.7 closing; LLY 6 open (Stork 2) / 5 closing.
- TSLA: 0.01 USD tick, 0.1 increment, 1,000 max order, 10,000 position limit. Cross margin 50/35/25%. SCAN spot shocks ±34/25.5/17/8.5%, tails 25.76/51.52/34/17/4.25/1.89/1.06/0.68%. LLY: 0.1 USD tick, 0.1 increment, 250 max order, 2,500 position limit. Cross margin 40/30/20%. SCAN ±30/22.5/15/7.5%, tails 22.73/45.45/30/15/3.75/1.67/0.94/0.6%. Both: min 20 USD order, 150 open orders, 50% bands, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, vol +64% / -35.2%. Both match the live endpoint.
- `strike_steps = '{}'`, so no strike step tabs. Perp pages already existed.
- `fern` CLI wasn't on PATH, so `fern check` was not run; `vale` passed.

## AAPL and SNDK specifics (tenth and eleventh single-stock dated options)

- AAPL (`aapl-usd.mdx`) and SNDK (`sndk-usd.mdx`), added 2026-12-10 from the same `prod_options_all.sql` batch. Both copy `tsla-usd.mdx` (NVDA source set: Stork 2 open hours, Block Scholes, Binance, Hyperliquid, OKX 1 each, Lighter 0.7, Closing/Internal Price; 6.7 open / 5.7 closing). Bybit is left off the pages even where the perp mapping has it.
- AAPL sources come from the user's perp listing SQL (Stork `AAPL_24_5`, Block Scholes spot, perps on Binance, Bybit, OKX, Hyperliquid, Lighter). SNDK had no mapping file, so its sources are an **assumption** (all venues list it on 2026-12-10); confirm with the team.
- AAPL: 0.01 USD tick, 0.1 increment, 1,000 max order, 10,000 position limit. Cross margin 40/30/20%, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±27/20.25/13.5/6.75%, vol +64% / -35.2%, tails 20.45/40.91/27/13.5/3.38/1.5/0.84/0.54%.
- SNDK: 0.01 USD tick, 1 increment, 2,500 max order, 25,000 position limit. Cross margin 55/40/27.5%, min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN ±39/29.25/19.5/9.75%, vol +96% / -52.8% (the NET ladder). Both match the live endpoint.
- Both perp pages already existed; `strike_steps = '{}'`, so no strike step tabs.

## MSFT specifics (twelfth single-stock dated option)

- MSFT (`msft-usd.mdx`, added 2026-12-11) copies `meta-usd.mdx` with the full generic source set including Pyth (3, open hours) and Stork (9.7 open / 5.7 closing). The sources are an **assumption**: no mapping SQL was given, Pyth lists MSFT (see tradfi-oracle-sources) and all venues list it (Binance, OKX, Hyperliquid `xyz:MSFT`, Lighter on 2026-12-11). Confirm with the team.
- Values: 0.1 USD tick, 0.1 increment, 500 max order, 5,000 position limit (same contract table as META). Cross margin 40/30/20%, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±28/21/14/7% (HYPE/META ladder), vol +64% / -35.2%, tails 21.21/42.42/28/14/3.5/1.56/0.88/0.56%. Matches the live endpoint.

## AMD specifics (thirteenth single-stock dated option)

- AMD (`amd-usd.mdx`, added 2026-12-14) copies `aapl-usd.mdx` (NVDA source set: Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; 6.7 open / 5.7 closing). Sources are inferred from the AMD perp mapping in the user's listing SQL (Stork `AMD_24_5`, Block Scholes spot, perps on Binance, OKX, Hyperliquid, Lighter; no Bybit). Pyth isn't in the known Pyth stock list, so it is not used.
- Values: 0.1 USD tick, 0.1 increment, 500 max order, 5,000 position limit. Cross margin 50/35/25%, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±35/26.25/17.5/8.75% (STRK ladder), vol +64% / -35.2%, tails 26.52/53.03/35/17.5/4.38/1.94/1.09/0.7%. Matches the live endpoint.

## AMZN specifics (fourteenth single-stock dated option)

- AMZN (`amzn-usd.mdx`, added 2026-12-15) copies `aapl-usd.mdx` (NVDA source set, 6.7 open / 5.7 closing), inferred from the AMZN perp mapping in the user's listing SQL (Stork `AMZN_24_5`, Block Scholes spot, perps on Binance, Bybit, OKX, Hyperliquid, Lighter; Bybit left off the page).
- Values: 0.01 USD tick, 1 AMZN increment, 1,000 max order, 10,000 position limit. Cross margin 40/30/20%, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN identical to AAPL (±27/20.25/13.5/6.75%, tails 20.45/40.91/27/13.5/3.38/1.5/0.84/0.54%). Matches the live endpoint.

## BB and NKE specifics (fifteenth and sixteenth single-stock dated options)

- BB (`bb-usd.mdx`) and NKE (`nke-usd.mdx`), added 2026-12-16 from `option-BB_NIKE_dec-16.sql`, with sources taken from the BB and NKE perp mapping SQL. BB uses the NVDA source set (Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; 6.7 open / 5.7 closing). Binance's BB perp is `BBXUSDT` (`BBUSDT` is a different token). NKE has no Block Scholes, Hyperliquid or Lighter in its mapping, so its sources are Pyth (3, open hours, from the mapping's Pyth entry), Stork (2, open hours), Binance and OKX (1, 24/7): 7 open / 3 closing. Bybit left off both, as elsewhere. Pyth's Hermes API lists `Equity.US.NKE/USD`, so the NKE Pyth source is verified.
- BB: 0.001 USD tick, 10 BB increment, 25,000 max order, 250,000 position limit. Cross margin 40/30/20% (MMR 20/15/10%), SCAN ±30/22.5/15/7.5%, tails 22.73/45.45/30/15/3.75/1.67/0.94/0.6%.
- NKE: 0.01 USD tick, 1 NKE increment, 10,000 max order, 100,000 position limit. Cross margin 35/25/17.5% (MMR 17.5/12.5/8.75%), SCAN ±25/18.75/12.5/6.25%, tails 18.94/37.88/25/12.5/3.12/1.39/0.78/0.5%.
- Both: 20 USD min order, 150 open orders, 50% bands, min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, vol +64% / -35.2%. Neither was on the live margin endpoint at writing, so the SCAN tabs come from the SQL; re-check after launch. `strike_steps = '{}'`, so no strike tabs. Both perp pages were added in PR #1574.

## GOOGL specifics (seventeenth single-stock dated option)

- GOOGL (`googl-usd.mdx`, added 2026-12-17) copies `msft-usd.mdx` (full generic source set including Pyth: 9.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption**: no GOOGL perp mapping SQL was given. Pyth (`GOOGL` in Hermes), Binance, Bybit, OKX, Hyperliquid (`xyz:GOOGL`) and Lighter all list it on 2026-12-17; Stork's page URL returns 200 for any symbol, so it proves nothing. Confirm with the team. The worked example prices are MSFT's shifted to about $270 (GOOGL traded around $269.4).
- Values: 0.01 USD tick, 1 GOOGL increment, 20 USD min order, 1,000 max order, 10,000 position limit, 150 open orders, 50% bands. Cross margin 30/20/15% (MMR 15/10/7.5%), min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±19/14.25/9.5/4.75%, vol +64% / -35.2%, tails 14.39/28.79/19/9.5/2.38/1.06/0.59/0.38%. SCAN matches the live endpoint.
- The SQL's `max_tenor_days` is 30 for this batch and 200 for BB/NKE; the docs do not state it. `strike_steps = '{}'`, so no strike tabs. Perp page already existed.

## PLTR specifics (eighteenth single-stock dated option)

- PLTR (`pltr-usd.mdx`, added 2026-12-17) copies `sndk-usd.mdx` (NVDA source set: Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; 6.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no PLTR perp mapping SQL): Pyth lists PLTR in Hermes, but PLTR is not in the known open hours Pyth list in tradfi-oracle-sources, so it is left out. Binance, Bybit, OKX, Hyperliquid (`xyz:PLTR`) and Lighter list it on 2026-12-17. Example prices are SNDK's shifted to about $186 (PLTR traded around $186.3). Confirm with the team.
- Values: 0.01 USD tick, 1 PLTR increment, 20 USD min order, 2,500 max order, 25,000 position limit, 150 open orders, 50% bands. Cross margin 55/40/27.5% (MMR 27.5/20/13.75%), min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN ±38/28.5/19/9.5%, vol +96% / -52.8%, tails 28.79/57.58/38/19/4.75/2.11/1.19/0.76%. Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## DELL specifics (nineteenth single-stock dated option)

- DELL (`dell-usd.mdx`, added 2026-12-18) copies `pltr-usd.mdx` (NVDA source set without Pyth: Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; 6.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no DELL perp mapping SQL). Pyth, Binance, Bybit, OKX, Hyperliquid (`xyz:DELL`) and Lighter list DELL on 2026-12-18; Pyth is left out as for PLTR. Example prices are PLTR's shifted to about $335 (DELL traded around $335.4). Confirm with the team.
- Values: 0.01 USD tick, 1 DELL increment, 20 USD min order, 1,000 max order, 10,000 position limit, 150 open orders, 50% bands. Cross margin 55/40/27.5% (MMR 27.5/20/13.75%), min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN ±39/29.25/19.5/9.75% (the SNDK ladder), vol +96% / -52.8%, tails 29.55/59.09/39/19.5/4.88/2.17/1.22/0.78%. Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## MRVL specifics (twentieth single-stock dated option)

- MRVL (`mrvl-usd.mdx`, added 2026-12-22) copies `googl-usd.mdx` (full generic source set including Pyth: 9.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no MRVL perp mapping SQL); MRVL is on the known open hours Pyth list in tradfi-oracle-sources, and Pyth, Binance, Bybit, OKX, Hyperliquid (`xyz:MRVL`) and Lighter list it on 2026-12-22. Example prices are GOOGL's shifted to about $173 (MRVL traded around $173). Confirm with the team.
- Values: 0.01 USD tick, 1 MRVL increment, 20 USD min order, 2,500 max order, 25,000 position limit, 150 open orders, 50% bands. Cross margin 55/40/27.5% (MMR 27.5/20/13.75%), min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN identical to DELL and SNDK (±39/29.25/19.5/9.75%, vol +96% / -52.8%, tails 29.55/59.09/39/19.5/4.88/2.17/1.22/0.78%). Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## CRWD specifics (twenty first single-stock dated option)

- CRWD (`crwd-usd.mdx`, added 2026-12-23) copies `lly-usd.mdx` (Stork, Block Scholes, Binance, Hyperliquid, OKX; no Lighter; 6 open / 5 closing). Values come from `prod_options_all.sql`. Sources match the live CRWD spot oracle (`production.reporting_dex.oracle`, 2026-12-15 to 2026-12-23): Lighter's `orderBooks` API has no CRWD on 2026-12-23, while Pyth lists it but it is not on the known open hours Pyth list, so it is left out. Binance, Bybit, OKX and Hyperliquid (`xyz:CRWD`) list it. Example prices are LLY's shifted to about $251 (CRWD traded around $251.7).
- Values: 0.01 USD tick, 1 CRWD increment, 20 USD min order, 2,000 max order, 20,000 position limit, 150 open orders, 50% bands. Cross margin 50/35/25% (MMR 25/17.5/12.5%), min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±32/24/16/8% (the NEAR ladder), vol +64% / -35.2%, tails 24.24/48.48/32/16/4/1.78/1/0.64%. Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## COIN specifics (twenty second single-stock dated option)

- COIN (`coin-usd.mdx`, added 2026-12-24) copies `dell-usd.mdx` (Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; no Pyth; 6.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no COIN perp mapping SQL). Pyth lists COIN but it is not on the known open hours Pyth list. Binance, Bybit, OKX, Hyperliquid (`xyz:COIN`) and Lighter (exact symbol `COIN`; a substring match also hits other tokens) list it on 2026-12-24. Example prices are DELL's shifted to about $98.5 (COIN traded around $98.5). Confirm with the team.
- Values: 0.01 USD tick, 1 COIN increment, 20 USD min order, 2,500 max order, 25,000 position limit, 150 open orders, 50% bands. Cross margin 55/40/27.5% (MMR 27.5/20/13.75%), min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN identical to DELL, MRVL and SNDK (±39/29.25/19.5/9.75%, vol +96% / -52.8%). Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## MRNA specifics (twenty third single-stock dated option)

- MRNA (`mrna-usd.mdx`, added 2026-12-28) copies `coin-usd.mdx` (Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; no Pyth; 6.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no MRNA perp mapping SQL). Pyth lists MRNA but it is not on the known open hours Pyth list. Binance, Bybit, OKX, Hyperliquid (`xyz:MRNA`) and Lighter list it on 2026-12-28. Example prices are COIN's shifted to about $249 (MRNA traded around $249.1). Confirm with the team.
- Values: 0.01 USD tick, 1 MRNA increment, 20 USD min order, 2,500 max order, 25,000 position limit, 150 open orders, 50% bands. MRNA has the **highest** cross margin of any underlying: IMR 95/70/47.5% (MMR 47.5/35/23.75%). Min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, vol +96% / -52.8%.
- MRNA's SCAN ladder is unlike the others: spot shocks ±66/49.5/33/16.5%, and the two downside tails have weights 50% (-66%) and **100%** (-33%) instead of a fraction; upside tails 66/33/8.25/3.67/2.06/1.32%. Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## HOOD specifics (twenty fourth single-stock dated option)

- HOOD (`hood-usd.mdx`, added 2026-12-29) copies `mrna-usd.mdx` (Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; no Pyth; 6.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources are an **assumption** (no HOOD perp mapping SQL). Pyth lists HOOD but it is not on the known open hours Pyth list. Binance, Bybit, OKX, Hyperliquid (`xyz:HOOD`) and Lighter list it on 2026-12-29. Example prices are MRNA's shifted to about $74 (HOOD traded around $74). Confirm with the team.
- Values: 0.01 USD tick, 1 HOOD increment, 20 USD min order, 5,000 max order, 50,000 position limit, 150 open orders, 50% bands. Cross margin 50/35/25% (MMR 25/17.5/12.5%), min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN identical to AMD (±35/26.25/17.5/8.75%, vol +64% / -35.2%, tails 26.52/53.03/35/17.5/4.38/1.94/1.09/0.7%). Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## DRAM specifics (twenty fifth single-stock dated option)

- DRAM (`dram-usd.mdx`, added 2026-12-29) copies `mrvl-usd.mdx` (full generic source set including Pyth: 9.7 open / 5.7 closing). Values come from `prod_options_all.sql`. Sources match the live DRAM spot oracle (`production.reporting_dex.oracle`, 2026-12-19 to 2026-12-29): Pyth and Stork in open hours, Closing and Internal Price in closing hours, and Block Scholes, Binance, Hyperliquid (`xyz:DRAM`), OKX and Lighter in both. DRAM is an ETF (Roundhill Memory ETF), not a single stock. Example prices are MRVL's shifted to about $40 (DRAM traded around $40.2).
- Values: 0.01 USD tick, 1 DRAM increment, 20 USD min order, 10,000 max order, 100,000 position limit, 150 open orders, 50% bands. Cross margin 60/45/30% (MMR 30/22.5/15%), min-delta 0.5% / 0.25%, `MIN_VOL_SHOCK_UP` 90%, SCAN ±41/30.75/20.5/10.25%, vol +96% / -52.8%, tails 31.06/62.12/41/20.5/5.13/2.28/1.28/0.82%. Matches the live endpoint. `strike_steps = '{}'`, so no strike tabs.

## XAG specifics (twenty seventh dated option)

- XAG (`xag-usd.mdx`, added 2027-01-02) copies `mrvl-usd.mdx` for the source table (Pyth, Stork, Block Scholes, Binance, Hyperliquid, OKX, Lighter; 9.7 open / 5.7 closing) with the CME commodity session text from `xau-usd.mdx`. Values come from the **testnet** API (markets and `portfolio-margin-config`), not the prod SQL. Sources are an **assumption**: XAG is on the known open hours Pyth list (feed `Metal.XAG/USD`, link `https://app.pyth.com/explore/Metal.XAG%2FUSD`), Binance `XAGUSDT`, OKX and Lighter list `XAG`, and Hyperliquid calls it `xyz:SILVER`. Example prices are about $42.3. Confirm with the team.
- Values: 0.01 USD tick, 1 XAG increment, 20 USD min order, 10,000 max order, 100,000 position limit, 150 open orders, 50% bands. Settlement is **13:25 ET** (18:25 UTC, 17:25 UTC in US daylight saving time), read from testnet expiry timestamps; XAU is 13:30 ET and XCU 13:00 ET. Cross margin 40/30/20% (MMR 20/15/10%), min-delta 0.3% / 0.15%, `MIN_VOL_SHOCK_UP` 60%, SCAN ±26/19.5/13/6.5%, vol +64% / -35.2%, tails 19.7/39.39/26/13/3.25/1.44/0.81/0.52%. No strike step config was read from testnet, so no strike tabs.

## Gotchas

- Portfolio Margin SCAN scenarios (spot shocks, vol shocks, tail weights) are sourced from the live endpoint `https://api.prod.paradex.trade/v1/system/portfolio-margin-config`. Each asset has its own spot-shock ladder and tail weights (e.g. BTC/US500 ±14/10.5/7/3.5%, ETH ±16/12/8/4%, SOL ±24/18/12/6%, HYPE/META ±28/21/14/7%); do not assume two assets match. Regenerate every tab from the JSON when updating. As of 2026-10-07 the endpoint returns BTC, CL, ETH, HYPE, META, MSTR, MU, NEAR, SOL, SPCX, US100, US500, XAU and ZEC.
- SOL uses the same strike step sizes and SCAN vol shocks as HYPE, but its own spot shocks, tail weights, and cross-margin fractions (Long ITM 25%, Short ITM 18%, Short OTM 12%).
- The Mark Price reference-exchange table (`fern/pages/dated-options/mark-price.mdx`) only lists BTC, ETH, and HYPE; SOL and US500 are not listed there.
- The Portfolio Margin `Parameters` section at the bottom of `portfolio-margin.mdx` contains constants that are mostly shared across assets; `MIN_VOL_SHOCK_UP` and `HEDGED_MARGIN_FACTOR` are the exceptions (HYPE/SOL = 60% / 1.5% vs BTC/ETH/US500 = 40% / 1%).
- Min-delta coefficients (Unhedged / Hedged Margin Factor) as of 2026-10-02: BTC, ETH, US500, US100, XAU 0.2% / 0.1%; HYPE, NEAR, SOL, STRK, META, SPCX, LLY, TSLA, AAPL, MSFT, AMD, AMZN 0.3% / 0.15%; ZEC, CL, MSTR, NET, SNDK 0.5% / 0.25%; MU 5% / 2.5%. Raw config values convert ×100 (`0.002` → 0.2%). When changing them, also recompute the BTC example calculation below the table.
- ZEC options are present on `main` as of 2026-09-22 (instrument page, sidebar entry, margin requirements tab, portfolio margin SCAN tab and min-delta row) even though an earlier note recorded their removal. Check the live files rather than trusting this file for ZEC status.

## Last updated

2026-12-17
