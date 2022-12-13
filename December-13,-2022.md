refactors
- TransactionBuilder refactor https://github.com/fedimint/fedimint/pull/1063
- streamline Amount usage https://github.com/fedimint/fedimint/pull/1075
- simplify reconnect logic https://github.com/fedimint/fedimint/pull/1078
  - https://github.com/fedimint/fedimint/issues/1080
- refactor integration test code https://github.com/fedimint/fedimint/pull/1085
- log faults and possibly ban https://github.com/fedimint/fedimint/pull/1091
- refactor configgen https://github.com/fedimint/fedimint/pull/1097
- it's easy to forget to commit db transactions https://github.com/fedimint/fedimint/issues/1100
- refactor configs to prepare for splitting them https://github.com/fedimint/fedimint/pull/1101#event-8018906523
- don't log sensitive info https://github.com/fedimint/fedimint/issues/1098
- fedimint-testing crate https://github.com/fedimint/fedimint/pull/1069
- denomination sets https://github.com/fedimint/fedimint/pull/1072
  - would be nice to have a way to produce ecash tokens without deleting from db. separate call to remove from db.

recovery
- core ecash recovery logic https://github.com/fedimint/fedimint/pull/1015
- test https://github.com/fedimint/fedimint/pull/1068
- more tests https://github.com/fedimint/fedimint/pull/1092
- track derivation level https://github.com/fedimint/fedimint/pull/1073
- fedimint-cli commands https://github.com/fedimint/fedimint/pull/1095#event-8014800679
- fixes https://github.com/fedimint/fedimint/pull/1107
- docs https://github.com/fedimint/fedimint/pull/1108

modularization
- newtypes for module and decoder registries https://github.com/fedimint/fedimint/pull/1076
- decoder cleanup https://github.com/fedimint/fedimint/pull/1089
- typed configgen parameters api https://github.com/fedimint/fedimint/pull/1099#event-8014811316

dev env
- crane multi-threaded zstd https://github.com/fedimint/fedimint/pull/1081
- make cachix optional https://github.com/fedimint/fedimint/issues/1086
- don't fail if cachix has issues https://github.com/fedimint/fedimint/pull/1087/files

lightning
- https://www.afrobitcoin.org/
- https://github.com/fedimint/fedimint/pull/1088
- detect offline gateways https://github.com/fedimint/fedimint/issues/1094
- save config https://github.com/fedimint/fedimint/pull/1096
- enforce expiry https://github.com/fedimint/fedimint/pull/1074
- new plugin design https://github.com/fedimint/fedimint/issues/1103#issuecomment-1347391916
