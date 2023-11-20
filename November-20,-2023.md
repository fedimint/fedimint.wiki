# Meta
* Let's try to always link issues<>closing PRs

## compatability

- [Make backup types enums for backwards compatibility](https://github.com/fedimint/fedimint/issues/3653)
- [Make backups typed](https://github.com/fedimint/fedimint/issues/3654)
- [Stop using `XOnlyPublicKey`s](https://github.com/fedimint/fedimint/issues/1458)
- [JSON-serialization of fedimint-client states in snake_case](https://github.com/fedimint/fedimint/issues/3332)

## client

- [`meta_override_url` is unnecessarily wrapped in quotes](https://github.com/fedimint/fedimint/issues/3648)
- [cache meta overrides sourced from meta_override_url](https://github.com/fedimint/fedimint/issues/3649)
- [Modularize `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/3630)


## wallet

- [Allow guardians to configure estimatesmartefee conf_target](https://github.com/fedimint/fedimint/issues/3646)

## consensus

- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Audit sometimes starts to take a long time on long running federations](https://github.com/fedimint/fedimint/issues/3623)
- [Lightning payment timeouts on AlephBFT when under load](https://github.com/fedimint/fedimint/issues/3621)

# Open Issues

- [Shutdown at specific epoch when applying new consensus rules](https://github.com/fedimint/fedimint/issues/948)
- [Parallelize everything](https://github.com/fedimint/fedimint/issues/1110)
- [Port recovery tool to Aleph Bft Consensus](https://github.com/fedimint/fedimint/issues/3482)
- [Issues on client/server while paying on AlephBFT](https://github.com/fedimint/fedimint/issues/3500)
- [`fedimintd` must check `consensus.json.version` against its current consensus version.](https://github.com/fedimint/fedimint/issues/3299)
- [On start print consensus versions](https://github.com/fedimint/fedimint/issues/3300)
- [AlephBFT warning at session switch](https://github.com/fedimint/fedimint/issues/3404)
- [fedimint-cli timeout while waiting for RocksDB filesystem lock](https://github.com/fedimint/fedimint/issues/3619)
- [Add bip39 secret strategy support to fedimint-cli](https://github.com/fedimint/fedimint/issues/3618)
- [Add minor consensus versions](https://github.com/fedimint/fedimint/issues/3571)
- [`just prepare_db_migration_snapshots` is broken](https://github.com/fedimint/fedimint/issues/3593)
- [Support multiple htlc subscriptions on LND](https://github.com/fedimint/fedimint/issues/3596)
- [Upstream `tonic_lnd` feature changes](https://github.com/fedimint/fedimint/issues/2718)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [Publish binairies for release branches](https://github.com/fedimint/fedimint/issues/3554)
- [Wrong esplora URL being used when a custom one was set](https://github.com/fedimint/fedimint/issues/3525)
- [Allow shutdown at a given block height](https://github.com/fedimint/fedimint/issues/3572)
- [Gateway: withdrawal to address from wrong network results in 500 error](https://github.com/fedimint/fedimint/issues/3575)
- [E-cash note was replaced in DB, this should never happen!](https://github.com/fedimint/fedimint/issues/2543)
- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)


# Open Pull Requests

- [chore: get rid of `DatabaseTransactionRef`](https://github.com/fedimint/fedimint/pull/3647)
- [Implement Next Generation Lightning ServerModule](https://github.com/fedimint/fedimint/pull/3468)
- [feat: clients use vetted gateway meta field in selecting gateway](https://github.com/fedimint/fedimint/pull/3533)
- [ refactor: stop ClientModule from accessing own module_id (mostly)](https://github.com/fedimint/fedimint/pull/3651)
- [chore: clean up two versions of same method](https://github.com/fedimint/fedimint/pull/3652)
- [ refactor: use ClientContext::get_own_active_states ](https://github.com/fedimint/fedimint/pull/3650)
- [Gateway leave federation](https://github.com/fedimint/fedimint/pull/3636)
- [backport: chore: add timing logs to module audits](https://github.com/fedimint/fedimint/pull/3637)
- [Nostrmint cli](https://github.com/fedimint/fedimint/pull/3583)


# Closed Issues

- [Gateway option to "withdraw everything"](https://github.com/fedimint/fedimint/issues/2785)
- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)
- [`just test-ci-all` fails locally on linux x86-64](https://github.com/fedimint/fedimint/issues/3259)
- [Investigate potential overpaying fees by ~4x](https://github.com/fedimint/fedimint/issues/3534)
- [State already exists in database! while trying to finish an interrupted LN payment](https://github.com/fedimint/fedimint/issues/3639)
- [Gateway fails to run state machines until it's restarted](https://github.com/fedimint/fedimint/issues/3478)
- [Remove `UnzipConsensus` trait/derive macro](https://github.com/fedimint/fedimint/issues/3633)
- [Make all module associated types enums for extensibility](https://github.com/fedimint/fedimint/issues/3570)
- [AlephBFT consensus code is too chatty](https://github.com/fedimint/fedimint/issues/3598)
- [Oracle standard module](https://github.com/fedimint/fedimint/issues/3408)
- [Revive reliable networking for DKG](https://github.com/fedimint/fedimint/issues/3532)
- [Backport PR `#3471`](https://github.com/fedimint/fedimint/issues/3475)
- [Backport PR `#3597`](https://github.com/fedimint/fedimint/issues/3599)
- [Gateway shows '0' instead of the details of the error](https://github.com/fedimint/fedimint/issues/3494)
- [fedimint-cli should wait for lock on rocksdb data dir](https://github.com/fedimint/fedimint/issues/3613)
- [Whenever `ConfigGenApi::state` is changed, log this change at `INFO` level](https://github.com/fedimint/fedimint/issues/3499)
- [Version Invite Codes](https://github.com/fedimint/fedimint/issues/3567)
- [Use `SafeUrl` all over the code](https://github.com/fedimint/fedimint/issues/1298)
- [Backwardscompatible DoS protection preparation](https://github.com/fedimint/fedimint/issues/3607)
- [Version `OOBNotes` serialization](https://github.com/fedimint/fedimint/issues/3568)
- [Dummy module produces duplicate transactions](https://github.com/fedimint/fedimint/issues/3604)
- [Encode enums length-prefixed](https://github.com/fedimint/fedimint/issues/3569)
- [Add a lot of debug logging to the gateway](https://github.com/fedimint/fedimint/issues/3477)
- [`ClientModuleInstance` should wrap `M`](https://github.com/fedimint/fedimint/issues/3562)


# Closed Pull Requests

- [experiment: Eliminated `DatabaseTransacationRef` by (ab-)using lifetimes](https://github.com/fedimint/fedimint/pull/3644)
- [Renamed dev-running.md  to tutorial.md ](https://github.com/fedimint/fedimint/pull/3645)
- [ refactor: remove (some) need for manual module id handling ](https://github.com/fedimint/fedimint/pull/3642)
- [fix: calculate tx fees using vbytes](https://github.com/fedimint/fedimint/pull/3641)
- [Let us properly pay HOLD invoices](https://github.com/fedimint/fedimint/pull/3615)
- [chore: remove `UnzipConsensus`](https://github.com/fedimint/fedimint/pull/3638)
- [Renamed  dev-running.md file to tutorial.md #2836](https://github.com/fedimint/fedimint/pull/3643)
- [refactor: get rid of GatewayClientExt](https://github.com/fedimint/fedimint/pull/3640)
- [feat: make wallet associated types extensible](https://github.com/fedimint/fedimint/pull/3632)
- [ feat: make lightning associated types extensible ](https://github.com/fedimint/fedimint/pull/3634)
- [feat: add BitcoinAmountOrAll to fedimint-cli ](https://github.com/fedimint/fedimint/pull/3574)
- [fix(gateway): shows the inner error instead of a "0"](https://github.com/fedimint/fedimint/pull/3612)
- [Hothotfix](https://github.com/fedimint/fedimint/pull/3476)
- [chore: streamline how we run devimint/mprocs/tmuxinator](https://github.com/fedimint/fedimint/pull/3624)
- [refactor: get rid of LightningClientExt](https://github.com/fedimint/fedimint/pull/3628)
- [chore: add timing logs to module audits](https://github.com/fedimint/fedimint/pull/3631)
- [cleanup: remove ability to return multiple pks per input](https://github.com/fedimint/fedimint/pull/3629)
- [refactor: `ClientModule::handle_cli_command` doesn't need Client](https://github.com/fedimint/fedimint/pull/3626)
- [refactor: get rid of `WalletClientExt`](https://github.com/fedimint/fedimint/pull/3627)
- [refactor: Rename `SafeUrl::reap_guts()` -> `SafeUrl::to_unsafe()`](https://github.com/fedimint/fedimint/pull/3602)
- [chore: get rid of some noisy error level log messages ](https://github.com/fedimint/fedimint/pull/3625)
- [feat: collect header signatures via federation API](https://github.com/fedimint/fedimint/pull/3501)
- [fix: no real change here, just testing if ci still works](https://github.com/fedimint/fedimint/pull/3442)
- [feat: enable single guardians](https://github.com/fedimint/fedimint/pull/3505)
- [cleanup: remove threshold signing of and download tokens for client config](https://github.com/fedimint/fedimint/pull/3544)
- [cleanup: associated error types for server modules](https://github.com/fedimint/fedimint/pull/3582)
- [cleanup: rename endpoints for consistency](https://github.com/fedimint/fedimint/pull/3606)
- [chore: specify rustfmt edition](https://github.com/fedimint/fedimint/pull/3614)
- [Make mint module associated types enums for extensibility](https://github.com/fedimint/fedimint/pull/3610)
- [fix: workaround for `Notifier` errors](https://github.com/fedimint/fedimint/pull/3622)
- [feat(fedimint-cli): lock the database with advisory fs locks](https://github.com/fedimint/fedimint/pull/3616)
- [feat(load-test-tool): LN circular load-test](https://github.com/fedimint/fedimint/pull/3601)
- [feat(devimint): dev-fed --exec <cmd> ](https://github.com/fedimint/fedimint/pull/3617)
- [chore: add devimint logging](https://github.com/fedimint/fedimint/pull/3611)
- [[WIP] fix: CI backend test connections](https://github.com/fedimint/fedimint/pull/3590)
- [chore: get rid of `MintClientExt`](https://github.com/fedimint/fedimint/pull/3587)
- [chore: info log whenever `ConfigGenApi::state` is changed](https://github.com/fedimint/fedimint/pull/3603)
- [chore: make invite codes extensible](https://github.com/fedimint/fedimint/pull/3595)
- [feat: add nonce to `Transaction` struct](https://github.com/fedimint/fedimint/pull/3608)
- [feat(mint): make `OOBNotes` forwards-compatible](https://github.com/fedimint/fedimint/pull/3609)
- [backport: chore: build binaries on release branch](https://github.com/fedimint/fedimint/pull/3600)
- [feat: more debugging logs on gateway](https://github.com/fedimint/fedimint/pull/3605)
- [Reactivate tests](https://github.com/fedimint/fedimint/pull/3594)
- [fix: bring back reliable network layer for config generation](https://github.com/fedimint/fedimint/pull/3592)
- [Add length encoding and default variant to enums](https://github.com/fedimint/fedimint/pull/3591)
- [fix: a typo that lead to all backend tests being skipped](https://github.com/fedimint/fedimint/pull/3589)
- [feat(mint-client): limit overpayment in OOB spends](https://github.com/fedimint/fedimint/pull/3157)
- [chore: build binaries on release branch](https://github.com/fedimint/fedimint/pull/3597)
- [fix: allow repeat calls to verify configs](https://github.com/fedimint/fedimint/pull/3547)
- [docs: add wallet module v2](https://github.com/fedimint/fedimint/pull/3586)
- [chore: `flakebox install` to update files](https://github.com/fedimint/fedimint/pull/3588)
- [feat: withdraw_fees gateway rpc command](https://github.com/fedimint/fedimint/pull/3573)
- [chore: update nixpkgs (`nix flake update`)](https://github.com/fedimint/fedimint/pull/3578)
- [chore: remove client.json from client data dir](https://github.com/fedimint/fedimint/pull/3584)
