### Client

- https://github.com/fedimint/fedimint/issues/4355
- https://github.com/fedimint/fedimint/pull/4282
- https://github.com/fedimint/fedimint/pull/4356
- https://github.com/fedimint/fedimint/pull/4326#issuecomment-1946231291

### Testing

- https://github.com/fedimint/fedimint/pull/4328
- https://github.com/fedimint/fedimint/pull/4247
- https://github.com/fedimint/fedimint/issues/4208
- https://github.com/fedimint/fedimint/pull/4320
- https://github.com/fedimint/fedimint/issues/4350
- https://github.com/fedimint/fedimint/issues/4290
- https://github.com/fedimint/fedimint/issues/4308
- https://github.com/fedimint/fedimint/issues/3234#issuecomment-1949526617
- https://github.com/fedimint/fedimint/issues/4305#issuecomment-1947516597
- https://github.com/fedimint/fedimint/issues/4313
- https://github.com/fedimint/fedimint/issues/4312
- https://github.com/fedimint/fedimint/pull/4318

### Dev env

- https://github.com/fedimint/fedimint/pull/4360

### Server

- https://github.com/fedimint/fedimint/pull/4361
- https://github.com/fedimint/fedimint/pull/4343

### Gateway

- https://github.com/fedimint/fedimint/pull/4327
- https://github.com/fedimint/fedimint/pull/4338

### Other

- https://github.com/fedimint/fedimint/pull/4339
- https://github.com/fedimint/fedimint/pull/4346
- https://github.com/fedimint/fedimint/pull/4354
- https://github.com/fedimint/fedimint/pull/4086
- https://github.com/fedimint/fedimint/pull/4335
- https://github.com/fedimint/fedimint/pull/4275
- https://github.com/fedimint/fedimint/pull/4357/files

### UI

- https://github.com/fedimint/ui/pull/377
- https://github.com/fedimint/fedimint/issues/4348

### Lightning

- https://github.com/fedimint/fedimint/issues/1241#issuecomment-1947660985

# Open Issues

- [Any sleep or wait in tests should be preceeded by log statement ](https://github.com/fedimint/fedimint/issues/1792)
- [reissue_external_notes doesn't work offline](https://github.com/fedimint/fedimint/issues/4355)
- [test_can_change_routing_fees flaky](https://github.com/fedimint/fedimint/issues/4350)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [Backport PR `#4347`](https://github.com/fedimint/fedimint/issues/4348)
- [`0.2.2` release binaries are incomplete ](https://github.com/fedimint/fedimint/issues/4305)
- [Gateway support for receiving multi-path payments](https://github.com/fedimint/fedimint/issues/1241)
- [Backport PR `#4138`](https://github.com/fedimint/fedimint/issues/4341)
- [`LeaveFederation` gateway RPC should optimistically try to de-register itself from the federation](https://github.com/fedimint/fedimint/issues/4027)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [re-enable test_gateway_configuration (flaky)](https://github.com/fedimint/fedimint/issues/4290)
- [Add Git commit checks to disallow `.unwrap()` ](https://github.com/fedimint/fedimint/issues/4313)
- [Investigate electrs warnings in our tests](https://github.com/fedimint/fedimint/issues/4312)
- [re-enable test_restart_setup (flaky)](https://github.com/fedimint/fedimint/issues/4308)
- [Allow filtering of `ActiveStateKey` and `InactiveStateKey` by `module_instance_id`](https://github.com/fedimint/fedimint/issues/4287)
- [Add a test for session completion](https://github.com/fedimint/fedimint/issues/4208)
- [Umbrel App](https://github.com/fedimint/fedimint/issues/4242)
- [Register wallets with Federation](https://github.com/fedimint/fedimint/issues/4285)
- [Gateway should retry if registration fails](https://github.com/fedimint/fedimint/issues/4280)
- [Future directions in client development](https://github.com/fedimint/fedimint/issues/4251)
- [Document client builder](https://github.com/fedimint/fedimint/issues/4264)
- [Devimint should save one invite code per guardian](https://github.com/fedimint/fedimint/issues/4225)
- [Invite codes should be able to encode arbitrary number of guardian URLs](https://github.com/fedimint/fedimint/issues/4306)


# Open Pull Requests

- [chore: client state machine migrations](https://github.com/fedimint/fedimint/pull/4282)
- [chore: remove unused `GatewayRequest` struct](https://github.com/fedimint/fedimint/pull/4358)
- [fix: remove use of system time in ln client](https://github.com/fedimint/fedimint/pull/4356)
- [feat(flake): use `sccache` in the dev shell](https://github.com/fedimint/fedimint/pull/4360)
- [chore: remove unneeded clippy exceptions](https://github.com/fedimint/fedimint/pull/4359)
- [chore: add single peer request strategy](https://github.com/fedimint/fedimint/pull/4361)
- [feat: save invite code for each guardian](https://github.com/fedimint/fedimint/pull/4318)
- [Upgrade to ldk-node 0.2.1](https://github.com/fedimint/fedimint/pull/4354)
- [chore: migrate to miniscript v10](https://github.com/fedimint/fedimint/pull/4086)
- [feat: immutable data structure for memdb](https://github.com/fedimint/fedimint/pull/4335)
- [test and improve gateway short channel id assignments](https://github.com/fedimint/fedimint/pull/4275)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [chore: remove unneeded usage of `pub` throughout gateway code](https://github.com/fedimint/fedimint/pull/4357)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [Gateway has built-in LDK lightning node (and it generates invoices rather than the client)](https://github.com/fedimint/fedimint/pull/4338)
- [chore: export overlays as flake output (v0.2)](https://github.com/fedimint/fedimint/pull/4349)
- [chore: re-enable sends_ecash_out_of_band_cancel](https://github.com/fedimint/fedimint/pull/4320)
- [ci sandbox - testing only](https://github.com/fedimint/fedimint/pull/4342)
- [ chore: cap maximum backup size at 64KiB](https://github.com/fedimint/fedimint/pull/4343)
- [feat: Impl Eq & ParialEq for OOBNotes](https://github.com/fedimint/fedimint/pull/4346)
- [Degraded federations for devimint and rust tests](https://github.com/fedimint/fedimint/pull/4247)
- [[do not merge] chore: more wasm tests](https://github.com/fedimint/fedimint/pull/4328)
- [feat: simple release signing system](https://github.com/fedimint/fedimint/pull/4339)
- [Remove FederationInfo](https://github.com/fedimint/fedimint/pull/4297)
- [cleanup: remove invite code from client db](https://github.com/fedimint/fedimint/pull/4326)
- [[DRAFT]: Gatewayd migrations](https://github.com/fedimint/fedimint/pull/4327)
- [chore: do not model write latency, read one is enough](https://github.com/fedimint/fedimint/pull/4257)
- [ fix: recovery waiting for the last session to close (mostly in tests) ](https://github.com/fedimint/fedimint/pull/4148)


# Closed Issues

- [The case for pseudonomous federation user accounts](https://github.com/fedimint/fedimint/issues/4352)
- [`nix develop` fails on MacOS on `releases/v0.2` but not on `master`](https://github.com/fedimint/fedimint/issues/4217)
- [Gateway does not register directly after restart](https://github.com/fedimint/fedimint/issues/3338)
- [Gateway registrations should use `gateway_id` instead of `node_pub_key` on server side](https://github.com/fedimint/fedimint/issues/3290)
- [`verify_rpc` in tests needs to go](https://github.com/fedimint/fedimint/issues/4307)
- [Fix Mint restore SM breaking change](https://github.com/fedimint/fedimint/issues/4271)


# Closed Pull Requests

- [fix: wait longer for lnd startup in reconnection test](https://github.com/fedimint/fedimint/pull/4351)
- [refactor: remove TieredMulti from MintInput and MintOutput, use single ecash notes instead](https://github.com/fedimint/fedimint/pull/3227)
- [Gateway registrations are stored on servers by `gateway_id`](https://github.com/fedimint/fedimint/pull/3389)
- [fix: disable flaky test_can_change_routing_fees](https://github.com/fedimint/fedimint/pull/4301)
- [refactor: improve client executor loop](https://github.com/fedimint/fedimint/pull/4230)
- [refactor(flake): export our overlays](https://github.com/fedimint/fedimint/pull/4347)
- [fix: stackoverflow link returns 403 in CI check](https://github.com/fedimint/fedimint/pull/4345)
- [chore: poll longer in devimint](https://github.com/fedimint/fedimint/pull/4344)
- [fix(ci): androideabi -> android in exclude list](https://github.com/fedimint/fedimint/pull/4337)
- [chore(memdb): use rwlock](https://github.com/fedimint/fedimint/pull/4340)
- [chore: better consensus item formatting](https://github.com/fedimint/fedimint/pull/4332)
- [chore: improve autocommit error debug messages](https://github.com/fedimint/fedimint/pull/4331)
- [fix: recognise vetted gateways configured in base meta](https://github.com/fedimint/fedimint/pull/4138)
- [chore: add highest-level logs to sends_ecash_out_of_band](https://github.com/fedimint/fedimint/pull/4333)
- [chore: no longer dead code](https://github.com/fedimint/fedimint/pull/4334)
- [chore: Notifier::notify improve logging](https://github.com/fedimint/fedimint/pull/4330)
- [fix(memdb): waaay too slow, at least use rwlock](https://github.com/fedimint/fedimint/pull/4329)
- [ fix(ci): don't use nix-fast-build for x-compiling on macos](https://github.com/fedimint/fedimint/pull/4336)
- [[repro, don't merge]: peer comms going crazy on random fake network error](https://github.com/fedimint/fedimint/pull/4250)
- [fix: build containers with normal `nix build`](https://github.com/fedimint/fedimint/pull/4324)
- [chore: skip rust_unit_tests in backwards-compatibility tests](https://github.com/fedimint/fedimint/pull/4323)
- [chore: try to re-enable test_can_change_routing_fees](https://github.com/fedimint/fedimint/pull/4322)
- [feat: return transaction error from await_tx_accepted](https://github.com/fedimint/fedimint/pull/4325)
- [chore: verify_gateway_rpc_success and verify_gateway_rpc_failure](https://github.com/fedimint/fedimint/pull/4310)
- [fix(ci): typo, failing master branch build](https://github.com/fedimint/fedimint/pull/4321)
- [fix: switch back to `nix build` for release builds on master](https://github.com/fedimint/fedimint/pull/4314)
- [chore: re-enable test_gateway_configuration](https://github.com/fedimint/fedimint/pull/4319)
- [chore: anti-flakiness spring offensive](https://github.com/fedimint/fedimint/pull/4278)
- [refactor: use version hash CLI helper (v0.2)](https://github.com/fedimint/fedimint/pull/4315)
- [fix(ci): client-pkgs doesn't contain any binaries (v0.2)](https://github.com/fedimint/fedimint/pull/4317)
- [chore: give macos-14 runner some time to cross-compile everything](https://github.com/fedimint/fedimint/pull/4316)
- [fix(flake): don't install some irrelevant things](https://github.com/fedimint/fedimint/pull/4303)
- [feat: wasm ecash tests](https://github.com/fedimint/fedimint/pull/4304)
- [chore: ignore TracingSetup test in client db migration tests](https://github.com/fedimint/fedimint/pull/4311)
- [[ignore] test the merge queue extra tests](https://github.com/fedimint/fedimint/pull/4292)
- [fix: test_restart_setup doesn't allocate enough ports](https://github.com/fedimint/fedimint/pull/4294)
- [ [ignore] (2) test the merge queue extra tests](https://github.com/fedimint/fedimint/pull/4309)
- [fix: gateway panic on two parallel join-federation requests](https://github.com/fedimint/fedimint/pull/4295)
- [fix: possible panic on server shutdown](https://github.com/fedimint/fedimint/pull/4298)
- [fix: remove random timeout from download of client config](https://github.com/fedimint/fedimint/pull/4261)
- [feat: latency tests on a degraded federation](https://github.com/fedimint/fedimint/pull/4173)
- [cleanup: remove operation id argument from await_tx_accepted](https://github.com/fedimint/fedimint/pull/4296)
