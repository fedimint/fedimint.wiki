- PG Database Support
- Production Gateways
- 0.4.4 and all the backporting
- Release planning / signoffs
- Fedimint Web SDK

# Open Issues

- [database doesn't use NOTIFY_ON_MODIFY constant](https://github.com/fedimint/fedimint/issues/6131)
- [Backport PR `#5852` feat: Gateway Mnemonic and Common Databa...](https://github.com/fedimint/fedimint/issues/6130)
- [Backport PR `#5823` feat: add gateway rpc + cli command to g...](https://github.com/fedimint/fedimint/issues/6129)
- [Gatway exits registration loop early if one federation is offline](https://github.com/fedimint/fedimint/issues/6107)
- [Idea: long-lived federations in staging environment for testing upgrades](https://github.com/fedimint/fedimint/issues/5727)
- [`get_balances` inbound liquidity should only include active channels](https://github.com/fedimint/fedimint/issues/6123)
- [Failed gateway withdraw: The generated transaction would be rejected by the federation for being too large](https://github.com/fedimint/fedimint/issues/5562)
- [CLN gateway connection should be authenticated](https://github.com/fedimint/fedimint/issues/6110)
- [RUSTSEC-2024-0376: Remotely exploitable Denial of Service in Tonic](https://github.com/fedimint/fedimint/issues/6117)
- [LDK Gateway spamming esplora and killing ldk-node](https://github.com/fedimint/fedimint/issues/5965)
- [Gateway/guardian passwords set in environment variables should be reflected on restarts](https://github.com/fedimint/fedimint/issues/6111)
- [0.5 LNv2 + LDK Node Gateway Requirements](https://github.com/fedimint/fedimint/issues/6072)
- [Expose API as HTTP server](https://github.com/fedimint/fedimint/issues/6078)
- [Gateway: withdrawal to address from wrong network results in 500 error](https://github.com/fedimint/fedimint/issues/3575)
- [Evolving client side event log](https://github.com/fedimint/fedimint/issues/6090)


# Open Pull Requests

- [chore(deps): bump bitcoin to v0.32](https://github.com/fedimint/fedimint/pull/6118)
- [chore: rename HTLC to lightning payment in gateway lib](https://github.com/fedimint/fedimint/pull/6141)
- [chore: cleanup cargo dep features](https://github.com/fedimint/fedimint/pull/6140)
- [fix: GatewayLdkClient::info() doesn't rely on timestamps](https://github.com/fedimint/fedimint/pull/6037)
- [chore(deps): bump tonic_lnd](https://github.com/fedimint/fedimint/pull/6098)
- [[Backport] chore: gateway-cli info cleanup](https://github.com/fedimint/fedimint/pull/6132)
- [chore: improve lnurl payment message](https://github.com/fedimint/fedimint/pull/6128)
- [feat: client side event log](https://github.com/fedimint/fedimint/pull/5995)
- [fix: gateway registration exits early](https://github.com/fedimint/fedimint/pull/6127)
- [chore: update flakebox](https://github.com/fedimint/fedimint/pull/6125)
- [feat: gateway waits for chain sync](https://github.com/fedimint/fedimint/pull/6097)
- [chore: upgrade core lightning to 24.08.1](https://github.com/fedimint/fedimint/pull/6095)


# Closed Issues

- [Improve ecash backup/recovery test](https://github.com/fedimint/fedimint/issues/3949)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [Client Wallet Module redesign](https://github.com/fedimint/fedimint/issues/4897)
- [Backport PR `#6099` chore(client): during recovery detect bu...](https://github.com/fedimint/fedimint/issues/6114)
- [Contract offers malleability](https://github.com/fedimint/fedimint/issues/1397)
- [Get rid of DATABASE_VERSION](https://github.com/fedimint/fedimint/issues/6108)
- [Coordinated shutdown sanity check](https://github.com/fedimint/fedimint/issues/6113)
- [New gateway fails to connect to old federation](https://github.com/fedimint/fedimint/issues/6115)
- [Self-hosted runner lost communication with server](https://github.com/fedimint/fedimint/issues/6021)
- [get_defaults_from_env_vars should account for FM_FORCE variables](https://github.com/fedimint/fedimint/issues/5993)
- [Benchmark `find_by_prefix_sorted_descending`](https://github.com/fedimint/fedimint/issues/6050)
- [`fedimintd` must check `consensus.json.version` against its current consensus version.](https://github.com/fedimint/fedimint/issues/3299)
- [Add flag in gateway to specify whether to register to LNv1](https://github.com/fedimint/fedimint/issues/5884)


# Closed Pull Requests

- [chore: re-export bip39 types from fedimint-bip39](https://github.com/fedimint/fedimint/pull/6139)
- [chore(deps): bump opentelemetry from 0.25.0 to 0.26.0](https://github.com/fedimint/fedimint/pull/6136)
- [chore: remove backon upgrade warning](https://github.com/fedimint/fedimint/pull/6138)
- [chore(deps): bump tempfile from 3.12.0 to 3.13.0](https://github.com/fedimint/fedimint/pull/6135)
- [chore(deps): bump cachix/install-nix-action from 29 to 30](https://github.com/fedimint/fedimint/pull/6133)
- [chore(deps): remove secp256k1-zkp](https://github.com/fedimint/fedimint/pull/6137)
- [chore(deps): bump the patch group with 4 updates](https://github.com/fedimint/fedimint/pull/6134)
- [feat: Gateway Mnemonic and Common Database](https://github.com/fedimint/fedimint/pull/5852)
- [feat: Adds Ecash Send and Receive commands and RPCs to Gateway](https://github.com/fedimint/fedimint/pull/5825)
- [feat: add gateway rpc + cli command to get balances](https://github.com/fedimint/fedimint/pull/5823)
- [chore: gateway-cli info cleanup](https://github.com/fedimint/fedimint/pull/5803)
- [fix: default esplora address for signet network shouldn't be mutinynet](https://github.com/fedimint/fedimint/pull/6126)
- [fix: use federation id for database prefix](https://github.com/fedimint/fedimint/pull/6124)
- [chore(client): during recovery detect burned ecash due to nonce reuse (backport to v0.4)](https://github.com/fedimint/fedimint/pull/6116)
- [chore: fix clippy warnings](https://github.com/fedimint/fedimint/pull/6122)
- [feat: gateway can withdraw its on-chain funds](https://github.com/fedimint/fedimint/pull/5907)
- [chore: remove DATABASE_VERSION](https://github.com/fedimint/fedimint/pull/6120)
- [chore: make meta source work without a client](https://github.com/fedimint/fedimint/pull/6119)
- [fix: fix gateway protoc warning](https://github.com/fedimint/fedimint/pull/6121)
- [fix: set lnv2 module consensus version to 1.0](https://github.com/fedimint/fedimint/pull/6109)
- [chore(client): during recovery detect burned ecash due to nonce reuse](https://github.com/fedimint/fedimint/pull/6099)
- [chore: benchmark DB access](https://github.com/fedimint/fedimint/pull/6069)
- [fix: set default limit to ldk default](https://github.com/fedimint/fedimint/pull/6112)
- [24 09 27 event log 3](https://github.com/fedimint/fedimint/pull/6100)
- [feat: check bitcoin status guardian endpoint](https://github.com/fedimint/fedimint/pull/5968)
