# Builder Codes pages

Pages live in `fern/pages/builder-codes/` and sit in the REST API tab under a `Builder Codes` section (`/api/builder-codes/...`): Overview, Builder Approvals, Attaching a Builder to Orders, Stats and Leaderboard.

## Gotchas

- The builder fields, the approval endpoints and session grants are not in the synced OpenAPI/AsyncAPI specs, so the pages document them inline (like the MMP page). Link out once the specs include them.
- `builder_fee_rate` is a decimal fraction of notional (`"0.0005"` = 5 bps), never bps. In signatures it is scaled by 10^8 (`"0.0005"` signs as `50000`).
- Caps per market kind are set on chain by Paradex and can change. The docs give the launch value, 25 bps per kind and 12.5% of an option's premium; update it if the caps change. A rate over the cap is rejected, not clamped, and a kind whose cap is `0` refuses every builder order. The approval ceiling is at most the server's approval maximum, written as "currently `0.0025` (25 bps)" so a change to that setting needs only the number edited (here and in `session-keys/create-a-session.mdx`).
- An order with a builder is signed as `BuilderOrder` (the `Order` fields plus `builder`, `builderFeeRate`).
- A bad order signature returns 400 `VALIDATION_ERROR`, not 401.
- Revoking a session does not revoke its builder approval, and the approval cannot outlive the grant's `expiresAt`.
- Two approval routes: the session grant `builder` member, and the standalone `POST /v2/builders/approvals` (EIP-712 `BuilderApproval`, no JWT, no session limits, expiry required and at most 180 days). A standalone approval with an expiry over 180 days returns `LIMIT_INVALID`; a Stark owner gets `INVALID_SIGNATURE` there but `ACCOUNT_NOT_ELIGIBLE` on the grant route.
- Do not describe fee-share routing, feature flags or internal service names. The Paradex share of builder fees (0% at launch) is the one split the pages state.
- Planned behavior that has not shipped carries an MDX comment, `{/* TODO: ... */}`, at the top of its section. The comment does not render, but the repo is public, so it names no tickets, flags or internal systems. Remove each one when the behavior ships. Resting order cancels, `builder_fee` on fills, the cap check and `BUILDER_FEE_INVALID` have shipped.
- A session's orders may name only the builder its own grant approves (`BUILDER_NOT_APPROVED` otherwise); orders signed with the main key or a subkey can use any live approval, whichever route wrote it. List and revoke refuse a session JWT with `INVALID_TOKEN_SCOPE` and a subkey with `UNAUTHORIZED_ERROR`.
- A modify of a builder order is refused unless the order could still be placed (flag, live approval covering the rate, current cap). A `201` is not final: the server can cancel a new builder order with `BUILDER_FEES_DISABLED` or `BUILDER_FEE_INVALID`.
- A session grant or standalone approval naming a builder while builder codes are off gets `403 BUILDER_CODES_NOT_ENABLED`; `SESSIONS_DISABLED` is only for sessions, and wins when both are off. Older servers answered grants with `SESSIONS_DISABLED`, so the pages carry a TODO until that server change is live.
- Builder fees are offered on order book orders and RFQ executions, not block trades. An RFQ execute takes `builder` and `builder_fee_rate` (unsigned); the taker pays on every leg, the maker none; the rate must fit the approval and every leg's market-kind cap (the cap is checked after the 202, result on the `rfq` channel). `403 BUILDER_CODES_NOT_ENABLED` while RFQ builder fees are not available for the account.
- Builder stats are `404` when no window has 3 paying users; the leaderboard answers `200` with empty `results` once stats are computed.
- TypeScript standalone approvals: `SessionConnector.approveBuilder` (sets `issuedAt` from server time, signs, posts).
- Stats report `fees_paid` (what traders paid the builder). A window with fewer than 3 paying users reads as zeros, and the leaderboard ranks only builders with at least 3.
- Vale flags "onboarded", "undercollateralized" and "underlying's"; reword around them.
- Builder fees are withdrawn like other funds, with an on-chain Paraclear withdraw that the EVM owner signs with EIP-191 (the Paradex app does it). `@paradex/sdk` 0.12.1 does it with `Client.fromEvmOwner` + `Bridge.starkgateWithdrawCall` (to Ethereum); never `Client.fromEthSigner`, which derives a different account. `getTokenBalance`/`getMaxWithdraw` are not on that client: read `GET /v1/balance`.
- A builder session may create and execute RFQs only if its grant lists `trade:rfq`, caps nothing, and Paradex has enabled RFQs for that builder (rollout allowlist); otherwise `403 REQUEST_NOT_ALLOWED`. Its executes name only its grant's builder. Revoking the approval ends the account's sessions for that builder. Capped grants on RFQs are coming (limits applied to executes, covered sells first): mark them as coming. RFQ is enabled once per account with `POST /v1/account/paradigm/enable` from the main key; before that RFQ requests return `403 RFQ_NOT_ENABLED`. With `@paradex/sdk` 0.12.1: `app.openSession({ scopes: ['trade', 'trade:rfq'] })` and owner-only `app.enableRfq()` (owner SIWE login; `OWNER_LOGIN_NEEDS_PARADEX_APP` with injected wallets).
- `PARADEX-PRIVY-ACCESS-TOKEN` is optional and skips the minimum balance check, for tokens from Paradex's own Privy app only, when a grant or onboarding creates a new account. It is also accepted as eth parent proof on `POST /v1/onboarding`.
- List and revoke need the owner's main-key JWT from SIWE `POST /v2/auth`, and the server accepts only Paradex's own SIWE domain per env, so injected wallets show a domain-mismatch warning from a builder's origin (Privy shows no domain warning, though the user still confirms unless the app turned that off). Pages point users to Settings › Sessions › Builder approvals; a later server change lets a builder session list and revoke its own approval (no date).
- Subkeys are not supported for Builder Codes (product decision). Pages name only sessions and the main key; don't document subkey registration here.
- Prod builder fees are switched on after an initial testing period. Never print a prod date. The Paradex share of builder fees is 0% at launch and set on chain.
- Each environment's stats come from its own fills. Both endpoints answer `404` until stats are available in that environment.
- Account deployment: `onboarding_status` (`ONBOARDING`/`ONBOARDED`) and `is_deployed` on `GET /v1/account/info` `results[]`.
- Deposits for builders go through the deposit address API (`GET /v1/deposit-addresses/networks` public, `POST /v1/deposit-addresses`, `GET /v1/deposit-addresses/{id}`; session tokens accepted), never the web app's Layerswap swap routes. Networks come from `DEPOSIT_ADDRESS_NETWORKS` in Helm: prod Arbitrum, Base and Ethereum; testnet Arbitrum Sepolia only, listed as `arbitrum`.

## Last updated
2026-12-02
