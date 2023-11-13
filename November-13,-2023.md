## Client
- [`ClientModuleInstance` should wrap `M`](https://github.com/fedimint/fedimint/issues/3562)
- [Leave Federation](https://github.com/fedimint/fedimint/issues/3272)
- [Client state machine failure and retry abstraction](https://github.com/fedimint/fedimint/issues/3530)
- [Allow user defined feerate for peg-outs](https://github.com/fedimint/fedimint/issues/3180)
- [feat: add BitcoinAmountOrAll to fedimint-cli ](https://github.com/fedimint/fedimint/pull/3574)
- [feat: withdraw_fees gateway rpc command](https://github.com/fedimint/fedimint/pull/3573)
- [feat: clients use vetted gateway meta field in selecting gateway](https://github.com/fedimint/fedimint/pull/3533)

## Lightning / Gateway
- [BOLT 12](https://github.com/fedimint/fedimint/issues/559)
- [Allow forcing gateway to re-register with federation](https://github.com/fedimint/fedimint/issues/3580)
- [Gateway: withdrawal to address from wrong network results in 500 error](https://github.com/fedimint/fedimint/issues/3575)
- [Gateway option to "withdraw everything"](https://github.com/fedimint/fedimint/issues/2785)
- [Gateway fails to run state machines until it's restarted](https://github.com/fedimint/fedimint/issues/3478)
- [Lightning module client should re-attempt refund transaction when transaction submission fails](https://github.com/fedimint/fedimint/issues/3249)

## UI/Setup

## Wallet
- [Investigate potential overpaying fees by ~4x](https://github.com/fedimint/fedimint/issues/3534)
- [Implement backup/recovery for wallet module](https://github.com/fedimint/fedimint/issues/2949)

## DB
- [E-cash note was replaced in DB, this should never happen!](https://github.com/fedimint/fedimint/issues/2543)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)

## DevOps
- [Intermittant CI failure tracking issue II](https://github.com/fedimint/fedimint/issues/2825)
- [Publish all dependencies as crates.io packages](https://github.com/fedimint/fedimint/issues/3168)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)

## Devimint
- [Improve backend tests (especially ln-gateway) scalability](https://github.com/fedimint/fedimint/issues/3209)
- [Devimint improvements](https://github.com/fedimint/fedimint/issues/2754)
- [`devimint run-ui` doesn't use random ports](https://github.com/fedimint/fedimint/issues/3541)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)

## Consensus
- [Properly handle lagging broadcast channel in SM notifier](https://github.com/fedimint/fedimint/issues/3557)
- [Allow shutdown at a given block height](https://github.com/fedimint/fedimint/issues/3572)
- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)
- [Issues on client/server while paying on AlephBFT](https://github.com/fedimint/fedimint/issues/3500)
- [Wrong esplora URL being used when a custom one was set](https://github.com/fedimint/fedimint/issues/3525)
- [`fedimint-cli config` crashes if there are unknown modules](https://github.com/fedimint/fedimint/issues/3548)
- [`client.json` obsolete?](https://github.com/fedimint/fedimint/issues/3292)
- [chore: remove client.json from client data dir](https://github.com/fedimint/fedimint/pull/3584)
- [Mainnet federations should enforce TLS](https://github.com/fedimint/fedimint/issues/3306)
- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)
- [Revive reliable networking for DKG](https://github.com/fedimint/fedimint/issues/3532)

## Backwards Compatibility
- [Making backwards compatibility easier](https://github.com/fedimint/fedimint/issues/3556)
- [Add minor consensus versions](https://github.com/fedimint/fedimint/issues/3571)
- [Version `OOBNotes` serialization](https://github.com/fedimint/fedimint/issues/3568)
- [Version Invite Codes](https://github.com/fedimint/fedimint/issues/3567)
- [Publish binairies for release branches](https://github.com/fedimint/fedimint/issues/3554)
- [Federation Maintenance with automated migration of funds](https://github.com/fedimint/fedimint/issues/3549)

## Misc
- [Encode enums length-prefixed](https://github.com/fedimint/fedimint/issues/3569)
- [Make all module associated types enums for extensibility](https://github.com/fedimint/fedimint/issues/3570)
- [Whenever `ConfigGenApi::state` is changed, log this change at `INFO` level](https://github.com/fedimint/fedimint/issues/3499)
- [Get rid of `user-shell.sh`](https://github.com/fedimint/fedimint/issues/3509)
- [Nostrmint cli](https://github.com/fedimint/fedimint/pull/3583)
- [chore: update nixpkgs (`nix flake update`)](https://github.com/fedimint/fedimint/pull/3578)
- [DON'T MERGE: single guardian tests](https://github.com/fedimint/fedimint/pull/3517)
- [feat: collect header signatures via federation API](https://github.com/fedimint/fedimint/pull/3501)

# Closed Issues

- [Backport PR `#3524`](https://github.com/fedimint/fedimint/issues/3581)
- [Why is LightningClientModule named GatewayClientModule ?](https://github.com/fedimint/fedimint/issues/3564)
- [Backport PR `#3490`](https://github.com/fedimint/fedimint/issues/3528)
- [Rename all the `*Gen` to `*Init` for constistency](https://github.com/fedimint/fedimint/issues/3565)
- [What is ExtendsCommonModuleInit](https://github.com/fedimint/fedimint/issues/3561)
- [Backport PR `#3516`](https://github.com/fedimint/fedimint/issues/3559)
- [Consensus API serves `get_verify_config_hash` RPC endpoint](https://github.com/fedimint/fedimint/issues/3543)
- [Client sometimes fails successful transactions when offline](https://github.com/fedimint/fedimint/issues/3173)
- [Wallet module server shouldn't panic if bitcoin RPC fails](https://github.com/fedimint/fedimint/issues/3266)
- [Remove ring patch in wasm-tests when a new ring version is released](https://github.com/fedimint/fedimint/issues/2583)
- [Gateway's "connect federation" flow should check network](https://github.com/fedimint/fedimint/issues/3450)
- [Update versions in fedimint's packages' Cargo.toml](https://github.com/fedimint/fedimint/issues/3537)
- [2nd fedimint user to pay lightning invoice via a gateway receives "successful payment" response](https://github.com/fedimint/fedimint/issues/2746)
- [Move to fedimint-maintained fork of `cln-rpc`](https://github.com/fedimint/fedimint/issues/3536)
- [Have gateway call get_info on startup](https://github.com/fedimint/fedimint/issues/3526)
- [Build & publish docs CI is failing](https://github.com/fedimint/fedimint/issues/3540)
- [Backport PR `#3233`](https://github.com/fedimint/fedimint/issues/3538)
- [Backport PR `#3455`](https://github.com/fedimint/fedimint/issues/3521)
- [Re-enable federations of fewer than 4 guardians](https://github.com/fedimint/fedimint/issues/3333)


# Closed Pull Requests

- [cleanup: remove threshold signing of messages from dummy module](https://github.com/fedimint/fedimint/pull/3560)
- [cleanup: associated error types for server modules](https://github.com/fedimint/fedimint/pull/3582)
- [fix: make sure we consider a transaction rejected only if it is actually invalid](https://github.com/fedimint/fedimint/pull/3524)
- [chore: add comments explaining standard vs gateway ln client module](https://github.com/fedimint/fedimint/pull/3579)
- [chore: enable cargo-deny check in the CI ](https://github.com/fedimint/fedimint/pull/3577)
- [refactor: rename *Gen to *Init (and related)](https://github.com/fedimint/fedimint/pull/3576)
- [refactor: get rid of DummyClientExt](https://github.com/fedimint/fedimint/pull/3563)
- [fix+build(deps): bump `fedimint-core` jsonrpsee dependency,  and fix `SafeUrl` parsing](https://github.com/fedimint/fedimint/pull/3454)
- [Backport: Review and fix retry behavior of all state machines](https://github.com/fedimint/fedimint/pull/3566)
- [Review and fix retry behavior of all state machines](https://github.com/fedimint/fedimint/pull/3516)
- [fix: allow repeat calls to verify configs](https://github.com/fedimint/fedimint/pull/3547)
- [fix: remove panics from wallet consensus_proposal](https://github.com/fedimint/fedimint/pull/3512)
- [cleanup: remove threshold signing from dummy module](https://github.com/fedimint/fedimint/pull/3545)
- [fix: DatabaseTransactionRef should share commit tracker with parent](https://github.com/fedimint/fedimint/pull/3558)
- [cleanup: remove threshold signing of and download tokens for client config](https://github.com/fedimint/fedimint/pull/3544)
- [chore(load-test-tool): usability improvements](https://github.com/fedimint/fedimint/pull/3551)
- [ feat: give ClientModule access to the final Client ](https://github.com/fedimint/fedimint/pull/3510)
- [chore: update to ring 0.17.5](https://github.com/fedimint/fedimint/pull/3555)
- [refactor: simplify database traits/handling](https://github.com/fedimint/fedimint/pull/3520)
- [feat: match node network to the gateway configuration](https://github.com/fedimint/fedimint/pull/3488)
- [chore: bump workspace and package versions to 0.2.0-alpha](https://github.com/fedimint/fedimint/pull/3550)
- [feat: Add Preimage Authentication to Gateway](https://github.com/fedimint/fedimint/pull/3425)
- [chore: move to fedimint-maintained fork of cln-rpc](https://github.com/fedimint/fedimint/pull/3546)
- [fix: use `ci` build profile for publishing docs](https://github.com/fedimint/fedimint/pull/3542)
- [chore: use fedimint forks of threshold_crypto & hbbft](https://github.com/fedimint/fedimint/pull/3539)
- [chore: use fedimint forks of threshold_crypto & hbbft](https://github.com/fedimint/fedimint/pull/3233)
- [chore: Update ldk to v0.0.118](https://github.com/fedimint/fedimint/pull/3527)
- [backport: feat: trait for NotesSelection in OOB spend](https://github.com/fedimint/fedimint/pull/3529)
- [feat: enable single guardians](https://github.com/fedimint/fedimint/pull/3505)
