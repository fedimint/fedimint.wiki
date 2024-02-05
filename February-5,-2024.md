- collect env vars https://github.com/fedimint/fedimint/issues/4191
- docker deployment tests https://github.com/fedimint/fedimint/issues/4201
- joscha can't run tests https://github.com/fedimint/fedimint/issues/3136

### DB

- databaseversion https://github.com/fedimint/fedimint/pull/4192

### Logging

- https://github.com/fedimint/fedimint/issues/4196
- https://github.com/fedimint/fedimint/issues/4195

### API

- https://github.com/fedimint/fedimint/issues/4190
- units https://github.com/fedimint/fedimint/issues/4185

### Client

- electrum https://github.com/fedimint/fedimint/issues/4223
- secret serialization https://github.com/fedimint/fedimint/issues/4170
- https://github.com/fedimint/fedimint/pull/4227
- https://github.com/fedimint/fedimint/pull/4230
- wait for session in recovery https://github.com/fedimint/fedimint/pull/4148
- better retries https://github.com/fedimint/fedimint/pull/4221


### Gateway

- remove active gateway https://github.com/fedimint/fedimint/issues/3844#issuecomment-1919411773
- mpp https://github.com/fedimint/fedimint/pull/4169
- meta https://github.com/fedimint/fedimint/pull/4138

### Devimint / tests

- degraded https://github.com/fedimint/fedimint/pull/4173
- https://github.com/fedimint/fedimint/pull/4238
- join https://github.com/fedimint/fedimint/pull/4226
- docker tests https://github.com/fedimint/fedimint/issues/4201
- bc test in parallel https://github.com/fedimint/fedimint/issues/4206
- invite codes https://github.com/fedimint/fedimint/issues/4225
- default to 1 guardian offline https://github.com/fedimint/fedimint/pull/4198

### Other

- https://github.com/fedimint/fedimint/pull/4086

### 0.2

- dev shell broke https://github.com/fedimint/fedimint/pull/4234
- backwards compatibility https://github.com/fedimint/fedimint/pull/4215
- https://github.com/fedimint/fedimint/issues/4205


### 0.3

- https://github.com/fedimint/fedimint/issues/4047

# Open Issues

- [Log output outcome failure](https://github.com/fedimint/fedimint/issues/4196)
- [Backport PR `#4235`](https://github.com/fedimint/fedimint/issues/4236)
- [Release 0.2.2](https://github.com/fedimint/fedimint/issues/4205)
- [`fedimint-cli dev api` should have a `--retry` flag](https://github.com/fedimint/fedimint/issues/4213)
- [Devimint should save one invite code per guardian](https://github.com/fedimint/fedimint/issues/4225)
- [Any sleep or wait in tests should be preceeded by log statement ](https://github.com/fedimint/fedimint/issues/1792)
- [v0.3 release planning](https://github.com/fedimint/fedimint/issues/4047)
- [Add a test for session completion](https://github.com/fedimint/fedimint/issues/4208)
- [Log should tell details about the invoice](https://github.com/fedimint/fedimint/issues/4195)
- [Convert electrum merkle proofs to txoutproofs](https://github.com/fedimint/fedimint/issues/4223)
- [`nix develop` fails on MacOS on `releases/v0.2` but not on `master`](https://github.com/fedimint/fedimint/issues/4217)
- [Update fedimint documentation for 0.2 with walkthrough video](https://github.com/fedimint/fedimint/issues/4211)
- [Backwards-compatibility tests for 0.2.1 <> 0.2.2 and 0.2.2 <> master](https://github.com/fedimint/fedimint/issues/4207)
- [`api_endpoint!` invocation should require a version number in which an api was introduced](https://github.com/fedimint/fedimint/issues/4190)
- [Run backwards-compatibility tests in parallel](https://github.com/fedimint/fedimint/issues/4206)
- [Docker deployment tests](https://github.com/fedimint/fedimint/issues/4201)
- [Collect all the env var names in one (few) modules](https://github.com/fedimint/fedimint/issues/4191)
- [Expose API endpoint to check for e-cash spent-ness](https://github.com/fedimint/fedimint/issues/4149)
- [Add API endpoint to query unit count of the current session](https://github.com/fedimint/fedimint/issues/4185)
- [Clarify gateway selection in `fedimint-ln-client`](https://github.com/fedimint/fedimint/issues/3844)
- [await_output_outcome timeout when re-adding same federation](https://github.com/fedimint/fedimint/issues/4152)
- [Ability to run full test suite (rust and devimint) where all 4-guardian federations have 1 offline](https://github.com/fedimint/fedimint/issues/4171)
- [Backport PR `#4175`](https://github.com/fedimint/fedimint/issues/4179)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Unable to restore without backup](https://github.com/fedimint/fedimint/issues/4143)
- [Expose helpful info about available modules from CLI](https://github.com/fedimint/fedimint/issues/3119)
- [Intermittant CI failure tracking issue II](https://github.com/fedimint/fedimint/issues/2825)
- [`gatewayd` and `fedimint-cli` serialize secrets differently](https://github.com/fedimint/fedimint/issues/4170)
- [LDK Node gateway backend with LSP Spec integration](https://github.com/fedimint/fedimint/issues/4095)
- [Client becomes slow if one guardian is down](https://github.com/fedimint/fedimint/issues/4130)
- [fedimint-client has no ability request exact amount of ecash if those notes are not available](https://github.com/fedimint/fedimint/issues/4144)
- [`raw_find_by_prefix` doesn't officially guarantee ordering](https://github.com/fedimint/fedimint/issues/4160)


# Open Pull Requests

- [Revert "chore: `nix flake update`"](https://github.com/fedimint/fedimint/pull/4234)
- [feat: latency tests on a degraded federation](https://github.com/fedimint/fedimint/pull/4173)
- [feat: allow multiple devimint clients with the same name](https://github.com/fedimint/fedimint/pull/4193)
- [fix: restore in latency tests for 0.2](https://github.com/fedimint/fedimint/pull/4238)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [chore: Migrate `DatabaseVersion` to global namespace](https://github.com/fedimint/fedimint/pull/4192)
- [chore: migrate to miniscript v10](https://github.com/fedimint/fedimint/pull/4086)
- [test: assert that client join degraded federations promptly](https://github.com/fedimint/fedimint/pull/4226)
- [refactor: improve client executor loop](https://github.com/fedimint/fedimint/pull/4230)
- [ fix: recovery waiting for the last session to close (mostly in tests) ](https://github.com/fedimint/fedimint/pull/4148)
- [Run devimint and rust tests with 1/4 guardians offline](https://github.com/fedimint/fedimint/pull/4198)
- [cleanup: remove unused error paths and consistently retry all errors](https://github.com/fedimint/fedimint/pull/4221)
- [wip: add releases/v0.2 branch to backwards-compatibility matrix](https://github.com/fedimint/fedimint/pull/4215)
- [refactor(gateway): make `gateway-cli ` commands names similar to `fedimint-cli`](https://github.com/fedimint/fedimint/pull/4187)
- [chore(consensus): helpful debug logging](https://github.com/fedimint/fedimint/pull/4183)
- [feat(fedimint-cli): create fedimint-cli module list subcommand](https://github.com/fedimint/fedimint/pull/4158)
- [Document fedimintd/src/fedimintd.rs](https://github.com/fedimint/fedimint/pull/4113)
- [feat: set mpp for generated invoices](https://github.com/fedimint/fedimint/pull/4169)
- [fix: recognise vetted gateways configured in base meta](https://github.com/fedimint/fedimint/pull/4138)


# Closed Issues

- [E-cash should optionally contain invite code](https://github.com/fedimint/fedimint/issues/4048)
- [CI should test on Apple M1 compatible architecture](https://github.com/fedimint/fedimint/issues/70)
- [Log should tell which gateway was chosen](https://github.com/fedimint/fedimint/issues/4194)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Fedimint git repo is getting large ](https://github.com/fedimint/fedimint/issues/4209)
- [Camera not working during social backup](https://github.com/fedimint/fedimint/issues/4224)
- [Backwards-compatibility doesn't work on Mac](https://github.com/fedimint/fedimint/issues/4218)
- [set_active_gateway is not concurrency safe](https://github.com/fedimint/fedimint/issues/4110)
- [Devimint backwards-compatibility tests](https://github.com/fedimint/fedimint/issues/3962)
- [Gateway logs should include federation_id as context](https://github.com/fedimint/fedimint/issues/4165)
- [Backport PR `#4023`](https://github.com/fedimint/fedimint/issues/4045)
- [`fedimint-cli --mnemonic` backwards incompatible change](https://github.com/fedimint/fedimint/issues/4016)
- [observation: rust-bitcoin does not impl `Encodable` for `Vec<T>` because they prefer `Vec<u8>` specialization for perf. reasons.](https://github.com/fedimint/fedimint/issues/4111)
- [Master has broken the compatibility (gateway `/info` now is a GET instead of a POST)](https://github.com/fedimint/fedimint/issues/3977)
- [Don't allow LN gateways to join with 0PPM](https://github.com/fedimint/fedimint/issues/4093)


# Closed Pull Requests

- [[0.2] update macos github runners to m1-based `macos-14`](https://github.com/fedimint/fedimint/pull/4239)
- [chore: improve devimint api](https://github.com/fedimint/fedimint/pull/4237)
- [feat(mint-client): include federation join info in `OOBNotes`](https://github.com/fedimint/fedimint/pull/4231)
- [chore: update macos github runners to m1-based `macos-14`](https://github.com/fedimint/fedimint/pull/4235)
- [chore: clean up documentation for `ILnRpcClient`](https://github.com/fedimint/fedimint/pull/4233)
- [chore: remove Garbage Collection ;)](https://github.com/fedimint/fedimint/pull/4227)
- [chore(ln-client): improve logging when choosing gateway](https://github.com/fedimint/fedimint/pull/4229)
- [fix: add fedimint-dbtool version-hash](https://github.com/fedimint/fedimint/pull/4232)
- [chore: print more useful error message on enum decode errors](https://github.com/fedimint/fedimint/pull/4061)
- [fix: remove non-fault tolerant query strategy](https://github.com/fedimint/fedimint/pull/4189)
- [fix: justfile uses import instead of \!include](https://github.com/fedimint/fedimint/pull/4228)
- [fix: poll in reconnect test](https://github.com/fedimint/fedimint/pull/4220)
- [fix: bump retry count for test_gateway_configuration](https://github.com/fedimint/fedimint/pull/4172)
- [Backport: remove redundant session counter from db](https://github.com/fedimint/fedimint/pull/4202)
- [Backport: remove redundant session counter from db](https://github.com/fedimint/fedimint/pull/4203)
- [[0.2] devimint latency tests with degraded federations](https://github.com/fedimint/fedimint/pull/4181)
- [chore(flake): `nix flake update`](https://github.com/fedimint/fedimint/pull/4200)
- [fix: pre-commit modified manually](https://github.com/fedimint/fedimint/pull/4219)
- [debug: consensus issues [don't merge]](https://github.com/fedimint/fedimint/pull/4182)
- [chore: bump version to 0.2.2-rc8](https://github.com/fedimint/fedimint/pull/4222)
- [Better logs for gateway [0.2]](https://github.com/fedimint/fedimint/pull/4210)
- [[Backport releases/v0.2] fix: remove non-fault tolerant query strategy](https://github.com/fedimint/fedimint/pull/4216)
- [[Backport releases/v0.2] fix: calculate the batches per sessions correctly to achieve fault tolerance](https://github.com/fedimint/fedimint/pull/4212)
- [[Backport releases/v0.2] feat: reexport lightning_invoice and bitcoin](https://github.com/fedimint/fedimint/pull/4214)
- [feat: reexport lightning_invoice and bitcoin](https://github.com/fedimint/fedimint/pull/4065)
- [fix: calculate the batches per sessions correctly to achieve fault tolerance](https://github.com/fedimint/fedimint/pull/4188)
- [cleanup: remove redundant session counter from db](https://github.com/fedimint/fedimint/pull/4159)
- [chore(ci): cancel previous CI build if new one was submitted](https://github.com/fedimint/fedimint/pull/4199)
- [chore: during dkg generate peer-ids by peer name ordering](https://github.com/fedimint/fedimint/pull/4178)
- [testing for fiat CI](https://github.com/fedimint/fedimint/pull/4197)
- [feat(spend): convert `amount` postional to named arg](https://github.com/fedimint/fedimint/pull/4120)
- [chore: get rid of `DatabaseSource` workaround](https://github.com/fedimint/fedimint/pull/3781)
- [fix: add bitcoind to 0.2.1 mutinynet docker compose](https://github.com/fedimint/fedimint/pull/4164)
- [fix(justfile): don't use `cargo -p`](https://github.com/fedimint/fedimint/pull/4184)
- [fix: remove racy endpoint PENDING_ACCEPTED_ITEMS_ENDPOINT for SESSION_STATUS_ENDPOINT](https://github.com/fedimint/fedimint/pull/4150)
- [chore: re-enable discord alerts for backwards-compatibility](https://github.com/fedimint/fedimint/pull/4177)
- [fix: make set_active_gateway concurrency safe](https://github.com/fedimint/fedimint/pull/4162)
- [refactor: remove unused error paths, use expect when possible](https://github.com/fedimint/fedimint/pull/4154)
- [Better gatewayd logs](https://github.com/fedimint/fedimint/pull/4175)
- [feat: refactor devimint into a library](https://github.com/fedimint/fedimint/pull/4176)
- [refactor: generic framework for from-history module recoveries](https://github.com/fedimint/fedimint/pull/4137)
- [chore(fedimint-cli): convert invalid JSON data to JSON string](https://github.com/fedimint/fedimint/pull/4088)
- [fix: back-compat ci tests are marking everything as :red-x:](https://github.com/fedimint/fedimint/pull/4167)
- [[Backport releases/v0.2] fix: remove racy endpoint PENDING_ACCEPTED_ITEMS_ENDPOINT for SESSION_STATUS_ENDPOINT](https://github.com/fedimint/fedimint/pull/4180)
- [feat: add span in TaskGroup::spawn](https://github.com/fedimint/fedimint/pull/4174)
- [fix: make devimint backup & restore test backwards-compatible](https://github.com/fedimint/fedimint/pull/4166)
- [Add doc strings modules/fedimint-ln-common/src/api.rs](https://github.com/fedimint/fedimint/pull/4062)
- [chore: Client Database Migrations (without state machine migrations)](https://github.com/fedimint/fedimint/pull/4103)
- [chore: specialize `Encodable`/`Decodable` for bytes](https://github.com/fedimint/fedimint/pull/4145)
- [chore(ci): upload release artifacts on tag builds](https://github.com/fedimint/fedimint/pull/4163)
- [chore: disable discord alerts for backwards-compatibility](https://github.com/fedimint/fedimint/pull/4139)
- [fix: make gateway api backwards-compatible](https://github.com/fedimint/fedimint/pull/4136)
- [chore: `nix flake update`](https://github.com/fedimint/fedimint/pull/4168)
- [fix: handle write write conflicts in mem db](https://github.com/fedimint/fedimint/pull/3989)
