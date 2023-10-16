- can't restart setup https://github.com/fedimint/ui/issues/224#issuecomment-1763478082

client

- module-specific configs https://github.com/fedimint/fedimint/pull/3394

release

- UI release https://github.com/fedimint/ui/releases/tag/v0.1.1
- API breakages https://github.com/fedimint/fedimint/issues/3356
- 0.2 https://github.com/fedimint/fedimint/issues/3344
- ln backports https://github.com/fedimint/fedimint/issues/3397
- 3400: [Release v0.1.3](https://github.com/fedimint/fedimint/issues/3400) - (2023-10-14 08:01:57)
- devimint backports https://github.com/fedimint/fedimint/issues/3387

testing / dev env

- https://github.com/fedimint/fedimint/pull/3364

ui

- dockerhub descriptions https://github.com/fedimint/ui/pull/231
- nixify https://github.com/fedimint/ui/issues/227

Ecash
​
- 3402: [Encode notes as indexes of denomination.](https://github.com/fedimint/fedimint/issues/3402) - (2023-10-16 11:47:51)
- 3305: [Make notes per denomination targeted by client configurable](https://github.com/fedimint/fedimint/issues/3305) - (2023-10-15 22:25:27)
- encoding https://github.com/fedimint/fedimint/issues/3342
- denominations https://github.com/fedimint/fedimint/pull/3401
- remove nonce from spenable note https://github.com/fedimint/fedimint/pull/3347
- FederationIdPrefix https://github.com/fedimint/fedimint/pull/3346

Consensus

- removing hbbft remnants https://github.com/fedimint/fedimint/pull/3363
- remove verification cache https://github.com/fedimint/fedimint/pull/3362
- updated ui https://github.com/fedimint/ui/pull/222
- panic https://github.com/fedimint/fedimint/issues/3345
- encoding correctly https://github.com/fedimint/fedimint/pull/3350
- panic https://github.com/fedimint/fedimint/issues/3399
- prevent write conlicts https://github.com/fedimint/fedimint/pull/3393
- parallelization https://github.com/fedimint/fedimint/issues/1110#issuecomment-1761071092
- refactor https://github.com/fedimint/fedimint/pull/3403
- fee rate https://github.com/fedimint/fedimint/pull/3351
- simplify network layer https://github.com/fedimint/fedimint/pull/3390
- db migrations https://github.com/fedimint/fedimint/pull/3361

Other

- 3398: [Investigate rust native DB alternatives](https://github.com/fedimint/fedimint/issues/3398) - (2023-10-14 08:05:00)
- type erasure https://github.com/fedimint/fedimint/issues/3355
- typed errors https://github.com/fedimint/fedimint/issues/3354
- https://github.com/fedimint/fedimint/issues/3309#issuecomment-1760082372
- snake case https://github.com/fedimint/fedimint/pull/3360
- cleanups https://github.com/fedimint/fedimint/pull/3296
- to_json https://github.com/fedimint/fedimint/pull/3386
- snake case https://github.com/fedimint/fedimint/pull/3371

lightning

- primary key for gateways https://github.com/fedimint/fedimint/pull/3389
- swaps https://github.com/fedimint/fedimint/pull/3297
- re-attempt https://github.com/fedimint/fedimint/pull/3322
- relative ttl https://github.com/fedimint/fedimint/issues/2573
- other ttl https://github.com/fedimint/fedimint/pull/3289
- remove polling https://github.com/fedimint/fedimint/pull/3328
- register after startup https://github.com/fedimint/fedimint/pull/3352
- 


Networking

- remove reliable network layer https://github.com/fedimint/fedimint/issues/3343


- 2746: [2nd fedimint user to pay lightning invoice via a gateway receives "successful payment" response](https://github.com/fedimint/fedimint/issues/2746) - (2023-10-13 14:23:18)
- 1110: [Parallelize everything](https://github.com/fedimint/fedimint/issues/1110) - (2023-10-13 07:58:39)
- 3178: [`fedimint-cli dev invite-code` broken in mprocs](https://github.com/fedimint/fedimint/issues/3178) - (2023-10-12 22:59:49)
- 2754: [Devimint improvements](https://github.com/fedimint/fedimint/issues/2754) - (2023-10-12 19:31:44)
- 3355: [Prevent type erasure in fedimint API calls](https://github.com/fedimint/fedimint/issues/3355) - (2023-10-12 19:26:17)
- 2955: [Gateway will use the default rpc client](https://github.com/fedimint/fedimint/issues/2955) - (2023-10-12 18:08:59)
- 3309: [test flake: federation_should_abort_if_balance_sheet_is_negative](https://github.com/fedimint/fedimint/issues/3309) - (2023-10-12 17:43:43)
- 3332: [JSON-serialization of fedimint-client states in snake_case](https://github.com/fedimint/fedimint/issues/3332) - (2023-10-12 15:10:46)
- 3316: [Devimint should set a `FM_INVITE_CODE` env var](https://github.com/fedimint/fedimint/issues/3316) - (2023-10-12 06:06:32)
- 3354: [Better typed errors in fedimint-client.](https://github.com/fedimint/fedimint/issues/3354) - (2023-10-11 17:33:25)
- 3300: [On start print consensus versions](https://github.com/fedimint/fedimint/issues/3300) - (2023-10-11 16:42:55)
- 3331: [Split `IBitcoindRpc` into separate server-side and client-side traits](https://github.com/fedimint/fedimint/issues/3331) - (2023-10-10 18:07:45)
- 3343: [Remove the reliable network layer. Neither Buffering nor maintaining the order of messages is necessary anymore.](https://github.com/fedimint/fedimint/issues/3343) - (2023-10-10 15:53:45)
- 3320: [`list_gateways` hangs if there are no registered gateways](https://github.com/fedimint/fedimint/issues/3320) - (2023-10-10 15:10:48)
- 2633: [Multi-federation lightning gateways design](https://github.com/fedimint/fedimint/issues/2633) - (2023-10-09 18:07:05)
- 2791: [Dynamic meta fields](https://github.com/fedimint/fedimint/issues/2791) - (2023-10-09 14:54:46)
​
# Open Pull Requests
​
- 3403: [refactor: refactor ConsensusServer](https://github.com/fedimint/fedimint/pull/3403) - (2023-10-16 12:40:30)
- 3296: [chore: cleanup imports and exports in fedimint-core and fedimint-server](https://github.com/fedimint/fedimint/pull/3296) - (2023-10-15 14:49:21)
- 3389: [Gateway registrations are stored on servers by `gateway_id`](https://github.com/fedimint/fedimint/pull/3389) - (2023-10-15 01:13:21)
- 3297: [feat: gateway swap between federations](https://github.com/fedimint/fedimint/pull/3297) - (2023-10-14 00:31:24)
- 3386: [feat: `IClientConfig::to_json`](https://github.com/fedimint/fedimint/pull/3386) - (2023-10-13 18:15:53)
- 3322: [feat: Support re-attempt LN invoice payment](https://github.com/fedimint/fedimint/pull/3322) - (2023-10-13 12:29:32)
​
# Closed Issues
​
- 3383: [Simplify E-Cash Mint Server Module Consensus Settings](https://github.com/fedimint/fedimint/issues/3383) - (2023-10-15 17:44:50)
- 3399: [Please ignore](https://github.com/fedimint/fedimint/issues/3399) - (2023-10-14 04:47:37)
- 3391: [AlephBFT panic: RocksDB commit "ResourceBusy"](https://github.com/fedimint/fedimint/issues/3391) - (2023-10-13 18:44:40)
- 3342: [Optimize the encoded sizes of notes (multi-notes).](https://github.com/fedimint/fedimint/issues/3342) - (2023-10-13 13:47:30)
- 3344: [Release 0.1.2](https://github.com/fedimint/fedimint/issues/3344) - (2023-10-13 11:04:33)
- 3356: [Backport some rust-API-breaking commits to v0.1](https://github.com/fedimint/fedimint/issues/3356) - (2023-10-13 11:04:02)
- 2056: [Investigate speed improvements of switching to AlephBFT](https://github.com/fedimint/fedimint/issues/2056) - (2023-10-12 19:36:35)
- 3384: [Backport](https://github.com/fedimint/fedimint/issues/3384) - (2023-10-12 17:16:24)
- 3382: [Backport](https://github.com/fedimint/fedimint/issues/3382) - (2023-10-12 17:07:46)
- 3381: [Backport](https://github.com/fedimint/fedimint/issues/3381) - (2023-10-12 17:07:19)
- 3380: [Backport](https://github.com/fedimint/fedimint/issues/3380) - (2023-10-12 17:07:03)
- 3379: [Backport](https://github.com/fedimint/fedimint/issues/3379) - (2023-10-12 17:06:45)
- 3378: [Backport](https://github.com/fedimint/fedimint/issues/3378) - (2023-10-12 17:06:26)
- 3377: [Backport](https://github.com/fedimint/fedimint/issues/3377) - (2023-10-12 17:06:10)
- 3349: [Wasm flakes in the CI](https://github.com/fedimint/fedimint/issues/3349) - (2023-10-12 17:03:14)
- 3376: [Backport](https://github.com/fedimint/fedimint/issues/3376) - (2023-10-12 16:54:53)
- 3374: [Backport](https://github.com/fedimint/fedimint/issues/3374) - (2023-10-12 16:54:48)
- 2573: [Make lightning gateway registration TTL relative](https://github.com/fedimint/fedimint/issues/2573) - (2023-10-12 16:38:02)
- 3370: [Backport](https://github.com/fedimint/fedimint/issues/3370) - (2023-10-12 16:28:04)
- 3366: [Backport](https://github.com/fedimint/fedimint/issues/3366) - (2023-10-12 15:35:24)
- 3337: [Wallet module continuously proposes fee level](https://github.com/fedimint/fedimint/issues/3337) - (2023-10-11 17:04:56)
- 3338: [Gateway does not register directly after restart](https://github.com/fedimint/fedimint/issues/3338) - (2023-10-11 15:23:25)
- 3294: [Remove polling from lightning client](https://github.com/fedimint/fedimint/issues/3294) - (2023-10-11 13:47:30)
- 3345: [AlephBFT panic](https://github.com/fedimint/fedimint/issues/3345) - (2023-10-11 13:33:54)
- 2638: [Switch from HBBFT to atomic broadcast abstraction based on Aleph BFT](https://github.com/fedimint/fedimint/issues/2638) - (2023-10-10 15:54:42)
- 3307: [Make `devimint` usable as an external tool](https://github.com/fedimint/fedimint/issues/3307) - (2023-10-09 15:06:10)
​
# Closed Pull Requests
​
- 3371: [Add snake_case attribute to fedimint-In-client for JSON serilaization [Fixes @3332]](https://github.com/fedimint/fedimint/pull/3371) - (2023-10-16 12:13:33)
- 3390: [cleanup: simplify network layer, pass ReconnectPeerConnections directly to broadcast without a additional relay task](https://github.com/fedimint/fedimint/pull/3390) - (2023-10-16 11:54:54)
- 3401: [Server mint consensus config stores denomination base instead of all denominations](https://github.com/fedimint/fedimint/pull/3401) - (2023-10-16 11:47:10)
- 3396: [fix: ui tags don't have a v\* prefix](https://github.com/fedimint/fedimint/pull/3396) - (2023-10-15 19:07:19)
- 3395: [Backport json client module config](https://github.com/fedimint/fedimint/pull/3395) - (2023-10-13 20:45:44)
- 3394: [Client config json with module-specific configs](https://github.com/fedimint/fedimint/pull/3394) - (2023-10-13 20:45:05)
- 3392: [fix: update conditional and title in open-issue action](https://github.com/fedimint/fedimint/pull/3392) - (2023-10-13 17:46:52)
- 3393: [fix: prevent write conflicts with running aleph instance](https://github.com/fedimint/fedimint/pull/3393) - (2023-10-13 16:47:37)
- 3247: [Devimint use random ports](https://github.com/fedimint/fedimint/pull/3247) - (2023-10-13 15:41:56)
- 3368: [chore: remove `our_peer_id` from wallet config](https://github.com/fedimint/fedimint/pull/3368) - (2023-10-13 12:11:30)
- 3373: [Backport epoch spamming fix](https://github.com/fedimint/fedimint/pull/3373) - (2023-10-12 21:13:32)
- 3359: [fix: wallet module spaming epochs (don't land yet)](https://github.com/fedimint/fedimint/pull/3359) - (2023-10-12 20:50:11)
- 3385: [[Backport releases/v0.1] feat: make guardian identity available in `ServerModuleInit::init`](https://github.com/fedimint/fedimint/pull/3385) - (2023-10-12 19:31:08)
- 3367: [feat: make guardian identity available in `ServerModuleInit::init`](https://github.com/fedimint/fedimint/pull/3367) - (2023-10-12 17:45:05)
- 3375: [chore: add debug logs for issue bot](https://github.com/fedimint/fedimint/pull/3375) - (2023-10-12 17:15:16)
- 3361: [fix: test db migration for AcceptedItems](https://github.com/fedimint/fedimint/pull/3361) - (2023-10-12 17:11:29)
- 3364: [fix: wasm tests race with faucet startup](https://github.com/fedimint/fedimint/pull/3364) - (2023-10-12 17:03:13)
- 3363: [cleanup: remove hbbft remnants](https://github.com/fedimint/fedimint/pull/3363) - (2023-10-12 16:59:09)
- 3362: [cleanup: remove verification cache as it is not use anymore](https://github.com/fedimint/fedimint/pull/3362) - (2023-10-12 16:56:41)
- 3289: [feat: LightningGateway TTL](https://github.com/fedimint/fedimint/pull/3289) - (2023-10-12 16:38:02)
- 3372: [WIP: Backport epoch spamming fix](https://github.com/fedimint/fedimint/pull/3372) - (2023-10-12 16:31:15)
- 3360: [feat: Add snake-casing for all the serde serialized structs [Fixes #3332]](https://github.com/fedimint/fedimint/pull/3360) - (2023-10-12 15:54:12)
- 3369: [fix: check conditional at open-issue job level](https://github.com/fedimint/fedimint/pull/3369) - (2023-10-12 15:52:12)
- 3365: [Fix: Add permissions for open-issue bot](https://github.com/fedimint/fedimint/pull/3365) - (2023-10-12 15:22:19)
- 3358: [refactor: Future proof arguments to ClientModuleInit::init](https://github.com/fedimint/fedimint/pull/3358) - (2023-10-12 13:23:18)
- 3357: [refactor!: Future proof arguments to ServerModuleInit::init](https://github.com/fedimint/fedimint/pull/3357) - (2023-10-12 13:03:53)
- 3350: [fix: calculate the maximum length of the encoding correctly](https://github.com/fedimint/fedimint/pull/3350) - (2023-10-12 07:02:26)
- 3351: [fix: only propose new fee rate when our vote changes](https://github.com/fedimint/fedimint/pull/3351) - (2023-10-11 20:02:32)
- 3352: [fix: gateway registers with federations right after startup](https://github.com/fedimint/fedimint/pull/3352) - (2023-10-11 18:45:34)
- 3353: [chore: update docker setup script ui docker tags](https://github.com/fedimint/fedimint/pull/3353) - (2023-10-11 17:10:58)
- 3348: [fix: gateway registers with federations right after startup](https://github.com/fedimint/fedimint/pull/3348) - (2023-10-11 15:23:45)
- 3347: [chore: `nonce` is redundant in `snote`](https://github.com/fedimint/fedimint/pull/3347) - (2023-10-11 14:04:50)
- 3346: [feat: `FederationIdPrefix` in `OOBNotes` to save on the encoding size](https://github.com/fedimint/fedimint/pull/3346) - (2023-10-11 13:47:30)
- 3328: [fix: Remove polling from Lightning Client](https://github.com/fedimint/fedimint/pull/3328) - (2023-10-11 13:47:29)
- 3339: [feat: return gateway fee to client when paying lightning invoice](https://github.com/fedimint/fedimint/pull/3339) - (2023-10-10 19:03:19)
- 3313: [feat: switch to Aleph BFT (rebase)](https://github.com/fedimint/fedimint/pull/3313) - (2023-10-10 16:59:42)
- 3340: [chore: change prepare_db_migration_snapshots justfile command](https://github.com/fedimint/fedimint/pull/3340) - (2023-10-09 16:04:01)


