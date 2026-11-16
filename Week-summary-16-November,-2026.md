# Week summary: 16 November, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-11-08T22:00:23Z <= activity < 2026-11-16T14:00:23Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-11-16T14:14:00Z
- **Current status checked (UTC):** 2026-11-16T14:02:33Z–2026-11-16T14:07:34Z, using details collected during this run.

**Coverage:** Bounded, all-state issue and PR searches for `updated:>=2026-11-08T22:00:23Z`, sorted by most recently updated, without an upper updated cutoff. Discovery returned **21 issues and 128 PRs**, against caps of 150 each; neither cap was hit. All 149 candidates were inspected using complete paginated timelines and current details. **146 items had observed in-window activity: 125 PRs and 21 issues.** PR categories contain 45 done, 32 updated, 8 abandoned, and 40 unimportant; issue categories contain 4 done, 15 updated, 1 abandoned, and 1 unimportant. No timestamped in-window activity was observed in the consulted sources for PRs #9323, #9325, and #9337; a current updated timestamp alone was not treated as proof of an edit's timing or content. No candidates were left uninspected.

Timeline discussion, submitted reviews, and embedded cross-reference snapshots supplied the evidence used below. No additional discussion, inline-comment, commit, or check collections were needed for the scoped claims. Cross-referenced items outside discovery are context, not an expansion into historical inventory. No collection requests failed, no retry was used, and no budget stop occurred. Collection used 322 estimated API requests of the 1,000-request budget, including a conservative discovery allowance, and approximately six minutes of the 30-minute collection budget. The latest observed core quota was 4,610, above the 1,000-request reserve; discovery commands did not expose quota headers.

This is a bounded development report, not exhaustive repository history or an atomic snapshot. The report may miss activity because of search-index delays, reference-only activity on older items outside discovery, deleted or inaccessible events, and unavailable edit or push history. Commit dates were not treated as push dates. Test, diagnosis, and review outcomes below are attributed reports, not tests rerun for this summary.

PR credits cover the consulted submitted-review history, not only this window. **Approved by (recorded approvals)** excludes dismissed reviews and does not establish current-head approval or merge readiness.

## Overview

**Main progress:** Client account separation, protected CLI file inputs, and a guardian-availability dashboard landed. Reliability work progressed across client recovery, Lightning payments, Bitcoin backend handling, and guardian connectivity, alongside runtime/database performance improvements, dependency fixes, and CI repairs. Issue triage distinguished remaining gaps from historically completed work.

**Main blockers / next actions:** Review the open recovery and payment proposals against their latest feedback, complete transport/privacy policy decisions, and address the reported consensus-liveness and shutdown-flake issues. The P2P-only session-sync proposal needs a recovery design that preserves valid session catch-up; an approval record alone does not resolve review findings.

## Pull requests

### done

#### [#8117 — refactor: retire immutable meta and immutable federation name](https://github.com/fedimint/fedimint/pull/8117)

**Author:** @dpc
**Reviewers:** @elsirion, @fedimint-tau, @joschisan

**What was done this week:** Discussion clarified setup-code and whole-DKG compatibility and produced the specification follow-up #9512. [Discussion/review](https://github.com/fedimint/fedimint/pull/8117#issuecomment-6816088202).
**Current status:** Closed unmerged before this window; the federation-name replacement #9288 and documentation follow-up #9512 are now merged.
**Next:** None — replacement and documentation follow-up merged.


#### [#8963 — fix(ln-client): stop truncating gateway-routed LNv1 preimage](https://github.com/fedimint/fedimint/pull/8963)

**Author:** @claude[bot].

**What was done this week:** Closed an old LNv1 preimage-truncation proposal after verifying that the fix, validation and regression coverage had already landed. [Discussion](https://github.com/fedimint/fedimint/pull/8963#issuecomment-6756550442)

**Current status:** Closed unmerged; #9382 completed the work on October 20, before this reporting window.

**Next:** None — resolved elsewhere.


#### [#9086 — fix(server): report bitcoind status without a feerate while syncing](https://github.com/fedimint/fedimint/pull/9086)

**Author:** @joschisan

**Reviewers:** @elsirion, @fedimint-bot

**Approved by (recorded approvals):** @elsirion

**What was done this week:** Maintainers requested a narrow v0.12 backport; the author supplied #9524 and reported focused validation. [Discussion/review](https://github.com/fedimint/fedimint/pull/9086#issuecomment-6874331015).

**Current status:** The original merged before this window; the retained detail for #9524 confirms the backport also merged this week.

**Next:** None — merged.



#### [#9090 — feat(client): five accounts per federation](https://github.com/fedimint/fedimint/pull/9090)

**Author:** @joschisan
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** The five-account client feature received final review and merged, adding client-side account separation while preserving the primary account's existing derivation. [Discussion/review](https://github.com/fedimint/fedimint/pull/9090#pullrequestreview-5879047459).
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9140 — docs(server): document guardian P2P delivery limits](https://github.com/fedimint/fedimint/pull/9140)

**Author:** @dpc

**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau

**What was done this week:** At the maintainer’s request, the documentation proposal was closed and replaced by a focused version without the unrelated LNURL commit. [Discussion/review](https://github.com/fedimint/fedimint/pull/9140#issuecomment-6848166056).

**Current status:** Closed unmerged here; the explicitly linked replacement #9516 merged this week, completing the documentation work.

**Next:** None — merged via #9516.



#### [#9175 — refactor(core): require nonzero peer counts](https://github.com/fedimint/fedimint/pull/9175)

**Author:** @dpc
**Reviewers:** @elsirion, @fedimint-bot, @fedimint-tau
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Reviewed and merged the nonzero peer-count invariant, preventing invalid zero counts from reaching quorum arithmetic while retaining positive-count behavior.
**Current status:** Merged November 11.
**Next:** None — merged.


#### [#9196 — fix(bitcoin): fall back when Core omits fee estimates](https://github.com/fedimint/fedimint/pull/9196)

**Author:** @dpc

**Reviewers:** @fedimint-bot, @fedimint-tau, @shaurya947

**Approved by (recorded approvals):** @shaurya947

**What was done this week:** Maintainers requested an adapted v0.12 fee-estimate fallback backport; #9525 was delivered with focused real-adapter coverage. [Discussion/review](https://github.com/fedimint/fedimint/pull/9196#issuecomment-6874441397).

**Current status:** The original merged before this window; the retained detail for #9525 confirms the backport merged this week.

**Next:** None — merged.



#### [#9275 — feat(cli): add protected file inputs for credentials and ecash](https://github.com/fedimint/fedimint/pull/9275)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Rebased and finalized protected file/stdin inputs for client and mint CLI credentials and e-cash, preserving intervening CLI changes. [Discussion/review](https://github.com/fedimint/fedimint/pull/9275#issuecomment-6815803526).
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9288 — refactor: retire immutable federation names while retaining legacy reads](https://github.com/fedimint/fedimint/pull/9288)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Rebased the retirement of newly configured immutable federation names while preserving legacy reads. Discussion clarified the release-branch compatibility boundary and generated #9514. [Discussion/review](https://github.com/fedimint/fedimint/pull/9288#issuecomment-6834725784).
**Current status:** Merged November 12; #9514 also merged.
**Next:** None — merged.


#### [#9336 — chore(deps): align OpenTelemetry family with tracing 0.34](https://github.com/fedimint/fedimint/pull/9336)

**Author:** @fedimint-tau
**Reviewers:** @dpc, @m1sterc001guy
**Approved by (recorded approvals):** @dpc

**What was done this week:** Completed the compatible OpenTelemetry dependency-family update; a stale-lockfile merge-queue failure was reproduced and repaired without adding further package upgrades. [Discussion/review](https://github.com/fedimint/fedimint/pull/9336#issuecomment-6824109604).
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9354 — feat(ui): show compact guardian availability observations](https://github.com/fedimint/fedimint/pull/9354)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Finalized the compact guardian-availability dashboard, repaired integration compile paths, removed the Refresh button, and incorporated review cleanup. [Discussion/review](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6817220608).
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9361 — ci(nix): reject build tools in production binary closures](https://github.com/fedimint/fedimint/pull/9361)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Reviewed and merged a guard against build-tool dependencies leaking into production binary runtime closures.
**Current status:** Merged November 12; this checks unwanted dependencies separately from byte-size limits.
**Next:** None — merged.


#### [#9366 — fix(lnv2-client): commit send operation and event together](https://github.com/fedimint/fedimint/pull/9366)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Reviewed and merged atomic persistence of an LNv2 outgoing operation and its start event, avoiding split commits.
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9367 — fix(mintv2-client): commit receive operation and event together](https://github.com/fedimint/fedimint/pull/9367)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Reviewed and merged atomic persistence of a mintv2 receive operation and its start event.
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9370 — fix(cli): validate dev wait duration during argument parsing](https://github.com/fedimint/fedimint/pull/9370)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Reviewed and merged argument-time validation of CLI wait durations, rejecting invalid values before opening the client.
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9377 — fix(connectors): disable iroh-next port mapping on ios](https://github.com/fedimint/fedimint/pull/9377)

**Author:** @otech47
**Reviewers:** @elsirion, @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Merged the iOS-specific disabling of iroh-next port mapping, avoiding router probes that trigger local-network permission prompts while retaining other platforms' mapping behavior.
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9420 — [Backport releases/v0.13] chore: enforce fixed modern WebPKI and trust-root versions (#9393)](https://github.com/fedimint/fedimint/pull/9420)

**Author:** @elsirion.
**Reviewers:** @fedimint-tau.

**What was done this week:** Closed the redundant TLS trust-root backport after documenting that the equivalent replacement had already landed. [Discussion](https://github.com/fedimint/fedimint/pull/9420#issuecomment-6766109780)

**Current status:** Closed unmerged; the closure assessment records the same changes merged through #9429 and shipped in v0.13.0.

**Next:** Separate follow-up remains for the legacy Iroh TLS dependency.


#### [#9423 — fix(client): quote mintv2 fees without creating change notes](https://github.com/fedimint/fedimint/pull/9423)

**Author:** @otech47
**Reviewers:** @elsirion, @fedimint-tau
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Review clarified why discarded quote transactions still consumed in-memory tweaks. Merged fee quoting without constructing mintv2 change notes. [Discussion/review](https://github.com/fedimint/fedimint/pull/9423#issuecomment-6747513298).
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9424 — fix(lnv2): check invoice expiry with the wasm clock](https://github.com/fedimint/fedimint/pull/9424)

**Author:** @otech47.
**Reviewers:** @MrImmortal09, @fedimint-tau.
**Approved by (recorded approvals):** @MrImmortal09.

**What was done this week:** Reviewed and merged the browser-compatible Lightning-v2 invoice-expiry clock fix; the separate v0.13 backport also landed. [Review](https://github.com/fedimint/fedimint/pull/9424#pullrequestreview-5838228858) [Discussion](https://github.com/fedimint/fedimint/pull/9424#issuecomment-6770065471) [Merged replacement/backport](https://github.com/fedimint/fedimint/pull/9500)

**Current status:** Merged November 10; backport #9500 merged later that day.

**Next:** None — fix and release-branch backport merged.


#### [#9441 — fix(lnv2-client): tolerate failing guardians when listing gateways](https://github.com/fedimint/fedimint/pull/9441)

**Author:** @maan2003.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Merged a more fault-tolerant gateway-list query, allowing useful answers despite individual guardian failures.

**Current status:** Merged November 10.

**Next:** None — merged.


#### [#9463 — feat(server): allow resetting availability observations for one peer](https://github.com/fedimint/fedimint/pull/9463)

**Author:** @shaurya947.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Merged an administrative option to reset availability observations for one guardian after changes such as moving its host.

**Current status:** Merged November 10.

**Next:** None — merged.


#### [#9466 — fix(devimint): reserve global ports with a single port_alloc call](https://github.com/fedimint/fedimint/pull/9466)

**Author:** @Markadrian6399.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Benchmarked and reviewed batched global port reservation; checked other devimint paths and found no additional missed batching group. [Discussion](https://github.com/fedimint/fedimint/pull/9466#issuecomment-6759556519)

**Current status:** Merged November 10; buffered allocator I/O landed separately in #9498.

**Next:** None — merged.


#### [#9480 — fix(ui): name guardian backup downloads by date and peer](https://github.com/fedimint/fedimint/pull/9480)

**Author:** @dpc.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Merged dated, sanitized guardian-specific backup filenames so downloads are easier to distinguish.

**Current status:** Merged November 10; archive contents and authentication are unchanged.

**Next:** None — merged.


#### [#9484 — fix(gateway): report the spendable on-chain balance](https://github.com/fedimint/fedimint/pull/9484)

**Author:** @maan2003
**Reviewers:** @elsirion, @fedimint-tau
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Reviewed and merged an additive spendable on-chain balance field while preserving the existing total. Review noted it is a pre-fee snapshot, not a guaranteed send amount. [Discussion/review](https://github.com/fedimint/fedimint/pull/9484#pullrequestreview-5830346571).
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9486 — fix(lnv2-client): retry failed gateway requests](https://github.com/fedimint/fedimint/pull/9486)

**Author:** @maan2003.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed and merged bounded retries for failed gateway requests, including fresh incoming contracts on invoice retries. [Review](https://github.com/fedimint/fedimint/pull/9486#pullrequestreview-5830340861)

**Current status:** Merged November 9; source review found no actionable findings.

**Next:** None — merged.


#### [#9487 — chore(deps): bump iroh-next to 1.4.1](https://github.com/fedimint/fedimint/pull/9487)

**Author:** @maan2003.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed and merged Iroh 1.4.1 to address unbounded memory growth in failed path-opening retries. [Review](https://github.com/fedimint/fedimint/pull/9487#pullrequestreview-5829916889)

**Current status:** Merged November 9; the legacy Iroh pins were unchanged.

**Next:** None — merged.


#### [#9491 — fix(ci): restore weekly Nix input updates](https://github.com/fedimint/fedimint/pull/9491)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Restored weekly Nix-input updates and resolved integration compatibility issues introduced by Bitcoin Core 32, including RPC capacity, LND startup and wallet-RPC handling. [Discussion/review](https://github.com/fedimint/fedimint/pull/9491#issuecomment-6761947447).
**Current status:** Merged November 11 after CI verification and rebasing.
**Next:** None — merged.


#### [#9492 — fix(deps): update compatible vulnerable audit dependencies](https://github.com/fedimint/fedimint/pull/9492)

**Author:** @fedimint-tau.
**Reviewers:** @dpc.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Merged compatible dependency updates and assessed the remaining advisory findings; scoped exception work moved into #9495. [Discussion](https://github.com/fedimint/fedimint/pull/9492#issuecomment-6755906372)

**Current status:** Merged November 10; the update itself was only a partial dependency repair.

**Next:** Track the remaining parent-level dependency migrations and exception re-verification dates.


#### [#9493 — fix(nix): exclude skills from build source filtering](https://github.com/fedimint/fedimint/pull/9493)

**Author:** @fedimint-tau.
**Reviewers:** @dpc.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Merged source-filter changes and regression coverage so skill-only edits do not invalidate Nix build inputs.

**Current status:** Merged November 9.

**Next:** None — merged.


#### [#9494 — fix(deps): migrate TLS certificates to rcgen 0.14](https://github.com/fedimint/fedimint/pull/9494)

**Author:** @fedimint-tau.
**Reviewers:** @dpc.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Merged the rcgen 0.14 update together with TLS consumer migration and a generated-identity mutual-TLS regression test.

**Current status:** Merged November 10.

**Next:** None — merged.


#### [#9495 — fix(ci): add advisory-specific audit exceptions with review dates](https://github.com/fedimint/fedimint/pull/9495)

**Author:** @fedimint-tau.
**Reviewers:** @dpc.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Simplified accepted Cargo Audit exceptions to advisory-specific ignores with rationale and re-verification dates, then merged them. [Discussion](https://github.com/fedimint/fedimint/pull/9495#issuecomment-6758847922)

**Current status:** Merged November 10; these are documented risk exceptions, not dependency repairs or enforced expiry gates.

**Next:** Re-verify SQLite on November 24, 2026 and crypto-bigint/webpki on December 10, 2026.


#### [#9498 — perf(portalloc): buffer reservation state JSON I/O](https://github.com/fedimint/fedimint/pull/9498)

**Author:** @fedimint-tau.
**Reviewers:** @dpc.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Added buffered reservation-state JSON I/O; controlled measurements showed substantially lower allocator contention with many reservations and workers.

**Current status:** Merged November 10; allocation policy and locking remain unchanged.

**Next:** None — merged.



#### [#9499 — fix(consensus): store each AlephBFT backup unit once](https://github.com/fedimint/fedimint/pull/9499)

**Author:** @maan2003
**Reviewers:** @elsirion, @fedimint-tau
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Reviewed and merged deduplication of AlephBFT backup units to prevent repeated guardian restarts from multiplying stored copies and startup memory use. [Discussion/review](https://github.com/fedimint/fedimint/pull/9499#pullrequestreview-5841671242).
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9500 — [Backport releases/v0.13] fix(lnv2): check invoice expiry with the wasm clock](https://github.com/fedimint/fedimint/pull/9500)

**Author:** @fedimint-tau
**Reviewers:** @elsirion
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Created, rebased and merged the v0.13 backport of the browser-compatible invoice-expiry clock fix. [Discussion/review](https://github.com/fedimint/fedimint/pull/9500#issuecomment-6777120982).
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9503 — ci: measure the release closure size and fail when it cannot be read](https://github.com/fedimint/fedimint/pull/9503)

**Author:** @Atishyy27
**Reviewers:** @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Fixed the release size gate to measure the full realized binary closure and reject missing or malformed measurements rather than silently passing. [Discussion/review](https://github.com/fedimint/fedimint/pull/9503#pullrequestreview-5868661294).
**Current status:** Merged November 12; the existing 300 MB limit is unchanged.
**Next:** None — merged.


#### [#9508 — refactor(walletv2): represent unavailable pending tips explicitly](https://github.com/fedimint/fedimint/pull/9508)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Implemented an explicit unavailable pending-tip representation, simplified it to `Option<u64>` after review, and preserved the required numeric wire format. [Discussion/review](https://github.com/fedimint/fedimint/pull/9508#issuecomment-6799509923).
**Current status:** Merged November 11; threshold selection and fallback policy were unchanged.
**Next:** None — merged.


#### [#9509 — fix: install crypto provider before bitcoind instantiation](https://github.com/fedimint/fedimint/pull/9509)

**Author:** @m1sterc001guy

**Reviewers:** @elsirion, @fedimint-tau

**Approved by (recorded approvals):** @elsirion, @fedimint-tau

**What was done this week:** Proposed, reviewed and merged the crypto-provider initialization-order fix to prevent startup failure when both Bitcoin backends are configured. [Discussion/review](https://github.com/fedimint/fedimint/pull/9509#pullrequestreview-5862835701).

**Current status:** Merged on 12 November 2026.

**Next:** None — merged.



#### [#9512 — docs(setup): clarify setup-code and DKG compatibility](https://github.com/fedimint/fedimint/pull/9512)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Clarified setup-code and whole-DKG compatibility in the existing specification, corrected its implementation-status text, and incorporated review to keep the change focused. [Discussion/review](https://github.com/fedimint/fedimint/pull/9512#issuecomment-6816324249).
**Current status:** Merged November 12.
**Next:** None — merged.


#### [#9514 — docs: clarify DKG compatibility on release branches](https://github.com/fedimint/fedimint/pull/9514)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Clarified that DKG backward compatibility is required on release branches, while unreleased trunk may break it.
**Current status:** Created and merged November 12 as the #9288 follow-up.
**Next:** None — merged.


#### [#9516 — docs(server): clarify guardian P2P delivery limits](https://github.com/fedimint/fedimint/pull/9516)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Delivered the focused guardian P2P delivery/reconnection documentation, replacing #9140 without its unrelated LNURL change.

**Current status:** Merged on 15 November 2026; this documents delivery boundaries rather than changing runtime guarantees.

**Next:** None — merged.



#### [#9518 — feat(connectors): let clients turn off direct iroh connections](https://github.com/fedimint/fedimint/pull/9518)

**Author:** @maan2003

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** Added an opt-in connector setting that disables direct Iroh connections while preserving the default behavior; review removed an unnecessary native-socket test. [Discussion/review](https://github.com/fedimint/fedimint/pull/9518#pullrequestreview-5899477049).

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9521 — chore(deps): bump the patch group with 2 updates](https://github.com/fedimint/fedimint/pull/9521)

**Author:** @dependabot[bot]

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc

**What was done this week:** Updated lightning-invoice and webpki-roots. Source review checked the invoice overflow-rejection change and found no actionable findings. [Discussion/review](https://github.com/fedimint/fedimint/pull/9521#pullrequestreview-5902130054).

**Current status:** Merged on 15 November 2026; the review was source-only, not a local integration-test pass.

**Next:** None — merged.



#### [#9524 — [Backport releases/v0.12] fix(server): report bitcoind status without a feerate while syncing](https://github.com/fedimint/fedimint/pull/9524)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Backported #9086 unchanged to v0.12 so reachable, syncing Bitcoin backends remain visible before fee estimates are available.

**Current status:** Merged on 14 November 2026.

**Next:** None — merged.



#### [#9525 — [Backport releases/v0.12] fix(bitcoin): fall back when Core omits fee estimates](https://github.com/fedimint/fedimint/pull/9525)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Adapted #9196 to the v0.12 hybrid backend so missing Core fee estimates can use the configured Esplora fallback.

**Current status:** Merged on 14 November 2026.

**Next:** None — merged.



#### [#9527 — [Backport releases/v0.12] fix(bitcoin): backport IBD count fallback from #9153](https://github.com/fedimint/fedimint/pull/9527)

**Author:** @dpc

**Reviewers:** @fedimint-tau

**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Backported the IBD-aware block-count routing from #9153 to v0.12 without importing the broader redesign.

**Current status:** Merged on 14 November 2026. Separate entries cover the dependency follow-ups.

**Next:** None — merged.

### updated

#### [#8213 — chore(server): finish the p2p session sync migration](https://github.com/fedimint/fedimint/pull/8213)

**Author:** @joschisan

**Reviewers:** @fedimint-tau

**What was done this week:** The P2P session-sync migration returned for review; source review identified a catch-up recovery limitation. [Discussion/review](https://github.com/fedimint/fedimint/pull/8213#pullrequestreview-5921106296).

**Current status:** Open. Review found that the proposed P2P-only recovery cannot handle every valid session outcome; mixed-version recovery coverage is also incomplete.

**Next:** Retain API recovery or provide bounded chunked recovery with regression coverage; extend mixed-version catch-up tests.



#### [#8758 — Add dynamic fee consensus](https://github.com/fedimint/fedimint/pull/8758)

**Author:** @elsiribot.

**What was done this week:** A source-based relevance assessment found dynamic fee-schedule and core fee-voting work still absent, distinguishing it from landed fee-decoding fixes. [Discussion](https://github.com/fedimint/fedimint/pull/8758#issuecomment-6756549836)

**Current status:** Open draft; the assessment recommends retaining it pending direction, not treating it as replaced or correctness-approved.

**Next:** Clarify whether work should resume or has moved elsewhere; resumption needs reconciliation with current consensus code and existing compatibility/fee-enforcement concerns.


#### [#9013 — fix(gateway): confirm contract before starting LNv1 pay state machine](https://github.com/fedimint/fedimint/pull/9013)

**Author:** @vsoons

**What was done this week:** Stale-PR triage checked the intended contract-confirmation behavior against current trunk and found no evidence that it had been superseded. [Discussion/review](https://github.com/fedimint/fedimint/pull/9013#issuecomment-6881164528).

**Current status:** Open draft. The gateway intake API has changed since the patch was written; triage was not a full correctness review.

**Next:** Refresh the patch and regression test against current trunk and renew validation before marking ready.



#### [#9018 — gateway: classify federation connectivity payout failures](https://github.com/fedimint/fedimint/pull/9018)

**Author:** @dpc.
**Reviewers:** @fedimint-tau.

**What was done this week:** Clarified ownership of the gateway payout-failure classification work. [Discussion](https://github.com/fedimint/fedimint/pull/9018#issuecomment-6751658491)

**Current status:** Open; the handoff identifies @m1sterc001guy as the decision owner.

**Next:** Direct triage and design decisions to @m1sterc001guy.


#### [#9202 — fix(wallet-client): retry a deposit the Bitcoin backend cannot prove](https://github.com/fedimint/fedimint/pull/9202)

**Author:** @Atishyy27

**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau

**Approved by (recorded approvals):** @dpc

**What was done this week:** The deposit-retry fix was reviewed and revised, including further recovery-wait feedback; focused re-review passed. [Discussion/review](https://github.com/fedimint/fedimint/pull/9202#issuecomment-6884560998).

**Current status:** Open after a close/reopen cycle. Discussion reports a queue CI failure and an outstanding recovery-await timeout suggestion; no successful merge is recorded.

**Next:** Decide whether to add the recovery-await timeout here or as a follow-up, then requeue through a maintainer.



#### [#9273 — feat(gateway): add file and stdin alternatives for CLI secrets](https://github.com/fedimint/fedimint/pull/9273)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Gateway credential file/stdin input support received approval and an explicit dependency/rebase request. [Discussion/review](https://github.com/fedimint/fedimint/pull/9273#issuecomment-6815023288).
**Current status:** Open; reapproval was requested after rebasing on the tools-input work.
**Next:** Rebase after #9274 merges, then request dpc's reapproval.


#### [#9274 — feat(tools): add protected file inputs for notes and raw database values](https://github.com/fedimint/fedimint/pull/9274)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Protected file inputs for load-test notes and raw database values received approval and a sequencing request. [Discussion/review](https://github.com/fedimint/fedimint/pull/9274#issuecomment-6815014137).
**Current status:** Open; #9275 is now merged.
**Next:** Rebase after #9275, then request dpc's reapproval.


#### [#9287 — Feature:fedimint-lnurl improvements](https://github.com/fedimint/fedimint/pull/9287)

**Author:** @nzubepolycap-hub

**Reviewers:** @fedimint-bot, @fedimint-tau

**What was done this week:** Maintainers requested clean history, and source review identified compilation and persisted-state/wire-compatibility blockers in the LNURL improvement proposal. [Discussion/review](https://github.com/fedimint/fedimint/pull/9287#pullrequestreview-5888012584).

**Current status:** Open. Review did not pass; the requested Lightning review follow-up was conditional on a satisfactory review.

**Next:** Clean the history and address the build and compatibility findings before renewed review.



#### [#9305 — Feature:Encode module instance in Mint v2 ecash](https://github.com/fedimint/fedimint/pull/9305)

**Author:** @nzubepolycap-hub

**What was done this week:** Maintainer triage identified unrelated commits and required a clean history before review. [Discussion/review](https://github.com/fedimint/fedimint/pull/9305#issuecomment-6846032673).

**Current status:** Open; not ready for further review until the history is cleaned.

**Next:** The author should remove unrelated commits and make the history ready for review before requesting further attention.



#### [#9312 — Feature:image is 2.5GB: clang/LLVM/gcc toolchain leaks into runtime closure](https://github.com/fedimint/fedimint/pull/9312)

**Author:** @nzubepolycap-hub
**Reviewers:** @fedimint-tau

**What was done this week:** Follow-up investigated whether the release-debuginfo fix resolved the reported ARM64 image-size problem; existing x86 measurements and older published ARM images did not establish that. [Discussion/review](https://github.com/fedimint/fedimint/pull/9312#issuecomment-6783861573).
**Current status:** Open; ARM64 post-fix validation remains unresolved.
**Next:** Measure post-fix ARM64 images before deciding whether this PR can close.


#### [#9365 — fix(gwv2-client): commit incoming starts with their funding operations](https://github.com/fedimint/fedimint/pull/9365)

**Author:** @fedimint-tau

**Reviewers:** @m1sterc001guy

**What was done this week:** The atomic incoming-funding/start-event fix was rebased after review. The author reported 18 upgrade scenarios, 52 gateway integration tests and focused replay/rollback coverage passing. [Discussion/review](https://github.com/fedimint/fedimint/pull/9365#issuecomment-6859330192).

**Current status:** Open. The author also reported broader test failures reproduced on unchanged trunk; a full integration pass was not established.

**Next:** Suggested: obtain maintainer review of the rebased patch and the documented baseline failures before merging.



#### [#9369 — fix(gateway): reject overflowing channel amounts](https://github.com/fedimint/fedimint/pull/9369)

**Author:** @fedimint-tau

**Reviewers:** @m1sterc001guy

**Approved by (recorded approvals):** @m1sterc001guy

**What was done this week:** The checked channel-amount conversion fix was rebased and received approval; the author reported all 23 focused Lightning tests passing. [Discussion/review](https://github.com/fedimint/fedimint/pull/9369#issuecomment-6862014276).

**Current status:** Open. Focused checks passed, but the author could not confirm completion of the full workspace suite.

**Next:** Suggested: have a maintainer assess the remaining full-suite validation limitation and merge when satisfied.



#### [#9436 — fix(mintv2-client): reject e-cash notes of denominations the federation does not issue](https://github.com/fedimint/fedimint/pull/9436)

**Author:** @amartya1523
**Reviewers:** @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Reviewed the denomination validation that rejects unsupported mintv2 notes before amount calculations or transaction construction. [Discussion/review](https://github.com/fedimint/fedimint/pull/9436#issuecomment-6847286606).
**Current status:** Open; review and recorded approval are present, followed by a request to rebase for a possible trunk CI fix.
**Next:** amartya1523: rebase onto trunk as requested.


#### [#9451 — fix(core): detect unit tests at environment helper call sites](https://github.com/fedimint/fedimint/pull/9451)

**Author:** @fedimint-tau
**Reviewers:** @dpc

**What was done this week:** Received review and a request for an approval reminder once the environment-helper unit-test detection change is updated. [Discussion/review](https://github.com/fedimint/fedimint/pull/9451#issuecomment-6847393060).
**Current status:** Open; the requested update is not established by retained evidence.
**Next:** Update in response to review, then request dpc's approval; specific outstanding changes need maintainer clarification.


#### [#9454 — fix(server-core): recognise testnet4 by its chain id](https://github.com/fedimint/fedimint/pull/9454)

**Author:** @amartya1523
**Reviewers:** @Christopherdominic, @fedimint-tau
**Approved by (recorded approvals):** @Christopherdominic, @fedimint-tau

**What was done this week:** Review validated the Testnet4 chain-ID mapping and its effects on network classification and fee-estimation selection. [Discussion/review](https://github.com/fedimint/fedimint/pull/9454#pullrequestreview-5887237777).
**Current status:** Open; recorded approval is present, but merging remains pending.
**Next:** Maintainer merge action.


#### [#9455 — fix(core): display invite codes too long for bech32 in the base32 form](https://github.com/fedimint/fedimint/pull/9455)

**Author:** @amartya1523
**Reviewers:** @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Reviewed the base32 display fallback for invite codes too long for bech32, retaining existing parsing and ordinary-size output. [Discussion/review](https://github.com/fedimint/fedimint/pull/9455#issuecomment-6846014111).
**Current status:** Open; a maintainer explicitly requested additional human approval from the Lightning team.
**Next:** Obtain the requested Lightning-team approval.


#### [#9459 — [Backport releases/v0.12] fix(mint-client): extend the slice recovery gap window from the newest used index](https://github.com/fedimint/fedimint/pull/9459)

**Author:** @amartya1523

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** Independent comparison with #9442 confirmed the v0.12 recovery-gap fix matched the original, with only the regression test’s placement adjusted. [Discussion/review](https://github.com/fedimint/fedimint/pull/9459#pullrequestreview-5836704866).

**Current status:** Open with recorded approvals. Review found no actionable correctness findings; approval is not proof of current-head merge readiness.

**Next:** Suggested: a maintainer should confirm required checks and complete the backport.



#### [#9468 — fix(mint-client): prevent stuck output state machines on recovery and timeout (#9464)](https://github.com/fedimint/fedimint/pull/9468)

**Author:** @afurious.
**Reviewers:** @fedimint-bot.

**What was done this week:** Assessed whether the timeout-based recovery alternative was still needed after the non-timeout fix landed. [Discussion](https://github.com/fedimint/fedimint/pull/9468#issuecomment-6751890870)

**Current status:** Open; the assessment says #9465 resolves the request-slot stall and recommends against this alternative because timeout cleanup can abandon valid outputs.

**Next:** Resolve the recommendation to close this as superseded; any further cleanup needs evidence of abandonment, not timeout alone.


#### [#9469 — fix(mint-client): make NoteIndex::prev return the previous index](https://github.com/fedimint/fedimint/pull/9469)

**Author:** @coolstack-coder.
**Reviewers:** @elsirion, @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed the previous-note-index correction and its recovery caller; source review found no blocking findings. [Review](https://github.com/fedimint/fedimint/pull/9469#pullrequestreview-5830211701)

**Current status:** Open; regression coverage was inspected, not executed in that review.

**Next:** Suggested: complete required verification and seek a merge decision.


#### [#9470 — fix(walletv2-client): ignore blind guardians when merging the pending tip](https://github.com/fedimint/fedimint/pull/9470)

**Author:** @coolstack-coder
**Reviewers:** @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Correctness review and discussion examined unavailable and lagging guardian observations when selecting the pending tip, leading to the separate explicit-`Option` prototype #9508. [Discussion/review](https://github.com/fedimint/fedimint/pull/9470#issuecomment-6784015121).
**Current status:** Open; #9508 has merged, but retained evidence does not establish resolution of this PR's selection-policy work.
**Next:** Unknown — needs maintainer clarification on the remaining work after #9508.


#### [#9471 — fix(lightning): keep the path of an LDK Esplora URL with a port](https://github.com/fedimint/fedimint/pull/9471)

**Author:** @coolstack-coder.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed preservation of Esplora URL paths when an explicit port is present; source review found no actionable findings. [Review](https://github.com/fedimint/fedimint/pull/9471#pullrequestreview-5830232970)

**Current status:** Open; recorded review did not run tests or an end-to-end sync.

**Next:** Suggested: complete required verification and seek a merge decision.


#### [#9472 — fix(gateway): read every event in payment_log pagination](https://github.com/fedimint/fedimint/pull/9472)

**Author:** @coolstack-coder.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed the payment-log pagination fix for inclusive cursors, contiguous ranges and sparse histories; source review found no blocking findings. [Review](https://github.com/fedimint/fedimint/pull/9472#pullrequestreview-5830233176)

**Current status:** Open; tests were inspected rather than run in the recorded review.

**Next:** Suggested: complete required verification and seek a merge decision.


#### [#9473 — fix(bitcoind): page through listtransactions for the full script history](https://github.com/fedimint/fedimint/pull/9473)

**Author:** @coolstack-coder.
**Reviewers:** @fedimint-tau.

**What was done this week:** Reviewed full-history bitcoind pagination and identified a resource-bound correction. [Review](https://github.com/fedimint/fedimint/pull/9473#pullrequestreview-5830236337)

**Current status:** Open; the review requests enforcing the unique-transaction limit during collection, not after fetching all pages.

**Next:** Enforce the pagination limit early and add coverage that rejects reads beyond the threshold.


#### [#9474 — fix(ci): measure the full Nix closure size in release builds](https://github.com/fedimint/fedimint/pull/9474)

**Author:** @Markadrian6399.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Reviewed release closure-size measurement against full Nix closures and invalid/missing measurements. [Review](https://github.com/fedimint/fedimint/pull/9474#pullrequestreview-5830216785)

**Current status:** Open; source and synthetic-probe review passed, but actual Linux/macOS release sizes were not verified.

**Next:** Suggested: verify real release-build measurements and seek a merge decision.


#### [#9477 — fix(server): reject duplicate guardian names in setup API and DKG](https://github.com/fedimint/fedimint/pull/9477)

**Author:** @bhuvan-somisetty.
**Reviewers:** @fedimint-tau.

**What was done this week:** Reviewed duplicate guardian-name rejection before setup-state mutation and DKG; source review found no actionable findings. [Review](https://github.com/fedimint/fedimint/pull/9477#pullrequestreview-5830233456)

**Current status:** Open; the recorded review explicitly leaves setup/DKG admission for human review.

**Next:** Obtain human review of the setup/DKG admission change.


#### [#9481 — fix(ln-client): accept tb BOLT11 invoices on testnet4 federations](https://github.com/fedimint/fedimint/pull/9481)

**Author:** @Christopherdominic.
**Reviewers:** @fedimint-tau.

**What was done this week:** Reviewed shared BOLT11 network mappings that accept testnet4 invoices and correct the LNv1 receive prefix. [Discussion](https://github.com/fedimint/fedimint/pull/9481#issuecomment-6751693724) [Review](https://github.com/fedimint/fedimint/pull/9481#pullrequestreview-5833043546)

**Current status:** Open; source review found no actionable defects. A dismissed review is not counted as approval.

**Next:** The Lightning team owns review and triage.


#### [#9482 — fix(connectors): show plain-text gateway error bodies](https://github.com/fedimint/fedimint/pull/9482)

**Author:** @Atishyy27.
**Reviewers:** @fedimint-tau.

**What was done this week:** Reviewed bounded plain-text gateway error excerpts and their information-disclosure implications. [Review](https://github.com/fedimint/fedimint/pull/9482#pullrequestreview-5830318439) [Discussion](https://github.com/fedimint/fedimint/pull/9482#issuecomment-6756768965)

**Current status:** Open; the review found no concrete disclosure to new recipients, but noted that excerpts do not redact secrets and can reach client logs.

**Next:** Obtain the requested Lightning-team opinion before landing.


#### [#9488 — feat(lnv2,walletv2): count each guardian's settled volume](https://github.com/fedimint/fedimint/pull/9488)

**Author:** @maan2003.
**Reviewers:** @fedimint-tau.

**What was done this week:** Added per-guardian settled-volume counters, reviewed upgrade-window completeness, and investigated optional CI failures in separate repair proposals. [Review](https://github.com/fedimint/fedimint/pull/9488#pullrequestreview-5831249596) [Discussion](https://github.com/fedimint/fedimint/pull/9488#issuecomment-6749234354) [Discussion](https://github.com/fedimint/fedimint/pull/9488#issuecomment-6750540478)

**Current status:** Open; the re-review resolved the earlier completeness finding. Lightning-team acknowledgement is still requested.

**Next:** Obtain Lightning-team acknowledgement; @m1sterc001guy was suggested for that review.


#### [#9497 — fix(mintv2): settle refunds and recover valid input notes](https://github.com/fedimint/fedimint/pull/9497)

**Author:** @fedimint-tau.
**Reviewers:** @elsirion.

**What was done this week:** Opened a replacement mint-v2 refund-recovery fix and discussed reducing its state-machine variants without losing settlement or persistence guarantees. [Discussion](https://github.com/fedimint/fedimint/pull/9497#issuecomment-6758611717) [Discussion](https://github.com/fedimint/fedimint/pull/9497#issuecomment-6775822263)

**Current status:** Open; the variant simplification is a proposal, not an implemented refactor.

**Next:** @joschisan to review; resolve the representation feedback while preserving recovery semantics and encoding compatibility.



#### [#9507 — ci(containers): guard Docker image sizes with provisional budgets](https://github.com/fedimint/fedimint/pull/9507)

**Author:** @fedimint-tau

**What was done this week:** A container image-size guard was proposed, with an explicit warning that its provisional thresholds were not accepted. [Discussion/review](https://github.com/fedimint/fedimint/pull/9507#issuecomment-6783969161).

**Current status:** Open. Despite the ready-for-review event, the retained description and discussion still require post-fix measurements of all seven images on both platforms, especially ARM.

**Next:** Measure the post-fix images on both platforms and replace provisional budgets before acceptance.



#### [#9519 — fix(ci): use job token for Codex reviews](https://github.com/fedimint/fedimint/pull/9519)

**Author:** @fedimint-tau

**What was done this week:** Proposed using the repository-scoped job token for Codex review API steps instead of a separate long-lived token, following a metadata-authentication failure.

**Current status:** Open. The proposal also preserves prior review context and handles installation-token identity; no merge is recorded.

**Next:** Suggested: review and validate the workflow change before merging.



#### [#9523 — fix(ln-client): keep asking the gateway for the preimage after a restart](https://github.com/fedimint/fedimint/pull/9523)

**Author:** @LakshyaBagani

**Reviewers:** @Christopherdominic

**What was done this week:** Proposed keeping LNv1 preimage requests alive across client restarts; source review accepted the retry safety argument but raised mobile polling/logging concerns. [Discussion/review](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-5917720189).

**Current status:** Open. The reviewer suggested capped backoff now that retries can last until the contract timeout.

**Next:** Address the capped-backoff concern in both retry error paths and renew review.

### abandoned

#### [#8765 — feat(lnv2): cache gateways for synchronous selection](https://github.com/fedimint/fedimint/pull/8765)

**Author:** @joschisan

**What was done this week:** The author closed the synchronous gateway-cache proposal rather than resume its current implementation. [Discussion/review](https://github.com/fedimint/fedimint/pull/8765#issuecomment-6917187002).

**Current status:** Closed without merging; the author says it can be rebuilt against current master if prioritized.

**Next:** Suggested: revisit in a fresh PR only if synchronous gateway selection becomes a priority.



#### [#8768 — perf(lnv2): long-poll outgoing contract expiration and send optimistically](https://github.com/fedimint/fedimint/pull/8768)

**Author:** @joschisan

**What was done this week:** The author closed the optimistic-send/long-poll proposal because it had drifted too far from master. [Discussion/review](https://github.com/fedimint/fedimint/pull/8768#issuecomment-6917131734).

**Current status:** Closed without merging; the underlying latency idea remains available for future work.

**Next:** Suggested: revisit in a fresh PR if outgoing-contract expiration latency becomes a problem.



#### [#9285 — feature:Mint input refund recovery can terminate without restoring](https://github.com/fedimint/fedimint/pull/9285)

**Author:** @nzubepolycap-hub.
**Reviewers:** @fedimint-bot, @fedimint-tau.

**What was done this week:** Handed off the incomplete mint refund-recovery work to replacement #9497 and closed this version. [Discussion](https://github.com/fedimint/fedimint/pull/9285#issuecomment-6758101619)

**Current status:** Closed unmerged; the replacement remains open, so completion is not established.

**Next:** Continue review and implementation in #9497.


#### [#9301 — fix(lnv2): make select_receive_gateway public](https://github.com/fedimint/fedimint/pull/9301)

**Author:** @AlphaSparrow

**What was done this week:** The gateway-selection refactor was closed.
**Current status:** Closed unmerged November 11; the retained discussion does not give a closure reason or establish completion elsewhere.
**Next:** Unknown — needs maintainer clarification.


#### [#9302 — Feature:Optional pure-Rust allocator for the same fragmentation reason](https://github.com/fedimint/fedimint/pull/9302)

**Author:** @nzubepolycap-hub
**Reviewers:** @fedimint-tau

**What was done this week:** The optional pure-Rust allocator proposal was explicitly declined. Discussion instead requested image-size guards, delivered separately as #9507. [Discussion/review](https://github.com/fedimint/fedimint/pull/9302#issuecomment-6783489938).
**Current status:** Closed unmerged November 11; the allocator proposal was not accepted.
**Next:** Follow the separate image-size-guard work in #9507; its recorded follow-up requires post-fix measurements and accepted budgets.


#### [#9375 — [Backport releases/v0.12] fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9375)

**Author:** @fedimint-tau.

**What was done this week:** Maintainers declined the v0.12 amount-parser backport as below the release-branch maintenance bar. [Discussion](https://github.com/fedimint/fedimint/pull/9375#issuecomment-6775695726)

**Current status:** Closed unmerged; the master fix does not complete this proposed release-branch backport.

**Next:** None — backport explicitly declined.


#### [#9376 — [Backport releases/v0.11] fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9376)

**Author:** @fedimint-tau.

**What was done this week:** Maintainers declined the v0.11 amount-parser backport as outside its security-critical maintenance scope. [Discussion](https://github.com/fedimint/fedimint/pull/9376#issuecomment-6775480110)

**Current status:** Closed unmerged; the master fix does not complete this proposed release-branch backport.

**Next:** None — backport explicitly declined.


#### [#9496 — fix(db): cancel notification waits on task shutdown](https://github.com/fedimint/fedimint/pull/9496)

**Author:** @fedimint-tau.

**What was done this week:** Proposed shutdown-aware database notification waits; maintainers rejected extending the API in favor of phasing out the old wait mechanism. [Discussion](https://github.com/fedimint/fedimint/pull/9496#issuecomment-6758493929)

**Current status:** Closed unmerged.

**Next:** Phase out existing wait-for-key uses incrementally, as requested.

### unimportant

#### [#8561 — Opt-in Taproot and ROAST Wallets](https://github.com/fedimint/fedimint/pull/8561)

**Author:** @m1sterc001guy
**Reviewers:** @fedimint-bot, @fedimint-tau, @m1sterc001guy

**What was done this week:** A force-push and cross-reference were observed; retained events do not establish substantive progress this week.
**Current status:** Open.
**Next:** Unknown — needs maintainer clarification.


#### [#8982 — fix(lnurl): verify invoice amount matches requested amount](https://github.com/fedimint/fedimint/pull/8982)

**Author:** @joschisan

**Reviewers:** @m1sterc001guy

**Approved by (recorded approvals):** @m1sterc001guy

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 10 August 2026, before this window.

**Next:** None — merged.



#### [#9084 — feat(ci): publish fedimintd:latest on stable releases](https://github.com/fedimint/fedimint/pull/9084)

**Author:** @joschisan

**Reviewers:** @fedimint-bot

**Approved by (recorded approvals):** @fedimint-bot

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 29 August 2026, before this window.

**Next:** None — merged.



#### [#9268 — chore(lint): prefer less-than comparisons for simple values](https://github.com/fedimint/fedimint/pull/9268)

**Author:** @dpc
**Reviewers:** @elsirion, @fedimint-tau
**Approved by (recorded approvals):** @elsirion

**What was done this week:** The routine less-than-comparison lint cleanup received approval and merged.
**Current status:** Merged November 11.
**Next:** None — merged.


#### [#9269 — chore(lint): warn about silent Result discards](https://github.com/fedimint/fedimint/pull/9269)

**Author:** @dpc

**Reviewers:** @fedimint-bot, @fedimint-tau

**What was done this week:** The advisory lint cleanup was closed and republished on current master as requested, retaining the warning rule and twelve explicit-discard substitutions. [Discussion/review](https://github.com/fedimint/fedimint/pull/9269#issuecomment-6849050755).

**Current status:** Closed unmerged here; replacement #9517 merged this week, completing the routine lint maintenance.

**Next:** None — merged via #9517.



#### [#9295 — chore(deps): bump iroh-next to 1.3.0](https://github.com/fedimint/fedimint/pull/9295)

**Author:** @joschisan

**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-bot

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 7 October 2026, before this window.

**Next:** None — merged.



#### [#9314 — perf(server): wake transaction submissions from watch channels](https://github.com/fedimint/fedimint/pull/9314)

**Author:** @joschisan

**Reviewers:** @elsirion, @fedimint-tau

**Approved by (recorded approvals):** @elsirion

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 8 October 2026, before this window.

**Next:** None — merged.



#### [#9315 — perf(eventlog): seek the ordering scan past already-ordered events](https://github.com/fedimint/fedimint/pull/9315)

**Author:** @joschisan

**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-bot, @fedimint-tau

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 12 October 2026, before this window.

**Next:** None — merged.



#### [#9333 — chore(deps): bump getrandom from 0.3.3 to 0.4.2](https://github.com/fedimint/fedimint/pull/9333)

**Author:** @dependabot[bot].
**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau, @m1sterc001guy.
**Approved by (recorded approvals):** @dpc.

**What was done this week:** Recorded approval of the routine getrandom dependency update. [Review](https://github.com/fedimint/fedimint/pull/9333#pullrequestreview-5832987626)

**Current status:** Open; recorded approval is not a statement of current-head readiness.

**Next:** Suggested: resolve remaining checks/review requirements before merging.


#### [#9334 — chore(deps): bump tempfile from 3.20.0 to 3.27.0](https://github.com/fedimint/fedimint/pull/9334)

**Author:** @dependabot[bot].
**Reviewers:** @fedimint-tau.

**What was done this week:** Enabled auto-merge on the routine tempfile dependency update.

**Current status:** Open; auto-merge configuration does not establish merge readiness.

**Next:** Suggested: resolve remaining checks/review requirements before merging.


#### [#9342 — perf(rocksdb): size the block cache to hold index blocks](https://github.com/fedimint/fedimint/pull/9342)

**Author:** @joschisan

**Reviewers:** @dpc, @fedimint-bot, @fedimint-tau

**Approved by (recorded approvals):** @dpc, @fedimint-bot, @fedimint-tau

**What was done this week:** Only deletion of the old PR branch was observed.

**Current status:** Merged on 12 October 2026, before this window.

**Next:** None — merged.



#### [#9348 — Feature:Periodic rebalancing of e-cash notes](https://github.com/fedimint/fedimint/pull/9348)

**Author:** @nzubepolycap-hub.
**Reviewers:** @fedimint-tau, @nzubepolycap-hub.

**What was done this week:** Received a brief positive submitted review, without a substantive new implementation update or resolution of earlier findings. [Review](https://github.com/fedimint/fedimint/pull/9348#pullrequestreview-5840203267) [Review](https://github.com/fedimint/fedimint/pull/9348#pullrequestreview-5656412546)

**Current status:** Open; an earlier source review raised compilation, compatibility and recovery concerns. The brief new comment does not establish that they are resolved.

**Next:** Suggested: reconcile the earlier findings against the current head and complete integration verification.


#### [#9362 — build: disable release debuginfo](https://github.com/fedimint/fedimint/pull/9362)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Only labels and cross-references were observed this week; the release-debuginfo change itself merged earlier.
**Current status:** Merged November 2, before this activity window.
**Next:** None — merged.


#### [#9368 — docs(walletv2): explain why the pending-stack assert is unreachable](https://github.com/fedimint/fedimint/pull/9368)

**Author:** @joschisan

**Reviewers:** @elsirion, @fedimint-tau

**Approved by (recorded approvals):** @elsirion, @fedimint-tau

**What was done this week:** The documentation-only explanation of the wallet recovery assertion received review and merged.

**Current status:** Merged on 9 November 2026; no runtime behavior changed.

**Next:** None — merged.



#### [#9391 — feat: ROAST with BIP445](https://github.com/fedimint/fedimint/pull/9391)

**Author:** @m1sterc001guy

**What was done this week:** A force-push and cross-reference were observed; retained events do not establish substantive progress this week.
**Current status:** Open.
**Next:** Unknown — needs maintainer clarification.


#### [#9403 — refactor(devimint): migrate backward-compatible module CLI calls](https://github.com/fedimint/fedimint/pull/9403)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Merged the routine migration of 11 devimint CLI calls to module commands supported by the backward-compatibility matrix.
**Current status:** Merged November 10; this is partial progress on #8644, not its resolution.
**Next:** Suggested: track remaining CLI migration under #8644.


#### [#9438 — chore: bump releases/v0.13 to v0.13.1-alpha](https://github.com/fedimint/fedimint/pull/9438)

**Author:** @elsirion.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Merged the routine release-branch version advance to v0.13.1-alpha.

**Current status:** Merged November 10.

**Next:** None — merged.


#### [#9439 — chore(ci): test against v0.13.0](https://github.com/fedimint/fedimint/pull/9439)

**Author:** @elsirion
**Reviewers:** @dpc, @fedimint-tau
**Approved by (recorded approvals):** @dpc, @fedimint-tau

**What was done this week:** The routine CI matrix addition for v0.13.0 received approval and merged.
**Current status:** Merged November 13.
**Next:** None — merged.


#### [#9440 — fix(lnv2-tests): skip direct HTLC below v0.14.0-alpha](https://github.com/fedimint/fedimint/pull/9440)

**Author:** @SeekerErebus
**Reviewers:** @fedimint-tau
**Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** Reviewed the compatibility test gate that skips direct-HTLC testing for release clients lacking the commands. [Discussion/review](https://github.com/fedimint/fedimint/pull/9440#pullrequestreview-5887220843).
**Current status:** Open; recorded approval is present, but merging remains pending.
**Next:** Maintainer merge action.


#### [#9475 — chore(core): replace vendored format_hex with hex-conservative](https://github.com/fedimint/fedimint/pull/9475)

**Author:** @Christopherdominic

**Reviewers:** @dpc, @fedimint-tau

**What was done this week:** The vendored hex-formatting cleanup was re-reviewed after its precision regression was fixed; source review passed. [Discussion/review](https://github.com/fedimint/fedimint/pull/9475#pullrequestreview-5913506348).

**Current status:** Open. The earlier approval was dismissed; later source-review comments are not recorded approvals.

**Next:** A maintainer should enqueue the cleanup after confirming required checks.



#### [#9478 — chore(deps): bump rcgen from 0.13.2 to 0.14.10](https://github.com/fedimint/fedimint/pull/9478)

**Author:** @dependabot[bot].
**Reviewers:** @fedimint-bot, @fedimint-tau.

**What was done this week:** Closed the standalone rcgen dependency bump after publishing a consumer-compatible replacement. [Discussion](https://github.com/fedimint/fedimint/pull/9478#issuecomment-6753403939)

**Current status:** Closed unmerged; replacement #9494 subsequently merged.

**Next:** None — replacement merged.


#### [#9479 — chore(deps): bump opentelemetry-otlp from 0.28.0 to 0.33.1](https://github.com/fedimint/fedimint/pull/9479)

**Author:** @dependabot[bot].
**Reviewers:** @fedimint-bot, @fedimint-tau.

**What was done this week:** Closed the routine standalone OpenTelemetry dependency bump in favor of the existing coordinated replacement. [Discussion](https://github.com/fedimint/fedimint/pull/9479#issuecomment-6753468923) [Merged replacement/backport](https://github.com/fedimint/fedimint/pull/9336)

**Current status:** Closed unmerged; replacement #9336 merged November 12.

**Next:** None — replacement merged.


#### [#9483 — fix(client): heal a cached api version set that lacks supported modules](https://github.com/fedimint/fedimint/pull/9483)

**Author:** @Atishyy27

**Reviewers:** @fedimint-bot

**Approved by (recorded approvals):** @fedimint-bot

**What was done this week:** The only observed activity was a maintainer request for review focused on unintended consequences; no completed review in this window was retained. [Discussion/review](https://github.com/fedimint/fedimint/pull/9483#issuecomment-6904041503).

**Current status:** Open. An older recorded approval exists, but it does not establish current-head readiness.

**Next:** Review the cache-healing change for unintended consequences.



#### [#9485 — fix(ci): replace retired macOS 14 runners](https://github.com/fedimint/fedimint/pull/9485)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Requested and delivered the routine retired-macOS-runner backports #9501 and #9502 after automatic backporting failed. [Discussion/review](https://github.com/fedimint/fedimint/pull/9485#issuecomment-6776422469).
**Current status:** The original change merged November 8 before this window; both release backports are now merged.
**Next:** None — backports merged.


#### [#9489 — docs(agents): add stale GitHub issue triage skill](https://github.com/fedimint/fedimint/pull/9489)

**Author:** @dpc.
**Reviewers:** @fedimint-tau.
**Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** Merged agent guidance for evidence-based stale-issue triage.

**Current status:** Merged November 9; instructions only, not an issue-triage implementation.

**Next:** None — merged.


#### [#9490 — docs: link directly to the Fedimint Discord invite](https://github.com/fedimint/fedimint/pull/9490)

**Author:** @fedimint-tau.

**What was done this week:** Closed a documentation-only proposal to replace the community redirect with a direct Discord invite. [Discussion](https://github.com/fedimint/fedimint/pull/9490#issuecomment-6751545560)

**Current status:** Closed unmerged; maintainers explicitly want to retain the redirect.

**Next:** @elsirion to fix the existing redirect when available.


#### [#9501 — [Backport releases/v0.13] fix(ci): replace retired macOS 14 runners](https://github.com/fedimint/fedimint/pull/9501)

**Author:** @fedimint-tau
**Reviewers:** @elsirion
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Backported the three retired macOS runner-label replacements to releases/v0.13.
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9502 — [Backport releases/v0.12] fix(ci): replace retired macOS 14 runners](https://github.com/fedimint/fedimint/pull/9502)

**Author:** @fedimint-tau
**Reviewers:** @elsirion
**Approved by (recorded approvals):** @elsirion

**What was done this week:** Backported the three retired macOS runner-label replacements to releases/v0.12.
**Current status:** Merged November 10.
**Next:** None — merged.


#### [#9504 — chore(nix): stop installing public skills in the project](https://github.com/fedimint/fedimint/pull/9504)

**Author:** @dpc

**What was done this week:** The skills-installation removal was closed after a scope correction; discussion redirected the routine input update to #9505 while preserving the selected Linked Specs skills. [Discussion/review](https://github.com/fedimint/fedimint/pull/9504#issuecomment-6780060330).
**Current status:** Closed unmerged; #9505 is merged, but the broader removal proposed here was not adopted.
**Next:** None — the corrected input-only follow-up merged.


#### [#9505 — chore(nix): update linked-specs skills input](https://github.com/fedimint/fedimint/pull/9505)

**Author:** @fedimint-tau
**Reviewers:** @dpc
**Approved by (recorded approvals):** @dpc

**What was done this week:** Updated only the Linked Specs skills input while retaining the installer and its selected skills.
**Current status:** Merged November 11.
**Next:** None — merged.

#### [#9513 — fix(devimint): make distinct ldk ports test pure and add portalloc timing](https://github.com/fedimint/fedimint/pull/9513)

**Author:** @afurious

**Reviewers:** @dpc

**What was done this week:** Maintainer review declined additional port-allocation changes and requested removal of the low-value LDK port-export test instead. [Discussion/review](https://github.com/fedimint/fedimint/pull/9513#issuecomment-6847969763).

**Current status:** Closed unmerged. Only the narrower test removal landed through #9515; the broader timing/default-derive proposal did not land.

**Next:** None — closed; narrower test removal merged in #9515.



#### [#9515 — test(devimint): remove low-value LDK port export test](https://github.com/fedimint/fedimint/pull/9515)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Removed the low-value LDK port-export test at the maintainer’s request, without production changes.

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9517 — chore(lint): warn about silent Result discards](https://github.com/fedimint/fedimint/pull/9517)

**Author:** @fedimint-tau

**Reviewers:** @dpc, @m1sterc001guy

**Approved by (recorded approvals):** @dpc, @m1sterc001guy

**What was done this week:** Added an advisory warning for silent Result discards and made the existing intentional discards explicit, replacing #9269.

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9520 — fix(deps): update quinn-udp to 0.5.16](https://github.com/fedimint/fedimint/pull/9520)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Updated the locked quinn-udp selection from 0.5.13 to 0.5.16 without manifest or dependency-edge changes. [Discussion/review](https://github.com/fedimint/fedimint/pull/9520#issuecomment-6869777737).

**Current status:** Merged on 15 November 2026. The author reported focused checks passing but the full service test run timing out.

**Next:** None — merged.



#### [#9522 — chore(deps): bump async-lock from 3.4.2 to 3.5.0](https://github.com/fedimint/fedimint/pull/9522)

**Author:** @dependabot[bot]

**Reviewers:** @dpc, @fedimint-tau

**Approved by (recorded approvals):** @dpc

**What was done this week:** Updated async-lock from 3.4.2 to 3.5.0; source review found no actionable findings or protocol/persistence change. [Discussion/review](https://github.com/fedimint/fedimint/pull/9522#pullrequestreview-5902113859).

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9526 — chore(nix): flake.lock update](https://github.com/fedimint/fedimint/pull/9526)

**Author:** @github-actions[bot]

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Performed the scheduled update of unpinned Nix flake inputs, leaving pinned inputs excluded.

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9528 — [Backport releases/v0.12] docs: drop the dead Nodana hosting link](https://github.com/fedimint/fedimint/pull/9528)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Backported removal of the dead Nodana hosting link to v0.12.

**Current status:** Merged on 15 November 2026.

**Next:** None — merged.



#### [#9529 — [Backport releases/v0.12] fix(deps): update quinn-udp to 0.5.16](https://github.com/fedimint/fedimint/pull/9529)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Backported the quinn-udp 0.5.16 lockfile selection to v0.12 as a standalone update.

**Current status:** Merged on 15 November 2026. The author explicitly limited validation claims; the retained checks do not establish updated-package execution or a full CI pass.

**Next:** None — merged.



#### [#9530 — [Backport releases/v0.12] fix(deps): backport three dependency selections](https://github.com/fedimint/fedimint/pull/9530)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Backported the ctutils, libz-sys and zstd-sys dependency selections from #9492 without manifest or dependency-edge changes.

**Current status:** Merged on 15 November 2026; focused validation did not establish full service or cross-platform coverage.

**Next:** None — merged.



#### [#9531 — [Backport releases/v0.12] fix(deps): update quinn-proto to 0.11.19](https://github.com/fedimint/fedimint/pull/9531)

**Author:** @fedimint-tau

**Reviewers:** @dpc

**Approved by (recorded approvals):** @dpc

**What was done this week:** Backported the quinn-proto 0.11.19 lockfile selection from #9346 to v0.12.

**Current status:** Merged on 14 November 2026. The updated optional package was inactive in the inspected release graph, so workspace tests did not execute it.

**Next:** None — merged.

## Issues

### done

#### [#3080 — Remove `modules_json` from `ServerConfigConsensus`](https://github.com/fedimint/fedimint/issues/3080)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/3080#issuecomment-6881160618) confirmed that #5365 had removed the field and redundant configuration plumbing in May 2024; the issue was closed this week. The triage confirmed a historical fix, not a new implementation.
- **Current status:** Closed as completed.
- **Next:** None — resolved.


#### [#9005 — ci: closure-size check silently skips itself, and measures the wrong thing](https://github.com/fedimint/fedimint/issues/9005)

- **What was done this week:** [#9503](https://github.com/fedimint/fedimint/pull/9503) merged November 12, correcting release closure-size measurement and failing when the size cannot be read; the issue was closed.
- **Current status:** Closed as completed, with the linked fix merged.
- **Next:** None — resolved.


#### [#9378 — iroh-next port mapper raises the Local Network prompt on iOS](https://github.com/fedimint/fedimint/issues/9378)

- **What was done this week:** [#9377](https://github.com/fedimint/fedimint/pull/9377), disabling iroh-next port mapping on iOS, merged November 10; the issue was closed.
- **Current status:** Closed as completed, with the linked fix merged.
- **Next:** None — resolved.


#### [#9506 — fedimintd v0.13.0 panics at startup (rustls CryptoProvider) when both bitcoind and esplora backends are configured](https://github.com/fedimint/fedimint/issues/9506)

- **What was done this week:** A startup regression with combined bitcoind/HTTPS Esplora configuration was reported. [#9509](https://github.com/fedimint/fedimint/pull/9509) merged November 12, installing the crypto provider before bitcoind instantiation; the issue was closed.
- **Current status:** Closed as completed, with the linked fix merged.
- **Next:** None — resolved.

### updated

#### [#559 — BOLT 12](https://github.com/fedimint/fedimint/issues/559)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/559#issuecomment-6756540404) distinguished the existing recurring-payment framework and gateway offers from unfinished BOLT12 client receiving.
- **Current status:** Open; the triage points to #6223 for implementation tracking.
- **Next:** Suggested in triage: clarify whether this issue should retain the recurring-payment/federation-signed-invoice design discussion while #6223 tracks implementation.


#### [#761 — Schnorr signature support (with ROAST)](https://github.com/fedimint/fedimint/issues/761)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/761#issuecomment-6756540988) confirmed that the inspected wallet still used P2WSH/ECDSA rather than threshold Schnorr/ROAST and identified the implementation proposals.
- **Current status:** Open; this week's triage did not establish completion.
- **Next:** Suggested in triage: retain the broader tracker and revisit it when implementation lands.


#### [#2190 — notification endpoints cleanup](https://github.com/fedimint/fedimint/issues/2190)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/2190#issuecomment-6756541606) narrowed the remaining API-consistency problem to Lightning's separate waiting/non-waiting endpoints and their client usage.
- **Current status:** Open; historical transaction/output API changes do not resolve the remaining cleanup.
- **Next:** Suggested in triage: update the checklist for Lightning endpoint/client consolidation, or document compatibility reasons for retaining both forms.


#### [#2209 — Document our dynamic dispatch system](https://github.com/fedimint/fedimint/issues/2209)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/2209#issuecomment-6756542193) located the existing dispatch macros and module wrappers but did not find a consolidated module-author explanation.
- **Current status:** Open; the documentation gap remains.
- **Next:** Suggested in triage: write a short guide connecting static traits, object-safe `I*` traits, `Dyn*` wrappers, and module-instance decoding.


#### [#2274 — `devimint` can stop / start child processes](https://github.com/fedimint/fedimint/issues/2274)

- **What was done this week:** [Source inspection](https://github.com/fedimint/fedimint/issues/2274#issuecomment-6881152389) distinguished internal guardian controls from the still-missing manual per-child CLI workflow and identified #8543 as targeting that gap.
- **Current status:** Open; the triage was not runtime validation.
- **Next:** Suggested in triage: pursue the proposed CLI work, then verify the individual-process workflow before closing.


#### [#2610 — Tor Support Tracking Issue](https://github.com/fedimint/fedimint/issues/2610)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/2610#issuecomment-6881156155) separated the previously landed MVP from this tracker's broader transport-policy checklist.
- **Current status:** Open; the review did not establish full checklist completion or new runtime/privacy validation.
- **Next:** Suggested in triage: refresh the checklist and decide the scope of remaining isolation and onion-invite requirements.


#### [#2644 — API Naming standardization](https://github.com/fedimint/fedimint/issues/2644)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/2644#issuecomment-6881153912) confirmed mixed noun-style and verb-led endpoint names and distinguished naming cleanup from API documentation.
- **Current status:** Open.
- **Next:** Suggested in triage: inventory endpoints alongside #6699, agree on conventions and exceptions, and plan compatibility/deprecation for public renames.


#### [#2697 — Transactions with more than 255 outputs fail](https://github.com/fedimint/fedimint/issues/2697)

- **What was done this week:** [Source-based triage](https://github.com/fedimint/fedimint/issues/2697#issuecomment-6881167860) confirmed that the historical client RPC concurrency workaround remains, distinguished it from encoded transaction size, and identified regression validation as the remaining question.
- **Current status:** Open; the triage did not run a reproduction or establish equivalent test coverage.
- **Next:** Suggested in triage: validate across the original output-count boundary, or identify existing equivalent coverage, before closing.


#### [#8313 — Periodic rebalancing of e-cash notes](https://github.com/fedimint/fedimint/issues/8313)

- **What was done this week:** [Maintainer guidance](https://github.com/fedimint/fedimint/issues/8313#issuecomment-6847655543) cautioned external contributors that unresolved design questions and papercuts make agreement difficult.
- **Current status:** Open; design questions remain.
- **Next:** Unknown — needs maintainer clarification.


#### [#8968 — client: a failed module recovery never retries — client stays stuck until process restart](https://github.com/fedimint/fedimint/issues/8968)

- **What was done this week:** [Discussion](https://github.com/fedimint/fedimint/issues/8968#issuecomment-6822760256) distinguished the already-landed failure reporting/reopen behavior from a possible in-process retry.
- **Current status:** Open; the retry contract remains undecided in the retained discussion.
- **Next:** Clarify whether recovery should retry in-process with networking backoff or whether reopening the client is the intended path.


#### [#9099 — Mint input refund recovery can terminate without restoring recoverable notes](https://github.com/fedimint/fedimint/issues/9099)

- **What was done this week:** A [November 9 source/status check](https://github.com/fedimint/fedimint/issues/9099#issuecomment-6747599281) found that both mint versions still had recovery gaps and advised against closing. The timeline later linked [#9497](https://github.com/fedimint/fedimint/pull/9497), a mint-v2 refund/recovery proposal.
- **Current status:** Open; no completion is established. The November 9 check was not a runtime test and its description of #9285 as open was historical: that proposal is now closed in the retained timeline.
- **Next:** Suggested: establish and verify recovery completion for both mint versions before closing; the retained issue discussion does not establish a complete resolution.


#### [#9282 — CI: guardian_metadata_test flakes with LNv2 over iroh during shutdown](https://github.com/fedimint/fedimint/issues/9282)

- **What was done this week:** [A new analysis](https://github.com/fedimint/fedimint/issues/9282#issuecomment-6917100942) attributed the flake to gateway runtime ownership/shutdown and ungraceful Iroh endpoint drops, proposing runtime handles, task joining, and explicit endpoint closure.
- **Current status:** Open; the reported diagnosis and proposed fixes do not establish a landed resolution.
- **Next:** Suggested in the analysis: implement and validate the proposed shutdown changes.


#### [#9447 — CI: devimint global_vars_export_distinct_ldk_ports timed out in merge queue](https://github.com/fedimint/fedimint/issues/9447)

- **What was done this week:** [A new analysis](https://github.com/fedimint/fedimint/issues/9447#issuecomment-6821059453) attributed the timeout to real port allocation and shared-lock/disk contention inside an environment-export test.
- **Current status:** Open; the diagnosis proposes a pure mapping test, with allocation batching and timing diagnostics as additional ideas.
- **Next:** Suggested in the analysis: decouple the environment-export assertion from live port allocation and validate the fix.


#### [#9461 — Client cannot route all traffic through Tor: iroh, HTTP gateways and pkarr bypass the `tor` feature](https://github.com/fedimint/fedimint/issues/9461)

- **What was done this week:** [Discussion](https://github.com/fedimint/fedimint/issues/9461#issuecomment-6847961633) noted uncertain implementation bandwidth and a longer-term preference for the modern Iroh stack. [A clarification](https://github.com/fedimint/fedimint/issues/9461#issuecomment-6849044955) identified the existing legacy transport fork and distinguished it from the requested Tor work.
- **Current status:** Open; the legacy fork adoption does not implement this proposal.
- **Next:** Unknown — needs maintainer clarification on scope and implementation capacity.


#### [#9510 — Consensus stalls permanently when 2 forkers leave fewer than threshold honest creators; forks are unguarded and invisible in status](https://github.com/fedimint/fedimint/issues/9510)

- **What was done this week:** A new issue reported a consensus-liveness failure and gaps in restart safeguards and status visibility, with a reproduction and related observability work linked in the issue.
- **Current status:** Open; no resolution is established in the retained discussion.
- **Next:** Unknown — needs maintainer clarification.

### abandoned

#### [#2262 — DB Notification system should detect shutdown and fail the call](https://github.com/fedimint/fedimint/issues/2262)

- **What was done this week:** Triage led to a shutdown-aware wait proposal, but [the maintainer declined the added complexity and closed the issue](https://github.com/fedimint/fedimint/issues/2262#issuecomment-6758551510), preferring migration away from database-key waits. [Follow-up](https://github.com/fedimint/fedimint/issues/2262#issuecomment-6758727084) identified #9400 as the direct replacement tracker and #9392 as related.
- **Current status:** Closed without implementing the proposed shutdown-aware workaround; the closure discussion supports this classification despite the completed state label.
- **Next:** Follow the logical-notification replacement work in #9400 rather than adding this workaround.

### unimportant

#### [#9319 — Release v0.13](https://github.com/fedimint/fedimint/issues/9319)

- **What was done this week:** The tracker received cross-references, including the [startup regression report #9506](https://github.com/fedimint/fedimint/issues/9506), and commit references. No substantive in-window discussion or independently evidenced checklist edit was observed.
- **Current status:** Open; these references do not establish release-checklist completion.
- **Next:** Unknown — needs maintainer clarification.
