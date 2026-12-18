# Markets v2 migration page

Page: `fern/pages/developer-portal/general-information/markets-v2-migration.mdx`, served at `/api/general-information/markets-v2-migration` (REST API tab, General Information, after API Best Practices).

## What it covers

How every `GET /v1/markets` and `GET /v1/markets/summary` request (each filter and combination, history included) maps to `GET /v2/markets`, `GET /v2/markets/summary`, `GET /v2/markets/summary/underlyings` and `GET /v2/markets/summary/history`, and how to rebuild the v1 fields from v2 responses. The reference pages of these endpoints come from the synced OpenAPI spec; this page links to them.

## Gotchas

- Behavior verified against the live API, keep it when editing:
  - Every v2 markets endpoint answers gzip only: `406 GZIP_REQUIRED` without `Accept-Encoding: gzip`, or with `identity` or `gzip;q=0`.
  - v2 refuses `market` (`400 INVALID_REQUEST_PARAMETER`) and takes `symbol`, at most 100. An unknown symbol or base asset is an empty `200` in v2; in v1 an unknown `market` is `404 MARKET_NOT_FOUND` on `/v1/markets` and `400` on `/v1/markets/summary`.
  - v2 accepts `symbol` together with `asset_kind` and `base_asset` (a symbol must match them too); v1 refuses `market` with filters.
  - `/v2/markets/summary` needs `asset_kind` without `symbol`, and `base_asset` with `OPTION` without `symbol`; `base_asset` applies to every kind listed. It refuses `start` and `end`. There is no `ALL`.
  - Summary rows: `delta` is never sent (use `greeks.delta`). On dated options `underlying_price`, `future_funding_rate`, `risk_free_rate` and `funding_rate` are left out; the first three come from `underlyings`, keyed by `base_asset`. `underlyings` is empty when no dated option is listed.
  - Rebuilt markets match v1 except `expiry_at` (left out when the market does not expire, v1 sends `0`) and the five funding fields, only on `PERP` and `PERP_OPTION`. Both versions list markets in symbol order.
  - Unfiltered `GET /v2/markets` carries an `ETag` and draws on the same per client budget as unfiltered `GET /v1/markets`; a `304` is not charged. Do not publish the budget's numbers.
  - History: `resolution` defaults to `1m`; `raw` matches v1. At most 5000 intervals per request.
- The prod example config values on the page are real; its `overrides` entry is illustrative (the text says so). Do not present a made up value as live data.
- The Python and TypeScript samples were run against the prod API and compared field by field with v1. Rerun that comparison after changing them.
- Vale: `gzip` and `ETag` are in `Technical/accept.txt`. Write "underlying assets" or the field name `underlyings` in code, never the plural noun in prose.

## Last updated

2026-12-18
