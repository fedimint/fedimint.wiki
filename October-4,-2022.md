deployment
- container improvements https://github.com/fedimint/fedimint/pull/705/files
- publish to docker with master tag https://github.com/fedimint/fedimint/pull/732
- docker-compose https://github.com/fedimint/fedimint/pull/702

refactors
- mint-client-cli -> fedimint-cli https://github.com/fedimint/fedimint/pull/713
- inject FedimintConsensus into FedimintServer https://github.com/fedimint/fedimint/pull/730
- split out fedimintd https://github.com/fedimint/fedimint/pull/684
- improve dyn_newtype_define https://github.com/fedimint/fedimint/pull/728
- nightly rustfmt https://github.com/fedimint/fedimint/pull/707
- cli logging level https://github.com/fedimint/fedimint/pull/712
- parametarize bitcoind https://github.com/fedimint/fedimint/pull/715
- tmuxinator millisat denominations https://github.com/fedimint/fedimint/issues/674

testing
- wrap gateway https://github.com/fedimint/fedimint/pull/669

bugfixes
- don't panic if gateway cant send across channel https://github.com/fedimint/fedimint/pull/716
- do not retry transactions https://github.com/fedimint/fedimint/pull/675
- await_outgoing_contract_execution doesn't ignore http error https://github.com/fedimint/fedimint/pull/722

lightning
- gw architecture https://github.com/fedimint/fedimint/pull/709
- expose expiry in invoices https://github.com/fedimint/fedimint/pull/727
- initialize gateway with federation code https://github.com/fedimint/fedimint/issues/699
- invoices without amounts https://github.com/fedimint/fedimint/issues/701
- set log level of cln plugin https://github.com/fedimint/fedimint/issues/721

db
- db transactions https://github.com/fedimint/fedimint/pull/581
- enum db prefixes https://github.com/fedimint/fedimint/pull/663
- json for api / db structs https://github.com/fedimint/fedimint/issues/700
- db replacing element https://github.com/fedimint/fedimint/issues/726

setup
- setup ui https://github.com/fedimint/fedimint/pull/584
- dkg https://github.com/fedimint/fedimint/pull/600
- encrypt configs at rest https://github.com/fedimint/fedimint/issues/724
- verify tls certs with fingerprint https://github.com/fedimint/fedimint/issues/723

