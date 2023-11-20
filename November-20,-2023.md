# Meta
* Let's try to always link issues<>closing PRs

## compatability

- [enum encoding](https://github.com/fedimint/fedimint/pull/3591)
- [associated types](https://github.com/fedimint/fedimint/issues/3570)
- [versioned invite codes](https://github.com/fedimint/fedimint/pull/3595)
- [versioned notes](https://github.com/fedimint/fedimint/pull/3609)
- [Make backup types enums for backwards compatibility](https://github.com/fedimint/fedimint/issues/3653)
- [Make backups typed](https://github.com/fedimint/fedimint/issues/3654)
- [Stop using `XOnlyPublicKey`s](https://github.com/fedimint/fedimint/issues/1458)
- [JSON-serialization of fedimint-client states in snake_case](https://github.com/fedimint/fedimint/issues/3332)
- [Port recovery tool to Aleph Bft Consensus](https://github.com/fedimint/fedimint/issues/3482)
- [Add minor consensus versions](https://github.com/fedimint/fedimint/issues/3571)
- [Allow shutdown at a given block height](https://github.com/fedimint/fedimint/issues/3572)

## client

- [`meta_override_url` is unnecessarily wrapped in quotes](https://github.com/fedimint/fedimint/issues/3648)
- [cache meta overrides sourced from meta_override_url](https://github.com/fedimint/fedimint/issues/3649)
- [Modularize `fedimint-cli` commands](https://github.com/fedimint/fedimint/issues/3630)
- [Issues on client/server while paying on AlephBFT](https://github.com/fedimint/fedimint/issues/3500)
- [E-cash note was replaced in DB, this should never happen!](https://github.com/fedimint/fedimint/issues/2543)
- [refactor: get rid of GatewayClientExt](https://github.com/fedimint/fedimint/pull/3640)
- [refactor: stop ClientModule from accessing own module_id (mostly)](https://github.com/fedimint/fedimint/pull/3651)
- [refactor: use ClientContext::get_own_active_states ](https://github.com/fedimint/fedimint/pull/3650)
- [refactor: remove (some) need for manual module id handling ](https://github.com/fedimint/fedimint/pull/3642)
- [chore: clean up two versions of same method](https://github.com/fedimint/fedimint/pull/3652)
- [notifier workaround](https://github.com/fedimint/fedimint/pull/3622)
- [fedimint-cli lock](https://github.com/fedimint/fedimint/pull/3616)

## wallet

- [Allow guardians to configure estimatesmartefee conf_target](https://github.com/fedimint/fedimint/issues/3646)
- [fix: calculate tx fees using vbytes](https://github.com/fedimint/fedimint/pull/3641)
- [feat: add BitcoinAmountOrAll to fedimint-cli ](https://github.com/fedimint/fedimint/pull/3574)

## consensus

- [chore: add timing logs to module audits](https://github.com/fedimint/fedimint/pull/3631)
- [Panics under load test](https://github.com/fedimint/fedimint/issues/3553)
- [Audit sometimes starts to take a long time on long running federations](https://github.com/fedimint/fedimint/issues/3623)
- [Lightning payment timeouts on AlephBFT when under load](https://github.com/fedimint/fedimint/issues/3621)
- [AlephBFT warning at session switch](https://github.com/fedimint/fedimint/issues/3404)
- [cleanup: remove ability to return multiple pks per input](https://github.com/fedimint/fedimint/pull/3629)
- [log changes to config state](https://github.com/fedimint/fedimint/pull/3603)
- [transaction nonce](https://github.com/fedimint/fedimint/pull/3608)

## DB

- [`just prepare_db_migration_snapshots` is broken](https://github.com/fedimint/fedimint/issues/3593)
- [chore: get rid of `DatabaseTransactionRef`](https://github.com/fedimint/fedimint/pull/3647)

## Lightning

- [Support multiple htlc subscriptions on LND](https://github.com/fedimint/fedimint/issues/3596)
- [feat: clients use vetted gateway meta field in selecting gateway](https://github.com/fedimint/fedimint/pull/3533)
- [Gateway option to "withdraw everything"](https://github.com/fedimint/fedimint/issues/2785)
- [Gateway leave federation](https://github.com/fedimint/fedimint/pull/3636)
- [Let us properly pay HOLD invoices](https://github.com/fedimint/fedimint/pull/3615)
- [new load test](https://github.com/fedimint/fedimint/pull/3601)
- [gateway debugging](https://github.com/fedimint/fedimint/pull/3605)
- [thunderhub](https://github.com/fedimint/fedimint-thunderhub)

## dev env / ci

- [chore: streamline how we run devimint/mprocs/tmuxinator](https://github.com/fedimint/fedimint/pull/3624)
- [exec](https://github.com/fedimint/fedimint/pull/3617)
- [rustfmt edition](https://github.com/fedimint/fedimint/pull/3614)
- [fiat ci fiasco](https://github.com/fedimint/fedimint/pull/3589)
- [release binaries](https://github.com/fedimint/fedimint/pull/3597)

## other

- [safeurl](https://github.com/fedimint/fedimint/issues/1298)
- [roadmap](https://github.com/orgs/fedimint/projects/5)

