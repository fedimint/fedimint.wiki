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
- put my original pr in here
- 3079: [Expose JSON encoded client config](https://github.com/fedimint/fedimint/pull/3079) - (2023-09-08 19:20:20)
- 3080: [Remove `modules_json` from `ServerConfigConsensus`](https://github.com/fedimint/fedimint/issues/3080) - (2023-09-11 13:18:03)
- 3099: [`modules_json` returns wrong config type](https://github.com/fedimint/fedimint/issues/3099) - (2023-09-05 08:12:49)
- 2791: [Dynamic meta fields](https://github.com/fedimint/fedimint/issues/2791) - (2023-09-07 13:26:44)
- 3124: [Guardian "meta" for arbitrary key / value data per guardian](https://github.com/fedimint/fedimint/issues/3124) - (2023-09-08 10:32:10)
- 3104: [On the api_endpoint failure jsonrpc server does not send any response](https://github.com/fedimint/fedimint/issues/3104) - (2023-09-06 16:23:41)
- dkg args https://github.com/fedimint/fedimint/pull/3126
- timeout https://github.com/fedimint/fedimint/pull/3093

### Devimint & Testing & CI

- 3061: [devimint docker container](https://github.com/fedimint/fedimint/issues/3061) - (2023-09-11 14:01:21)
- 3121: [Investigate running some tests on ios simulator / android emulator](https://github.com/fedimint/fedimint/issues/3121) - (2023-09-07 02:09:09)
- 3102: [Code Coverage tests failures/hangs/slow?](https://github.com/fedimint/fedimint/issues/3102) - (2023-09-06 08:21:54)
- 3130: [chore: prevent gh workflows with secrets on forks](https://github.com/fedimint/fedimint/pull/3130) - (2023-09-11 12:52:38)
- 3073: [feat(nix): build and publish `fedimint-devtools` container](https://github.com/fedimint/fedimint/pull/3073) - (2023-09-11 11:33:06)
- rebuilds https://github.com/fedimint/fedimint/pull/3062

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
### Consensus

- 3134: [refactor: use endpoints for outpoint outcomes instead of transactions](https://github.com/fedimint/fedimint/pull/3134) - (2023-09-11 14:26:08)
- u32::max https://github.com/fedimint/fedimint/pull/3053

### Modules

- 3120: [Consolidate API endpoints between a module's client and server](https://github.com/fedimint/fedimint/issues/3120) - (2023-09-07 13:28:32)
- 3119: [Expose helpful info about available modules from CLI](https://github.com/fedimint/fedimint/issues/3119) - (2023-09-07 13:17:06)
- module commands https://github.com/fedimint/fedimint/pull/3118

# Closed Pull Requests

- 3114: [Prevent `extra-docker-images` GH workflow on forks](https://github.com/fedimint/fedimint/pull/3114) - (2023-09-08 04:01:25)
- 3118: [fix(client): reintroduce module commands](https://github.com/fedimint/fedimint/pull/3118) - (2023-09-07 22:01:13)
- 3070: [Add LightningAuditItemKeys and db compaction](https://github.com/fedimint/fedimint/pull/3070) - (2023-09-07 21:39:03)
- 3122: [chore: disable incremental builds in ci build profile](https://github.com/fedimint/fedimint/pull/3122) - (2023-09-07 15:41:52)
- 3053: [chore: set consensus version on master to `u32::MAX`](https://github.com/fedimint/fedimint/pull/3053) - (2023-09-07 15:41:52)
- 3054: [chore: set consensus version to 1](https://github.com/fedimint/fedimint/pull/3054) - (2023-09-07 13:27:09)
- 3116: [fix: don't execute state transitions for outdated states](https://github.com/fedimint/fedimint/pull/3116) - (2023-09-06 16:47:13)
- 3112: [[Backport releases/v0.1] fix: db commit failures on `/config` endpoint](https://github.com/fedimint/fedimint/pull/3112) - (2023-09-06 16:25:48)
- 3106: [fix: missing commit_tx call ](https://github.com/fedimint/fedimint/pull/3106) - (2023-09-06 15:58:21)
- 3111: [ fix: warning about uncommited writes ](https://github.com/fedimint/fedimint/pull/3111) - (2023-09-06 15:45:12)
- 3096: [chore(deps): bump cachix/install-nix-action from 22 to 23](https://github.com/fedimint/fedimint/pull/3096) - (2023-09-06 12:13:45)
- 3110: [chore: use explicit targets for client requests](https://github.com/fedimint/fedimint/pull/3110) - (2023-09-06 10:46:22)
- 3109: [fix: `Vec<u8>` serde serialization for Raw dyn values](https://github.com/fedimint/fedimint/pull/3109) - (2023-09-06 10:25:15)
- 3115: [Abort database transaction in `submit_transaction`](https://github.com/fedimint/fedimint/pull/3115) - (2023-09-06 09:59:37)
- 3105: [fix: db commit failures on `/config` endpoint](https://github.com/fedimint/fedimint/pull/3105) - (2023-09-06 08:48:49)
- 3101: [feat: Switch to vanilla cln-plugin instead of custom fork](https://github.com/fedimint/fedimint/pull/3101) - (2023-09-05 17:59:42)
- 3093: [chore: put a timeout on an api request for config](https://github.com/fedimint/fedimint/pull/3093) - (2023-09-05 17:27:05)
- 3103: [[Backport releases/v0.1] feature(gateway): add ClientConfig to FederationInfo for /info api endpoint](https://github.com/fedimint/fedimint/pull/3103) - (2023-09-05 17:24:21)
- 3082: [fix: boot when a client fails to initialize](https://github.com/fedimint/fedimint/pull/3082) - (2023-09-05 14:49:09)
- 3098: [small mispelling fix](https://github.com/fedimint/fedimint/pull/3098) - (2023-09-05 12:49:51)
- 3092: [chore: improvements after debugging API request crash](https://github.com/fedimint/fedimint/pull/3092) - (2023-09-05 12:49:51)
- 3081: [feat(cli): Add command for outputting config](https://github.com/fedimint/fedimint/pull/3081) - (2023-09-05 11:10:34)
- 3091: [ chore(devimint): speed up fed initialization ](https://github.com/fedimint/fedimint/pull/3091) - (2023-09-05 10:44:15)
- 3094: [feature(gateway): add ClientConfig to FederationInfo for /info api endpoint](https://github.com/fedimint/fedimint/pull/3094) - (2023-09-05 10:39:07)
- 3097: [chore(deps): bump actions/checkout from 3 to 4](https://github.com/fedimint/fedimint/pull/3097) - (2023-09-05 10:35:56)
- 3062: [chore: guard against mistakes causing rebuilds in CI tests](https://github.com/fedimint/fedimint/pull/3062) - (2023-09-05 03:41:12)
- 3083: [feat(module/wallet): add `block_count_local` api](https://github.com/fedimint/fedimint/pull/3083) - (2023-09-04 23:13:17)
- 3088: [[Backport releases/v0.1] Start externals with `devimint run-ui`](https://github.com/fedimint/fedimint/pull/3088) - (2023-09-04 12:58:37)
