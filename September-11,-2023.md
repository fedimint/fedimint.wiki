# Dev Call - September 11, 2023

## Things since last week:

- TABConf (Rc4 Federation Setups Feedback)
- Fedimint 0.1 Release Date?
- Deep Dives on Nix

## Qs:

- Are Fedimint Modules stable? Worth updating the docs and making tutorials for the dummy module or roll to later?
- Priorities for upcoming deep dives?

# Open PRs and Issues

### Configs

- 2815: [Config API: Split `ReadyForConfigGen` to 2 states](https://github.com/fedimint/fedimint/issues/2815) - (2023-09-11 14:19:42)
- modules_json rpc command https://github.com/fedimint/fedimint/pull/3072
- 3079: [Expose JSON encoded client config](https://github.com/fedimint/fedimint/pull/3079) - (2023-09-08 19:20:20)
- 3080: [Remove `modules_json` from `ServerConfigConsensus`](https://github.com/fedimint/fedimint/issues/3080) - (2023-09-11 13:18:03)
- 3099: [`modules_json` returns wrong config type](https://github.com/fedimint/fedimint/issues/3099) - (2023-09-05 08:12:49)
- 2791: [Dynamic meta fields](https://github.com/fedimint/fedimint/issues/2791) - (2023-09-07 13:26:44)
- 3124: [Guardian "meta" for arbitrary key / value data per guardian](https://github.com/fedimint/fedimint/issues/3124) - (2023-09-08 10:32:10)
- 3104: [On the api_endpoint failure jsonrpc server does not send any response](https://github.com/fedimint/fedimint/issues/3104) - (2023-09-06 16:23:41)
- dkg args https://github.com/fedimint/fedimint/pull/3126
- timeout https://github.com/fedimint/fedimint/pull/3093

### Devimint & Testing & CI

- tagged docker containers https://github.com/fedimint/fedimint/pull/3044
- backport bot https://github.com/fedimint/fedimint/pull/3065
- 3061: [devimint docker container](https://github.com/fedimint/fedimint/issues/3061) - (2023-09-11 14:01:21)
- 3121: [Investigate running some tests on ios simulator / android emulator](https://github.com/fedimint/fedimint/issues/3121) - (2023-09-07 02:09:09)
- 3102: [Code Coverage tests failures/hangs/slow?](https://github.com/fedimint/fedimint/issues/3102) - (2023-09-06 08:21:54)
- 3130: [chore: prevent gh workflows with secrets on forks](https://github.com/fedimint/fedimint/pull/3130) - (2023-09-11 12:52:38)
- 3073: [feat(nix): build and publish `fedimint-devtools` container](https://github.com/fedimint/fedimint/pull/3073) - (2023-09-11 11:33:06)
- rebuilds https://github.com/fedimint/fedimint/pull/3062
- dump one server https://github.com/fedimint/fedimint/pull/3084

### Rust

- 1031: [Look into using `anyhow` more intelligently and attaching context](https://github.com/fedimint/fedimint/issues/1031) - (2023-09-09 22:10:08)
- 1298: [Use `SafeUrl` all over the code](https://github.com/fedimint/fedimint/issues/1298) - (2023-09-09 20:58:45)
- 3133: [feat: Use `SafeUrl` to avoid exposing passwords in logs & UI](https://github.com/fedimint/fedimint/pull/3133) - (2023-09-11 11:44:31)

### Gateway / Lightning

- 3131: [Integrate Gateway with LSP Spec](https://github.com/fedimint/fedimint/issues/3131) - (2023-09-09 22:04:56)
- 3107: [Intermittent `switch-gateway` failures](https://github.com/fedimint/fedimint/issues/3107) - (2023-09-09 17:45:10)
- 3132: [chore: Update LDK deps](https://github.com/fedimint/fedimint/pull/3132) - (2023-09-11 13:57:11)
- 3135: [fix: set gateway state to running prior to register clients timer](https://github.com/fedimint/fedimint/pull/3135) - (2023-09-10 02:25:58)
- 2960: [cln: update to v23.08 to allow self payments](https://github.com/fedimint/fedimint/pull/2960) - (2023-09-08 10:42:22)
- compaction https://github.com/fedimint/fedimint/pull/3070
- decouple webserver https://github.com/fedimint/fedimint/pull/3048

### Consensus

- 3134: [refactor: use endpoints for outpoint outcomes instead of transactions](https://github.com/fedimint/fedimint/pull/3134) - (2023-09-11 14:26:08)
- u32::max https://github.com/fedimint/fedimint/pull/3053
- redundant block height proposal https://github.com/fedimint/fedimint/issues/3063

### Modules

- 3120: [Consolidate API endpoints between a module's client and server](https://github.com/fedimint/fedimint/issues/3120) - (2023-09-07 13:28:32)
- 3119: [Expose helpful info about available modules from CLI](https://github.com/fedimint/fedimint/issues/3119) - (2023-09-07 13:17:06)
- module commands https://github.com/fedimint/fedimint/pull/3118

