### db

- raw_find_by_prefix ordering https://github.com/fedimint/fedimint/issues/4160
- 0x50 https://github.com/fedimint/fedimint/issues/3481#issuecomment-1909413408
- client migrations https://github.com/fedimint/fedimint/pull/4103
- Encodable bytes https://github.com/fedimint/fedimint/pull/4145
- write / write in mem db https://github.com/fedimint/fedimint/pull/3989

### client

- unable to restore without backup https://github.com/fedimint/fedimint/issues/4143
- await_output_outcome https://github.com/fedimint/fedimint/issues/4152
- available https://github.com/fedimint/fedimint/issues/4144
- slow https://github.com/fedimint/fedimint/issues/4130
- from-history https://github.com/fedimint/fedimint/pull/4137
- recovery waiting for last session https://github.com/fedimint/fedimint/pull/4148
- set_active_gateway https://github.com/fedimint/fedimint/pull/4162

### Lightning

- LND PR https://github.com/fedimint/fedimint/issues/3826#issuecomment-1904679332
- LDK https://github.com/fedimint/fedimint/issues/4095
- random scid https://github.com/fedimint/fedimint/issues/4085
- backwards compatible API https://github.com/fedimint/fedimint/pull/4136

### Consensus

- hashes endpoint https://github.com/fedimint/fedimint/issues/4155
- rebuild db state from session log https://github.com/fedimint/fedimint/issues/4156
- backups https://github.com/fedimint/fedimint/issues/4127
- redundant session counter https://github.com/fedimint/fedimint/pull/4159
- remove racy endpoint https://github.com/fedimint/fedimint/pull/4150

### Setup

- restart question https://github.com/fedimint/fedimint/issues/4124

### API

- expose API to check ecash spentness https://github.com/fedimint/fedimint/issues/4149
- rate limit auth https://github.com/fedimint/fedimint/issues/4122
- w/ gateway https://github.com/fedimint/fedimint/issues/4123
- 2FA https://github.com/fedimint/fedimint/issues/4129
- session tokens https://github.com/fedimint/fedimint/issues/4128

### General

- async-trait https://github.com/fedimint/fedimint/issues/4132
- reqwest https://github.com/fedimint/fedimint/issues/4100
- expandable logs https://github.com/fedimint/fedimint/issues/4098
- https://github.com/fedimint/fedimint/issues/4045

### 0.2.2


### Deep dive

- https://github.com/fedimint/fedimint/issues/4109


# Open Issues

- [`raw_find_by_prefix` doesn't officially guarantee ordering](https://github.com/fedimint/fedimint/issues/4160)
- [`fedimint-cli --mnemonic` backwards incompatible change](https://github.com/fedimint/fedimint/issues/4016)
- [Unable to restore without backup](https://github.com/fedimint/fedimint/issues/4143)
- [Expose helpful info about available modules from CLI](https://github.com/fedimint/fedimint/issues/3119)
- [Rebuild DB state from local session log](https://github.com/fedimint/fedimint/issues/4156)
- [Build Admin API state hashes endpoint](https://github.com/fedimint/fedimint/issues/4155)
- [set_active_gateway is not concurrency safe](https://github.com/fedimint/fedimint/issues/4110)
- [Create method to query  `backup recovery progress` in `ClientModule`](https://github.com/fedimint/fedimint/issues/4161)
- [await_output_outcome timeout when re-adding same federation](https://github.com/fedimint/fedimint/issues/4152)
- [Investigate excessive p2p reconnects seen in the wild](https://github.com/fedimint/fedimint/issues/4157)
- [Expose API endpoint to check for e-cash spent-ness](https://github.com/fedimint/fedimint/issues/4149)
- [observation: rust-bitcoin does not impl `Encodable` for `Vec<T>` because they prefer `Vec<u8>` specialization for perf. reasons.](https://github.com/fedimint/fedimint/issues/4111)
- [fedimint-client has no request exact amount of ecash if those notes are not available](https://github.com/fedimint/fedimint/issues/4144)
- [Allow federation members to kick a gateway](https://github.com/fedimint/fedimint/issues/4092)
- [Master has broken the compatibility (gateway `/info` now is a GET instead of a POST)](https://github.com/fedimint/fedimint/issues/3977)
- [Return `incorrect_or_unknown_payment_details` if a payment hash cannot be found in the federation](https://github.com/fedimint/fedimint/issues/3826)
- [Modules can't write to `0x50` database key](https://github.com/fedimint/fedimint/issues/3481)
- [Remove `async-trait` crate](https://github.com/fedimint/fedimint/issues/4132)
- [Dynamic meta fields](https://github.com/fedimint/fedimint/issues/2791)
- [`fedimintd` fails to catch up with peers](https://github.com/fedimint/fedimint/issues/4131)
- [LDK Node gateway backend with LSP Spec integration](https://github.com/fedimint/fedimint/issues/4095)
- [Potential fedimint-cli improvements/problems](https://github.com/fedimint/fedimint/issues/3822)
- [Client becomes slow if one guardian is down](https://github.com/fedimint/fedimint/issues/4130)
- [Rate-limit guardian authentication attempts](https://github.com/fedimint/fedimint/issues/4122)
- [2FA for guardian API](https://github.com/fedimint/fedimint/issues/4129)
- [Use session tokens for admin API auth](https://github.com/fedimint/fedimint/issues/4128)
- [Create DB backup when detecting `fedimintd` got upgraded](https://github.com/fedimint/fedimint/issues/4127)
- [Intermittant CI failure tracking issue II](https://github.com/fedimint/fedimint/issues/2825)
- [setup restart when some peers have consensus running](https://github.com/fedimint/fedimint/issues/4124)
- [Client balance subscription granularity](https://github.com/fedimint/fedimint/issues/3974)
- [Rate-limit gateway authentication attempts](https://github.com/fedimint/fedimint/issues/4123)
- [reqwest has no timeout by default](https://github.com/fedimint/fedimint/issues/4100)
- [`IServerModule::consensus_proposal` hanging for one module can block all consensus proposals for other modules](https://github.com/fedimint/fedimint/issues/4101)
- [Asynchronous consensus proposals](https://github.com/fedimint/fedimint/issues/4109)
- [Federation Maintenance with automated migration of funds](https://github.com/fedimint/fedimint/issues/3549)
- [Lightning Gateway SCID should be random or contain more identification info](https://github.com/fedimint/fedimint/issues/4085)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Expandable logs in GitHub Actions](https://github.com/fedimint/fedimint/issues/4098)
- [Don't allow LN gateways to join with 0PPM](https://github.com/fedimint/fedimint/issues/4093)
- [Backport PR `#4023`](https://github.com/fedimint/fedimint/issues/4045)
- [Restrict Federation access II](https://github.com/fedimint/fedimint/issues/4096)


# Open Pull Requests

- [fix: make gateway api backwards-compatible](https://github.com/fedimint/fedimint/pull/4136)
- [cleanup: remove redundant session counter from db](https://github.com/fedimint/fedimint/pull/4159)
- [refactor: generic framework for from-history module recoveries](https://github.com/fedimint/fedimint/pull/4137)
- [fix: make set_active_gateway concurrency safe](https://github.com/fedimint/fedimint/pull/4162)
- [chore: specialize `Encodable`/`Decodable` for bytes](https://github.com/fedimint/fedimint/pull/4145)
- [feat(fedimint-cli): create fedimint-cli module list subcommand](https://github.com/fedimint/fedimint/pull/4158)
- [fix: handle write write conflicts in mem db](https://github.com/fedimint/fedimint/pull/3989)
- [fix: recognise vetted gateways configured in base meta](https://github.com/fedimint/fedimint/pull/4138)
- [wip(refactor): make `WsFederationApi` `OperationId` based](https://github.com/fedimint/fedimint/pull/4094)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [Document fedimintd/src/fedimintd.rs](https://github.com/fedimint/fedimint/pull/4113)
- [refactor: remove unused error paths, use expect when possible](https://github.com/fedimint/fedimint/pull/4154)
- [ fix: recovery waiting for the last session to close (mostly in tests) ](https://github.com/fedimint/fedimint/pull/4148)
- [fix: remove racy endpoint PENDING_ACCEPTED_ITEMS_ENDPOINT for CURRENT_ACCEPTED_ITEMS_ENDPOINT](https://github.com/fedimint/fedimint/pull/4150)
- [chore: Client Database Migrations (without state machine migrations)](https://github.com/fedimint/fedimint/pull/4103)
- [chore: migrate to miniscript v10](https://github.com/fedimint/fedimint/pull/4086)
- [test gateway fees and revise docker defaults](https://github.com/fedimint/fedimint/pull/4108)
- [ci sandbox](https://github.com/fedimint/fedimint/pull/4050)
- [feat: cln selective htlc filtering (edge filtering aka predicate pushdown)](https://github.com/fedimint/fedimint/pull/4012)
- [Alby Lightning Gateway Integration using Webhook and Alby API](https://github.com/fedimint/fedimint/pull/4083)


# Closed Issues

- [Test that fedimintd shutss down cleanly](https://github.com/fedimint/fedimint/issues/4153)
- [`fedimint-cli dev api` usability is meh.](https://github.com/fedimint/fedimint/issues/3194)
- [fedimint-cli: No config source present](https://github.com/fedimint/fedimint/issues/4091)
- [`devimint_cli_test_single` fails backwards-compatibility test](https://github.com/fedimint/fedimint/issues/4017)
- [Go back to `aleph-bft` v0.30](https://github.com/fedimint/fedimint/issues/4126)
- [Gateway API versioning](https://github.com/fedimint/fedimint/issues/3904)
- [Backport PR `#4075`](https://github.com/fedimint/fedimint/issues/4079)
- [`UnitSaver::flush` is using wrong `block_on`?](https://github.com/fedimint/fedimint/issues/4054)
- [Investigating `strip = "debug-symbols"`](https://github.com/fedimint/fedimint/issues/4115)
- [Restart federation flaky?](https://github.com/fedimint/fedimint/issues/4099)
- [Should `audit` RPC command be authenticated?](https://github.com/fedimint/fedimint/issues/4077)
- [Backport PR `#4072`](https://github.com/fedimint/fedimint/issues/4082)
- [`ConsensusApi::session_count()` is extremely CPU-intensive](https://github.com/fedimint/fedimint/issues/4066)
- [Lack of ecash should yield some specific error, not "no routes"](https://github.com/fedimint/fedimint/issues/4049)
- [Implement metadata consensus module](https://github.com/fedimint/fedimint/issues/4087)
- [Client timeout errors should say which servers didn't respond in time](https://github.com/fedimint/fedimint/issues/1304)
- [Update `ui.md` with any new instructions for new UI](https://github.com/fedimint/fedimint/issues/2369)


# Closed Pull Requests

- [feat(dbtool): delete whole key ranges](https://github.com/fedimint/fedimint/pull/4140)
- [fix: correct description of `fedimint-build` & `fedimint-server`](https://github.com/fedimint/fedimint/pull/4074)
- [fix: ignore TracingSetup error in migration tests](https://github.com/fedimint/fedimint/pull/4146)
- [chore: disable discord alerts for backwards-compatibility](https://github.com/fedimint/fedimint/pull/4139)
- [chore: delete incorrect argument](https://github.com/fedimint/fedimint/pull/4147)
- [build(deps): bump cachix/install-nix-action from 24 to 25](https://github.com/fedimint/fedimint/pull/4141)
- [fix(gateway): re-introduce post info API endpoint](https://github.com/fedimint/fedimint/pull/4037)
- [build(deps): bump cachix/cachix-action from 13 to 14](https://github.com/fedimint/fedimint/pull/4142)
- [chore(fedimint-cli): convert invalid JSON data to JSON string](https://github.com/fedimint/fedimint/pull/4088)
- [ feat: await_block LRU cache (non-global) ](https://github.com/fedimint/fedimint/pull/4080)
- [Add backwards-compatible test matrix](https://github.com/fedimint/fedimint/pull/4010)
- [testing: deadlock repro test](https://github.com/fedimint/fedimint/pull/4073)
- [fix: make single guardian devimint cli test backwards-compatible](https://github.com/fedimint/fedimint/pull/4104)
- [feat: expose pending accepted items in api for recovery and debugging.](https://github.com/fedimint/fedimint/pull/4133)
- [0.2.2-rc7](https://github.com/fedimint/fedimint/pull/4134)
- [feat: versioned gateway api](https://github.com/fedimint/fedimint/pull/4000)
- [fix: downgrade alephbft](https://github.com/fedimint/fedimint/pull/4135)
- [Backport #4031](https://github.com/fedimint/fedimint/pull/4125)
- [feat(spend): convert `amount` postional to named arg](https://github.com/fedimint/fedimint/pull/4120)
- [feat: stream blocks in new refactoring of mint module recovery](https://github.com/fedimint/fedimint/pull/4042)
- [chore: rm unused wasm tests cargo.lock](https://github.com/fedimint/fedimint/pull/4118)
- [chore: store Lightning Gateway Registrations by gateway id](https://github.com/fedimint/fedimint/pull/4114)
- [v0.2.2-rc6 with fedimint-aleph-bft](https://github.com/fedimint/fedimint/pull/4117)
- [backport: feat(ln-client): make LN gateway known upfront](https://github.com/fedimint/fedimint/pull/4119)
- [fix: use fedimint-aleph-bft](https://github.com/fedimint/fedimint/pull/4116)
- [chore: better (hopefully) lock file handling](https://github.com/fedimint/fedimint/pull/4106)
- [chore: client module recovery refactor](https://github.com/fedimint/fedimint/pull/4035)
- [Backport "expose fedimint-dbtool output"](https://github.com/fedimint/fedimint/pull/4107)
- [ feat: await_block LRU cache ](https://github.com/fedimint/fedimint/pull/4046)
- [v0.2.2-rc5](https://github.com/fedimint/fedimint/pull/4112)
- [refactor: client error handling](https://github.com/fedimint/fedimint/pull/4064)
- [refactor: tbs](https://github.com/fedimint/fedimint/pull/4009)
- [chore: add module dkg message](https://github.com/fedimint/fedimint/pull/4055)
- [chore: expose fedimint-dbtool](https://github.com/fedimint/fedimint/pull/4105)
- [chore(flake): expose fedimint-dbtool output](https://github.com/fedimint/fedimint/pull/4075)
- [docs: readme updates remove 0.1 and clovyr broken links](https://github.com/fedimint/fedimint/pull/4102)
- [refactor: Lightning Dir for Gateway](https://github.com/fedimint/fedimint/pull/4081)
- [test: Run Dummy Migration Tests](https://github.com/fedimint/fedimint/pull/4018)
- [fix: mark JsonRpcClientError:Call as retryable regardless of code](https://github.com/fedimint/fedimint/pull/4097)
- [v0.2.2-rc3](https://github.com/fedimint/fedimint/pull/4089)
- [fix RUSTSEC-2024-0006](https://github.com/fedimint/fedimint/pull/4090)
