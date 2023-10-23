# Fedimint Dev Call List

## Lightning

- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)
- [feat: vetted gateways in federations](https://github.com/fedimint/fedimint/pull/3434)
- [If a client creates a lot of invoices it will get MaxSlotsExceeded](https://github.com/fedimint/fedimint/issues/3406)
- [Reduce client <-> gateway communication rounds for outgoing lightning payments](https://github.com/fedimint/fedimint/issues/3430)
- [Leave Federation](https://github.com/fedimint/fedimint/issues/3272)
- [WIP: Add Payment Secret to Gateway](https://github.com/fedimint/fedimint/pull/3425)
- [Gateway registrations are stored on servers by `gateway_id`](https://github.com/fedimint/fedimint/pull/3389)

## Client

- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Lighting client should retry payments in refund case](https://github.com/fedimint/fedimint/issues/3405)
- [Client ecash aggregation](https://github.com/fedimint/fedimint/pull/3419)
- [fix: fedimint-cli invite-code](https://github.com/fedimint/fedimint/pull/3432)

## Consensus

- [Oracle standard module](https://github.com/fedimint/fedimint/issues/3408)

## Devimint

- [Devimint should set a `FM_INVITE_CODE` env var](https://github.com/fedimint/fedimint/issues/3316)
- [Backport all devimint fixes to 0.1](https://github.com/fedimint/fedimint/issues/3387)

## DevOps

- [re-enable required cross ci checks](https://github.com/fedimint/fedimint/issues/3431)
- [Docker: To `v` or not to `v`](https://github.com/fedimint/fedimint/issues/3409)

## Misc

- [Delete multipass setup instructions](https://github.com/fedimint/fedimint/issues/3414)
- [refactor: remove TieredMulti from MintInput and MintOutput, use single ecash notes instead](https://github.com/fedimint/fedimint/pull/3227)
- [Split `IBitcoindRpc` into separate server-side and client-side traits](https://github.com/fedimint/fedimint/issues/3331)
- [refactor: move `OperationId` to `fedimint_core`](https://github.com/fedimint/fedimint/pull/3440)
- [chore: better version-hash on dirty git builds ](https://github.com/fedimint/fedimint/pull/3439)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
- [chore(deps): bump codecov/codecov-action from 3 to 4](https://github.com/fedimint/fedimint/pull/3189)





## Closed Issues

- [Investigate rust native DB alternatives](https://github.com/fedimint/fedimint/issues/3398)
- [Add `RestartNeeded` variant to retryable errors](https://github.com/fedimint/fedimint/issues/3410)
- [fedimint-cli/gateway-cli should show how much was pegged-in](https://github.com/fedimint/fedimint/issues/3324)
- [Support re-attempting LN invoice payment](https://github.com/fedimint/fedimint/issues/3248)
- [v0.1.x: Sometimes the gateway will give up on connecting to LND](https://github.com/fedimint/fedimint/issues/3397)
- [Release v0.1.3](https://github.com/fedimint/fedimint/issues/3400)
- [test flake: federation_should_abort_if_balance_sheet_is_negative](https://github.com/fedimint/fedimint/issues/3309)
- [Remove the reliable network layer. Neither Buffering nor maintaining the order of messages is necessary anymore.](https://github.com/fedimint/fedimint/issues/3343)
- [Switch from HBBFT to atomic broadcast abstraction based on Aleph BFT](https://github.com/fedimint/fedimint/issues/2638)


## Closed Pull Requests

- [fix: typo on `s/passhthrough/passthrough/g`](https://github.com/fedimint/fedimint/pull/3441)
- [fix: no real change here, just testing if ci still works](https://github.com/fedimint/fedimint/pull/3442)
- [feat: make replaceGitHash more usable downstream](https://github.com/fedimint/fedimint/pull/3438)
- [chore: update docker-compose tags to v0.1.3](https://github.com/fedimint/fedimint/pull/3433)
- [backport: feat(client): expose BitcoinTransactionData in onchain deposit](https://github.com/fedimint/fedimint/pull/3437)
- [chore(ci): remind about updating nixpkgs-unstable as well](https://github.com/fedimint/fedimint/pull/3436)
- [feat: gateway swap between federations](https://github.com/fedimint/fedimint/pull/3297)
- [chore: migrate to using Flakebox](https://github.com/fedimint/fedimint/pull/3426)
- [feat: support new docker compose](https://github.com/fedimint/fedimint/pull/3311)
- [[Backport releases/v0.1] feat: cargo nextest support](https://github.com/fedimint/fedimint/pull/3429)
- [fix: save output from the backport create-pr step to job outputs](https://github.com/fedimint/fedimint/pull/3427)
- [feat: add availability check before paying lightning invoice](https://github.com/fedimint/fedimint/pull/3415)
- [feat: cargo nextest support](https://github.com/fedimint/fedimint/pull/3156)
- [Remove MacOS Multipass Setup Instructions](https://github.com/fedimint/fedimint/pull/3428)
- [[Backport releases/v0.1] fix(client): retry RPC requests on `JsonRpcError::RestartNeeded`](https://github.com/fedimint/fedimint/pull/3424)
- [[Backport releases/v0.1] feat(mint-client): oob_notes_operation_id](https://github.com/fedimint/fedimint/pull/3423)
- [fix(client): retry RPC requests on `JsonRpcError::RestartNeeded`](https://github.com/fedimint/fedimint/pull/3421)
- [feat(mint-client): oob_notes_operation_id](https://github.com/fedimint/fedimint/pull/3422)
- [Backport devimint](https://github.com/fedimint/fedimint/pull/3411)
- [feat(client): expose BitcoinTransactionData in onchain deposit](https://github.com/fedimint/fedimint/pull/3412)
- [feat: Support re-attempt LN invoice payment](https://github.com/fedimint/fedimint/pull/3322)
- [refactor: remove AtomicBroadcast and FedimintConsensus](https://github.com/fedimint/fedimint/pull/3403)
- [chore: cleanup imports and exports in fedimint-core and fedimint-server](https://github.com/fedimint/fedimint/pull/3296)
- [Crane zstd incremntal test](https://github.com/fedimint/fedimint/pull/3418)
- [chore: remove `Amount::from_coins()`](https://github.com/fedimint/fedimint/pull/3416)
- [chore: bump nixpkgs](https://github.com/fedimint/fedimint/pull/3413)
- [[Backport] Gateway Backport Fixes to 0.1.x](https://github.com/fedimint/fedimint/pull/3407)
- [cleanup: remove verification cache as it is not use anymore](https://github.com/fedimint/fedimint/pull/3362)
- [cleanup: remove hbbft remnants](https://github.com/fedimint/fedimint/pull/3363)
- [fix: test db migration for AcceptedItems](https://github.com/fedimint/fedimint/pull/3361)
- [fix: prevent write conflicts with running aleph instance](https://github.com/fedimint/fedimint/pull/3393)
- [cleanup: simplify network layer, pass ReconnectPeerConnections directly to broadcast without a additional relay task](https://github.com/fedimint/fedimint/pull/3390)
- [Server mint consensus config stores denomination base instead of all denominations](https://github.com/fedimint/fedimint/pull/3401)
- [feat: `IClientConfig::to_json`](https://github.com/fedimint/fedimint/pull/3386)
- [fix: ui tags don't have a v* prefix](https://github.com/fedimint/fedimint/pull/3396)
