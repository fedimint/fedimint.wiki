Questions

- How to name binaries? `foo-bar` or `foo_bar` or `foobar` or something else?
- Gateway admin UI. Highlights and progress so far...
- Our docs are consistently outdated ...
- multiple reviews? does this work?

Database

- Migrations discussion w/ dpc & mistercoolguy https://github.com/fedimint/fedimint/issues/1265#issuecomment-1376722927
- Remove polling https://github.com/fedimint/fedimint/pull/1197
- Remove Sled https://github.com/fedimint/fedimint/pull/1270
- Code version https://github.com/fedimint/fedimint/pull/1257

Naming

- bind -> listen https://github.com/fedimint/fedimint/pull/1264
- cfg_path -> data_dir https://github.com/fedimint/fedimint/pull/1260
- networking doc https://github.com/fedimint/fedimint/pull/1212

Lightning

- admin UI
- short channel ids https://github.com/fedimint/fedimint/pull/1180
- decision to make RPC translation microservice
- interface in gRPC https://github.com/fedimint/fedimint/pull/1143
- cln extension https://github.com/fedimint/fedimint/pull/1224
- gatewayd client of extension service https://github.com/fedimint/fedimint/pull/1198
- MPP https://github.com/fedimint/fedimint/issues/1241

Setup

- setup ui https://github.com/fedimint/fedimint/pull/1155
- fixes https://github.com/fedimint/fedimint/pull/1261
- testing https://github.com/fedimint/fedimint/issues/1266

Docker

- docker-composer script to run federation locally https://github.com/fedimint/fedimint/pull/1192
- docker fixup https://github.com/fedimint/fedimint/pull/1250
- CLN docker image https://github.com/fedimint/fedimint/issues/1252

DKG

- RIP configgen, long live distributedgen https://github.com/fedimint/fedimint/pull/1238
- Don't inject default port https://github.com/fedimint/fedimint/pull/1267
- Allows duplicate `federation_name` https://github.com/fedimint/fedimint/issues/1262
- Struggles with distributedgen
  - Panics https://github.com/fedimint/fedimint/issues/1211
  - how to communicate with it? how to run more than once if first try fails?
- Remove port offsets https://github.com/fedimint/fedimint/pull/1194

Configuration

- Passwords via env vars https://github.com/fedimint/fedimint/pull/1203
- The plan https://github.com/fedimint/fedimint/issues/1205
- Generate auth pk https://github.com/fedimint/fedimint/pull/1213
  - Question: why not just re-use epock keys?
- Move p2p certs and urls to local config https://github.com/fedimint/fedimint/pull/1228
- Federation ID https://github.com/fedimint/fedimint/pull/1216
- Don't hardcode RPC credentials https://github.com/fedimint/fedimint/issues/1243

CI

- Silent failure https://github.com/fedimint/fedimint/issues/1242

Modularization

- Split ModuleKey https://github.com/fedimint/fedimint/pull/1269
- configgen https://github.com/fedimint/fedimint/pull/1113
- get rid of hacks https://github.com/fedimint/fedimint/pull/1225
- Cleanup naming https://github.com/fedimint/fedimint/issues/1232
- Generalize module registry https://github.com/fedimint/fedimint/issues/1231
- Dummy module https://github.com/fedimint/fedimint/pull/1195
- module id w/ version https://github.com/fedimint/fedimint/issues/1235
- Module building docs https://github.com/fedimint/fedimint/pull/1200
- module hackathon https://twitter.com/fedibtc/status/1610303187160027138?s=20

Thursday

- Module building workshop?
