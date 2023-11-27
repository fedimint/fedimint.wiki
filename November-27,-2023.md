## release

- issue https://github.com/fedimint/fedimint/issues/3722
- release candidate https://github.com/fedimint/fedimint/tree/v0.2.0-rc1
- update rust + consensus versions https://github.com/fedimint/fedimint/pull/3718
- branching strategy?
- backport bot?

## crates.io

- https://github.com/fedimint/fedimint/pull/3729
- .cargo_vcs_info.json https://github.com/fedimint/fedimint/issues/3727
- fix ^^ https://github.com/fedimint/fedimint/pull/3735
- repository links to cargo.toml https://github.com/fedimint/fedimint/issues/3725
- prefix https://github.com/fedimint/fedimint/pull/3721
- self-published ldk-node https://github.com/fedimint/fedimint/pull/3719

## consensus

- remove multiple pks / input https://github.com/fedimint/fedimint/pull/3629
- remove musig2 https://github.com/fedimint/fedimint/pull/3671
- extensible signature schemes https://github.com/fedimint/fedimint/pull/3683
- session outcomes https://github.com/fedimint/fedimint/pull/3710
- xonly https://github.com/fedimint/fedimint/pull/3709
- extensible consensus item https://github.com/fedimint/fedimint/pull/3708
- fast https://github.com/fedimint/fedimint/pull/3694
- minor consensus versions https://github.com/fedimint/fedimint/pull/3690
- improved logging https://github.com/fedimint/fedimint/pull/3670

## wallet

- esplore submission errors https://github.com/fedimint/fedimint/issues/3732
- filter electrs errors using codes https://github.com/fedimint/fedimint/issues/3731
- tx already submitted https://github.com/fedimint/fedimint/pull/3733


## general

- fix recovery tool https://github.com/fedimint/fedimint/pull/3663
- fix recovery tool https://github.com/fedimint/fedimint/pull/3714
- check that crates compile on their own https://github.com/fedimint/fedimint/issues/3730
- modularize fedimint-cli commands https://github.com/fedimint/fedimint/issues/3630
- significant idle compute https://github.com/fedimint/fedimint/issues/3715
- list artifacts https://github.com/fedimint/fedimint/issues/3692
- recovery tool tests https://github.com/fedimint/fedimint/issues/3664
- bincode https://github.com/fedimint/fedimint/pull/2333
- json meta fields https://github.com/fedimint/fedimint/pull/3699
- backup associated type https://github.com/fedimint/fedimint/pull/3655
- extensible backups https://github.com/fedimint/fedimint/pull/3685

# docs

- wasm typo https://github.com/fedimint/fedimint/issues/3681

# dev env / ci

- devimint 1.5g https://github.com/fedimint/fedimint/issues/3665
- smaller pre-allocation https://github.com/fedimint/fedimint/pull/3668
- rename config dir https://github.com/fedimint/fedimint/issues/3667
- multiple clients https://github.com/fedimint/fedimint/pull/3698
- fixed bitcoin-cli https://github.com/fedimint/fedimint/pull/3666


## lightning

- cln is slow https://github.com/fedimint/fedimint/issues/3705

# testing

- re-enable balance assertions https://github.com/fedimint/fedimint/pull/3697
- audit duration https://github.com/fedimint/fedimint/issues/3657
- improved latency tests https://github.com/fedimint/fedimint/pull/3693
- latency test for gateway swap https://github.com/fedimint/fedimint/issues/3696
- latency test for internal swap https://github.com/fedimint/fedimint/issues/3695
- idempotency test https://github.com/fedimint/fedimint/issues/3677
- improved load test metrics https://github.com/fedimint/fedimint/pull/3717
- receiving method https://github.com/fedimint/fedimint/pull/3706
- logs https://github.com/fedimint/fedimint/pull/3680
- timeouts https://github.com/fedimint/fedimint/issues/3621
- panics under load https://github.com/fedimint/fedimint/issues/3553

# client

- deactivate secret derivation https://github.com/fedimint/fedimint/pull/3689
- operation ids without operations https://github.com/fedimint/fedimint/issues/3687
- tor update https://github.com/fedimint/fedimint/issues/2610#issuecomment-1821826437
- consistent metadata names https://github.com/fedimint/fedimint/pull/3734
- derivation from federation id https://github.com/fedimint/fedimint/pull/3704
- extra meta https://github.com/fedimint/fedimint/pull/3703
- improved restore_from_backup https://github.com/fedimint/fedimint/pull/3684
- meta serialization https://github.com/fedimint/fedimint/pull/3660
- default https://github.com/fedimint/fedimint/issues/3736

# setup

- restart https://github.com/fedimint/fedimint/pull/3669#issuecomment-1826051856

# backports

- freezing https://github.com/fedimint/fedimint/pull/3713







# Open Issues

- [Release 0.2](https://github.com/fedimint/fedimint/issues/3722)
- [Suppress `esplora-client` already submitted errors when client is updated](https://github.com/fedimint/fedimint/issues/3732)
- [Filter `electrs` errors using codes instead of string when available in `electrum-client`](https://github.com/fedimint/fedimint/issues/3731)
- [Check if crates compile on their own](https://github.com/fedimint/fedimint/issues/3730)
- [CLN gateway is 2x slower than LND gateway](https://github.com/fedimint/fedimint/issues/3705)
- [Detect `.cargo_vcs_info.json` when building from crates.io](https://github.com/fedimint/fedimint/issues/3727)
- [Add repository link to `Cargo.toml`s](https://github.com/fedimint/fedimint/issues/3725)
- [Modularize `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/3630)
- [Idle federation uses significant amount of cpu](https://github.com/fedimint/fedimint/issues/3715)
- [Improve tutorial in our docs](https://github.com/fedimint/fedimint/issues/2836)
- [Errors on running `cargo build --target wasm32-unknown-unknown` command](https://github.com/fedimint/fedimint/issues/3681)
- [Add latency test for gateway swap](https://github.com/fedimint/fedimint/issues/3696)
- [Add latency test for internal swap](https://github.com/fedimint/fedimint/issues/3695)
- [Remove workaround for `get_active_operations` returns oeprations IDs not associated with operations](https://github.com/fedimint/fedimint/issues/3687)
- [Leave Federation](https://github.com/fedimint/fedimint/issues/3272)
- [List fedimintd server artifacts created on setup](https://github.com/fedimint/fedimint/issues/3692)
- [Tracing support in gateway-cln-extension](https://github.com/fedimint/fedimint/issues/3691)
- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)
- [Tor Support Tracking Issue](https://github.com/fedimint/fedimint/issues/2610)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Add a test to make sure fetch_parameters_and_pay idempotent](https://github.com/fedimint/fedimint/issues/3677)
- [Add automated tests for recovery tool](https://github.com/fedimint/fedimint/issues/3664)
- [Lightning payment timeouts on AlephBFT when under load](https://github.com/fedimint/fedimint/issues/3621)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [Investigate why devimint data dir takes 1.5G after start](https://github.com/fedimint/fedimint/issues/3665)
- [devimint: $FM_DATA_DIR should not be named `cfg`  and server data should live in it.](https://github.com/fedimint/fedimint/issues/3667)
- [Support multiple htlc subscriptions on LND](https://github.com/fedimint/fedimint/issues/3596)
- [Add devimint tests to detect linear growth in module audit duration](https://github.com/fedimint/fedimint/issues/3657)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Allow shutdown at a given block height](https://github.com/fedimint/fedimint/issues/3572)
- [Allow user defined feerate for peg-outs](https://github.com/fedimint/fedimint/issues/3180)
- [Wrong esplora URL being used when a custom one was set](https://github.com/fedimint/fedimint/issues/3525)
- [Add bip39 secret strategy support to fedimint-cli](https://github.com/fedimint/fedimint/issues/3618)
- [On start print consensus versions](https://github.com/fedimint/fedimint/issues/3300)
- [`fedimintd` must check `consensus.json.version` against its current consensus version.](https://github.com/fedimint/fedimint/issues/3299)


# Open Pull Requests

- [feat: read git hash from .cargo_vcs_info.json if compiling release](https://github.com/fedimint/fedimint/pull/3735)
- [fix: `MintOperationMetaVariant` uses singular name](https://github.com/fedimint/fedimint/pull/3734)
- [feat: restart federation setup](https://github.com/fedimint/fedimint/pull/3669)
- [Implement Next Generation Lightning ServerModule](https://github.com/fedimint/fedimint/pull/3468)
- [refactor: remove in-built client in devimint fed](https://github.com/fedimint/fedimint/pull/3698)
- [chore(devimint): use smaller rocksdb preallocation size](https://github.com/fedimint/fedimint/pull/3668)


# Closed Issues

- [Backport "Let us properly pay HOLD invoices"](https://github.com/fedimint/fedimint/issues/3712)
- [Set versions for workspace dependencies](https://github.com/fedimint/fedimint/issues/3726)
- [Wallet module should ignore transactions that have already been accepted in the blockchain](https://github.com/fedimint/fedimint/issues/3676)
- [prosody config is different than what prosody_config_writer shows](https://github.com/fedimint/fedimint/issues/3724)
- [Publish all dependencies as crates.io packages](https://github.com/fedimint/fedimint/issues/3168)
- [Fix recoverytool](https://github.com/fedimint/fedimint/issues/3711)
- [Make client forward-compatible](https://github.com/fedimint/fedimint/issues/3556)
- [Stop using `XOnlyPublicKey`s](https://github.com/fedimint/fedimint/issues/1458)
- [Make top level `ConsensusItem` extensible](https://github.com/fedimint/fedimint/issues/3707)
- [`test_gateway_executes_swaps_between_connected_federations` fails often](https://github.com/fedimint/fedimint/issues/3672)
- [Derive root secret that is actually used using federation id ](https://github.com/fedimint/fedimint/issues/3508)
- [Add `extra_meta` to `LightningMeta` / `WalletOperationMeta`](https://github.com/fedimint/fedimint/issues/3042)
- [Make AlephBFT parameters configurable and find more performant defaults](https://github.com/fedimint/fedimint/issues/3682)
- [`meta_override_url` is unnecessarily wrapped in quotes](https://github.com/fedimint/fedimint/issues/3648)
- [Reactivate partially disabled intermittently failing gateway test](https://github.com/fedimint/fedimint/issues/3679)
- [Verify that latency tests are working](https://github.com/fedimint/fedimint/issues/3686)
- [Add minor consensus versions](https://github.com/fedimint/fedimint/issues/3571)
- [Make backup types enums for backwards compatibility](https://github.com/fedimint/fedimint/issues/3653)
- [Make transaction signature type extensible](https://github.com/fedimint/fedimint/issues/3673)
- [Backport PR `#3631`](https://github.com/fedimint/fedimint/issues/3635)
- [Gateway option to "withdraw everything"](https://github.com/fedimint/fedimint/issues/2785)
- [Make backups typed](https://github.com/fedimint/fedimint/issues/3654)
- [AlephBFT consensus code is too chatty](https://github.com/fedimint/fedimint/issues/3598)
- [Port recovery tool to Aleph Bft Consensus](https://github.com/fedimint/fedimint/issues/3482)
- [JSON-serialization of fedimint-client states in snake_case](https://github.com/fedimint/fedimint/issues/3332)
- [refactor: Replace `ClientModuleExt` and tons of arguments with a `ClientModuleCtx`.](https://github.com/fedimint/fedimint/issues/3447)
- [AlephBFT warning at session switch](https://github.com/fedimint/fedimint/issues/3404)
- [`just prepare_db_migration_snapshots` is broken](https://github.com/fedimint/fedimint/issues/3593)
- [cache meta overrides sourced from meta_override_url](https://github.com/fedimint/fedimint/issues/3649)
- [fedimint-cli timeout while waiting for RocksDB filesystem lock](https://github.com/fedimint/fedimint/issues/3619)
- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)


# Closed Pull Requests

- [Backport: fix: refactor gateway to avoid payments freezing state machines](https://github.com/fedimint/fedimint/pull/3713)
- [chore: suppress tx already submitted error logs](https://github.com/fedimint/fedimint/pull/3733)
- [Fixes I had to apply to 0.2 to be ablet to release Fedimint on crates.io](https://github.com/fedimint/fedimint/pull/3729)
- [Fixes I had to apply to be ablet to release Fedimint on crates.io](https://github.com/fedimint/fedimint/pull/3728)
- [feat: improved load-test-metrics](https://github.com/fedimint/fedimint/pull/3717)
- [chore: update consensus+rust versions](https://github.com/fedimint/fedimint/pull/3718)
- [[Backport releases/v0.2] chore: ensure prefix `fedimint` on all published crates](https://github.com/fedimint/fedimint/pull/3723)
- [chore: ensure prefix `fedimint` on all published crates](https://github.com/fedimint/fedimint/pull/3721)
- [[Backport releases/v0.2] chore: move to self-published version of ldk-node](https://github.com/fedimint/fedimint/pull/3720)
- [chore: move to self-published version of ldk-node](https://github.com/fedimint/fedimint/pull/3719)
- [WIP: chore: update consensus versions](https://github.com/fedimint/fedimint/pull/3716)
- [cleanup: remove ability to return multiple pks per input](https://github.com/fedimint/fedimint/pull/3629)
- [chore: remove musig2 signature compression for transaction signatures](https://github.com/fedimint/fedimint/pull/3671)
- [chore: remove xonly public keys from all modules](https://github.com/fedimint/fedimint/pull/3702)
- [fix: recoverytool](https://github.com/fedimint/fedimint/pull/3714)
- [Renamed dev-running.md to tutorial #2836](https://github.com/fedimint/fedimint/pull/3701)
- [Rename block to session outcome](https://github.com/fedimint/fedimint/pull/3710)
- [Remove XOnlyPublicKeys](https://github.com/fedimint/fedimint/pull/3709)
- [feat(core): make `ConsensusItem` extensible](https://github.com/fedimint/fedimint/pull/3708)
- [fix: make consensus fast again](https://github.com/fedimint/fedimint/pull/3694)
- [feat(load-test-tool): add receiving method to metric](https://github.com/fedimint/fedimint/pull/3706)
- [fix: rederive root_secret using federation ID](https://github.com/fedimint/fedimint/pull/3704)
- [fix(lightning): replace bincode encoding impl](https://github.com/fedimint/fedimint/pull/2333)
- [Add extra meta to wallet and ln operations](https://github.com/fedimint/fedimint/pull/3703)
- [feat: improved latency tests](https://github.com/fedimint/fedimint/pull/3693)
- [chore(gateway): log error when config fetching failed](https://github.com/fedimint/fedimint/pull/3123)
- [Changed `cargo build --target wasm32-unknown-unknown ` to `cargo buil…#3681](https://github.com/fedimint/fedimint/pull/3700)
- [feat: require all meta fields as json](https://github.com/fedimint/fedimint/pull/3699)
- [test: re-enable gateway swap balance assertion](https://github.com/fedimint/fedimint/pull/3697)
- [fix(client): only list operation ids with associated operations as active](https://github.com/fedimint/fedimint/pull/3688)
- [feat(core): make backups extensible](https://github.com/fedimint/fedimint/pull/3685)
- [fix(wallet-client): deactivate secret derivation](https://github.com/fedimint/fedimint/pull/3689)
- [Introduce minor consensus version](https://github.com/fedimint/fedimint/pull/3690)
- [feat(core): make transaction signature scheme extensible](https://github.com/fedimint/fedimint/pull/3683)
- [feat: provide more control in restore_from_backup to clients](https://github.com/fedimint/fedimint/pull/3684)
- [Introduce module associated type for backups](https://github.com/fedimint/fedimint/pull/3655)
- [chore(load-test-tool): better logging](https://github.com/fedimint/fedimint/pull/3680)
- [fix: debug logging for fetch gateways without meta overrides](https://github.com/fedimint/fedimint/pull/3678)
- [chore(devimint): increase bitcoin rpc timeout on tests](https://github.com/fedimint/fedimint/pull/3674)
- [Improve logging](https://github.com/fedimint/fedimint/pull/3670)
- [patch: partially disable intermittently failing gateway test](https://github.com/fedimint/fedimint/pull/3675)
- [Let us properly pay HOLD invoices](https://github.com/fedimint/fedimint/pull/3615)
- [chore(mprocs): improve `bitcoin-cli` alias](https://github.com/fedimint/fedimint/pull/3666)
- [feat: port recovery tool to AlephBFT](https://github.com/fedimint/fedimint/pull/3663)
- [chore: serialize operation meta in snake case](https://github.com/fedimint/fedimint/pull/3660)
- [ refactor: ClientModule::recover to use ClientContext ](https://github.com/fedimint/fedimint/pull/3662)
- [ refactor: use ClientContext::get_own_active_states ](https://github.com/fedimint/fedimint/pull/3650)
- [chore: peer connections should be debug level](https://github.com/fedimint/fedimint/pull/3661)
- [ refactor: ClientModule::backup to use ClientContext ](https://github.com/fedimint/fedimint/pull/3659)
- [ refactor: stop ClientModule from accessing own module_id (mostly)](https://github.com/fedimint/fedimint/pull/3651)
- [WIP: new backup/recovery API](https://github.com/fedimint/fedimint/pull/3008)
- [Gateway leave federation](https://github.com/fedimint/fedimint/pull/3636)
- [fix: reintroduce invite_code rpc](https://github.com/fedimint/fedimint/pull/3658)
- [chore: clean up two versions of same method](https://github.com/fedimint/fedimint/pull/3652)
- [fix: make fedimint-ln-client::receive public](https://github.com/fedimint/fedimint/pull/3656)
- [feat: Add snake-casing for all the serde serialized structs [Fixes #3332]](https://github.com/fedimint/fedimint/pull/3360)
- [chore: get rid of `DatabaseTransactionRef`](https://github.com/fedimint/fedimint/pull/3647)
- [backport: chore: add timing logs to module audits](https://github.com/fedimint/fedimint/pull/3637)
- [feat: clients use vetted gateway meta field in selecting gateway](https://github.com/fedimint/fedimint/pull/3533)
