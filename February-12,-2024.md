
## Spring flake offensive

- WAR https://github.com/fedimint/fedimint/pull/4278
- disabled some https://github.com/fedimint/fedimint/issues/4290
- random peer errors https://github.com/fedimint/fedimint/issues/4281
- doesn't allocate enough https://github.com/fedimint/fedimint/pull/4294

## DB

- filtering https://github.com/fedimint/fedimint/issues/4287

## Consensus

- audit https://github.com/fedimint/fedimint/issues/4283
- network errors https://github.com/fedimint/fedimint/pull/4250

## Client

- refactor https://github.com/fedimint/fedimint/pull/4230
- migrations https://github.com/fedimint/fedimint/pull/4282
- random timeout https://github.com/fedimint/fedimint/pull/4261
- await_tx_accepted https://github.com/fedimint/fedimint/pull/4296
- registering https://github.com/fedimint/fedimint/issues/4285
- https://github.com/fedimint/fedimint/issues/1477
- document client builder https://github.com/fedimint/fedimint/issues/4264
- future directinos https://github.com/fedimint/fedimint/issues/4251
- FederationInfo https://github.com/fedimint/fedimint/pull/4297
- wait for last session https://github.com/fedimint/fedimint/pull/4148

# Other

- miniscript https://github.com/fedimint/fedimint/pull/4086
- https://github.com/fedimint/fedimint/issues/4306
- kv store https://github.com/fedimint/fedimint/issues/4284
- hardening https://github.com/fedimint/fedimint/issues/4289
- umbrel https://github.com/fedimint/fedimint/issues/4242

## Release

- Docker files https://github.com/fedimint/fedimint/issues/4262
- docker updates https://github.com/fedimint/fedimint/pull/4269
- https://github.com/fedimint/fedimint/issues/4273
- https://github.com/fedimint/fedimint/issues/4305

## Lightning

- retry registration https://github.com/fedimint/fedimint/issues/4280
- quicker invoices https://github.com/fedimint/fedimint/issues/4246
- https://github.com/fedimint/fedimint/pull/3468
- https://github.com/fedimint/fedimint/pull/4295
- scid https://github.com/fedimint/fedimint/pull/4275

## Tests

- degraded https://github.com/fedimint/fedimint/pull/4247
- degraded latency https://github.com/fedimint/fedimint/pull/4173
- wasm ecash tests https://github.com/fedimint/fedimint/pull/4304

# Open Issues

- [re-enable test_gateway_configuration (flaky)](https://github.com/fedimint/fedimint/issues/4290)
- [re-enable test_gateway_client_pay_unpayable_invoice (flaky)](https://github.com/fedimint/fedimint/issues/4302)
- [re-enable test_can_change_routing_fees (flaky)](https://github.com/fedimint/fedimint/issues/4300)
- [Devimint should save one invite code per guardian](https://github.com/fedimint/fedimint/issues/4225)
- [Implement KV storage micro service](https://github.com/fedimint/fedimint/issues/4284)
- [Allow filtering of `ActiveStateKey` and `InactiveStateKey` by `module_instance_id`](https://github.com/fedimint/fedimint/issues/4287)
- [Re-enable random peer networking errors](https://github.com/fedimint/fedimint/issues/4281)
- [LDK Node gateway backend with LSP Spec integration](https://github.com/fedimint/fedimint/issues/4095)
- [re-enable sends_ecash_out_of_band_cancel disabled (flaky)](https://github.com/fedimint/fedimint/issues/4293)
- [Public usage hardening](https://github.com/fedimint/fedimint/issues/4289)
- [Test how client handles federations charging fees](https://github.com/fedimint/fedimint/issues/4060)
- [Register wallets with Federation](https://github.com/fedimint/fedimint/issues/4285)
- [Make audit functionality more useful](https://github.com/fedimint/fedimint/issues/4283)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [How to organize our docker files](https://github.com/fedimint/fedimint/issues/4262)
- [Gateway should retry if registration fails](https://github.com/fedimint/fedimint/issues/4280)
- [Ability to run full test suite (rust and devimint) where all 4-guardian federations have 1 offline](https://github.com/fedimint/fedimint/issues/4171)
- [Intermittant CI failure tracking issue II](https://github.com/fedimint/fedimint/issues/2825)
- [Umbrel App](https://github.com/fedimint/fedimint/issues/4242)
- [Release binaries lack version in their file names](https://github.com/fedimint/fedimint/issues/4273)
- [Update rust-bitcoin](https://github.com/fedimint/fedimint/issues/2356)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [Gateway: withdrawal to address from wrong network results in 500 error](https://github.com/fedimint/fedimint/issues/3575)
- [Investigate excessive p2p reconnects seen in the wild](https://github.com/fedimint/fedimint/issues/4157)
- [Document client builder](https://github.com/fedimint/fedimint/issues/4264)
- [Investtigate why re-joining a federation every time the client is started works](https://github.com/fedimint/fedimint/issues/4265)
- [Build and push mutinynet-bitcoind CI job fails](https://github.com/fedimint/fedimint/issues/4243)
- [Quicker Lightning Invoice Generation](https://github.com/fedimint/fedimint/issues/4246)
- [Future directions in client development](https://github.com/fedimint/fedimint/issues/4251)
- [Convert electrum merkle proofs to txoutproofs](https://github.com/fedimint/fedimint/issues/4223)
- [Docker deployment tests](https://github.com/fedimint/fedimint/issues/4201)


# Open Pull Requests

- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [fix(flake): don't install some irrelevant things](https://github.com/fedimint/fedimint/pull/4303)
- [feat: wasm ecash tests](https://github.com/fedimint/fedimint/pull/4304)
- [chore: anti-flakiness spring offensive](https://github.com/fedimint/fedimint/pull/4278)
- [fix: possible panic on server shutdown](https://github.com/fedimint/fedimint/pull/4298)
- [[ignore] test the merge queue extra tests](https://github.com/fedimint/fedimint/pull/4292)
- [Remove FederationInfo](https://github.com/fedimint/fedimint/pull/4297)
- [cleanup: remove operation id argument from await_tx_accepted](https://github.com/fedimint/fedimint/pull/4296)
- [fix: remove random timeout from download of client config](https://github.com/fedimint/fedimint/pull/4261)
- [fix: gateway panic on two parallel join-federation requests](https://github.com/fedimint/fedimint/pull/4295)
- [fix: test_restart_setup doesn't allocate enough ports](https://github.com/fedimint/fedimint/pull/4294)
- [fix: disable flaky test_can_change_routing_fees](https://github.com/fedimint/fedimint/pull/4301)
- [refactor: improve client executor loop](https://github.com/fedimint/fedimint/pull/4230)
- [chore: client state machine migrations](https://github.com/fedimint/fedimint/pull/4282)
- [chore: migrate to miniscript v10](https://github.com/fedimint/fedimint/pull/4086)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [test and improve gateway short channel id assignments](https://github.com/fedimint/fedimint/pull/4275)
- [fix: recognise vetted gateways configured in base meta](https://github.com/fedimint/fedimint/pull/4138)
- [fix: restore in latency tests for 0.2](https://github.com/fedimint/fedimint/pull/4238)
- [wip: degraded devimint](https://github.com/fedimint/fedimint/pull/4247)
- [chore: do not model write latency, read one is enough](https://github.com/fedimint/fedimint/pull/4257)
- [test: assert that clients join degraded federations promptly](https://github.com/fedimint/fedimint/pull/4226)
- [v0.2.2 mainnet scripts](https://github.com/fedimint/fedimint/pull/4269)
- [fix: update docker paths for CI build and push jobs](https://github.com/fedimint/fedimint/pull/4253)
- [[repro, don't merge]: peer comms going crazy on random fake network error](https://github.com/fedimint/fedimint/pull/4250)
- [wip(refactor): make `WsFederationApi` `OperationId` based](https://github.com/fedimint/fedimint/pull/4094)
- [feat: latency tests on a degraded federation](https://github.com/fedimint/fedimint/pull/4173)
- [ fix: recovery waiting for the last session to close (mostly in tests) ](https://github.com/fedimint/fedimint/pull/4148)


# Closed Issues

- [Fix Mint restore SM breaking change](https://github.com/fedimint/fedimint/issues/4271)
- [`GW_ANNOUNCEMENT_TTL` is defined twice](https://github.com/fedimint/fedimint/issues/4279)
- [`api_endpoint!` invocation should require a version number in which an api was introduced](https://github.com/fedimint/fedimint/issues/4190)
- [Log output outcome failure](https://github.com/fedimint/fedimint/issues/4196)
- [Backwards-compatibility tests for 0.2.1 <> 0.2.2 and 0.2.2 <> master](https://github.com/fedimint/fedimint/issues/4207)
- [Release 0.2.2](https://github.com/fedimint/fedimint/issues/4205)
- [Modules can't write to `0x50` database key](https://github.com/fedimint/fedimint/issues/3481)
- [[ignore]](https://github.com/fedimint/fedimint/issues/4249)
- [Upload DEB packages conflict](https://github.com/fedimint/fedimint/issues/4241)


# Closed Pull Requests

- [fix: broken db backward compat (MintRestoreStateMachine)](https://github.com/fedimint/fedimint/pull/4274)
- [chore(portalloc): increase port allocation time](https://github.com/fedimint/fedimint/pull/4299)
- [feat: wasm test concurrency](https://github.com/fedimint/fedimint/pull/4291)
- [[Backport releases/v0.2] chore: during dkg generate peer-ids by peer name ordering](https://github.com/fedimint/fedimint/pull/4286)
- [feat: decoding of url-safe base64 encoding for oobnotes](https://github.com/fedimint/fedimint/pull/4259)
- [chore: gateway integration tests use select_client, not remove_client](https://github.com/fedimint/fedimint/pull/4266)
- [chore: remove unused constants](https://github.com/fedimint/fedimint/pull/4288)
- [test gateway fees and revise docker defaults](https://github.com/fedimint/fedimint/pull/4108)
- [ chore: try if flakiness is caused by random crits.  [ do not merge ]](https://github.com/fedimint/fedimint/pull/4276)
- [chore: check out if nix-fast-build would work for us](https://github.com/fedimint/fedimint/pull/4258)
- [chore: during dkg generate peer-ids by peer name ordering](https://github.com/fedimint/fedimint/pull/4178)
- [refactor(nix): split workspaceCov into separate build and test steps](https://github.com/fedimint/fedimint/pull/4277)
- [Add doc strings to gateway/ln-gateway/src/bin/gatewayd.rs](https://github.com/fedimint/fedimint/pull/4063)
- [chore: document version an endpoint was introduced in ...](https://github.com/fedimint/fedimint/pull/4267)
- [chore(ci): test dev shell building](https://github.com/fedimint/fedimint/pull/4256)
- [feat: decoding of url-safe base64 encoding for oobnotes (v0.2)](https://github.com/fedimint/fedimint/pull/4260)
- [fix: document consensus](https://github.com/fedimint/fedimint/pull/4270)
- [ chore: test tests  with nix-fast-build](https://github.com/fedimint/fedimint/pull/4272)
- [chore: dont fail server db migration on unknown module](https://github.com/fedimint/fedimint/pull/4268)
- [chore: client module recovery refactor](https://github.com/fedimint/fedimint/pull/4035)
- [chore: add backwards compatibility test as just command](https://github.com/fedimint/fedimint/pull/4263)
- [chore: make debug statement more informative](https://github.com/fedimint/fedimint/pull/4240)
- [fix: raw bytes Debug formatting](https://github.com/fedimint/fedimint/pull/4255)
- [ci sandbox](https://github.com/fedimint/fedimint/pull/4050)
- [wip: add releases/v0.2 branch to backwards-compatibility matrix](https://github.com/fedimint/fedimint/pull/4215)
- [DO NOT MERGE - sanity check releases/v0.2 with all tests degraded](https://github.com/fedimint/fedimint/pull/4254)
- [chore: collect env variables in `envs.rs` modules](https://github.com/fedimint/fedimint/pull/4248)
- [chore: cut release 0.2.2](https://github.com/fedimint/fedimint/pull/4252)
- [Document fedimintd/src/fedimintd.rs](https://github.com/fedimint/fedimint/pull/4113)
- [Run devimint and rust tests with 1/4 guardians offline](https://github.com/fedimint/fedimint/pull/4198)
- [feat: overridable binaries and cross test](https://github.com/fedimint/fedimint/pull/3982)
- [chore: Migrate `DatabaseVersion` to global namespace](https://github.com/fedimint/fedimint/pull/4192)
- [cleanup: remove unused error paths and consistently retry all errors](https://github.com/fedimint/fedimint/pull/4221)
- [chore: update flakebox to remove a workaround](https://github.com/fedimint/fedimint/pull/4245)
- [fix: fail to upload debs/rpms bundle on master](https://github.com/fedimint/fedimint/pull/4244)
- [Revert "chore: `nix flake update`"](https://github.com/fedimint/fedimint/pull/4234)
- [feat: set mpp for generated invoices](https://github.com/fedimint/fedimint/pull/4169)
