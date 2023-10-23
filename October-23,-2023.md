# Fedimint Dev Call List

## Lightning

- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)
- [feat: vetted gateways in federations](https://github.com/fedimint/fedimint/pull/3434)
- [If a client creates a lot of invoices it will get MaxSlotsExceeded](https://github.com/fedimint/fedimint/issues/3406)
- [Leave Federation](https://github.com/fedimint/fedimint/issues/3272)
- [WIP: Add Payment Secret to Gateway](https://github.com/fedimint/fedimint/pull/3425)
- [Gateway registrations are stored on servers by `gateway_id`](https://github.com/fedimint/fedimint/pull/3389)
- [feat: gateway swap between federations](https://github.com/fedimint/fedimint/pull/3297)
- [feat: add availability check before paying lightning invoice](https://github.com/fedimint/fedimint/pull/3415)
- [Reduce client <-> gateway communication rounds for outgoing lightning payments](https://github.com/fedimint/fedimint/issues/3430)
- [feat: Support re-attempt LN invoice payment](https://github.com/fedimint/fedimint/pull/3322)


## Client

- [fix(client): retry RPC requests on `JsonRpcError::RestartNeeded`](https://github.com/fedimint/fedimint/pull/3421)
- [feat(mint-client): oob_notes_operation_id](https://github.com/fedimint/fedimint/pull/3422)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Lighting client should retry payments in refund case](https://github.com/fedimint/fedimint/issues/3405)
- [Client ecash aggregation](https://github.com/fedimint/fedimint/pull/3419)
- [fix: fedimint-cli invite-code](https://github.com/fedimint/fedimint/pull/3432)
- [Add `RestartNeeded` variant to retryable errors](https://github.com/fedimint/fedimint/issues/3410)
- [feat(client): expose BitcoinTransactionData in onchain deposit](https://github.com/fedimint/fedimint/pull/3412)

## Consensus

- [Oracle standard module](https://github.com/fedimint/fedimint/issues/3408)
- [chore: cleanup imports and exports in fedimint-core and fedimint-server](https://github.com/fedimint/fedimint/pull/3296)


## Dev env

- [Devimint should set a `FM_INVITE_CODE` env var](https://github.com/fedimint/fedimint/issues/3316)
- [feat: make replaceGitHash more usable downstream](https://github.com/fedimint/fedimint/pull/3438)
- [chore(ci): remind about updating nixpkgs-unstable as well](https://github.com/fedimint/fedimint/pull/3436)
- [chore: migrate to using Flakebox](https://github.com/fedimint/fedimint/pull/3426)
- [Remove MacOS Multipass Setup Instructions](https://github.com/fedimint/fedimint/pull/3428)
- [chore: bump nixpkgs](https://github.com/fedimint/fedimint/pull/3413)

## Release

- [Backport all devimint fixes to 0.1](https://github.com/fedimint/fedimint/issues/3387)
- [Docker: To `v` or not to `v`](https://github.com/fedimint/fedimint/issues/3409)
- [chore: update docker-compose tags to v0.1.3](https://github.com/fedimint/fedimint/pull/3433)
- [feat: support new docker compose](https://github.com/fedimint/fedimint/pull/3311)
- [fix: save output from the backport create-pr step to job outputs](https://github.com/fedimint/fedimint/pull/3427)
- [[Backport] Gateway Backport Fixes to 0.1.x](https://github.com/fedimint/fedimint/pull/3407)


## Misc

- [refactor: remove TieredMulti from MintInput and MintOutput, use single ecash notes instead](https://github.com/fedimint/fedimint/pull/3227)
- [Split `IBitcoindRpc` into separate server-side and client-side traits](https://github.com/fedimint/fedimint/issues/3331)
- [refactor: move `OperationId` to `fedimint_core`](https://github.com/fedimint/fedimint/pull/3440)
- [chore: better version-hash on dirty git builds ](https://github.com/fedimint/fedimint/pull/3439)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
- [chore(deps): bump codecov/codecov-action from 3 to 4](https://github.com/fedimint/fedimint/pull/3189)