​
## Client
​
- [Client state machine failure and retry abstraction](https://github.com/fedimint/fedimint/issues/3530)
- [Derive root secret that is actually used using federation id ](https://github.com/fedimint/fedimint/issues/3508)
- [Save root secret hash in DB](https://github.com/fedimint/fedimint/issues/3504)
- [Client detects being offline](https://github.com/fedimint/fedimint/issues/3496)
- [Client should have API for storing arbitrary KV pairs](https://github.com/fedimint/fedimint/issues/3507)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [secret derivation](https://github.com/fedimint/fedimint/issues/1477#issuecomment-1789187386)
- [Review and fix retry behavior of all state machines](https://github.com/fedimint/fedimint/pull/3516)
- [fix: make sure we consider a transaction rejected only if it is actually invalid](https://github.com/fedimint/fedimint/pull/3524)
- [feat: give ClientModule access to the final Client ](https://github.com/fedimint/fedimint/pull/3510)
- [feat: trait for NotesSelection in OOB spend](https://github.com/fedimint/fedimint/pull/3490)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
- [WIP: new backup/recovery API](https://github.com/fedimint/fedimint/pull/3008)
- [feat: Add Preimage Authentication to Gateway](https://github.com/fedimint/fedimint/pull/3425)

## Lightning

- [Have gateway call get_info on startup](https://github.com/fedimint/fedimint/issues/3526)
- [gateway logging](https://github.com/fedimint/fedimint/issues/3477#issuecomment-1789243661)
- [gateway bug](https://github.com/fedimint/fedimint/issues/3478)
- [DO NOT MERGE: feat(dbtool): dump state machines](https://github.com/fedimint/fedimint/pull/3492)
- [feat: match node network to the gateway configuration](https://github.com/fedimint/fedimint/pull/3488)

## UI

- [Wrong esplora URL being used when a custom one was set](https://github.com/fedimint/fedimint/issues/3525)
- [Allow guardians to set custom `client_default_bitcoin_rpc` during setup](https://github.com/fedimint/fedimint/issues/3531)
- [Whenever `ConfigGenApi::state` is changed, log this change at `INFO` level](https://github.com/fedimint/fedimint/issues/3499)
- [Surface semantic version of fedimintd/gatewayd via API](https://github.com/fedimint/fedimint/issues/3169)

## DB

- [Modules can't write to `0x50` database key](https://github.com/fedimint/fedimint/issues/3481)
- [refactor: simplify database traits/handling](https://github.com/fedimint/fedimint/pull/3520)

## Wallet

- [Use `u64` instead of `u32` for block height](https://github.com/fedimint/fedimint/issues/3513)
- [rust-bitcoin's Network struct](https://github.com/rust-bitcoin/rust-bitcoin/issues/2169)
- [fix: remove panics from wallet consensus_proposal](https://github.com/fedimint/fedimint/pull/3512)

## Devimint

- [Get rid of `user-shell.sh`](https://github.com/fedimint/fedimint/issues/3509)

## Aleph

- [Issues on client/server while paying](https://github.com/fedimint/fedimint/issues/3500)
- [feat: enable single guardians](https://github.com/fedimint/fedimint/pull/3505)
- [DON'T MERGE: single guardian tests](https://github.com/fedimint/fedimint/pull/3517)
- [feat: collect header signatures via federation API](https://github.com/fedimint/fedimint/pull/3501)


## 0.1

- https://github.com/fedimint/fedimint/pull/3529

## 0.2

- [Cannot use macros when using fedimint_core under a different name](https://github.com/fedimint/fedimint/issues/3518)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [JSON-serialization of fedimint-client states in snake_case](https://github.com/fedimint/fedimint/issues/3332)
- [backwards incompatible label](https://github.com/fedimint/fedimint/labels/backwards%20incompatible)

# Open Pull Requests
​
- [fix+build(deps): bump `fedimint-core` jsonrpsee dependency,  and fix `SafeUrl` parsing](https://github.com/fedimint/fedimint/pull/3454)
​​
# Closed Pull Requests
​
- [Only give gatewayd read access to lnd files](https://github.com/fedimint/fedimint/pull/3523)
- [Remove unecessary restart on docker](https://github.com/fedimint/fedimint/pull/3522)
- [feat: make federation info available before joining](https://github.com/fedimint/fedimint/pull/3515)
- [feat: gateway checks network on connect federation](https://github.com/fedimint/fedimint/pull/3455)
- [chore(docker): use 0.1 docker tags for ui images to always use latest 0.1.x release](https://github.com/fedimint/fedimint/pull/3498)
- [Fix docker tags](https://github.com/fedimint/fedimint/pull/3511)
- [feat: propose vetted gateways meta field](https://github.com/fedimint/fedimint/pull/3434)
- [[Backport releases/v0.1] fix: Reduce client log levels](https://github.com/fedimint/fedimint/pull/3503)
- [fix: Reduce client log levels](https://github.com/fedimint/fedimint/pull/3502)
- [refactor: ClientWeak and move logic to ClientInner](https://github.com/fedimint/fedimint/pull/3466)
- [fix: let load-test-tool properly load the wallet from archive dir](https://github.com/fedimint/fedimint/pull/3495)
- [docs: update readme](https://github.com/fedimint/fedimint/pull/3483)
- [dev: expose FM_INVITE_CODE in user shells](https://github.com/fedimint/fedimint/pull/3463)
- [backport: fix: don't limit max number of concurrent requests](https://github.com/fedimint/fedimint/pull/3470)
- [fix: increase limit of max number of concurrent requests](https://github.com/fedimint/fedimint/pull/3497)
- [chore(deps): bump korthout/backport-action from 1 to 2](https://github.com/fedimint/fedimint/pull/3485)
- [chore: bump version of tonic lnd](https://github.com/fedimint/fedimint/pull/3484)
- [feat: ClientModule::leave ](https://github.com/fedimint/fedimint/pull/3446)