### CLI

- laundry list https://github.com/fedimint/fedimint/issues/3822
- `dev api` https://github.com/fedimint/fedimint/issues/3194
- gateway-cli too verbose https://github.com/fedimint/fedimint/issues/3815
- unify https://github.com/fedimint/fedimint/issues/1561
- arbitrary secrets https://github.com/fedimint/fedimint/issues/3828
- setup federation https://github.com/fedimint/fedimint/pull/3796
- `&` causes problems https://github.com/fedimint/fedimint/issues/3784
- create datadir https://github.com/fedimint/fedimint/pull/3825

### Client

- combine ecash state machines https://github.com/fedimint/fedimint/issues/3741
- builder error-prone https://github.com/fedimint/fedimint/issues/3748
- less verbose https://github.com/fedimint/fedimint/pull/3830
- derivation https://github.com/fedimint/fedimint/pull/3740

### Gateway

- GET https://github.com/fedimint/fedimint/issues/3809
- probing https://github.com/fedimint/fedimint/issues/3826
- htlc failure https://github.com/fedimint/fedimint/issues/3806
- more private https://github.com/fedimint/fedimint/pull/3816
- backport https://github.com/fedimint/fedimint/pull/3817
- lnurl https://github.com/fedimint/fedimint/pull/3820
- hotfix https://github.com/fedimint/fedimint/pull/3812
- ng https://github.com/fedimint/fedimint/pull/3468
- remove network_to_currency https://github.com/fedimint/fedimint/pull/3819
- log withdrawals https://github.com/fedimint/fedimint/pull/3818
- mainnet network https://github.com/fedimint/fedimint/pull/3811
- withdraw all https://github.com/fedimint/fedimint/pull/3755
- cln concurrency https://github.com/fedimint/fedimint/pull/3742
- longer timeout https://github.com/fedimint/fedimint/pull/3762

### Wallet

- fix recovery tool https://github.com/fedimint/fedimint/pull/3746
- detect external spends https://github.com/fedimint/fedimint/issues/3802
- corner case https://github.com/fedimint/fedimint/issues/3797
- recover change https://github.com/fedimint/fedimint/issues/3789
- recovery tool tests https://github.com/fedimint/fedimint/pull/3777

### fedimintd

- require bitcoin env var https://github.com/fedimint/fedimint/issues/3794
- clarify args https://github.com/fedimint/fedimint/issues/3793
- remove staged artifacts https://github.com/fedimint/fedimint/issues/3788

### Docs

- warn https://github.com/fedimint/fedimint/issues/3807
- progress https://github.com/fedimint/fedimint/pull/3824
- docs for release https://github.com/fedimint/fedimint/issues/3737

### Consensus

- measure ordering latency https://github.com/fedimint/fedimint/issues/3759
- restart setup https://github.com/fedimint/fedimint/pull/3669
- lower cpu usage https://github.com/fedimint/fedimint/pull/3801
- warnings https://github.com/fedimint/fedimint/pull/3775
- ignore uncommitted writes https://github.com/fedimint/fedimint/pull/3756
- always propose https://github.com/fedimint/fedimint/pull/3758

### Release

- binaries https://github.com/fedimint/fedimint/issues/3554
- fix debian packages https://github.com/fedimint/fedimint/issues/3766
- remove fedimint-ldk-node https://github.com/fedimint/fedimint/issues/3738

### DB

- databasesource https://github.com/fedimint/fedimint/pull/3781

### Dev env

- remove client https://github.com/fedimint/fedimint/pull/3698
- reorganize devimint dir https://github.com/fedimint/fedimint/pull/3798
- parametric just mprocs https://github.com/fedimint/fedimint/pull/3827
- single guardian https://github.com/fedimint/fedimint/pull/3821
- fedimint-build https://github.com/fedimint/fedimint/issues/3773
- clean out nixpkgs https://github.com/fedimint/fedimint/pull/3823
- advisory db https://github.com/fedimint/fedimint/pull/3780














# Open Issues

- [`gateway-cli info` displays far too much information](https://github.com/fedimint/fedimint/issues/3815)
- [Gateway API's `info` endpoint should be GET request](https://github.com/fedimint/fedimint/issues/3809)
- [Potential fedimint-cli improvements/problems](https://github.com/fedimint/fedimint/issues/3822)
- [fedimint-cli can't restore arbitrary secrets](https://github.com/fedimint/fedimint/issues/3828)
- [Modularize `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/3630)
- [Ability to complete DKG using `fedimint-cli admin ...`](https://github.com/fedimint/fedimint/issues/3315)
- [Return `incorrect_or_unknown_payment_details` if a payment hash cannot be found in the federation](https://github.com/fedimint/fedimint/issues/3826)
- [Wallet won't detect spends constructed outside of federation's wallet](https://github.com/fedimint/fedimint/issues/3802)
- [Should we require `FM_BITCOIN_RPC_KIND` env var for startup?](https://github.com/fedimint/fedimint/issues/3794)
- [Clarify or remove some `fedimintd` CLI arguments](https://github.com/fedimint/fedimint/issues/3793)
- [Take our documentation game to the next level](https://github.com/fedimint/fedimint/issues/3807)
- [Do not give full invoice to LN Gateway when sending lightning payments](https://github.com/fedimint/fedimint/issues/278)
- [Release 0.2.0](https://github.com/fedimint/fedimint/issues/3722)
- [Gateway Failed to establish htlc stream (v0.2rc2)](https://github.com/fedimint/fedimint/issues/3806)
- [Run fedimintd in replit](https://github.com/fedimint/fedimint/issues/1435)
- [Gateway CLI should be able to spend / reissue ecash](https://github.com/fedimint/fedimint/issues/1178)
- [Unify `gateway-cli` and `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/1561)
- [gateway-cli returns user-friendly error messages](https://github.com/fedimint/fedimint/issues/1999)
- [Add test that client / CLI work with configs containing unknown modules](https://github.com/fedimint/fedimint/issues/2045)
- [`just mprocs` is causing global warming](https://github.com/fedimint/fedimint/issues/3782)
- [Recovery tool tests check that change is recovered](https://github.com/fedimint/fedimint/issues/3789)
- [Recover operation log](https://github.com/fedimint/fedimint/issues/3493)
- [Wallet corner case handling](https://github.com/fedimint/fedimint/issues/3797)
- [Allow setting up federation via `fedimint-cli admin …` commands](https://github.com/fedimint/fedimint/issues/3795)
- [0.2.0 Release Docs/Docker Update Checklist](https://github.com/fedimint/fedimint/issues/3737)
- [Safely  remove staged config artifacts when we start consensus](https://github.com/fedimint/fedimint/issues/3788)
- [List fedimintd server artifacts created on setup](https://github.com/fedimint/fedimint/issues/3692)
- [Setting gateway password with & character has undesired effects in CLI](https://github.com/fedimint/fedimint/issues/3784)
- [Publish binairies for release branches](https://github.com/fedimint/fedimint/issues/3554)
- [Measure consensus ordering latency](https://github.com/fedimint/fedimint/issues/3759)
- [Combine e-cash state machines](https://github.com/fedimint/fedimint/issues/3741)
- [Publish `fedimint-build` as general purpose crate so other projects can use it](https://github.com/fedimint/fedimint/issues/3773)
- [Fix debian packages](https://github.com/fedimint/fedimint/issues/3766)
- [Intermittant CI failure tracking issue II](https://github.com/fedimint/fedimint/issues/2825)
- [Axum API endpoints should report JSON validation errors](https://github.com/fedimint/fedimint/issues/1843)
- [`fedimint-cli dev api` usability is meh.](https://github.com/fedimint/fedimint/issues/3194)
- [fedimint-client Builder is error-prone](https://github.com/fedimint/fedimint/issues/3748)
- [test to ensure that we all out json-serialization is snake-case](https://github.com/fedimint/fedimint/issues/3736)
- [Keep nix versioning in lockstep with cargo versioning](https://github.com/fedimint/fedimint/issues/3739)
- [Remove workaround for `get_active_operations` returns oeprations IDs not associated with operations](https://github.com/fedimint/fedimint/issues/3687)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Add a test to make sure fetch_parameters_and_pay idempotent](https://github.com/fedimint/fedimint/issues/3677)
- [remove fedimint-ldk-node](https://github.com/fedimint/fedimint/issues/3738)


# Open Pull Requests

- [fix: make client less verbose](https://github.com/fedimint/fedimint/pull/3830)
- [WIP: backport private payments](https://github.com/fedimint/fedimint/pull/3817)
- [Make LN payments more private](https://github.com/fedimint/fedimint/pull/3816)
- [chore: make `just mprocs` parametric](https://github.com/fedimint/fedimint/pull/3827)
- [feat(wallet): special-case descriptor for single-guardian instances](https://github.com/fedimint/fedimint/pull/3821)
- [chore: display message warning about docstring requirements](https://github.com/fedimint/fedimint/pull/3824)
- [Get rid of needless nixpkgs](https://github.com/fedimint/fedimint/pull/3823)
- [feat: Support receiving LN for other users](https://github.com/fedimint/fedimint/pull/3820)
- [Gateway hotfix](https://github.com/fedimint/fedimint/pull/3812)
- [chore: get rid of `DatabaseSource` workaround](https://github.com/fedimint/fedimint/pull/3781)
- [WIP: allow setting up federation via `fedimint-cli`](https://github.com/fedimint/fedimint/pull/3796)
- [feat: restart federation setup](https://github.com/fedimint/fedimint/pull/3669)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [refactor: remove in-built client in devimint fed](https://github.com/fedimint/fedimint/pull/3698)


# Closed Issues

- [Getting some errors while commiting changes](https://github.com/fedimint/fedimint/issues/3829)
- [Gateway should log when you do on-chain withdrawal](https://github.com/fedimint/fedimint/issues/3751)
- [fedimint-cli doesn't create data dir](https://github.com/fedimint/fedimint/issues/3753)
- [Backport PR `#3755`](https://github.com/fedimint/fedimint/issues/3804)
- [Can't run gatewayd with LND on mainnet](https://github.com/fedimint/fedimint/issues/3810)
- [Gatewayd ignored `FM_GATEWAY_NETWORK`](https://github.com/fedimint/fedimint/issues/3808)
- [Easy to mis-type RPC requests](https://github.com/fedimint/fedimint/issues/3805)
- [Add automated tests for recovery tool](https://github.com/fedimint/fedimint/issues/3664)
- [Check if crates compile on their own](https://github.com/fedimint/fedimint/issues/3730)
- [Document how to get connection string using `websocat`](https://github.com/fedimint/fedimint/issues/1986)
- [Implement API endpoint that returns the federation's connection string](https://github.com/fedimint/fedimint/issues/2009)
- [Turn `tmuxinator` into re-usable `regfed`](https://github.com/fedimint/fedimint/issues/1987)
- [fedimint-cli can't withdraw "all"](https://github.com/fedimint/fedimint/issues/3752)
- [`fedimint-cli withdraw --amount all` assumes user has balance](https://github.com/fedimint/fedimint/issues/3754)
- [traefik fails to generate certificate for xmpp domain during tls-mutinynet setup](https://github.com/fedimint/fedimint/issues/3799)
- [External module developer environment v0](https://github.com/fedimint/fedimint/issues/2314)
- [Implement gateway client recovery](https://github.com/fedimint/fedimint/issues/3792)
- [Implement gateway client backup](https://github.com/fedimint/fedimint/issues/3791)
- [Lightning payment timeouts on AlephBFT when under load](https://github.com/fedimint/fedimint/issues/3621)
- [Backport PR `#3735`](https://github.com/fedimint/fedimint/issues/3745)
- [Add repository link to `Cargo.toml`s](https://github.com/fedimint/fedimint/issues/3725)
- [`audit` RPC logs logs "DatabaseTransaction has writes and has not called commit" warning](https://github.com/fedimint/fedimint/issues/3750)
- [`status` RPC always returns `last_contribution: 0`](https://github.com/fedimint/fedimint/issues/3744)
- [Backport PR `#3740`](https://github.com/fedimint/fedimint/issues/3767)
- [snake_case serialization in config & consensus API](https://github.com/fedimint/fedimint/issues/3743)
- [CLN gateway is 2x slower than LND gateway](https://github.com/fedimint/fedimint/issues/3705)
- [Detect `.cargo_vcs_info.json` when building from crates.io](https://github.com/fedimint/fedimint/issues/3727)
- [Idle federation uses significant amount of cpu](https://github.com/fedimint/fedimint/issues/3715)


# Closed Pull Requests

- [fix(fedimint-cli): create data dir if doesn't exist](https://github.com/fedimint/fedimint/pull/3825)
- [chore: remove unneeded network_to_currency](https://github.com/fedimint/fedimint/pull/3819)
- [chore: log successful ln-gateway withdrawal](https://github.com/fedimint/fedimint/pull/3818)
- [chore: improve organization of ./devimint](https://github.com/fedimint/fedimint/pull/3798)
- [feat: make FM_NUMBER_OF_ROUTE_HINTS default more explicit](https://github.com/fedimint/fedimint/pull/3814)
- [[Backport releases/v0.2] fix: allow `mainnet` as a valid network](https://github.com/fedimint/fedimint/pull/3813)
- [fix: only send authentication to one peer](https://github.com/fedimint/fedimint/pull/3785)
- [fix: allow `mainnet` as a valid network](https://github.com/fedimint/fedimint/pull/3811)
- [feat: added recoverytool tests](https://github.com/fedimint/fedimint/pull/3777)
- [[Backport releases/v0.2] fix 'withdraw all' feature](https://github.com/fedimint/fedimint/pull/3803)
- [chore: lower cpu use when consensus is running locally in dev profile](https://github.com/fedimint/fedimint/pull/3801)
- [fix 'withdraw all' feature](https://github.com/fedimint/fedimint/pull/3755)
- [chore: lower the parameters on latency tests](https://github.com/fedimint/fedimint/pull/3790)
- [fix: dont require muc.xmpp as a traefik router](https://github.com/fedimint/fedimint/pull/3800)
- [fedimint-client secret derivation path in fedimint-CLI](https://github.com/fedimint/fedimint/pull/3740)
- [feat: can pass --auth flag to `fedimint-cli dev api`](https://github.com/fedimint/fedimint/pull/3749)
- [Use IPV4 in tls-download-mutinynet.sh](https://github.com/fedimint/fedimint/pull/3783)
- [chore: cut release 0.2.0-rc3](https://github.com/fedimint/fedimint/pull/3787)
- [[Backport releases/v0.2] fix: avoid warnings on recovery from mid session crash](https://github.com/fedimint/fedimint/pull/3778)
- [[Backport releases/v0.2] feat: can pass --auth flag to `fedimint-cli dev api`](https://github.com/fedimint/fedimint/pull/3786)
- [fix: make consensus fast again](https://github.com/fedimint/fedimint/pull/3694)
- [[Backport releases/v0.2] chore: add repo link to `Cargo.toml` of published crates](https://github.com/fedimint/fedimint/pull/3779)
- [fix: nix advisory db update](https://github.com/fedimint/fedimint/pull/3780)
- [chore: add repo link to `Cargo.toml` of published crates](https://github.com/fedimint/fedimint/pull/3776)
- [fix: avoid warnings on recovery from mid session crash](https://github.com/fedimint/fedimint/pull/3775)
- [fix(cln-extension): avoid holding the sender lock during HTLC processing](https://github.com/fedimint/fedimint/pull/3742)
- [[Backport releases/v0.2] simplification: always propose block height and feerate votes](https://github.com/fedimint/fedimint/pull/3774)
- [chore: ignore uncommitted dbtx writes for endpoint audits](https://github.com/fedimint/fedimint/pull/3756)
- [[Backport releases/v0.2] fix: give gateway test more time to send/receive money](https://github.com/fedimint/fedimint/pull/3772)
- [simplification: always propose block height and feerate votes](https://github.com/fedimint/fedimint/pull/3758)
- [fix: run_dkg in background task instead of blocking](https://github.com/fedimint/fedimint/pull/3218)
- [chore(deps): bump cachix/cachix-action from 12 to 13](https://github.com/fedimint/fedimint/pull/3770)
- [chore(deps): bump cachix/install-nix-action from 23 to 24](https://github.com/fedimint/fedimint/pull/3769)
- [[Backport releases/v0.2] fix(api): serialize enums in snake case](https://github.com/fedimint/fedimint/pull/3771)
- [Backport: fedimint-client secret derivation path in fedimint-CLI](https://github.com/fedimint/fedimint/pull/3768)
- [fix: give gateway test more time to send/receive money](https://github.com/fedimint/fedimint/pull/3762)
- [fix(api): serialize enums in snake case](https://github.com/fedimint/fedimint/pull/3761)
- [Backport: feat: read git hash from .cargo_vcs_info.json if compiling release](https://github.com/fedimint/fedimint/pull/3760)
- [[Backport releases/v0.2] chore: ignore uncommitted dbtx writes for endpoint audits](https://github.com/fedimint/fedimint/pull/3765)
- [[Backport releases/v0.2] fix: use 33 byte tweaks in recovery tool parser](https://github.com/fedimint/fedimint/pull/3764)
- [[Backport releases/v0.2] fix(cln-extension): avoid holding the sender lock during HTLC processing](https://github.com/fedimint/fedimint/pull/3763)
- [fix: use 33 byte tweaks in recovery tool parser](https://github.com/fedimint/fedimint/pull/3746)
- [fix: `MintOperationMetaVariant` uses singular name](https://github.com/fedimint/fedimint/pull/3734)
- [feat: read git hash from .cargo_vcs_info.json if compiling release](https://github.com/fedimint/fedimint/pull/3735)
- [feat: add a heartbeat for peer status reporting](https://github.com/fedimint/fedimint/pull/3757)
- [[Backport releases/v0.2] fix: `MintOperationMetaVariant` uses singular name](https://github.com/fedimint/fedimint/pull/3747)
- [Fixes I had to apply to 0.2 to be able to release Fedimint on crates.io](https://github.com/fedimint/fedimint/pull/3729)
