

# Open Issues

- [CI should test on Apple M1 compatible architecture](https://github.com/fedimint/fedimint/issues/70)
- [OOB Notes are hard to copy / paste](https://github.com/fedimint/fedimint/issues/4040)
- [Make guardian config+keys backupable via the admin UI](https://github.com/fedimint/fedimint/issues/4039)
- [`LeaveFederation` in the gateway should optimistically try to de-register itself from the federation](https://github.com/fedimint/fedimint/issues/4027)
- [Any sleep or wait in tests should be preceeded by log statement ](https://github.com/fedimint/fedimint/issues/1792)
- [gatewayd can fail to connect to LND if `tls.cert` contains multiple certificates](https://github.com/fedimint/fedimint/issues/3915)
- [Stream gateway payment progress to client](https://github.com/fedimint/fedimint/issues/4028)
- [LN: can reach pending refund state if payment succeeded](https://github.com/fedimint/fedimint/issues/4021)
- [`devimint_cli_test_single` fails backwards-compatibility test](https://github.com/fedimint/fedimint/issues/4017)
- [0.2.0 Release Docs/Docker Update Checklist](https://github.com/fedimint/fedimint/issues/3737)
- [Cancelled LN payment update stream doesn't yield `Cancelled` state](https://github.com/fedimint/fedimint/issues/4014)
- [Client is less parallelism-safe than expected](https://github.com/fedimint/fedimint/issues/3988)


# Open Pull Requests

- [chore: client module recovery refactor](https://github.com/fedimint/fedimint/pull/4035)
- [chore(ci): upload release artifacts on tag builds](https://github.com/fedimint/fedimint/pull/4023)
- [chore: add Relative path of root README.md](https://github.com/fedimint/fedimint/pull/4038)
- [chore: upgrade tonic_lnd to 0.2.0](https://github.com/fedimint/fedimint/pull/4031)
- [Implement Next Generation Lightning Module](https://github.com/fedimint/fedimint/pull/3468)
- [fix(gateway): re-introduce post info API endpoint](https://github.com/fedimint/fedimint/pull/4037)
- [fix: incorrect URL for Launch Lightning Gateway in Mutinynet setup guide](https://github.com/fedimint/fedimint/pull/4036)
- [chore: speed up recovery by batching and streaming](https://github.com/fedimint/fedimint/pull/4019)
- [refactor: Only load federation clients when gateway boots](https://github.com/fedimint/fedimint/pull/4026)
- [feat: Support receiving LN for other users](https://github.com/fedimint/fedimint/pull/3820)
- [Add backwards-compatible test matrix](https://github.com/fedimint/fedimint/pull/4010)
- [chore: get rid of `DatabaseSource` workaround](https://github.com/fedimint/fedimint/pull/3781)
- [[DRAFT] refactor: remove refundable state](https://github.com/fedimint/fedimint/pull/4024)
- [refactor: 0.2.1, and 0.1 docker scripts](https://github.com/fedimint/fedimint/pull/4025)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [feat: cln selective htlc filtering (edge filtering aka predicate pushdown)](https://github.com/fedimint/fedimint/pull/4012)
- [fix: handle write write conflicts in mem db](https://github.com/fedimint/fedimint/pull/3989)
- [refactor: tbs](https://github.com/fedimint/fedimint/pull/4009)
- [test: Run Dummy Migration Tests](https://github.com/fedimint/fedimint/pull/4018)


# Closed Issues

- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)
- [Add commando CLN gateway](https://github.com/fedimint/fedimint/issues/4034)
- [Fedimint tonic_lnd tracking issue](https://github.com/fedimint/fedimint/issues/4029)
- [Re-register gateway after updating the configuration](https://github.com/fedimint/fedimint/issues/4013)
- [More efficient client-side e-cash handling](https://github.com/fedimint/fedimint/issues/3907)
- [Database Migrations](https://github.com/fedimint/fedimint/issues/1038)


# Closed Pull Requests

- [build(deps): bump cachix/install-nix-action from 24 to 25](https://github.com/fedimint/fedimint/pull/4033)
- [build(deps): bump cachix/cachix-action from 13 to 14](https://github.com/fedimint/fedimint/pull/4032)
- [feat: restart federation setup](https://github.com/fedimint/fedimint/pull/3669)
- [chore: add Readme.md links in each Cargo.toml](https://github.com/fedimint/fedimint/pull/4030)
- [refactor: remove `DatabaseSource` from client builder](https://github.com/fedimint/fedimint/pull/4006)
- [fix: re-register gateway when routing fees are updated](https://github.com/fedimint/fedimint/pull/4020)
- [fix: avoid warnings on recovery from mid session crash](https://github.com/fedimint/fedimint/pull/3775)
- [ci sandbox](https://github.com/fedimint/fedimint/pull/4022)
- [feat: Support re-attempt LN invoice payment](https://github.com/fedimint/fedimint/pull/3322)
- [chore: add more logging to SM notifier](https://github.com/fedimint/fedimint/pull/4003)
