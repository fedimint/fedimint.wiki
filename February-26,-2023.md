### Lightning

- receive for other users https://github.com/fedimint/fedimint/pull/3820
- remove active gateway https://github.com/fedimint/fedimint/issues/3844#issuecomment-1961949687
- faster gateway registration retries https://github.com/fedimint/fedimint/pull/4414
- https://github.com/fedimint/fedimint/issues/4014
- https://github.com/fedimint/fedimint/issues/4365
- enforce routing fees https://github.com/fedimint/fedimint/pull/4412
- remove gateway https://github.com/fedimint/fedimint/pull/4366

### Testing

- parallel backwards compatibility tests https://github.com/fedimint/fedimint/pull/4418
- unknown module https://github.com/fedimint/fedimint/pull/4399
- fix flaky test https://github.com/fedimint/fedimint/pull/4410
- ldk upgrade https://github.com/fedimint/fedimint/pull/4342
- fiat ci https://github.com/fedimint/fedimint/pull/4388
- backport real tests https://github.com/fedimint/fedimint/pull/4406
- log when sleeping https://github.com/fedimint/fedimint/pull/4376

### Client

- fees + note selection https://github.com/fedimint/fedimint/issues/4387
- network_timeout https://github.com/fedimint/fedimint/issues/4398
- re-issue external notes doesn't block https://github.com/fedimint/fedimint/pull/4384
- test parallel spends and re-issuances https://github.com/fedimint/fedimint/pull/4407
- document joining a federation https://github.com/fedimint/fedimint/pull/4409
- invite codes with more URLs https://github.com/fedimint/fedimint/pull/4371

### WASM

- mutex in wasm https://github.com/fedimint/fedimint/issues/4396
- wasm flake https://github.com/fedimint/fedimint/issues/4393
- elapsed helper https://github.com/fedimint/fedimint/issues/4383

### Recovery

- bloom filters https://github.com/fedimint/fedimint/issues/4416

### DOS

- roadmap https://github.com/fedimint/fedimint/issues/4385
- serialization https://github.com/fedimint/fedimint/issues/4395
- https://github.com/fedimint/fedimint/pull/4343#issuecomment-1960192354

### Other

- Close our PRs
- What happened to dependabot?
- more descriptive backport issues https://github.com/fedimint/fedimint/issues/4362
- cargo update https://github.com/fedimint/fedimint/pull/4408
- group dep https://github.com/fedimint/fedimint/issues/4400
- tohex https://github.com/fedimint/fedimint/pull/3994
- canonical encoding https://github.com/fedimint/fedimint/issues/4378

### UI

- backup keys https://github.com/fedimint/fedimint/pull/4415
- generate passwords https://github.com/fedimint/fedimint/issues/4364

### Release

- https://github.com/fedimint/fedimint/issues/4047
- https://github.com/orgs/fedimint/projects/5/views/9


# Open Issues

- [v0.3 release planning](https://github.com/fedimint/fedimint/issues/4047)
- [Improve e-cash note selection to support charging fees](https://github.com/fedimint/fedimint/issues/4387)
- [Anti DoS roadmap](https://github.com/fedimint/fedimint/issues/4385)
- [More efficient recovery through session range bloom filters](https://github.com/fedimint/fedimint/issues/4416)
- [Clarify gateway selection in `fedimint-ln-client`](https://github.com/fedimint/fedimint/issues/3844)
- [`fedimint-cli config` crashes if there are unknown modules](https://github.com/fedimint/fedimint/issues/3548)
- [Create `network_timeout` variable in the API client](https://github.com/fedimint/fedimint/issues/4398)
- [Gateway should retry if registration fails](https://github.com/fedimint/fedimint/issues/4280)
- [Review usage of `tokio::sync::Mutex` in WASM](https://github.com/fedimint/fedimint/issues/4396)
- [Upgrade `group` dependency](https://github.com/fedimint/fedimint/issues/4400)
- [test_can_change_routing_fees flaky](https://github.com/fedimint/fedimint/issues/4350)
- [Weird WASM flake](https://github.com/fedimint/fedimint/issues/4393)
- [Make guardian config+keys backupable via the admin UI](https://github.com/fedimint/fedimint/issues/4039)
- [Deserialization DoS protection tracking](https://github.com/fedimint/fedimint/issues/4395)
- [Client is less parallelism-safe than expected](https://github.com/fedimint/fedimint/issues/3988)
- [Cancelled LN payment update stream doesn't yield `Cancelled` state](https://github.com/fedimint/fedimint/issues/4014)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Create `.elapsed()` helper](https://github.com/fedimint/fedimint/issues/4383)
- [Add Git commit checks to disallow `.unwrap()` ](https://github.com/fedimint/fedimint/issues/4313)
- [Backport PR `#4373`](https://github.com/fedimint/fedimint/issues/4379)
- [Use canonical encoding for TLV-like structs](https://github.com/fedimint/fedimint/issues/4378)
- [`gateway-cli info` should report the SCID being used for each federation](https://github.com/fedimint/fedimint/issues/4365)
- [Don't allow guardians to choose a password but auto-generate it](https://github.com/fedimint/fedimint/issues/4364)


# Open Pull Requests

- [feat: Support receiving LN for other users](https://github.com/fedimint/fedimint/pull/3820)
- [fix: Gateway Enforce Routing Fees](https://github.com/fedimint/fedimint/pull/4412)
- [feat: allow multiple devimint clients with the same name](https://github.com/fedimint/fedimint/pull/4193)
- [Parallel backward compat. tests improvements](https://github.com/fedimint/fedimint/pull/4418)
- [chore(mint-client): test parallel spends and reissuances](https://github.com/fedimint/fedimint/pull/4407)
- [chore: cargo update](https://github.com/fedimint/fedimint/pull/4408)
- [Allow downloading guardian config](https://github.com/fedimint/fedimint/pull/4415)
- [chore: decrease sleep time when registration fails](https://github.com/fedimint/fedimint/pull/4414)
- [feat: `unknown` module](https://github.com/fedimint/fedimint/pull/4399)
- [fix: flaky test_can_change_routing_fees](https://github.com/fedimint/fedimint/pull/4410)
- [demo: ldk node upgrade with tests against real nodes](https://github.com/fedimint/fedimint/pull/4342)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [cleanup: remove invite code from client db](https://github.com/fedimint/fedimint/pull/4326)
- [chore: upgrade to ldk-node 0.2.1](https://github.com/fedimint/fedimint/pull/4354)
- [[Backport releases/v0.2] fix: run real fedimint-ln-gateway tests](https://github.com/fedimint/fedimint/pull/4406)
- [chore: remove unneeded usage of `pub` throughout gateway code](https://github.com/fedimint/fedimint/pull/4357)
- [ chore: cap maximum backup size at 64KiB](https://github.com/fedimint/fedimint/pull/4343)
- [feat: remove gateway from federation](https://github.com/fedimint/fedimint/pull/4366)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [Gateway has built-in LDK lightning node (and it generates invoices rather than the client)](https://github.com/fedimint/fedimint/pull/4338)


# Closed Issues

- [Add network to fedimint invite code](https://github.com/fedimint/fedimint/issues/4397)
- [Run backwards-compatibility tests in parallel](https://github.com/fedimint/fedimint/issues/4206)
- [Backport PR `#4356`](https://github.com/fedimint/fedimint/issues/4363)
- [Ability to run full test suite (rust and devimint) where all 4-guardian federations have 1 offline](https://github.com/fedimint/fedimint/issues/4171)
- [Migration to delete the removed `FederationRegistration` key in gateway database](https://github.com/fedimint/fedimint/issues/4404)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Invite codes should be able to encode arbitrary number of guardian URLs](https://github.com/fedimint/fedimint/issues/4306)
- [reissue_external_notes doesn't work offline](https://github.com/fedimint/fedimint/issues/4355)
- [Test how client handles federations charging fees](https://github.com/fedimint/fedimint/issues/4060)
- [Deadlock somewhere on the database layer on Fedimint](https://github.com/fedimint/fedimint/issues/3996)
- [fedimint-cli can't restore arbitrary secrets](https://github.com/fedimint/fedimint/issues/3828)
- [`consenus_decode` somewhere is supectible to DoS](https://github.com/fedimint/fedimint/issues/2328)
- [Public usage hardening](https://github.com/fedimint/fedimint/issues/4289)
- [`client.json` obsolete?](https://github.com/fedimint/fedimint/issues/3292)
- [Any sleep or wait in tests should be preceeded by log statement ](https://github.com/fedimint/fedimint/issues/1792)
- [Make backport issues/PRs more descriptive](https://github.com/fedimint/fedimint/issues/4362)
- [Waiting for recovery to finish needs to wait for the current block to end which is slow.](https://github.com/fedimint/fedimint/issues/4043)
- [Release binaries lack version in their file names](https://github.com/fedimint/fedimint/issues/4273)
- [Devimint should save one invite code per guardian](https://github.com/fedimint/fedimint/issues/4225)
- [re-enable sends_ecash_out_of_band_cancel disabled (flaky)](https://github.com/fedimint/fedimint/issues/4293)


# Closed Pull Requests

- [refactor: run backwards-compatibility tests in parallel](https://github.com/fedimint/fedimint/pull/4413)
- [chore: add blank .semgrepignore & fix findings](https://github.com/fedimint/fedimint/pull/4417)
- [chore(client): document joining a federation](https://github.com/fedimint/fedimint/pull/4409)
- [ chore: increase parallelism level of CI tests ](https://github.com/fedimint/fedimint/pull/4419)
- [feat: replit support](https://github.com/fedimint/fedimint/pull/4405)
- [chore: add basic .editorconfig file](https://github.com/fedimint/fedimint/pull/4411)
- [demo: semgrep fails to identify std::time import](https://github.com/fedimint/fedimint/pull/4386)
- [Add semgrep rule for `.elapsed()`](https://github.com/fedimint/fedimint/pull/4369)
- [fix(mint-client): reissuing eternal notes doesn't block](https://github.com/fedimint/fedimint/pull/4384)
- [Degraded federations for devimint and rust tests](https://github.com/fedimint/fedimint/pull/4247)
- [Remove FederationInfo](https://github.com/fedimint/fedimint/pull/4297)
- [Gatewayd migrations](https://github.com/fedimint/fedimint/pull/4327)
- [chore: switch exported bundlers to deterministic ones](https://github.com/fedimint/fedimint/pull/4403)
- [ chore(ci): update install-nix-action nixpkgs channel ](https://github.com/fedimint/fedimint/pull/4402)
- [feat: generate essential num guardians InviteCode](https://github.com/fedimint/fedimint/pull/4371)
- [chore(deps): bump codecov/codecov-action from 3 to 4](https://github.com/fedimint/fedimint/pull/3189)
- [chore: prevent hanging connnections failing builds](https://github.com/fedimint/fedimint/pull/4401)
- [chore: do not model write latency, read one is enough](https://github.com/fedimint/fedimint/pull/4257)
- [fix: run real fedimint-ln-gateway tests](https://github.com/fedimint/fedimint/pull/4388)
- [chore: ignore uncommitted transaction during db migrations](https://github.com/fedimint/fedimint/pull/4394)
- [fix: slow client recovery in tests](https://github.com/fedimint/fedimint/pull/4392)
- [Reproduce deadlock](https://github.com/fedimint/fedimint/pull/3995)
- [chore: switch to signing bundled binaries](https://github.com/fedimint/fedimint/pull/4372)
- [chore(deps): bump bitcoincore-rpc from 0.16.0 to 0.17.0](https://github.com/fedimint/fedimint/pull/2899)
- [Bump group from 0.12.1 to 0.13.0](https://github.com/fedimint/fedimint/pull/1062)
- [chore(deps): bump jsonrpsee-wasm-client from 0.18.2 to 0.20.0](https://github.com/fedimint/fedimint/pull/2937)
- [Nostrmint cli](https://github.com/fedimint/fedimint/pull/3583)
- [test: assert that clients join degraded federations promptly](https://github.com/fedimint/fedimint/pull/4226)
- [feat(fedimint-cli): create fedimint-cli module list subcommand](https://github.com/fedimint/fedimint/pull/4158)
- [refactor(gateway): make `gateway-cli ` commands names similar to `fedimint-cli`](https://github.com/fedimint/fedimint/pull/4187)
- [ chore(backward-compat-test): test each version of every component once ](https://github.com/fedimint/fedimint/pull/4389)
- [chore(devimint): print out stderr of commands we're running](https://github.com/fedimint/fedimint/pull/4391)
- [chore: split latency test into 5 sub-tests to run in parallel](https://github.com/fedimint/fedimint/pull/4390)
- [test: gateway short channel id assignments](https://github.com/fedimint/fedimint/pull/4275)
- [fix: make sure blinding key is not zero or one](https://github.com/fedimint/fedimint/pull/4368)
- [refactor: remove register_with_federation_inner](https://github.com/fedimint/fedimint/pull/4377)
- [chore: use sleep_in_test over sleep in tests](https://github.com/fedimint/fedimint/pull/4376)
- [chore(nix): re-export bundlers we're using](https://github.com/fedimint/fedimint/pull/4374)
- [chore: include PR titles in failed backport issues](https://github.com/fedimint/fedimint/pull/4382)
- [refactor(nix): split-out overlays into own files](https://github.com/fedimint/fedimint/pull/4375)
- [chore(nix): export gateway-cln-extension binary](https://github.com/fedimint/fedimint/pull/4380)
- [feat: immutable data structure for memdb](https://github.com/fedimint/fedimint/pull/4335)
- [fix: remove use of system time in ln client](https://github.com/fedimint/fedimint/pull/4370)
- [chore: client state machine migrations](https://github.com/fedimint/fedimint/pull/4282)
- [fix: flaky latency test](https://github.com/fedimint/fedimint/pull/4381)
- [chore: add single peer request strategy](https://github.com/fedimint/fedimint/pull/4361)
- [chore: more wasm tests](https://github.com/fedimint/fedimint/pull/4328)
- [chore(nix): export gateway-cln-extension binary](https://github.com/fedimint/fedimint/pull/4373)
- [feat: save invite code for each guardian](https://github.com/fedimint/fedimint/pull/4318)
- [ fix: recovery waiting for the last session to close (mostly in tests) ](https://github.com/fedimint/fedimint/pull/4148)
- [chore(consensus): helpful debug logging](https://github.com/fedimint/fedimint/pull/4183)
- [chore: migrate to miniscript v10](https://github.com/fedimint/fedimint/pull/4086)
- [feat: Impl Eq & ParialEq for OOBNotes](https://github.com/fedimint/fedimint/pull/4346)
- [chore: remove unused `GatewayRequest` struct](https://github.com/fedimint/fedimint/pull/4358)
- [fix: gitignore mistake for `releases/bins`](https://github.com/fedimint/fedimint/pull/4367)
- [feat: simple release signing system](https://github.com/fedimint/fedimint/pull/4339)
- [refactor(flake): export our overlays](https://github.com/fedimint/fedimint/pull/4347)
- [chore: re-enable sends_ecash_out_of_band_cancel](https://github.com/fedimint/fedimint/pull/4320)
- [chore: export overlays as flake output (v0.2)](https://github.com/fedimint/fedimint/pull/4349)
- [feat(flake): use `sccache` in the dev shell](https://github.com/fedimint/fedimint/pull/4360)
- [fix(memdb): waaay too slow, at least use rwlock](https://github.com/fedimint/fedimint/pull/4329)
- [fix: remove use of system time in ln client](https://github.com/fedimint/fedimint/pull/4356)
- [chore: remove unneeded clippy exceptions](https://github.com/fedimint/fedimint/pull/4359)
