# Week summary: 2 November, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-10-25T22:00:23Z <= activity time < 2026-11-02T14:00:23Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-11-02T14:10:09Z
- **Current status checked (UTC):** 2026-11-02T14:03:46Z–2026-11-02T14:07:27Z (per-item reads; not a simultaneous snapshot).

## Coverage

This is a bounded recent-activity report, not an exhaustive activity ledger. Two all-state searches used `updated:>=2026-10-25T22:00:23Z sort:updated-desc`, with **no upper updated cutoff**, capped at 150 issues and 150 PRs. Discovery returned **24 issues and 81 PRs**; neither cap was hit. We inspected **8 issues and 23 PRs**, all with observed in-window activity, and left **16 issues and 58 PRs uninspected** within the editorial/time budget. We make no claim about activity on uninspected items.

We consulted current item details and complete paginated timelines for the 31 selected items, including timestamped discussion and submitted-review events. PR credits cover the observed review history, not just this window. **Approved by** means **recorded approvals**, excluding dismissed reviews; it does not establish current-head approval or merge readiness. These claims required no separate commit, check-run, inline-review-comment or review-list collections. Related links provide context, not an independently surveyed historical inventory.

There were **no failed collection requests, no retries, no quota stop, and no candidate-cap stop**. We stopped collection after the selected sample; the estimated charge was 72 API requests, leaving 928 of the 1,000-request budget, including the 100-request status reserve. The last retained core quota was 4,938, above the 1,000-request reserve. Search quotas are separate; discovery does not expose REST core headers.

Limitations include search-index delays, deleted or inaccessible events, unavailable edit/push history, and reference-only events on older items absent from recent-updated discovery. We did not treat commit author dates as push times or survey every repository event or linked discussion. Status below reflects the recorded check interval, which is later than the activity window.

## Overview

- **Main progress:** wallet recovery-finalization fixes and v0.11/v0.12 backports merged; slice-based mint recovery now extends its gap window correctly. Guardian P2P stalled-send recovery, session-boundary shutdown, stored-metadata preservation, event-log persistence, and gateway fee-setting validation also landed.
- **Dependency and release work:** LDK 0.7.1 and the v0.13 modern TLS floor backport merged. Source remediation and release/deployment evidence are distinct; the broader TLS tracker remains open.
- **Main blockers / next actions:** finish the open mint recovery backports; decide whether to integrate the legacy Iroh fork and the release-debuginfo alternative; continue release v0.13 housekeeping and the outstanding recovery/TLS/connectivity investigations described below. We label suggested actions rather than assign them to an owner without supporting evidence.

## Pull requests

### done

#### [#9015 — fix(mint): validate decoded fee consensus](https://github.com/fedimint/fedimint/pull/9015)

**Author:** @dpc

**Reviewers:** @elsirion, @fedimint-tau, @m1sterc001guy

**Approved by (recorded approvals):** @m1sterc001guy

**What was done this week:** Merged validation of decoded mint fee schedules in both mint generations, rejecting values outside the constructors' supported domain.

**Current status:** Merged 2026-10-26.

**Next:** None — merged. This narrows accepted configuration decoding; unchanged encodings do not imply compatibility for unsupported custom schedules.

#### [#9172 — fix(bitcoind): load existing wallet during startup](https://github.com/fedimint/fedimint/pull/9172)

**Author:** @dpc

**Reviewers:** @fedimint-tau

**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Merged startup handling that reuses a loaded Bitcoin Core wallet, loads an existing unloaded wallet, or creates an absent wallet; lifecycle errors now propagate.

**Current status:** Merged 2026-10-27.

**Next:** None — merged.

#### [#9387 — chore: update fedimint-ldk-node to 0.7.1](https://github.com/fedimint/fedimint/pull/9387)

**Author:** @m1sterc001guy

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc

**What was done this week:** Merged fedimint-ldk-node 0.7.1, including the wallet-birthday fix, SQLite patch and higher LDK CLTV. [A release backport was delivered in #9413](https://github.com/fedimint/fedimint/pull/9387#issuecomment-6454661557) after automatic cherry-picking failed.

**Current status:** Merged 2026-10-27. [Earlier review raised configured-gateway upgrade and event-durability follow-ups](https://github.com/fedimint/fedimint/pull/9387#pullrequestreview-5601620786), tracked in #9388. This bounded report did not check their current resolution.

**Next:** Suggested — confirm the disposition of the upstream follow-ups.

#### [#9404 — fix(wallet-client): resume after committed recovery finalization](https://github.com/fedimint/fedimint/pull/9404)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Merged crash-safe wallet recovery finalization: commit recovered entries, cursor and completion marker atomically, and recognize already-finalized legacy recovery before restarting it. [Review clarified why both cursor and marker checks remain](https://github.com/fedimint/fedimint/pull/9404#issuecomment-6421136780).

**Current status:** Merged 2026-10-26.

**Next:** None — merged; release follow-ups are covered by #9427 and #9428 below.

#### [#9405 — feat(server): shut down after the current session](https://github.com/fedimint/fedimint/pull/9405)

**Author:** @maan2003

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc

**What was done this week:** Added authenticated shutdown after the current consensus session and dedicated exit code 3. [Review narrowed the exit-code contract](https://github.com/fedimint/fedimint/pull/9405#pullrequestreview-5656662939) to a completed session boundary, not clean shutdown of every background task.

**Current status:** Merged 2026-10-26.

**Next:** None — merged.

#### [#9406 — perf(walletv2): reuse the public tweak point across guardian keys](https://github.com/fedimint/fedimint/pull/9406)

**Author:** @fedimint-tau

**Reviewers:** @fedimint-bot

**Approved by (recorded approvals):** @fedimint-bot

**What was done this week:** Merged reuse of the public tweak point across walletv2 guardian keys, removing repeated scalar multiplication from address search. The PR reports about 2.11× throughput in its fixed-work probe, not guaranteed timeout elimination.

**Current status:** Merged 2026-10-29.

**Next:** Suggested — continue the separate #9063 address-allocation/timeout investigation; this optimization does not bound the probabilistic search tail.

#### [#9410 — fix(server): redial when a p2p send stalls](https://github.com/fedimint/fedimint/pull/9410)

**Author:** @maan2003

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** Merged a one-minute bound on guardian P2P sends so a stalled connection can fail and redial instead of blocking indefinitely. [Review emphasized](https://github.com/fedimint/fedimint/pull/9410#pullrequestreview-5671410586) that the implementation does not retry the timed-out message or promise reliable delivery.

**Current status:** Merged 2026-10-27.

**Next:** None — merged.

#### [#9417 — fix(meta-client): keep stored meta when the meta module is unreachable](https://github.com/fedimint/fedimint/pull/9417)

**Author:** @maan2003

**Reviewers:** @fedimint-bot, @fedimint-tau

**Approved by (recorded approvals):** @fedimint-bot, @fedimint-tau

**What was done this week:** Merged preservation of stored module metadata when fetching consensus metadata fails, rather than replacing it with static fallback values. Discussion separated unrelated merge-queue failures from this fix.

**Current status:** Merged 2026-10-28.

**Next:** None — merged. The separate walletv2 timeout investigation remains outside this metadata change.

#### [#9427 — [Backport releases/v0.11] fix(wallet-client): resume after committed recovery finalization](https://github.com/fedimint/fedimint/pull/9427)

**Author:** @fedimint-tau

**What was done this week:** Merged the wallet recovery-finalization fix onto releases/v0.11, retaining legacy recovery recognition and adapting regression coverage to that release's API.

**Current status:** Merged 2026-10-29.

**Next:** None — merged.

#### [#9428 — [Backport releases/v0.12] fix(wallet-client): resume after committed recovery finalization](https://github.com/fedimint/fedimint/pull/9428)

**Author:** @fedimint-tau

**What was done this week:** Merged the wallet recovery-finalization fix onto releases/v0.12, preserving atomic finalization and the already-finalized recovery guard.

**Current status:** Merged 2026-10-29.

**Next:** None — merged.

#### [#9429 — [Backport releases/v0.13] preserve current release graph while enforcing modern WebPKI floors](https://github.com/fedimint/fedimint/pull/9429)

**Author:** @fedimint-tau

**Reviewers:** @elsirion

**Approved by (recorded approvals):** @elsirion

**What was done this week:** Merged the modern WebPKI/trust-root floor backport for releases/v0.13 while preserving the release's current dependency graph, including LDK 0.7.1. This is bounded modern-TLS remediation, not completion of older verifier work.

**Current status:** Merged 2026-10-29.

**Next:** Continue the release/deployment follow-up tracked in #9381; the backport itself is merged.

#### [#9434 — fix(eventlog): persist trimable events to the trimable log](https://github.com/fedimint/fedimint/pull/9434)

**Author:** @amartya1523

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** Restored persistence of trimable events to the trimable log instead of treating them as transient; [review covered a regression through the actual ordering task](https://github.com/fedimint/fedimint/pull/9434#pullrequestreview-5716542070).

**Current status:** Merged 2026-10-31.

**Next:** None — merged.

#### [#9437 — fix(gateway): reject set_fees for a federation the gateway is not connected to](https://github.com/fedimint/fedimint/pull/9437)

**Author:** @amartya1523

**Reviewers:** @fedimint-tau, @m1sterc001guy

**Approved by (recorded approvals):** @fedimint-tau, @m1sterc001guy

**What was done this week:** Merged rejection of set-fees requests for a federation the gateway is not connected to, replacing a misleading success response for unknown IDs.

**Current status:** Merged 2026-10-30.

**Next:** None — merged.

#### [#9442 — fix(mint-client): extend the slice recovery gap window from the newest used index](https://github.com/fedimint/fedimint/pull/9442)

**Author:** @amartya1523

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** Merged the slice-recovery gap-window correction: extend from the newest maximum used index, so successive observations do not leave recoverable notes outside the nonce pool. [Regression coverage uses indices 50, 149 and 200](https://github.com/fedimint/fedimint/pull/9442#pullrequestreview-5721575291).

**Current status:** Merged 2026-10-31.

**Next:** Complete the releases/v0.13 and releases/v0.12 backports, #9452 and #9459, which remain open.

#### [#9448 — chore(deps): bump the patch group with 6 updates](https://github.com/fedimint/fedimint/pull/9448)

**Author:** @dependabot[bot]

**Reviewers:** @fedimint-tau

**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Merged the dependency patch group after [substantive dependency review](https://github.com/fedimint/fedimint/pull/9448#issuecomment-6539845852), including Tokio/parser changes and removal of two emSign trust roots. The review records tonic 0.14.9 in the lockfile, rather than 0.14.8 in the description; this was more than version-only churn.

**Current status:** Merged 2026-10-31.

**Next:** None — merged.

#### [#9450 — chore(deps): update bitcoin-units with compatible denomination errors](https://github.com/fedimint/fedimint/pull/9450)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Merged bitcoin-units 0.6.0 with denomination errors derived from bitcoin's actual parsing type, fixing the incompatible direct-upgrade proposal while retaining invalid-denomination regression coverage.

**Current status:** Merged 2026-10-31.

**Next:** None — merged.

### updated

#### [#9362 — build: disable release debuginfo](https://github.com/fedimint/fedimint/pull/9362)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Recorded approval of the simpler release-debuginfo alternative; the PR entered and then left the merge queue on 1 November. The consulted timeline did not establish a queue-failure cause.

**Current status:** Open.

**Next:** Suggested — inspect the queue result and decide whether to requeue; approval alone does not establish merge readiness.

#### [#9407 — fix(iroh): use the published Fedimint transport fork](https://github.com/fedimint/fedimint/pull/9407)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Adopted the published legacy iroh-fedimint transport fork and resolved a requested rebase/lockfile conflict. [The discussion reports focused validation](https://github.com/fedimint/fedimint/pull/9407#issuecomment-6450049458), without a rerun of full runtime integration tests.

**Current status:** Open.

**Next:** Suggested — resolve the remaining integration/merge decision; the retained discussion does not specify a newer implementation request.

#### [#9415 — fix(core): update commit_tracker.has_writes on remove operations](https://github.com/fedimint/fedimint/pull/9415)

**Author:** @bhuvan-somisetty

**Reviewers:** @fedimint-tau

**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Proposed marking single-key removals as writes in CommitTracker, with an isolated regression test, and [received source-review approval](https://github.com/fedimint/fedimint/pull/9415#issuecomment-6461080028). This repairs diagnostics for dropped uncommitted transactions without changing transaction execution semantics.

**Current status:** Open.

**Next:** Suggested — maintainers decide integration; no further implementation blocker is identified in the retained discussion.

#### [#9452 — [Backport releases/v0.13] fix(mint-client): extend the slice recovery gap window from the newest used index](https://github.com/fedimint/fedimint/pull/9452)

**Author:** @fedimint-bot

**Reviewers:** @fedimint-tau

**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Created and reviewed the releases/v0.13 backport of the slice-recovery gap-window fix; [source review confirmed that the backport preserved the upstream calculation and regression](https://github.com/fedimint/fedimint/pull/9452#pullrequestreview-5722180656).

**Current status:** Open.

**Next:** Suggested — maintainers decide integration of the still-open release backport.

#### [#9459 — [Backport releases/v0.12] fix(mint-client): extend the slice recovery gap window from the newest used index](https://github.com/fedimint/fedimint/pull/9459)

**Author:** @amartya1523

**What was done this week:** Opened the manual releases/v0.12 slice-recovery backport after automatic cherry-picking failed; its description explains relocating the regression to that branch's existing inline tests and reports a focused test pass.

**Current status:** Open.

**Next:** Suggested — review and integrate the manual backport; its reported test pass was not independently rerun for this summary.

### abandoned

#### [#9353 — fix(nix): sanitize store references in container debug sections](https://github.com/fedimint/fedimint/pull/9353)

**Author:** @fedimint-tau

**What was done this week:** Closed the DWARF store-reference sanitizer proposal without merging it on 1 November. Earlier discussion had introduced #9362 as a simpler alternative; that alternative is still open, so completion elsewhere is not established.

**Current status:** Closed without merging.

**Next:** Suggested — continue the separate #9362 decision. The closure event supplies no explicit closure reason.

### unimportant

#### [#9393 — chore: enforce fixed modern WebPKI and trust-root versions](https://github.com/fedimint/fedimint/pull/9393)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** We observed only routine backport labels and [automated cherry-pick-failure comments](https://github.com/fedimint/fedimint/pull/9393#issuecomment-6468281962) in-window; the modern TLS change itself merged on 22 October, before this window.

**Current status:** Merged 2026-10-22.

**Next:** Suggested — reconcile remaining release backports. The releases/v0.13 replacement #9429 is merged; the broader TLS tracker #9381 remains open.

## Issues

### done

#### [#8908 — wallet: interrupted recover_from_slices permanently bricks recovery (insert_new_entry panics on re-run)](https://github.com/fedimint/fedimint/issues/8908)

- **What was done this week:** [The issue was closed as fixed by #9404](https://github.com/fedimint/fedimint/issues/8908#issuecomment-6471563795), including rescue of wallets already stuck after an interrupted slices recovery. [The release follow-up](https://github.com/fedimint/fedimint/issues/8908#issuecomment-6489500503) reported v0.13 already covered by #9422 and delivered backport PRs #9427 (v0.11) and #9428 (v0.12), with focused recovery tests and independent review.
- **Current status:** Closed as resolved in source. Both backports subsequently merged on October 29 (#9427 at 06:19:49 UTC and #9428 at 06:19:53 UTC), completing the requested release-branch coverage alongside v0.13. The follow-up disclosed incomplete aggregate checks rather than claiming a fully green result; actual deployment is not established.
- **Next:** Ship the release-branch fixes to affected users; the retained evidence does not establish deployment.

### updated

#### [#9099 — Mint input refund recovery can terminate without restoring recoverable notes](https://github.com/fedimint/fedimint/issues/9099)

- **What was done this week:** [A recovery-design follow-up](https://github.com/fedimint/fedimint/issues/9099#issuecomment-6550870713) connected SDK defensive failure reporting to unresolved core guarantees. It described mint-v1 per-note errors and unobserved refund settlement, plus mint-v2 panic/aggregate-refund failure paths, and highlighted persisted-state compatibility and retry concerns with the earlier v2 approach.
- **Current status:** Open; no completed core recovery fix is established by this discussion.
- **Next:** Decide whether to land a focused mint-v1 fix first or redesign v1/v2 recovery together, as explicitly requested in the follow-up.

#### [#9120 — gatewayd v0.12.0: sustained heap growth in iroh DISCO ping state — ~200 MiB/h, OOMKilled daily](https://github.com/fedimint/fedimint/issues/9120)

- **What was done this week:** [New production observations](https://github.com/fedimint/fedimint/issues/9120#issuecomment-6449225316) reported continuing v0.12-line OOM kills and 180–250 MiB/hour growth without a reconnect-rate change. The reporter said a second process stayed flat after a custom iroh-0.35 build disabled hole punching, and proposed adding that opt-in capability to the `iroh-fedimint` fork used by #9407.
- **Current status:** Open. The reported workaround is not an established upstream fix; gateways still need the legacy stack when connecting to guardians without an Iroh 1.0 identity.
- **Next:** Decide whether to add the proposed `no_holepunch` feature to the fork and enable it at least for `gatewayd`.

#### [#9319 — Release v0.13](https://github.com/fedimint/fedimint/issues/9319)

- **What was done this week:** Release preparation advanced through [the 16-fix backport batch #9422](https://github.com/fedimint/fedimint/pull/9422) to v0.13.0. The release checklist records signed final tagging, a green release build with 24 assets, and publication of 79 crates. The October 30 follow-up PRs [#9438](https://github.com/fedimint/fedimint/pull/9438) and [#9439](https://github.com/fedimint/fedimint/pull/9439) explicitly state that v0.13.0 was released.
- **Current status:** The tracker remains open for outstanding release work. Its final-release checklist defers #9424 and #9417 to v0.13.1 rather than treating them as final-release blockers.
- **Next:** Sign binaries; complete the v0.13.1-alpha bump and CI-matrix updates; close superseded #9420 and finish release notes, as listed in the tracker.

#### [#9381 — Track eMudhra TLS dependency mitigations, including the legacy LDK gateway stack](https://github.com/fedimint/fedimint/issues/9381)

- **What was done this week:** [The October 28 follow-up](https://github.com/fedimint/fedimint/issues/9381#issuecomment-6458406508) reported that merged #9387 superseded the old node-0.6 backport/publication blocker, alongside the merged modern-stack fix #9393. It verified the affected standard HTTPS Esplora path now selected WebPKI 0.103.16 and roots 1.0.10, without the old reqwest/WebPKI branch, and connected the selected source to the retained direct/cross-signed distrust test.
- **Current status:** Implementation follow-up is complete in current source, but the issue explicitly remains open for release/deployment criteria. This was source/provenance verification, not a new build or live handshake, and does not establish safety of older deployed binaries. The follow-up also reported residual audit findings and made no green-audit claim; that is distinct from the subsequently merged #9389 dependency-removal PR.
- **Next:** Establish release of rebuilt binaries and deployment of the mitigation; do not equate the source fix with a green audit or deployment.

#### [#9414 — core(db): raw_remove_entry and raw_remove_entry_no_previous do not update commit_tracker.has_writes](https://github.com/fedimint/fedimint/issues/9414)

- **What was done this week:** A new report identified that single-entry removal paths fail to mark a database transaction as having writes, suppressing the diagnostic warning when deletion-only transactions are dropped without commit. It proposed consistent tracking and regression coverage; [fix PR #9415](https://github.com/fedimint/fedimint/pull/9415) was linked in the timeline.
- **Current status:** Open, with an approved but still-open fix PR #9415.
- **Next:** Complete review and integration of #9415's proposed write-tracking fix and regression coverage.

#### [#9461 — Client cannot route all traffic through Tor: iroh, HTTP gateways and pkarr bypass the `tor` feature](https://github.com/fedimint/fedimint/issues/9461)

- **What was done this week:** A new report described direct-network paths outside the existing guardian-WebSocket Tor support and proposed an opt-in connector proxy configuration. [The author shared a test patch and the separate iroh-0.35 port-mapper change](https://github.com/fedimint/fedimint/issues/9461#issuecomment-6549020487), reporting packet-capture tests and soaks while explicitly noting ambient `HTTPS_PROXY` dependence, untested iOS/WASM behavior, and the need for leak-regression coverage.
- **Current status:** Open design/upstreaming request, not a merged all-traffic Tor guarantee.
- **Next:** Answer the author's API/transport questions: two proxy addresses versus a SOCKS-to-CONNECT shim, handling legacy iroh port mapping, and whether discovery should be disabled or proxied; then shape the proposed PR.

### abandoned

#### [#9431 — deposit funded into a reorged block is stranded in AddressShown with the funding tx dropped](https://github.com/fedimint/fedimint/issues/9431)

- **What was done this week:** The new report was triaged after a maintainer asked which component owned `AddressShown`. [The reporter then closed it as filed against the wrong repository](https://github.com/fedimint/fedimint/issues/9431#issuecomment-6549186286), identifying a Berlin Wallet bug rather than a Fedimint bug.
- **Current status:** Closed without a Fedimint implementation fix. Although GitHub labels the closure `completed`, the discussion establishes out-of-repository disposition, not resolution of the wallet defect.
- **Next:** Unknown — the discussion does not identify a Berlin Wallet tracking issue or establish that the reported defect was fixed.

### unimportant

None.
