

# Open Issues

- [devimint and gateway-pkgs should be pinned ](https://github.com/fedimint/fedimint/issues/6167)
- [Caugh a worrying consensus panic](https://github.com/fedimint/fedimint/issues/6155)
- [LDK gateway panic due to `block_on` in LDK](https://github.com/fedimint/fedimint/issues/6159)
- [Setup process is flaky](https://github.com/fedimint/fedimint/issues/6165)
- [LightningClientModule shouldn't attempt to update gateway cache during init](https://github.com/fedimint/fedimint/issues/6153)
- [Backport PR `#5968` feat: check bitcoin status guardian endp...](https://github.com/fedimint/fedimint/issues/6142)
- [Moon math research: Next gen Ecash](https://github.com/fedimint/fedimint/issues/6143)
- [CLN gateway connection should be authenticated](https://github.com/fedimint/fedimint/issues/6110)
- [Failed gateway withdraw: The generated transaction would be rejected by the federation for being too large](https://github.com/fedimint/fedimint/issues/5562)
- [`get_balances` inbound liquidity should only include active channels](https://github.com/fedimint/fedimint/issues/6123)


# Open Pull Requests

- [chore: disable miniscript serde feature for fedimint-core](https://github.com/fedimint/fedimint/pull/6168)
- [chore: remove duplicate version check for ldk gw](https://github.com/fedimint/fedimint/pull/6169)
- [fix: GatewayLdkClient::info() doesn't rely on timestamps](https://github.com/fedimint/fedimint/pull/6037)
- [fix: fix index bug in case of incomplete mid-session recovery](https://github.com/fedimint/fedimint/pull/6166)
- [[Backport] chore: gateway-cli info cleanup](https://github.com/fedimint/fedimint/pull/6132)
- [fix: gateway registration exits early](https://github.com/fedimint/fedimint/pull/6127)
- [feat: gateway waits for chain sync](https://github.com/fedimint/fedimint/pull/6097)
- [chore(deps): bump the patch group with 12 updates](https://github.com/fedimint/fedimint/pull/6164)
- [test: gateway upgrade test runs for ldk gw](https://github.com/fedimint/fedimint/pull/6146)
- [Renamed `incoming_amount` to `incoming_amount_msats`](https://github.com/fedimint/fedimint/pull/5958)
- [chore(client): add api call events](https://github.com/fedimint/fedimint/pull/6151)
- [chore: rename HTLC to lightning payment in gateway lib](https://github.com/fedimint/fedimint/pull/6141)
- [chore(deps): bump the patch group with 12 updates](https://github.com/fedimint/fedimint/pull/6161)
- [chore(deps): bump bip39 from 2.0.0 to 2.1.0](https://github.com/fedimint/fedimint/pull/6163)
- [chore(deps): bump tracing-opentelemetry from 0.24.0 to 0.27.0](https://github.com/fedimint/fedimint/pull/6162)
- [chore(deps): bump rustsec/audit-check from 1 to 2](https://github.com/fedimint/fedimint/pull/6160)
- [fix: update GW cache outside LN module init](https://github.com/fedimint/fedimint/pull/6154)
- [chore: better consensus problem debugging](https://github.com/fedimint/fedimint/pull/6156)
- [chore(ci): just shuffle to test order](https://github.com/fedimint/fedimint/pull/6157)
- [chore: update our fork of esplora-electrs](https://github.com/fedimint/fedimint/pull/6148)
- [feat(gateway): Add admin session authentication manager](https://github.com/fedimint/fedimint/pull/6147)


# Closed Issues

- [Gateway shutdown improvements](https://github.com/fedimint/fedimint/issues/5052)
- [Tracing support in gateway-cln-extension](https://github.com/fedimint/fedimint/issues/3691)
- [Explicitily test a case where ln gateway checks a contract status and gets "pending decryption"](https://github.com/fedimint/fedimint/issues/1920)
- [RPC is very slow when we are connected to a LND without channels](https://github.com/fedimint/fedimint/issues/4875)
- [Add string constants for gateway route names](https://github.com/fedimint/fedimint/issues/4545)
- [`gatewayd` and `fedimint-cli` serialize secrets differently](https://github.com/fedimint/fedimint/issues/4170)
- [LN: can reach pending refund state if payment succeeded](https://github.com/fedimint/fedimint/issues/4021)
- [Cancelled LN payment update stream doesn't yield `Cancelled` state](https://github.com/fedimint/fedimint/issues/4014)
- [When gateway leaves a federation, we should ensure they have no funds remaining](https://github.com/fedimint/fedimint/issues/3935)
- [LND doesn't support multiple HTLC subscriptions](https://github.com/fedimint/fedimint/issues/3596)
- [Improve `gateway-cli info` command](https://github.com/fedimint/fedimint/issues/4365)
- [`Gatewayd` NG implement backup/restore](https://github.com/fedimint/fedimint/issues/2652)
- [Generate invoices with route hints for multiple gateways](https://github.com/fedimint/fedimint/issues/2366)
- [Option to run LND gateway without providing TLS cert or macaroon](https://github.com/fedimint/fedimint/issues/2000)
- [Enforce offer expiry](https://github.com/fedimint/fedimint/issues/749)
- [Gateway CLI should be able to spend / reissue ecash](https://github.com/fedimint/fedimint/issues/1178)
- [Backport PR `#5852` feat: Gateway Mnemonic and Common Databa...](https://github.com/fedimint/fedimint/issues/6130)


# Closed Pull Requests

- [fix: consensus panic](https://github.com/fedimint/fedimint/pull/6158)
- [Removed the TODO about `balance_msat` field](https://github.com/fedimint/fedimint/pull/5957)
- [fix(client): always adding retry delay, even on first connection](https://github.com/fedimint/fedimint/pull/6152)
- [feat: client side event log](https://github.com/fedimint/fedimint/pull/5995)
- [chore: improve lnurl payment message](https://github.com/fedimint/fedimint/pull/6128)
- [feat: add tweaked invoice rpcs](https://github.com/fedimint/fedimint/pull/6149)
- [chore: improve p2p connectivity logging for debugging issues](https://github.com/fedimint/fedimint/pull/6145)
- [Session tokens for admin api auth](https://github.com/fedimint/fedimint/pull/5991)
- [chore: update flakebox](https://github.com/fedimint/fedimint/pull/6125)
- [test: gateway reboot test runs for ldk gw](https://github.com/fedimint/fedimint/pull/6144)
- [feat: check bitcoin status guardian endpoint](https://github.com/fedimint/fedimint/pull/5968)
