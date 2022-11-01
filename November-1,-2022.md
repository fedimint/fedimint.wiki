General

- Text standups in Discord?

bugs & flakiness
- timing tweaks https://github.com/fedimint/fedimint/pull/838
- duplicate proposal bug https://github.com/fedimint/fedimint/pull/846
- don't panic in peer connection thread https://github.com/fedimint/fedimint/pull/850
- task groups https://github.com/fedimint/fedimint/pull/834
- taskgroup everything https://github.com/fedimint/fedimint/pull/849
- `MissingPreviousEpoch` https://github.com/fedimint/fedimint/issues/860
- Investigate tokio utilities https://github.com/fedimint/fedimint/issues/865

db
- async `IDatabasetransaction` https://github.com/fedimint/fedimint/pull/856
- webimint broken https://github.com/justinmoon/webimint/issues/9
- wasm-compatible db crate https://github.com/fedimint/fedimint/issues/841

modularization
- bitcoind_rpc crate https://github.com/fedimint/fedimint/pull/823
- abstract module errors https://github.com/fedimint/fedimint/pull/839
- don't pass rng into `FedimintModule` https://github.com/fedimint/fedimint/pull/845

gateway
- gateway auth https://github.com/fedimint/fedimint/pull/837
- pass federation_id on pay invoice https://github.com/fedimint/fedimint/pull/855
- gateway registration with retries https://github.com/fedimint/fedimint/pull/840
- use federation_id in scripts https://github.com/fedimint/fedimint/pull/868 
- multiple federations https://github.com/fedimint/fedimint/pull/794
- invoice for specific federation https://github.com/fedimint/fedimint/pull/869

deterministic ecash
- https://github.com/fedimint/fedimint/pull/811
- test fix https://github.com/fedimint/fedimint/pull/864

Other
- Exponential client backup https://github.com/fedimint/fedimint/issues/859
- Make `NotEnoughCoins` more descriptive https://github.com/fedimint/fedimint/issues/847
- refactor setup-ui into fedimintd https://github.com/fedimint/fedimint/pull/844
- Parallelize `rejoin_consensus` https://github.com/fedimint/fedimint/issues/866

