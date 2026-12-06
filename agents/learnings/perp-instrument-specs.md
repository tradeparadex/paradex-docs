# Perpetual instrument spec pages

## Sourcing values

- When no internal admin JSON is provided, `curl -s "https://api.prod.paradex.trade/v1/markets?market=<SYMBOL>"` gives every field except the per-market EWMA factor (`oracle_ewma_alpha`). The public `oracle_ewma_factor` is unrelated, so don't use it. AERO-USD-PERP's public value was ~0.067, not the ~3.2% the skill describes, so it isn't even constant across markets.
- If `oracle_ewma_alpha` is missing, flag `ewmaFactor` for confirmation in the PR. Tier-2 pages currently use 14%, 15%, 20% or 3%. The most recent listings (GRAM, VVV) use 14%.
- `delta1_cross_margin_params.imf_base` is the public API's equivalent of `cross_margin_params.imf_base`.

## Log

- 2026-10-07: AERO-USD-PERP added to tier-2 from the public API. `ewmaFactor` is 19%, from DB `oracle_ewma_alpha` 0.81196832 (1 − 0.812 = 18.8%, rounded). The first draft guessed 14%, so ask for the DB value before guessing.
- 2026-10-08: TradFi (also called RWA) commodity and SPCX pages had `maxFundingRate` raised from 0.5% to 1%. "RWA" and "TradFi" mean the same thing. Check live caps with `curl -s https://api.prod.paradex.trade/v1/markets` (`max_funding_rate`). Prod markets carry `tags: ["RWA"]`, so filter on that. On this date every RWA tagged perp returned 0.01, so the stock and index pages (previously 5%) were also set to 1%.
- 2026-10-08: EUR-USD-PERP delisted. Removed its page and `docs.yml` entry.
- 2026-11-13: SNDK-USD-PERP delisted. Removed its `futures/tradfi/` page and `docs.yml` entry; no other references existed. Use the `delist-perp` skill for this.
- 2026-10-08: Deleted the orphaned `futures/rwa/` folder. Commit `b0bcd2b6` copied its pages to `futures/tradfi/` instead of moving them, and later edits (e.g. `717c2e66`) went to the dead copy by mistake. `futures/tradfi/` is the only folder for RWA/TradFi perp pages.
- 2026-11-20: ANT-USD-PERP added to `futures/tradfi/` (testnet tags it `RWA`) from `https://api.testnet.paradex.trade/v1/markets?market=ANT-USD-PERP`, since it isn't on prod yet. Testnet returned `max_funding_rate` 0.05, but the page uses 1% to match the prod TradFi pages (user decision). `ewmaFactor` is 14%, matching the majority of TradFi pages (17 at 14%, 6 at 15%), since no EWMA alpha is public. New TradFi pages go in alphabetical order in `docs.yml`.
- 2026-12-03: XPL-USD-PERP, JTO-USD-PERP and KAITO-USD-PERP delisted. Removed their `futures/tier-2/` pages and `docs.yml` entries. The only other "Kaito" hits are the Kaito social score in the referral/affiliate pages, which is unrelated.
- 2026-12-03: WLFI-USD-PERP delisted. Removed its `futures/tier-2/` page and `docs.yml` entry; no other references existed.
- 2026-12-04: NET-USD-PERP added to `futures/tradfi/` (testnet tags it `RWA`) from `https://api.testnet.paradex.trade/v1/markets?market=NET-USD-PERP`. Same conventions as ANT: `maxFundingRate` 1% (testnet returned 0.05), `ewmaFactor` 14% (no public EWMA alpha, so flag for confirmation). Sorted by symbol in `docs.yml`, so NET goes before NG.
