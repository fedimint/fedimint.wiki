## General

- network https://github.com/fedimint/fedimint/issues/3831
- update flake https://github.com/fedimint/fedimint/pull/3862

## CI / dev env

- issue for not opening backport when backport was actually opened https://github.com/fedimint/fedimint/issues/3887
- long dirs https://github.com/fedimint/fedimint/issues/3856
- devimint non-local addresses https://github.com/fedimint/fedimint/issues/3841
- electrs port problems https://github.com/fedimint/fedimint/pull/3894
- remove dead ref https://github.com/fedimint/fedimint/pull/3890
- wasm-bindgen yanked https://github.com/fedimint/fedimint/pull/3877
- customize version-hash https://github.com/fedimint/fedimint/pull/3858

## Client

- spans https://github.com/fedimint/fedimint/issues/3883
- excessive network requests https://github.com/fedimint/fedimint/issues/3842
- gateway selection https://github.com/fedimint/fedimint/issues/3844
- fix ^^ https://github.com/fedimint/fedimint/pull/3882
- gateway state machines https://github.com/fedimint/fedimint/issues/3881
- double payments https://github.com/fedimint/fedimint/issues/3876
- https://github.com/fedimint/fedimint/issues/3249
- remote lightning-invoice std https://github.com/fedimint/fedimint/issues/3838

## CLI

- spend exact amount https://github.com/fedimint/fedimint/issues/3834
- amount improvements https://github.com/fedimint/fedimint/pull/3889
- https://github.com/fedimint/fedimint/pull/3880
- split and combine https://github.com/fedimint/fedimint/pull/3879
- configurable wallet timeouts https://github.com/fedimint/fedimint/pull/3864

## Lightning

- timeouts https://github.com/fedimint/fedimint/issues/3874
- multiple outputs https://github.com/fedimint/fedimint/pull/3899
- private payments https://github.com/fedimint/fedimint/pull/3896

## Setup

- config gen params after dkg https://github.com/fedimint/fedimint/issues/3875
- restart https://github.com/fedimint/fedimint/pull/3669
- docker image versioning https://github.com/fedimint/fedimint/pull/3853

## Consensus

- byte limit https://github.com/fedimint/fedimint/issues/3868
- hotfix ^^ https://github.com/fedimint/fedimint/pull/3867
- increase amounts https://github.com/fedimint/fedimint/issues/3866
- fix ^^ https://github.com/fedimint/fedimint/pull/3872

## Wallet

- public wallet data https://github.com/fedimint/fedimint/issues/3843
- mempool off-by-one https://github.com/fedimint/fedimint/pull/3893
- recovery tool change outputs https://github.com/fedimint/fedimint/pull/3865

# Open Issues

- [fedimint_core::Network](https://github.com/fedimint/fedimint/issues/3831)
- [Split `IBitcoindRpc` into separate server-side and client-side traits](https://github.com/fedimint/fedimint/issues/3331)
- [Stop using `nix develop --ignore-environment --command` in our scripts](https://github.com/fedimint/fedimint/issues/3891)
- [Backport PR `#3885`](https://github.com/fedimint/fedimint/issues/3887)
- [Tor Support Tracking Issue](https://github.com/fedimint/fedimint/issues/2610)
- [Configurable lightning node payment timeouts when gateway pays invoice](https://github.com/fedimint/fedimint/issues/3874)
- [State transitions/trigger futures should be executed inside spans](https://github.com/fedimint/fedimint/issues/3883)
- [Gateway client payment receive state machines have issues](https://github.com/fedimint/fedimint/issues/3881)
- [Gateway will timeout if someone tries to pay an invoice twice](https://github.com/fedimint/fedimint/issues/3876)
- [Setup UI needs leader to continue to serve `consensus_config_gen_params` after ](https://github.com/fedimint/fedimint/issues/3875)
- [Do not give full invoice to LN Gateway when sending lightning payments](https://github.com/fedimint/fedimint/issues/278)
- [Clarify gateway selection in `fedimint-ln-client`](https://github.com/fedimint/fedimint/issues/3844)
- [Gateways with multiple node pubkeys](https://github.com/fedimint/fedimint/issues/2365)
- [On start print consensus versions](https://github.com/fedimint/fedimint/issues/3300)
- [`BYTE_LIMIT` limits number of e-cash notes per transaction](https://github.com/fedimint/fedimint/issues/3868)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [E-cash note was replaced in DB, this should never happen!](https://github.com/fedimint/fedimint/issues/2543)
- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)
- [Lightning client should retry payments in refund case](https://github.com/fedimint/fedimint/issues/3405)
- [Lightning module client should re-attempt refund transaction when transaction submission fails](https://github.com/fedimint/fedimint/issues/3249)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Increase amounts in some of our tests](https://github.com/fedimint/fedimint/issues/3866)
- [Mutinynet Docker Compose Scripts for v0.2 ](https://github.com/fedimint/fedimint/issues/3863)
- [Excessively long tmp directories on MacOS](https://github.com/fedimint/fedimint/issues/3856)
- [Potential fedimint-cli improvements/problems](https://github.com/fedimint/fedimint/issues/3822)
- [Create tooling to analyze publicly available wallet data](https://github.com/fedimint/fedimint/issues/3843)
- [Remove `lightning-invoice` `std` feature from client](https://github.com/fedimint/fedimint/issues/3838)
- [Wallet won't detect spends constructed outside of federation's wallet](https://github.com/fedimint/fedimint/issues/3802)
- [`pay_bolt11_invoice` can make 2 calls to `fetch_registered_gateways` when paying invoice](https://github.com/fedimint/fedimint/issues/3842)
- [Devimint should be able to set non-localhost addresses](https://github.com/fedimint/fedimint/issues/3841)
- [`fedimint-cli spend` should have a flag to give exact change or error if it can't](https://github.com/fedimint/fedimint/issues/3834)
- [Return `incorrect_or_unknown_payment_details` if a payment hash cannot be found in the federation](https://github.com/fedimint/fedimint/issues/3826)
- [remove fedimint-ldk-node](https://github.com/fedimint/fedimint/issues/3738)
- [fedimint-client Builder is error-prone](https://github.com/fedimint/fedimint/issues/3748)
- [Combine e-cash state machines](https://github.com/fedimint/fedimint/issues/3741)
- [Setting gateway password with & character has undesired effects in CLI](https://github.com/fedimint/fedimint/issues/3784)
- [Unify `gateway-cli` and `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/1561)
- [`gateway-cli info` displays far too much information](https://github.com/fedimint/fedimint/issues/3815)
- [`fedimint-cli dev api` usability is meh.](https://github.com/fedimint/fedimint/issues/3194)
- [Axum API endpoints should report JSON validation errors](https://github.com/fedimint/fedimint/issues/1843)
- [0.2.0 Release Docs/Docker Update Checklist](https://github.com/fedimint/fedimint/issues/3737)
- [Allow setting up federation via `fedimint-cli admin …` commands](https://github.com/fedimint/fedimint/issues/3795)


# Open Pull Requests

- [feat: restart federation setup](https://github.com/fedimint/fedimint/pull/3669)
- [feat(ln-client): make LN gateway known upfront](https://github.com/fedimint/fedimint/pull/3882)
- [feat: Support receiving LN to multiple outputs](https://github.com/fedimint/fedimint/pull/3899)
- [refactor: amount improvements](https://github.com/fedimint/fedimint/pull/3889)
- [chore: separate fedimint config info from gateway info endpoint](https://github.com/fedimint/fedimint/pull/3880)
- [chore: use larger amounts in tests](https://github.com/fedimint/fedimint/pull/3872)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
- [Bump group from 0.12.1 to 0.13.0](https://github.com/fedimint/fedimint/pull/1062)
- [wip: bump docker images versioning](https://github.com/fedimint/fedimint/pull/3853)
- [chore: get rid of `DatabaseSource` workaround](https://github.com/fedimint/fedimint/pull/3781)


# Closed Issues

- [For the flakes in the fedi CI, we need devimint with 4d84c957dd751a9fb055f18c19461e6cd19cadc0 patch from fedimint](https://github.com/fedimint/fedimint/issues/3892)
- [Inter-Federation payments are broken for private payments](https://github.com/fedimint/fedimint/issues/3895)
- [Investigate `generate_epochs` off by one error](https://github.com/fedimint/fedimint/issues/3884)
- [Recovery tool tests check that change is recovered](https://github.com/fedimint/fedimint/issues/3789)
- [Backport PR `#3825`](https://github.com/fedimint/fedimint/issues/3849)
- [`fedimint-cli deposit-address` hard-codes 10 minute timeout](https://github.com/fedimint/fedimint/issues/3859)
- [Add `headless` mode configuration  to gatewayd](https://github.com/fedimint/fedimint/issues/2092)
- [Publish binairies for release branches](https://github.com/fedimint/fedimint/issues/3554)
- [[RC5] "The gateway is disconnected" on new federation setups](https://github.com/fedimint/fedimint/issues/3852)
- [Gateway API's `info` endpoint should be GET request](https://github.com/fedimint/fedimint/issues/3809)
- [Fix debian packages](https://github.com/fedimint/fedimint/issues/3766)
- [Getting some errors while commiting changes](https://github.com/fedimint/fedimint/issues/3829)
- [Client should not rely on `std` features of `lightning-invoice`](https://github.com/fedimint/fedimint/issues/3837)
- [Ability to complete DKG using `fedimint-cli admin ...`](https://github.com/fedimint/fedimint/issues/3315)
- [Gateway Failed to establish htlc stream (v0.2rc2)](https://github.com/fedimint/fedimint/issues/3806)
- [devimint: $FM_DATA_DIR should not be named `cfg`  and server data should live in it.](https://github.com/fedimint/fedimint/issues/3667)


# Closed Pull Requests

- [Backport fix: supply LN invoice features to LN gateway node](https://github.com/fedimint/fedimint/pull/3897)
- [fix: supply LN invoice features to LN gateway node](https://github.com/fedimint/fedimint/pull/3896)
- [fix: electrs new port causing bind conflicts](https://github.com/fedimint/fedimint/pull/3894)
- [refactor(devimint): add get_block_count to bitcoind](https://github.com/fedimint/fedimint/pull/3898)
- [fix(devimint): off-by-one error for mempool transactions](https://github.com/fedimint/fedimint/pull/3893)
- [fix: a reference to a no longer existing ln_tonic package/repo (v0.1)](https://github.com/fedimint/fedimint/pull/3890)
- [fix: a reference to a no longer existing ln_tonic package/repo (v0.1)](https://github.com/fedimint/fedimint/pull/3888)
- [fix: wasm-bindgen 0.2.88 was yanked](https://github.com/fedimint/fedimint/pull/3877)
- [[Backport releases/v0.2] chore: change some errors to warns/infos](https://github.com/fedimint/fedimint/pull/3886)
- [CLI: split and combine e-cash](https://github.com/fedimint/fedimint/pull/3879)
- [chore: change some errors to warns/infos](https://github.com/fedimint/fedimint/pull/3885)
- [test: verify recoverytool includes change outputs](https://github.com/fedimint/fedimint/pull/3865)
- [chore: change warning to a info](https://github.com/fedimint/fedimint/pull/3873)
- [chore: `nix flake update` (v0.2)](https://github.com/fedimint/fedimint/pull/3862)
- [[Backport releases/v0.2] chore: change warning to a info](https://github.com/fedimint/fedimint/pull/3878)
- [ feat: ability to customize version string when building custom bins ](https://github.com/fedimint/fedimint/pull/3858)
- [[backport] Increase BYTE_LIMIT to 50k](https://github.com/fedimint/fedimint/pull/3870)
- [[Backport releases/v0.2] Increase BYTE_LIMIT to 50k](https://github.com/fedimint/fedimint/pull/3871)
- [Increase BYTE_LIMIT to 50k](https://github.com/fedimint/fedimint/pull/3867)
- [DON'T MERGE: single guardian tests](https://github.com/fedimint/fedimint/pull/3517)
- [[Backport releases/v0.2] fix(cli): increase deposit timeout and make it configurable](https://github.com/fedimint/fedimint/pull/3869)
- [fix(cli): increase deposit timeout and make it configurable](https://github.com/fedimint/fedimint/pull/3864)
- [Introducing gateway admin UI (aka, Mintgate)](https://github.com/fedimint/fedimint/pull/1454)
- [feat: `just backport-pr`](https://github.com/fedimint/fedimint/pull/3861)
- [fix(fedimint-cli): create data dir if doesn't exist](https://github.com/fedimint/fedimint/pull/3860)
- [fix: make client less verbose](https://github.com/fedimint/fedimint/pull/3830)
- [chore: display message warning about docstring requirements](https://github.com/fedimint/fedimint/pull/3824)
- [Backport: allow setting gateway configuration when disconnected](https://github.com/fedimint/fedimint/pull/3857)
- [fix(gateway): allow setting configuration when disconnected](https://github.com/fedimint/fedimint/pull/3855)
- [Get rid of needless nixpkgs](https://github.com/fedimint/fedimint/pull/3823)
- [Update tls-download-mutinynet.sh to reflect snake case awaiting_password](https://github.com/fedimint/fedimint/pull/3851)
- [feat(fedimint-cli): added support to pay a lnurl](https://github.com/fedimint/fedimint/pull/3848)
- [[Backport releases/v0.2] feat(fedimint-cli): added support to pay a lnurl](https://github.com/fedimint/fedimint/pull/3854)
- [chore: change info endpoint http method to get](https://github.com/fedimint/fedimint/pull/3847)
- [chore: update nix flakes](https://github.com/fedimint/fedimint/pull/3850)
- [fix(fedimint-cli): create data dir if doesn't exist](https://github.com/fedimint/fedimint/pull/3825)
- [chore: bundle per-binary debs and rpms](https://github.com/fedimint/fedimint/pull/3836)
- [chore: refactor invoice expiration check in client](https://github.com/fedimint/fedimint/pull/3845)
- [[Backport releases/v0.2] chore: refactor invoice expiration check in client](https://github.com/fedimint/fedimint/pull/3846)
- [feat(wallet): special-case descriptor for single-guardian instances](https://github.com/fedimint/fedimint/pull/3821)
- [fix: don't depend on std features from lightning-invoice](https://github.com/fedimint/fedimint/pull/3839)
- [refactor: consensus_encode_to_vec can't fail](https://github.com/fedimint/fedimint/pull/3832)
- [Backport: don't depend on std features from lightning-invoice](https://github.com/fedimint/fedimint/pull/3840)
- [[Backport releases/v0.2] fix(gateway): disconnect before changing the network](https://github.com/fedimint/fedimint/pull/3835)
- [fix(gateway): disconnect before changing the network](https://github.com/fedimint/fedimint/pull/3833)
- [Make LN payments more private](https://github.com/fedimint/fedimint/pull/3816)
- [Backport private LN payments](https://github.com/fedimint/fedimint/pull/3817)
- [chore: make `just mprocs` parametric](https://github.com/fedimint/fedimint/pull/3827)
- [Gateway hotfix](https://github.com/fedimint/fedimint/pull/3812)
