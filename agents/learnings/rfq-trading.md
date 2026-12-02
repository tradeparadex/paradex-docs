# RFQ Trading page

Page: `fern/pages/trading/rfq.mdx`, served at `/trading/rfq` (Trading tab, listed after Trading Fees in `docs.yml`). It is the canonical home for RFQ: value for takers, how an RFQ works, taker setup (app and API), and market maker onboarding through Paradigm.

## Gotchas

- RFQs on Paradex are powered by Paradigm (the enable route is `POST /v1/account/paradigm/enable`). Makers quote through Paradigm, not the Paradex API, so the maker section links out to `docs.paradigm.co` (onboarding, RFQ API) instead of documenting Paradigm's API.
- RFQ trading can only be enabled from the main account. Undeployed accounts get `NOT_ONBOARDED` on every RFQ route.
- Until RFQ is enabled, create, execute, list and market data (BBO) return `403 RFQ_NOT_ENABLED`. Listed on the RFQ page and in Session Key Scopes.
- RFQ market data has two kinds of prices. `best_bid_price` / `best_ask_price` are indicative, built from the legs' order books, and are not maker quotes. `best_executable_*` are the best open maker quotes, the prices an execute fills at, and only the RFQ's creator sees them. Never describe the indicative fields as quotes.
- Any side with no value is omitted from the market data response (strategy and legs), never `0`.
- Create and execute are asynchronous: results arrive on the private `rfq` WebSocket channel. Execute is a Fill or Kill taker limit order.
- Makers always quote both directions. A taker can commit an RFQ to one side, which holds less collateral. An account can hold only one two way RFQ open at a time.
- Fee facts (taker 0%, maker standard fee, Multi-leg Fee Discount) live on `trading-fees.mdx` in `## RFQ Fees`; MMP coverage of RFQ legs lives in the MMP page "RFQ and block trades" section. Link to those instead of restating details.
- The "Connect your Paradex account" maker step is general. Update it if Paradex publishes a specific linking flow for Paradigm desks.

## Patterns

- API reference links use `/api/prod/rfqs/<operationId>` (e.g. `/api/prod/rfqs/rfq-enable`). The internal link check rejects `/ws/web-socket-channels/...` URLs (it expects `/ws/websocket-channels`), so link WebSocket channels via `/ws/general-information/subscription-channels`.
- Cross links point to this page from `## RFQ Fees` on Trading Fees and from "RFQ and block trades" on the MMP page.

## Last updated

2026-12-02
