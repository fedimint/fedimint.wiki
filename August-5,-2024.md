

# Open Issues

- [Allow guardians to configure estimatesmartefee conf_target](https://github.com/fedimint/fedimint/issues/3646)
- [Update `tokio-rustls` to v0.26](https://github.com/fedimint/fedimint/issues/5793)
- [Jsonrpc authentication via http headers](https://github.com/fedimint/fedimint/issues/5787)
- [11 member federation failed to setup](https://github.com/fedimint/fedimint/issues/5784)
- [Test v0.3.3 and v0.4.0 upgrade paths](https://github.com/fedimint/fedimint/issues/5649)
- [Devimint `run-ui` doesn't start a gateway](https://github.com/fedimint/fedimint/issues/5782)
- [LNV2 Test Coverage](https://github.com/fedimint/fedimint/issues/5490)
- [Investigate electrum's estimate fee returning zero](https://github.com/fedimint/fedimint/issues/5773)
- [migration complete log after every client command](https://github.com/fedimint/fedimint/issues/5657)
- [`test_gateway_enforces_fees` flaky timeout](https://github.com/fedimint/fedimint/issues/5730)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [lnv2_module flake](https://github.com/fedimint/fedimint/issues/5768)


# Open Pull Requests

- [demo: large federation setups](https://github.com/fedimint/fedimint/pull/5800)
- [chore: get_rpc_config no longer ignores bitcoind](https://github.com/fedimint/fedimint/pull/5665)
- [chore: wallet client recovery privacy improvements](https://github.com/fedimint/fedimint/pull/5697)
- [chore: refactor recoverytool](https://github.com/fedimint/fedimint/pull/5798)
- [feat(consensus): consensus version votes](https://github.com/fedimint/fedimint/pull/5568)
- [chore: cleanup workspace deps](https://github.com/fedimint/fedimint/pull/5797)
- [chore: review our usage of footgun-y: `FuturesUnordered` and `BufferedStream`](https://github.com/fedimint/fedimint/pull/5796)
- [chore: split core code into separate files](https://github.com/fedimint/fedimint/pull/5795)
- [chore: implement ILnRpcClient::routehints() for ldk gateway](https://github.com/fedimint/fedimint/pull/5794)
- [chore: remove Gateway.client_joining_lock](https://github.com/fedimint/fedimint/pull/5788)
- [feat(tor): add initial mvp tor support connection to hostnames and onion addresses](https://github.com/fedimint/fedimint/pull/5443)
- [chore: update gateway documentation](https://github.com/fedimint/fedimint/pull/5783)
- [demo: run 0.4.0-rc.* upgrade tests in ci](https://github.com/fedimint/fedimint/pull/5752)
- [chore: split up htlc handling logic](https://github.com/fedimint/fedimint/pull/5610)
- [feat(consensus): consensus version votes, improved (wip)](https://github.com/fedimint/fedimint/pull/5766)


# Closed Issues

- [`fedimint-cli` should not depend on `fedimint-server`](https://github.com/fedimint/fedimint/issues/5776)
- [Next Generation Lightning Integration](https://github.com/fedimint/fedimint/issues/3467)
- [Measure consensus ordering latency](https://github.com/fedimint/fedimint/issues/3759)
- [Save root secret hash in DB](https://github.com/fedimint/fedimint/issues/3504)


# Closed Pull Requests

- [chore: wallet client uses bitcoind rpc](https://github.com/fedimint/fedimint/pull/5799)
- [chore: cleanup confusing loop](https://github.com/fedimint/fedimint/pull/5786)
- [chore(deps): bump tokio-rustls from 0.24.1 to 0.26.0](https://github.com/fedimint/fedimint/pull/5626)
- [chore(deps): bump the patch group with 9 updates](https://github.com/fedimint/fedimint/pull/5789)
- [chore(deps): bump tokio from 1.38.1 to 1.39.2](https://github.com/fedimint/fedimint/pull/5790)
- [chore(deps): bump bytes from 1.6.1 to 1.7.1](https://github.com/fedimint/fedimint/pull/5792)
- [chore(deps): bump esplora-client from 0.6.0 to 0.9.0](https://github.com/fedimint/fedimint/pull/5791)
- [feat(tor): add initial mvp tor support connection to onion addresses](https://github.com/fedimint/fedimint/pull/5485)
- [chore: bump opentelemetry-jaeger and tracing-opentelemetry](https://github.com/fedimint/fedimint/pull/5785)
- [chore(deps): bump tracing-opentelemetry from 0.23.0 to 0.25.0](https://github.com/fedimint/fedimint/pull/5765)
- [feat: meta source for meta module](https://github.com/fedimint/fedimint/pull/5781)
- [chore: liquidity api uses bytes for pubkey](https://github.com/fedimint/fedimint/pull/5663)
- [chore: remove `once_cell` crate](https://github.com/fedimint/fedimint/pull/5780)
- [chore: remove api_version fns](https://github.com/fedimint/fedimint/pull/5774)
- [chore: update rust toolchain](https://github.com/fedimint/fedimint/pull/5779)
- [chore: tighten clippy rules](https://github.com/fedimint/fedimint/pull/5770)
- [fix(docs): Search does not hide the static content](https://github.com/fedimint/fedimint/pull/5778)
- [refactor: cli crate should not depend on server crate](https://github.com/fedimint/fedimint/pull/5777)
- [fix: increase maximum lightning routing fees to LDK default](https://github.com/fedimint/fedimint/pull/5775)
- [chore: polish lnv2 tpe](https://github.com/fedimint/fedimint/pull/5750)
- [chore: bump version to v0.4.0-rc.6](https://github.com/fedimint/fedimint/pull/5772)
- [refactor(server): remove bind addr's from local config](https://github.com/fedimint/fedimint/pull/5722)
- [[Backport releases/v0.4] refactor(server): remove bind addr's from local config](https://github.com/fedimint/fedimint/pull/5771)
- [feat: add ldk gateway to mprocs](https://github.com/fedimint/fedimint/pull/5431)
- [chore: FederationPeer::request retries with backoff](https://github.com/fedimint/fedimint/pull/5580)
- [feat: track ordering latency](https://github.com/fedimint/fedimint/pull/5747)
- [feat(client): save and verify root secret hash when creating the client](https://github.com/fedimint/fedimint/pull/5734)
