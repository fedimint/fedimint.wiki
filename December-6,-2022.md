
refactors
* remove no_consensus_db https://github.com/fedimint/fedimint/pull/975
* remove lifetimes from clients https://github.com/fedimint/fedimint/pull/1020

cli
* flexible `api` command https://github.com/fedimint/fedimint/pull/1012

other
* remove bincode https://github.com/fedimint/fedimint/pull/1014
* don't generate client config in configgen https://github.com/fedimint/fedimint/pull/1024
* dkg logging improvement https://github.com/fedimint/fedimint/pull/1013
* pretty logs https://github.com/fedimint/fedimint/pull/1040
* contract tracker https://github.com/fedimint/fedimint/issues/1050
* improve anyhow usage https://github.com/fedimint/fedimint/issues/1031
* close websockets on inactivity https://github.com/fedimint/fedimint/issues/1017

consensus
* missing previous epoch https://github.com/fedimint/fedimint/pull/1025
* "not contributing valid epoch sigs" https://github.com/fedimint/fedimint/issues/1039

recovery
* ecash recovery https://github.com/fedimint/fedimint/pull/1015
* epoch_pk https://github.com/fedimint/fedimint/pull/1058
* NoteIssuanceRequests::finalize https://github.com/fedimint/fedimint/pull/1054

mint
* powers of 2 https://github.com/fedimint/fedimint/pull/1030
* deterministic blind nonces for amount tiers https://github.com/fedimint/fedimint/pull/1035
* mint renames https://github.com/fedimint/fedimint/pull/1026
* mint consensus item https://github.com/fedimint/fedimint/issues/1053

gateway
* test auth https://github.com/fedimint/fedimint/pull/1019
* fix crash on invalid member string https://github.com/fedimint/fedimint/pull/1021
* `test_auth` https://github.com/fedimint/fedimint/pull/1023
* more tests https://github.com/fedimint/fedimint/pull/1027
* spurious errors https://github.com/fedimint/fedimint/pull/1034
* async mutexes https://github.com/fedimint/fedimint/pull/1041
* show mint pubkey https://github.com/fedimint/fedimint/pull/1060
* saving config can fail https://github.com/fedimint/fedimint/pull/1056
* wrong port / protocol https://github.com/fedimint/fedimint/issues/1047
* version hash broken https://github.com/fedimint/fedimint/issues/1046
* channel closures https://github.com/fedimint/fedimint/issues/1018

db
* more async https://github.com/fedimint/fedimint/pull/1032
* even more https://github.com/fedimint/fedimint/pull/1059
* expose db reference https://github.com/fedimint/fedimint/pull/1044
* sqlite https://github.com/fedimint/fedimint/pull/1055
* migrations https://github.com/fedimint/fedimint/issues/1038
* caller-provided db tx in interconnect https://github.com/fedimint/fedimint/issues/1043