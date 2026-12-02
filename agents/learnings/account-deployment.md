# Account deployment

## Where it is documented

New main accounts are not deployed on chain at onboarding; their first credit (a deposit through any bridge, or an incoming transfer) deploys them. The canonical explanation is the `## Account deployment` section of `fern/pages/introduction/architecture-overview/wallet-integration.mdx` (anchor `/docs/accounts/wallet-integration#account-deployment`). Short notes link to it from:

| Location | Note |
|---|---|
| `fern/pages/accounts/overview.mdx` | First deposit or transfer deploys a new account |
| `fern/pages/accounts/sub-accounts.mdx` | Fund the main account first; API returns `400 INVALID_PARENT_ACCOUNT` |
| `fern/pages/accounts/transfers.mdx` | Transfers to an account not yet deployed are allowed |
| `fern/pages/developer-portal/general-information/api-authentication.mdx` | Note after EVM onboarding, covers `/v1` and `/v2` onboarding |
| `fern/pages/developer-portal/general-information/api-quick-start.mdx` | Fund before trading or creating sub-accounts |
| `fern/pages/vaults/tutorials/create-a-vault.mdx` | VTF creation needs a deployed owner account (`INVALID_PARENT_ACCOUNT`) |
| `fern/pages/developer-portal/session-keys/create-a-session.mdx` | An account opened by its first grant: orders, leverage and RFQ return `NOT_ONBOARDED` until funded |

## Gotchas
- Anything created under a main account (sub-accounts, isolated market accounts, VTF operators) needs that main account deployed first.
- Exceptions that still deploy at onboarding: portfolio margin accounts and accounts on the legacy proxy account class.
- The `POST /onboarding` description in the REST reference comes from the synced OpenAPI spec. Change it in the API source, not in `openapi.json`.
- Until deployed, order create, batch, modify, algo create and leverage changes return `400 NOT_ONBOARDED` (REST). Over WebSocket, `order.create`, `order.create_batch` and `order.modify` return `-32602` with `NOT_ONBOARDED` in the error data. Cancels and reads still work. Accounts in `ONBOARDING_FAILED` get `VALIDATION_ERROR` instead; the page does not cover that edge case.
- `GET /v1/account/info` returns `onboarding_status` and `is_deployed`. `is_deployed` is `true` only for `ONBOARDED`; blocked accounts read `false` either way. `GET /v1/account` cannot tell an undeployed account from an empty one (zero balances, `status` `UNSPECIFIED`).
- Vale flags the past tense of "onboard" as a spelling error; reword around it.
- `fern check` fails on a missing `fern/assets/vendor-cookieconsent.bundle.js` until `yarn install` has run (its install hook generates the file).

## Last updated
2026-12-02
