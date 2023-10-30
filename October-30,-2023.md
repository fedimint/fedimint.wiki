
Consensus

- prefix panix https://github.com/fedimint/fedimint/issues/3481
- port recovery tool https://github.com/fedimint/fedimint/issues/3482
- stateless nonce generation https://github.com/fedimint/fedimint/issues/3480
- single ecash notes https://github.com/fedimint/fedimint/pull/3227
- ecash aggregation https://github.com/fedimint/fedimint/pull/3419

CI / dev env

- invite code env var https://github.com/fedimint/fedimint/pull/3463
- https://github.com/fedimint/fedimint/issues/70#issuecomment-1783594248

Lightning

- re-attempt https://github.com/fedimint/fedimint/pull/3322
- bug https://github.com/fedimint/fedimint/issues/3478
- logging https://github.com/fedimint/fedimint/issues/3477
- re-register https://github.com/fedimint/fedimint/issues/3338#issuecomment-1785013345
- gateway wightlist https://github.com/fedimint/fedimint/issues/3420
- lightninggatewaykey https://github.com/fedimint/fedimint/issues/3479
- ng https://github.com/fedimint/fedimint/issues/3467
- pr https://github.com/fedimint/fedimint/pull/3468
- payment secret https://github.com/fedimint/fedimint/pull/3425
- vetted gw https://github.com/fedimint/fedimint/pull/3434#pullrequestreview-1703014275
- check network https://github.com/fedimint/fedimint/pull/3455

Client

- derivable secret https://github.com/fedimint/fedimint/pull/3464
- refactor https://github.com/fedimint/fedimint/pull/3466
- leave https://github.com/fedimint/fedimint/pull/3446
- don't consume all subscriptions https://github.com/fedimint/fedimint/pull/3471
- https://github.com/fedimint/fedimint/issues/2610
- https://github.com/fedimint/fedimint/issues/2543
- don't limit concurrent requests https://github.com/fedimint/fedimint/pull/3470
- update jsonrpsee https://github.com/fedimint/fedimint/pull/3454
- oob cancel test https://github.com/fedimint/fedimint/pull/3435
- adaptive polling https://github.com/fedimint/fedimint/issues/3472

Docs

- https://github.com/fedimint/fedimint/pull/3483

old

- https://github.com/fedimint/fedimint/issues/3234

0.2

- milestones https://github.com/fedimint/fedimint/milestones















# Open Issues

- [Specific server module DBKeyPrefix enum variant causing panic](https://github.com/fedimint/fedimint/issues/3481)
- [Prevent double-issuance of e-cash notes](https://github.com/fedimint/fedimint/issues/2216)
- [Gateway does not register directly after restart](https://github.com/fedimint/fedimint/issues/3338)
- [Whitelist gateways](https://github.com/fedimint/fedimint/issues/3420)
- [Port recovery tool to Aleph Bft Consensus](https://github.com/fedimint/fedimint/issues/3482)
- [Stateless Nonce Generation](https://github.com/fedimint/fedimint/issues/3480)
- [Does client ever write to `LightningGatewayKey` key?](https://github.com/fedimint/fedimint/issues/3479)
- [Gateway fails to run state machines until it's restarted](https://github.com/fedimint/fedimint/issues/3478)
- [Add a lot of debug logging to the gateway](https://github.com/fedimint/fedimint/issues/3477)
- [Lightning module should re-attempt refund transaction in case federation is offline](https://github.com/fedimint/fedimint/issues/3249)
- [Derive all client secrets from `Client`'s root secret](https://github.com/fedimint/fedimint/issues/1477)
- [Backport PR `#3471`](https://github.com/fedimint/fedimint/issues/3475)
- [Wallet module server shouldn't panic if bitcoin RPC fails](https://github.com/fedimint/fedimint/issues/3266)
- [Mainnet federations should enforce TLS](https://github.com/fedimint/fedimint/issues/3306)
- [DKG fails if `FM_PASSWORD` env var is set](https://github.com/fedimint/fedimint/issues/3314)
- [`list_gateways` hangs if there are no registered gateways](https://github.com/fedimint/fedimint/issues/3320)
- [Re-enable federations of fewer than 4 guardians](https://github.com/fedimint/fedimint/issues/3333)
- [Lightning client should retry payments in refund case](https://github.com/fedimint/fedimint/issues/3405)
- [Backwards-compatible client state machine changes](https://github.com/fedimint/fedimint/issues/3417)
- [CI should test on Apple M1 compatible architecture](https://github.com/fedimint/fedimint/issues/70)
- [Gateway tests for HTLC subscription assumptions](https://github.com/fedimint/fedimint/issues/3473)
- [Client needs adaptive subscription / polling](https://github.com/fedimint/fedimint/issues/3472)
- [Enforce offer expiry](https://github.com/fedimint/fedimint/issues/749)
- [Schnorr signature support (with ROAST)](https://github.com/fedimint/fedimint/issues/761)
- [WASM-compatible database crate ](https://github.com/fedimint/fedimint/issues/841)
- [Gateway CLI should be able to spend / reissue ecash](https://github.com/fedimint/fedimint/issues/1178)
- [Generalized module client backup API](https://github.com/fedimint/fedimint/issues/1481)
- [If a client creates a lot of invoices it will get MaxSlotsExceeded](https://github.com/fedimint/fedimint/issues/3406)
- [Update documentation to describe what is running in tests / tmuxinator and why](https://github.com/fedimint/fedimint/issues/1738)
- [Test that canceling HTLCs actually cancels HTLCs](https://github.com/fedimint/fedimint/issues/1779)
- [fedimint-ln-client's select_active_gateway doesn't respect gateway expiry](https://github.com/fedimint/fedimint/issues/2664)
- [just mprocs does not work on macOS](https://github.com/fedimint/fedimint/issues/3136)
- [Make `fedimint-mint-client` -> `handle_cli_command` instance aware](https://github.com/fedimint/fedimint/issues/2490)
- [Next Generation Lightning Integration](https://github.com/fedimint/fedimint/issues/3467)
- [Tor Support Tracking Issue](https://github.com/fedimint/fedimint/issues/2610)
- [Consensus on block hash, not just block height](https://github.com/fedimint/fedimint/issues/2645)
- [2nd fedimint user to pay lightning invoice via a gateway receives "successful payment" response](https://github.com/fedimint/fedimint/issues/2746)
- [Wallet client doesn't detect address re-use](https://github.com/fedimint/fedimint/issues/2749)
- [Gateway option to "withdraw everything"](https://github.com/fedimint/fedimint/issues/2785)
- [Gateway will use the default rpc client](https://github.com/fedimint/fedimint/issues/2955)
- [Rearchitect modularized backup recovery](https://github.com/fedimint/fedimint/issues/2977)
- [Client sometimes fails successful transactions when offline](https://github.com/fedimint/fedimint/issues/3173)
- [Allow user defined feerate for peg-outs](https://github.com/fedimint/fedimint/issues/3180)
- [JSON config API](https://github.com/fedimint/fedimint/issues/3229)
- [Option to run LND gateway without providing TLS cert or macaroon](https://github.com/fedimint/fedimint/issues/2000)
- [E-cash note was replaced in DB, this should never happen!](https://github.com/fedimint/fedimint/issues/2543)
- [`thread 'main' panicked at 'Unexpected state TimedOut(TimedOutDepositState)',` during `fedimint-cli await-deposit`](https://github.com/fedimint/fedimint/issues/2917)
- [Port "legacy" integration tests](https://github.com/fedimint/fedimint/issues/3234)
- [Gateway's "connect federation" flow should check network](https://github.com/fedimint/fedimint/issues/3450)
- [Devimint should set a `FM_INVITE_CODE` env var](https://github.com/fedimint/fedimint/issues/3316)
- [refactor: Replace `ClientModuleExt` and tons of arguments with a `ClientModuleCtx`.](https://github.com/fedimint/fedimint/issues/3447)


# Open Pull Requests

- [dev: expose FM_INVITE_CODE in user shells](https://github.com/fedimint/fedimint/pull/3463)
- [fix: don't limit max number of concurrent requests](https://github.com/fedimint/fedimint/pull/3470)
- [docs: update readme](https://github.com/fedimint/fedimint/pull/3483)
- [feat: Add Payment Secret to Gateway](https://github.com/fedimint/fedimint/pull/3425)
- [fix+build(deps): bump `fedimint-core` jsonrpsee dependency,  and fix `SafeUrl` parsing](https://github.com/fedimint/fedimint/pull/3454)
- [bug: test for ecash oob cancel failure](https://github.com/fedimint/fedimint/pull/3435)
- [Gateway registrations are stored on servers by `gateway_id`](https://github.com/fedimint/fedimint/pull/3389)
- [feat: vetted gateways in federations](https://github.com/fedimint/fedimint/pull/3434)
- [Implement Next Generation Lightning ServerModule](https://github.com/fedimint/fedimint/pull/3468)
- [Hothotfix](https://github.com/fedimint/fedimint/pull/3476)
- [feat: gateway checks network on connect federation](https://github.com/fedimint/fedimint/pull/3455)
- [refactor: ClientWeak and move logic to ClientInner](https://github.com/fedimint/fedimint/pull/3466)


# Closed Issues

- [Investigate stalling when using small network buffers](https://github.com/fedimint/fedimint/issues/160)
- [Allow specifying BIP32 `Xpriv` for root secret when building `fedimint-client`](https://github.com/fedimint/fedimint/issues/3451)
- [Mint Consenus Item could be just `Vec<BlindedSignatureShare>`](https://github.com/fedimint/fedimint/issues/1053)
- [Follow-up to AlephBFT PR](https://github.com/fedimint/fedimint/issues/3329)
- [Select output denominations based on mint statistics](https://github.com/fedimint/fedimint/issues/116)
- [Gateway Testing](https://github.com/fedimint/fedimint/issues/742)
- [Add version number to all serialized structs](https://github.com/fedimint/fedimint/issues/951)
- [Client inter-process locking](https://github.com/fedimint/fedimint/issues/1120)
- [CLI amount parameters are confusing](https://github.com/fedimint/fedimint/issues/1177)
- [Cleanup naming in module types.](https://github.com/fedimint/fedimint/issues/1232)
- [Renames around `OutputOutcome` in mint module](https://github.com/fedimint/fedimint/issues/1342)
- [Can't source build.sh from `nix develop`](https://github.com/fedimint/fedimint/issues/1883)
- [CI should run all tests and report all errors](https://github.com/fedimint/fedimint/issues/1894)
- [test fixture setup logging improvements](https://github.com/fedimint/fedimint/issues/1882)
- [Update `tonic_lnd` to use `u64` to represent amounts, no `i64` as it does currently](https://github.com/fedimint/fedimint/issues/1961)
- [Improve error "Failed to start cln plugin"](https://github.com/fedimint/fedimint/issues/2027)
- [Rename `ContractUpdateKey`](https://github.com/fedimint/fedimint/issues/2218)
- [`connect-info` after a `join-federation` should work](https://github.com/fedimint/fedimint/issues/2556)
- [Ring 0.17 has been released](https://github.com/fedimint/fedimint/issues/3449)
- [Core Lightning Gateway Docker image](https://github.com/fedimint/fedimint/issues/1252)
- [Change SQLite to use WAL](https://github.com/fedimint/fedimint/issues/1485)
- [Test out SQLite in WASM](https://github.com/fedimint/fedimint/issues/1487)
- [RUSTSEC-2022-0090: `libsqlite3-sys` via C SQLite CVE-2022-35737](https://github.com/fedimint/fedimint/issues/1680)
- [Add new client to client-pkgs in Nix shell](https://github.com/fedimint/fedimint/issues/2148)
- [Federation ID pictogram](https://github.com/fedimint/fedimint/issues/2249)
- [Documentation for docker-based deployment of gatewayd and fedimintd](https://github.com/fedimint/fedimint/issues/2665)
- [Is how we test against `esplora` completley redundant?](https://github.com/fedimint/fedimint/issues/3457)
- [`module_decode_stubs` got to go](https://github.com/fedimint/fedimint/issues/1332)
- [`fedimint-cli dev invite-code` broken in mprocs](https://github.com/fedimint/fedimint/issues/3178)
- [Backport all devimint fixes to 0.1](https://github.com/fedimint/fedimint/issues/3387)
- [Delete multipass setup instructions](https://github.com/fedimint/fedimint/issues/3414)
- [re-enable required cross ci checks](https://github.com/fedimint/fedimint/issues/3431)


# Closed Pull Requests

- [refactor: remove TieredMulti from MintInput and MintOutput, use single ecash notes instead](https://github.com/fedimint/fedimint/pull/3227)
- [Refactor ClientBuilder to take in DerivableSecret](https://github.com/fedimint/fedimint/pull/3464)
- [feat: ClientModule::leave ](https://github.com/fedimint/fedimint/pull/3446)
- [feat: add a xmpp server to full tls docker-compose](https://github.com/fedimint/fedimint/pull/3453)
- [fix: don't consume all JsonRPC subscriptions in `await_funding_success`](https://github.com/fedimint/fedimint/pull/3471)
- [fix: fedimint-cli invite-code](https://github.com/fedimint/fedimint/pull/3432)
- [fix: missing `devimint` flake output](https://github.com/fedimint/fedimint/pull/3465)
- [fix: missing git commits in `version-hash` commands](https://github.com/fedimint/fedimint/pull/3462)
- [fix: use right tags on docker](https://github.com/fedimint/fedimint/pull/3461)
- [fix: change docker context so we can include entrypoint](https://github.com/fedimint/fedimint/pull/3459)
- [fix: change docker context so we can include entrypoint](https://github.com/fedimint/fedimint/pull/3458)
- [[Backport] add availability check before paying lightning invoice](https://github.com/fedimint/fedimint/pull/3444)
- [fix: workflow ID for new image](https://github.com/fedimint/fedimint/pull/3456)
- [fix: delete leftover redundant `ClientModule`](https://github.com/fedimint/fedimint/pull/3445)
- [chore: trigger docker and add TODO](https://github.com/fedimint/fedimint/pull/3452)
- [Client-side ecash aggregation](https://github.com/fedimint/fedimint/pull/3419)
- [fix: `nix flake show` broken and missing things in the output](https://github.com/fedimint/fedimint/pull/3448)
- [refactor: move `OperationId` to `fedimint_core`](https://github.com/fedimint/fedimint/pull/3440)
- [refactor: cleanup OutgoingPaymentError in gateway](https://github.com/fedimint/fedimint/pull/3443)
- [feat: Support re-attempt LN invoice payment](https://github.com/fedimint/fedimint/pull/3322)
- [chore: better version-hash on dirty git builds ](https://github.com/fedimint/fedimint/pull/3439)
- [feat: add availability check before paying lightning invoice](https://github.com/fedimint/fedimint/pull/3415)
