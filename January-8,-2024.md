

# Open Issues

- [`devimint_cli_test_single` fails backwards-compatibility test](https://github.com/fedimint/fedimint/issues/4017)
- [Re-register gateway after updating the configuration](https://github.com/fedimint/fedimint/issues/4013)
- [`fedimint-cli --mnemonic` backwards incompatible change](https://github.com/fedimint/fedimint/issues/4016)
- [Cancelled LN payment update stream doesn't yield `Cancelled` state](https://github.com/fedimint/fedimint/issues/4014)
- [Devimint backwards-compatibility tests](https://github.com/fedimint/fedimint/issues/3962)
- [Update rust-bitcoin](https://github.com/fedimint/fedimint/issues/2356)
- [Switch Gateway APIs to use Websockets](https://github.com/fedimint/fedimint/issues/2293)
- [Ability to change log level at runtime](https://github.com/fedimint/fedimint/issues/3984)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [Automatically add issues to "Roadmap" project when assigned to a milestone](https://github.com/fedimint/fedimint/issues/4004)
- [JSON config API](https://github.com/fedimint/fedimint/issues/3229)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [RPC method to restart setup process](https://github.com/fedimint/fedimint/issues/3535)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Gateway API versioning](https://github.com/fedimint/fedimint/issues/3904)
- [`devimint run-ui` doesn't use random ports](https://github.com/fedimint/fedimint/issues/3541)
- [Remove tokio_unstable rust cfg flag](https://github.com/fedimint/fedimint/issues/3951)
- [Devimint supports multiple feds with shared daemons](https://github.com/fedimint/fedimint/issues/3985)
- [Add daily spending limit to gateway](https://github.com/fedimint/fedimint/issues/3998)
- [Gateway should return a proper error on too big withdraws](https://github.com/fedimint/fedimint/issues/3905)


# Open Pull Requests

- [refactor: tbs](https://github.com/fedimint/fedimint/pull/4009)
- [feat: cln selective htlc filtering (edge filtering aka predicate pushdown)](https://github.com/fedimint/fedimint/pull/4012)
- [feat: restart federation setup](https://github.com/fedimint/fedimint/pull/3669)
- [fix: handle write write conflicts in mem db](https://github.com/fedimint/fedimint/pull/3989)
- [Add backwards-compatible test matrix](https://github.com/fedimint/fedimint/pull/4010)
- [refactor: rename server db migrations](https://github.com/fedimint/fedimint/pull/4011)
- [feat: versioned gateway api](https://github.com/fedimint/fedimint/pull/4000)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [refactor: remove `DatabaseSource` from client builder](https://github.com/fedimint/fedimint/pull/4006)
- [chore: add more logging to SM notifier](https://github.com/fedimint/fedimint/pull/4003)
- [feat: Support receiving LN for other users](https://github.com/fedimint/fedimint/pull/3820)
- [feat: overridable binaries and cross test](https://github.com/fedimint/fedimint/pull/3982)


# Closed Issues

- [Lots of hbbft code left on master](https://github.com/fedimint/fedimint/issues/3925)
- [Look into `ClientSMDatabaseTransaction`](https://github.com/fedimint/fedimint/issues/4002)
- [Gateway fails to pay despite LND paying invoice just fine](https://github.com/fedimint/fedimint/issues/3990)
- [Have gateway call get_info on startup](https://github.com/fedimint/fedimint/issues/3526)
- [Verify that latency tests are working](https://github.com/fedimint/fedimint/issues/3686)
- [Add automated tests for recovery tool](https://github.com/fedimint/fedimint/issues/3664)
- [Easy to mis-type RPC requests](https://github.com/fedimint/fedimint/issues/3805)
- [Publish binairies for release branches](https://github.com/fedimint/fedimint/issues/3554)
- [Lightning client payment receive state machines have issues](https://github.com/fedimint/fedimint/issues/3881)
- [Upstream `tonic_lnd` feature changes](https://github.com/fedimint/fedimint/issues/2718)
- [Backport PR `#3975`](https://github.com/fedimint/fedimint/issues/3991)
- [Client NG: Remove `with_config` in client builder](https://github.com/fedimint/fedimint/issues/2769)


# Closed Pull Requests

- [fix: add exponential backoff to autocommit with random delay](https://github.com/fedimint/fedimint/pull/4015)
- [refactor: remove in-built client in devimint fed](https://github.com/fedimint/fedimint/pull/3698)
- [chore: fix some typos in the database structs](https://github.com/fedimint/fedimint/pull/4008)
- [feat: Return preimage when creating ln invoice](https://github.com/fedimint/fedimint/pull/3997)
- [chore: remove hbbft](https://github.com/fedimint/fedimint/pull/3993)
- [Keep track of server artifacts written to disk](https://github.com/fedimint/fedimint/pull/3940)
- [chore: bump version to 0.2.1](https://github.com/fedimint/fedimint/pull/4007)
- [chore: `nix flake update`](https://github.com/fedimint/fedimint/pull/4005)
- [chore: bump version to 0.2.1-rc4](https://github.com/fedimint/fedimint/pull/3999)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
