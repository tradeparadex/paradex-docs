# TradFi oracle sources

## Where they are documented

| Location | Content |
|---|---|
| `fern/pages/trading/real-world-assets.mdx` | TradFi Price Oracle page: source scores, weights by market state, equity indices section |
| `fern/pages/instruments-guide/dated-options/<asset>-usd.mdx` | Per option underlying: source table, weight tabs, worked example |

The TradFi perp pages (`instruments-guide/futures/tradfi/`) use `snippets/contractTemplate-TradFi.mdx` and list no sources.

## Facts (prod)

- Block Scholes is the 24/7 index source (score 1) on every TradFi market with an options page. It replaced Pyth's 24/7 RWA indices (PYTHOIL, GOLD, US500, US100 and the 24/7 stock feeds).
- Pyth (score 3, open hours) still prices some stocks and XAG: GOOGL, META, MSFT, MSTR, MU, SPCX, DRAM, MRVL, CRCL, EWY, INTC, XAG. ANT, NVDA, TSLA and the commodities have no open hours Pyth source.
- Binance prices closing hours too (24/7). Bybit is not an oracle source on prod.
- US500 and US100 have only Block Scholes, Hyperliquid and Lighter (plus Closing and Internal Price in closing hours).
- Check a market's live sources in Snowflake: keys of `market_details:external_prices` on the `SPOT` rows of `production.reporting_dex.oracle`.

## Gotchas

- When a source changes, update the source table, both weight tabs and both worked examples on every affected options page, and the TradFi Price Oracle page.
- Worked examples must not land exactly on half of the total score unless the page shows the averaging rule; with scores 3, 2, 1, 0.7 and 0.5 the halves used today (1.35, 1.85, 2.35, 2.85, 3.35, 4.85) cannot be hit.

## Last updated
2026-11-30
