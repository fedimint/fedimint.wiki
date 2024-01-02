

# Open Issues

- [Add daily spending limit to gateway](https://github.com/fedimint/fedimint/issues/3998)
- [Deadlock somewhere on the database layer on Fedimint](https://github.com/fedimint/fedimint/issues/3996)
- [Update rust-bitcoin](https://github.com/fedimint/fedimint/issues/2356)
- [Backport PR `#3975`](https://github.com/fedimint/fedimint/issues/3991)
- [Excessively long tmp directories cause devimint to fail](https://github.com/fedimint/fedimint/issues/3856)
- [Client is less parallelism-safe than expected](https://github.com/fedimint/fedimint/issues/3988)
- [Devimint improvements](https://github.com/fedimint/fedimint/issues/2754)
- [Devimint supports multiple feds with shared daemons](https://github.com/fedimint/fedimint/issues/3985)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Ability to change log level at runtime](https://github.com/fedimint/fedimint/issues/3984)
- [Client balance subscription granularity](https://github.com/fedimint/fedimint/issues/3974)
- [Gateway Target E-cash Range per Federation](https://github.com/fedimint/fedimint/issues/3980)
- [Test coverage for paying LNURLs](https://github.com/fedimint/fedimint/issues/3981)
- [Remove tokio_unstable rust cfg flag](https://github.com/fedimint/fedimint/issues/3951)
- [Try the cranelift backend for cargo](https://github.com/fedimint/fedimint/issues/3979)
- [Write backwards compatibility documentation](https://github.com/fedimint/fedimint/issues/3978)
- [Master has broken the compatibility (gateway `/info` now is a GET instead of a POST)](https://github.com/fedimint/fedimint/issues/3977)
- [remove fedimint-ldk-node](https://github.com/fedimint/fedimint/issues/3738)
- [Fix gateway-cli error handling and auto-completion](https://github.com/fedimint/fedimint/issues/3966)
- [LND doesn't support multiple HTLC subscriptions](https://github.com/fedimint/fedimint/issues/3596)
- [Checking for peg-in deposit txs should have increasing retry time](https://github.com/fedimint/fedimint/issues/3970)
- [Should we require `FM_BITCOIN_RPC_KIND` env var for startup?](https://github.com/fedimint/fedimint/issues/3794)
- [Gateway should return a proper error on too big withdraws](https://github.com/fedimint/fedimint/issues/3905)
- [Investigate high latency on internal payments](https://github.com/fedimint/fedimint/issues/3967)
- [Devimint backwards-compatibility tests](https://github.com/fedimint/fedimint/issues/3962)


# Open Pull Requests

- [feat: overridable binaries and cross test](https://github.com/fedimint/fedimint/pull/3982)
- [refactor: remove in-built client in devimint fed](https://github.com/fedimint/fedimint/pull/3698)
- [feat: Return preimage when creating ln invoice](https://github.com/fedimint/fedimint/pull/3997)
- [Reproduce deadlock](https://github.com/fedimint/fedimint/pull/3995)
- [fix: handle write write conflicts in mem db](https://github.com/fedimint/fedimint/pull/3989)
- [chore: remove usage of bitcoin_hashes::hex::ToHex trait](https://github.com/fedimint/fedimint/pull/3994)
- [chore: remove hbbft](https://github.com/fedimint/fedimint/pull/3993)


# Closed Issues

- [Gateway fails to pay despite LND paying invoice just fine](https://github.com/fedimint/fedimint/issues/3990)
- [Sock paths > 108 chars breaks local test env](https://github.com/fedimint/fedimint/issues/3983)
- [Update docker description](https://github.com/fedimint/fedimint/issues/3945)
- [`gateway-cli info` displays far too much information](https://github.com/fedimint/fedimint/issues/3815)
- [Backport PR `#3972`](https://github.com/fedimint/fedimint/issues/3976)
- [`BYTE_LIMIT` limits number of e-cash notes per transaction](https://github.com/fedimint/fedimint/issues/3868)
- [Add latency test for internal swap](https://github.com/fedimint/fedimint/issues/3695)


# Closed Pull Requests

- [chore: bump version to 0.2.1-rc4](https://github.com/fedimint/fedimint/pull/3999)
- [[Backport releases/v0.2] feat: more server metrics](https://github.com/fedimint/fedimint/pull/3992)
- [feat: more server metrics](https://github.com/fedimint/fedimint/pull/3975)
- [fix: wasm dev shell on macos](https://github.com/fedimint/fedimint/pull/3986)
- [feat: added comment/description for lnurl invoices](https://github.com/fedimint/fedimint/pull/3971)
- [[Backport releases/v0.2] fix: dont require muc.xmpp as a traefik router](https://github.com/fedimint/fedimint/pull/3987)
- [fix: dont require muc.xmpp as a traefik router](https://github.com/fedimint/fedimint/pull/3800)
- [fix: prevent spamming blockchain.info with requests](https://github.com/fedimint/fedimint/pull/3969)
- [feat: latency test for restore](https://github.com/fedimint/fedimint/pull/3956)
- [chore: separate fedimint config info from gateway info endpoint](https://github.com/fedimint/fedimint/pull/3880)
- [chore: update zerocopy to fix vulnerability](https://github.com/fedimint/fedimint/pull/3972)
- [fix: client detects too big transactions and rejects them](https://github.com/fedimint/fedimint/pull/3953)
- [chore: fix `nix flake show .#`](https://github.com/fedimint/fedimint/pull/3973)
- [feat(lightning-client): deterministically derive lightning keys](https://github.com/fedimint/fedimint/pull/2878)
- [chore: release v0.2.1-rc2](https://github.com/fedimint/fedimint/pull/3968)
- [fix(lightning): proper handle timeouts while receiving a payment](https://github.com/fedimint/fedimint/pull/3963)
- [[Backport releases/v0.2] fix(lightning): proper handle timeouts while receiving a payment](https://github.com/fedimint/fedimint/pull/3965)
- [test: latency of internal payments within fed](https://github.com/fedimint/fedimint/pull/3964)
