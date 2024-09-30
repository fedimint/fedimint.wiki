

# Open Issues

- [Get rid of DATABASE_VERSION](https://github.com/fedimint/fedimint/issues/6108)
- [Gatway exits registration loop early if one federation is offline](https://github.com/fedimint/fedimint/issues/6107)
- [Admin UI/fedimint fails to verify basic stuff before DKG](https://github.com/fedimint/fedimint/issues/5315)
- [Evolving client side event log](https://github.com/fedimint/fedimint/issues/6090)
- [Benchmark `find_by_prefix_sorted_descending`](https://github.com/fedimint/fedimint/issues/6050)
- [Upstream HtlcAccepted, Onion, and Htlc structs to cln_plugin](https://github.com/fedimint/fedimint/issues/1245)
- [Gateway should query chain sync status of Lightning node when booting up](https://github.com/fedimint/fedimint/issues/6079)
- [Gateway: withdrawal to address from wrong network results in 500 error](https://github.com/fedimint/fedimint/issues/3575)
- [Expose API as HTTP server](https://github.com/fedimint/fedimint/issues/6078)
- [0.5 LNv2 + LDK Node Gateway Requirements](https://github.com/fedimint/fedimint/issues/6072)


# Open Pull Requests

- [chore(client): during recovery detect burned ecash due to nonce reuse](https://github.com/fedimint/fedimint/pull/6099)
- [feat: check bitcoin status guardian endpoint](https://github.com/fedimint/fedimint/pull/5968)
- [chore(deps): bump tower from 0.4.13 to 0.5.1](https://github.com/fedimint/fedimint/pull/6104)
- [Session tokens for admin api auth](https://github.com/fedimint/fedimint/pull/5991)
- [feat: client side event log](https://github.com/fedimint/fedimint/pull/5995)
- [24 09 27 event log 3](https://github.com/fedimint/fedimint/pull/6100)
- [chore(deps): bump tonic_lnd](https://github.com/fedimint/fedimint/pull/6098)
- [feat: gateway waits for chain sync](https://github.com/fedimint/fedimint/pull/6097)
- [chore: upgrade core lightning to 24.08.1](https://github.com/fedimint/fedimint/pull/6095)
- [test: add gateway liquidity test](https://github.com/fedimint/fedimint/pull/6086)


# Closed Issues

- [Broken gateway upgrade tests](https://github.com/fedimint/fedimint/issues/6077)
- [CLN Gateway Docker Image](https://github.com/fedimint/fedimint/issues/6088)
- [Add flag in gateway to specify whether to register to LNv1](https://github.com/fedimint/fedimint/issues/5884)
- [v0.4.3 release](https://github.com/fedimint/fedimint/issues/6074)
- [Why do we have `sqlite` in the `fedimintd` container?](https://github.com/fedimint/fedimint/issues/5977)
- [`fedimintd` must check `consensus.json.version` against its current consensus version.](https://github.com/fedimint/fedimint/issues/3299)
- [Backport PR `#5973` feat: add fedimintd tagged version endpo...](https://github.com/fedimint/fedimint/issues/6082)
- [Database overwriting element when expecting insertion of new entry](https://github.com/fedimint/fedimint/issues/3937)
- [Upgrade all (most) dependencies before releasing 0.3](https://github.com/fedimint/fedimint/issues/4561)
- [Don't key client config in DB on federation id](https://github.com/fedimint/fedimint/issues/5555)
- [Local config API endpoint](https://github.com/fedimint/fedimint/issues/5842)
- [Backport PR `#5868` feat: gateway can pay invoices as itself](https://github.com/fedimint/fedimint/issues/5932)
- [`GatewayBalances` should include inbound liquidity](https://github.com/fedimint/fedimint/issues/5980)
- [Self-hosted runner lost communication with server](https://github.com/fedimint/fedimint/issues/6021)


# Closed Pull Requests

- [fix: devimint does not fetch channel funding txids for older gateways](https://github.com/fedimint/fedimint/pull/6081)
- [Remove redundant recovery code](https://github.com/fedimint/fedimint/pull/6096)
- [chore(deps): bump rustls-pki-types from 1.8.0 to 1.9.0](https://github.com/fedimint/fedimint/pull/6103)
- [chore(deps): bump bitcoin_hashes from 0.11.0 to 0.14.0](https://github.com/fedimint/fedimint/pull/6106)
- [chore(deps): bump cachix/install-nix-action from V28 to 29](https://github.com/fedimint/fedimint/pull/6101)
- [chore(deps): bump secp256k1 from 0.27.0 to 0.29.1](https://github.com/fedimint/fedimint/pull/6105)
- [chore(deps): bump the patch group with 12 updates](https://github.com/fedimint/fedimint/pull/6102)
- [feat: add lightweight CLN container](https://github.com/fedimint/fedimint/pull/6093)
- [chore: remove unused const strings](https://github.com/fedimint/fedimint/pull/6092)
- [chore(test): another mint module recovery test](https://github.com/fedimint/fedimint/pull/6084)
- [chore: make meta source more generic](https://github.com/fedimint/fedimint/pull/6094)
- [feat: gateway can withdraw its on-chain funds](https://github.com/fedimint/fedimint/pull/5907)
- [feat: add Lightning Module Mode flag](https://github.com/fedimint/fedimint/pull/6080)
- [Lnv2 put gateway url in receive meta](https://github.com/fedimint/fedimint/pull/6087)
- [fix: clippy warning lightning_context](https://github.com/fedimint/fedimint/pull/6089)
- [chore: update nix flake](https://github.com/fedimint/fedimint/pull/6091)
- [chore: remove unnecessary `sqlite` package from container](https://github.com/fedimint/fedimint/pull/6073)
- [feat: dynamic config service](https://github.com/fedimint/fedimint/pull/5914)
- [chore: bump version to v0.4.3-rc.2](https://github.com/fedimint/fedimint/pull/6085)
- [Backport feat: add fedimintd tagged version endpoint](https://github.com/fedimint/fedimint/pull/6083)
- [fix: stop listening for payments when shutting down](https://github.com/fedimint/fedimint/pull/6034)
- [feat: add fedimintd tagged version endpoint](https://github.com/fedimint/fedimint/pull/5973)
- [refactor: get rid of ClientDbTxContext](https://github.com/fedimint/fedimint/pull/6075)
- [feat: cache gateways](https://github.com/fedimint/fedimint/pull/6076)
- [chore(deps): bump tracing-opentelemetry from 0.24.0 to 0.26.0](https://github.com/fedimint/fedimint/pull/6062)
- [chore(deps): bump opentelemetry from 0.24.0 to 0.25.0](https://github.com/fedimint/fedimint/pull/6061)
- [refactor: gateway error refactor](https://github.com/fedimint/fedimint/pull/6051)
- [chore(db): improve `global_dbtx` when module uses nested `with_prefix`](https://github.com/fedimint/fedimint/pull/6058)
- [feat(balance): add inbound lightning liquidity to GetBalancesResponse](https://github.com/fedimint/fedimint/pull/5994)
- [chore: cleanup FakeLightningTest](https://github.com/fedimint/fedimint/pull/6071)
- [[Backport releases/v0.4] chore(consensus): ask for signed session outcomes without a delay](https://github.com/fedimint/fedimint/pull/6044)
- [chore(deps): bump cln-rpc from 0.1.9 to 0.2.0](https://github.com/fedimint/fedimint/pull/6070)
- [Add transasction fees](https://github.com/fedimint/fedimint/pull/5963)
- [chore: remove unused logging consts](https://github.com/fedimint/fedimint/pull/6053)
