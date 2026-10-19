# Week summary: 19 October, 2026

- Repository: [fedimint/fedimint](https://github.com/fedimint/fedimint)
- Activity window (UTC): 2026-10-11T21:00:58Z <= time < 2026-10-19T13:00:58Z
- Lookback: 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- Generated (UTC): 2026-10-19T13:14:25Z
- Current item statuses checked (UTC): 2026-10-19T13:04:29.909738Z through 2026-10-19T13:06:18.590716Z; the two referenced replacement/original PRs were checked afterward during this run.
- Coverage: **59 pull requests and 8 issues** with observed activity, from 59 PRs and 8 issues discovered by all-state recent-updated searches with no upper updated cutoff. Neither search reached its 150-item cap. All 67 candidates were inspected; none were left uninspected. Two additional PR details were checked solely to resolve closure context, not to expand discovery.
- Sources and bounds: complete timestamped timelines and current details for all 67 candidates, including available discussion/review bodies; creation timestamps where appropriate. No failed requests, unresolved capture failures, retries, or collection-budget stops. The ledger charges 156 estimated API requests, including conservative discovery allowances.
- Limitations: this is a bounded recent-development report, not an exhaustive activity ledger. Old non-updated reference-only events, search-indexing delays, deleted/inaccessible activity, and unavailable edit/push history may be missed. Current descriptions provide context, not proof of when every code change was pushed. Review and test claims below are attributed to their evidence; this report did not rerun builds or infer merge readiness from old approvals.
- Classification totals: PRs — 19 done, 29 updated, 5 abandoned, 6 unimportant. Issues — 1 done, 7 updated, 0 abandoned, 0 unimportant.

## Overview

- **Landed:** guardian availability reporting; WalletV2 progress, fee-preview, and atomic event/operation fixes; MintV2 Notes-tab repair; database/event-log optimizations; safer Devimint/load-test behavior; and CLI/Devimint refactors paired with the new absolute complexity ceiling.
- **Still in progress:** gateway recovery/backport review, overflow and mixed-version error handling, Taproot/ROAST wallets, compact guardian UI, release debuginfo/closure alternatives, and several client recovery fixes. A passing review does not imply that a later force-pushed head is approved.
- **Operational follow-up:** open trackers cover WalletV2/peer-availability timeouts, Nix installer Node-24 failures, possible Iroh runtime blocking, and runner contention. The report distinguishes proposed mitigations from verified fixes.

## Pull requests

### done

#### [#9093 — feat(walletv2): Walletv2 Mempool and Confirmation Progress](https://github.com/fedimint/fedimint/pull/9093)

- **What was done this week:** Added Walletv2 mempool and pre-finality confirmation progress. Review refined partial/empty snapshot semantics and follow-up handling before final acceptance ([discussion](https://github.com/fedimint/fedimint/pull/9093#issuecomment-6130757310); [discussion](https://github.com/fedimint/fedimint/pull/9093#issuecomment-6131722989); [review](https://github.com/fedimint/fedimint/pull/9093#pullrequestreview-5507883900)).
- **Current status:** Merged October 14. Mempool reporting currently needs a Bitcoind-backed guardian; Esplora support is not included.
- **Next:** None — merged.

#### [#9163 — fix(devimint): preserve startup errors on marker failure](https://github.com/fedimint/fedimint/pull/9163)

- **What was done this week:** Reviewed and merged best-effort ERROR marker writing so a secondary marker-write failure no longer replaces the original devimint startup error ([review](https://github.com/fedimint/fedimint/pull/9163#pullrequestreview-5538807666)).
- **Current status:** Merged October 15.
- **Next:** None — merged.

#### [#9164 — fix(fuzz): measure partial decoding consumption](https://github.com/fedimint/fedimint/pull/9164)

- **What was done this week:** Reviewed and merged the fuzz-oracle correction to measure each successful decoder's consumed prefix rather than the entire supplied slice, with trailing-input/oversize regressions ([review](https://github.com/fedimint/fedimint/pull/9164#pullrequestreview-5537878657)).
- **Current status:** Merged on 15 October; production decoders and decode limits are unchanged.
- **Next:** None — merged.

#### [#9169 — fix(devimint): reject overflowing explicit gateway port ranges](https://github.com/fedimint/fedimint/pull/9169)

- **What was done this week:** Refreshed and reviewed checked gateway port derivation, rejecting explicit bases above 65527 before initialization while leaving automatic allocation unchanged ([review](https://github.com/fedimint/fedimint/pull/9169#pullrequestreview-5552027870)).
- **Current status:** Merged October 16.
- **Next:** None — merged.

#### [#9171 — fix(load-test): fail canceled invoice receives](https://github.com/fedimint/fedimint/pull/9171)

- **What was done this week:** Reviewed and merged the load-test receive-result fix: canceled receives now fail instead of reporting success; an early stream end also returns a defensive error ([review](https://github.com/fedimint/fedimint/pull/9171#pullrequestreview-5537935299); [review](https://github.com/fedimint/fedimint/pull/9171#pullrequestreview-5537937096)).
- **Current status:** Merged on 15 October; claimed receives retain success-metric ordering.
- **Next:** None — merged.

#### [#9262 — refactor(bitcoin-rpc): avoid hybrid constructor chain identity probes](https://github.com/fedimint/fedimint/pull/9262)

- **What was done this week:** Reassessed and approved removing the hybrid Bitcoin-RPC constructor's one-time chain-identity probes, with explicit documentation of faulty-backend and local-wallet limits ([review](https://github.com/fedimint/fedimint/pull/9262#pullrequestreview-5536258895); [review](https://github.com/fedimint/fedimint/pull/9262#pullrequestreview-5536260929)).
- **Current status:** Merged on 15 October; lazy identity lookup and downstream network/readiness checks remain.
- **Next:** None — merged.

#### [#9267 — chore(lint): warn on formatted push_str inside for loops](https://github.com/fedimint/fedimint/pull/9267)

- **What was done this week:** Merged the advisory ast-grep rule warning about formatted string appends in for loops, with rule-fixture testing in GitHub and SelfCI lint jobs.
- **Current status:** Merged October 16; the warning remains advisory.
- **Next:** None — merged.

#### [#9315 — perf(eventlog): seek the ordering scan past already-ordered events](https://github.com/fedimint/fedimint/pull/9315)

- **What was done this week:** Advanced event-log scans past old tombstones while retaining periodic full scans; fixed notification-driven postponement of the full-scan deadline and added a regression test ([discussion](https://github.com/fedimint/fedimint/pull/9315#issuecomment-6123069184); [review](https://github.com/fedimint/fedimint/pull/9315#pullrequestreview-5489983695)).
- **Current status:** Merged October 12 after follow-up review confirmed the deadline fix.
- **Next:** None — merged.

#### [#9316 — perf(mintv2-client): read spendable notes with their signature undecoded](https://github.com/fedimint/fedimint/pull/9316)

- **What was done this week:** Completed the MintV2 optimization that reads stored spendable-note signatures as encoded bytes and decodes only selected notes, avoiding repeated full-table curve-point checks ([review](https://github.com/fedimint/fedimint/pull/9316#pullrequestreview-5490765353)).
- **Current status:** Merged October 12.
- **Next:** None — merged.

#### [#9338 — fix(walletv2-client): commit an operation and its event together](https://github.com/fedimint/fedimint/pull/9338)

- **What was done this week:** Re-reviewed the Walletv2 operation/event atomic-commit fix; the follow-up review confirmed the prior blocker resolved ([review](https://github.com/fedimint/fedimint/pull/9338#pullrequestreview-5490264968)).
- **Current status:** Merged October 12. Operation submission and payment-event logging now share a database transaction.
- **Next:** None — merged.

#### [#9342 — perf(rocksdb): size the block cache to hold index blocks](https://github.com/fedimint/fedimint/pull/9342)

- **What was done this week:** Resized and unsharded RocksDB's bounded block cache so large index blocks can remain cached instead of being repeatedly read and decoded ([review](https://github.com/fedimint/fedimint/pull/9342#pullrequestreview-5490102917)).
- **Current status:** Merged October 12; the review did not independently measure performance or RSS.
- **Next:** Nonblocking follow-up: characterize warm RSS and concurrent workloads on memory-constrained clients and multi-database gateways.

#### [#9343 — docs: drop the dead Nodana hosting link](https://github.com/fedimint/fedimint/pull/9343)

- **What was done this week:** Removed the dead Nodana hosting link that was causing the repository's Markdown link check to fail across pushes and pull requests ([review](https://github.com/fedimint/fedimint/pull/9343#pullrequestreview-5493250453)).
- **Current status:** Merged October 12.
- **Next:** None — merged.

#### [#9346 — chore: update quinn-proto to fix audit](https://github.com/fedimint/fedimint/pull/9346)

- **What was done this week:** Updated quinn-proto to 0.11.19 to address advisories blocking audit. Review supported the version choice but explicitly left an upstream source/provenance evidence gap ([review](https://github.com/fedimint/fedimint/pull/9346#pullrequestreview-5495157164)).
- **Current status:** Merged October 12; the cited review did not independently establish full audit success.
- **Next:** Suggested: complete the independent upstream source/provenance review identified in the review.

#### [#9349 — feat: report how available each guardian has been](https://github.com/fedimint/fedimint/pull/9349)

- **What was done this week:** Implemented guardian availability observation, aggregation, API, and CLI reporting. Review led to corrected coverage filtering and explicit one-sided guarantees when reports are incomplete ([discussion](https://github.com/fedimint/fedimint/pull/9349#issuecomment-6164632846); [review](https://github.com/fedimint/fedimint/pull/9349#pullrequestreview-5515555484); [discussion](https://github.com/fedimint/fedimint/pull/9349#issuecomment-6178772270)).
- **Current status:** Merged October 14. The requested compact guardian UI follow-up is open as #9354.
- **Next:** Review the separate UI follow-up #9354.

#### [#9350 — fix: MintV2 Notes tab in Gateway](https://github.com/fedimint/fedimint/pull/9350)

- **What was done this week:** Fixed the gateway Notes tab for MintV2 federations. Follow-up review corrected selection to the Bitcoin-denominated primary MintV2 module ([review](https://github.com/fedimint/fedimint/pull/9350#pullrequestreview-5506278647)).
- **Current status:** Merged October 14; linked issue #9347 is closed.
- **Next:** None — merged.

#### [#9351 — fix(gateway): Gateway Walletv2 Peg Out Fee estimation](https://github.com/fedimint/fedimint/pull/9351)

- **What was done this week:** Corrected Walletv2 gateway peg-out fee previews to include quoted federation fees and the fixed transaction weight; added waiting for withdrawal change before returning an updated balance ([review](https://github.com/fedimint/fedimint/pull/9351#pullrequestreview-5522990152)).
- **Current status:** Merged October 14 after follow-up review confirmed the overflow and change-settlement handling.
- **Next:** None — merged.

#### [#9357 — fix: update rustls and document legacy audit applicability](https://github.com/fedimint/fedimint/pull/9357)

- **What was done this week:** Updated rustls to 0.23.46 to address four advisories and documented narrowly assessed applicability exceptions for two unpatched legacy-line advisories ([review](https://github.com/fedimint/fedimint/pull/9357#pullrequestreview-5528843409)).
- **Current status:** Merged on 15 October; the modern-line minimum remains required, while legacy rustls 0.21 stays transitive.
- **Next:** None — merged.

#### [#9360 — fix: LNv2 lock handling of HOLD invoices](https://github.com/fedimint/fedimint/pull/9360)

- **What was done this week:** Added payment-hash locking to serialize duplicate LNv2 HOLD-invoice notifications; reviewed and merged on 15 October ([review](https://github.com/fedimint/fedimint/pull/9360#pullrequestreview-5537658211); [review](https://github.com/fedimint/fedimint/pull/9360#pullrequestreview-5537712494)).
- **Current status:** Merged; the lock prevents concurrent dispatch of the same invoice, rather than covering asynchronous settlement.
- **Next:** None — merged.

#### [#9364 — ci: replace complexity baseline with a ceiling and refactor top five](https://github.com/fedimint/fedimint/pull/9364)

- **What was done this week:** Replaced the large per-function complexity baseline with an absolute ceiling and refactored the five highest-complexity functions. Review documented the tradeoff: regressions below the ceiling are now allowed ([review](https://github.com/fedimint/fedimint/pull/9364#pullrequestreview-5555979394); [discussion](https://github.com/fedimint/fedimint/pull/9364#issuecomment-6260700672)).
- **Current status:** Merged October 19; the gate rejects scores strictly above 2862.
- **Next:** None — merged.

### updated

#### [#8561 — Opt-in Taproot and ROAST Wallets](https://github.com/fedimint/fedimint/pull/8561)

- **What was done this week:** The author supplied recovery-key parity fixes and a deterministic selected-signer stall regression; re-review found the earlier blockers resolved at that reviewed revision ([discussion](https://github.com/fedimint/fedimint/pull/8561#issuecomment-6126694931); [review](https://github.com/fedimint/fedimint/pull/8561#pullrequestreview-5493697994)).
- **Current status:** Open, not draft; several later force-pushes advanced the head beyond that review. The historical PASS is not current-head approval.
- **Next:** Suggested: review the latest head before deciding whether the consensus-critical wallet change can proceed.

#### [#9015 — fix(mint): validate decoded fee consensus](https://github.com/fedimint/fedimint/pull/9015)

- **What was done this week:** Re-review confirmed that mint v1/v2 fee-decoding regression tests had moved into standalone files. The proposal rejects schedules outside the constructor-supported domain ([review](https://github.com/fedimint/fedimint/pull/9015#pullrequestreview-5538731324)).
- **Current status:** Open; the source review passed but explicitly withheld approval because the accepted decoding domain narrows. A subsequent force-push means that review is not current-head validation.
- **Next:** Obtain maintainer review of the decoding-compatibility boundary and verify the refreshed head.

#### [#9018 — gateway: classify federation connectivity payout failures](https://github.com/fedimint/fedimint/pull/9018)

- **What was done this week:** Reworked connectivity failures around a durable pre-dispatch check while preserving retryable recovery for persisted payments. Re-review accepted the recovery, bounded HTTP-error parsing, and refund-finalization corrections ([review](https://github.com/fedimint/fedimint/pull/9018#pullrequestreview-5513963483); [review](https://github.com/fedimint/fedimint/pull/9018#pullrequestreview-5554226031)).
- **Current status:** Open; the October 16 source re-review found no remaining blockers but remained comment-only under the consensus-path approval rule.
- **Next:** Obtain human review and approval for the current proposal.

#### [#9140 — docs(server): document guardian P2P delivery limits](https://github.com/fedimint/fedimint/pull/9140)

- **What was done this week:** Reviewed the linked documentation of guardian P2P delivery/reconnection limits and the test-only LNURL recovery progress labels. Discussion clarified that production changes are comments, while the test labels are executable ([review](https://github.com/fedimint/fedimint/pull/9140#pullrequestreview-5554084585); [discussion](https://github.com/fedimint/fedimint/pull/9140#issuecomment-6225640502)).
- **Current status:** Open; source review passed, with human approval requested for the touched consensus-critical paths.
- **Next:** Obtain human review and approval; the diagnostic labels do not establish a recovery-timeout fix.

#### [#9148 — feat(gateway): Disable Swaps between federations](https://github.com/fedimint/fedimint/pull/9148)

- **What was done this week:** Received a passing source review of applying the receive-disable policy to federation swaps; the review also suggested deterministic synchronization instead of test sleeps ([review](https://github.com/fedimint/fedimint/pull/9148#pullrequestreview-5536525061)).
- **Current status:** Open; the branch was force-pushed after that review, so the earlier PASS is not current-head validation.
- **Next:** Suggested: verify the refreshed head; deterministic test synchronization remains an optional robustness improvement.

#### [#9167 — fix(devimint): await every running federation peer](https://github.com/fedimint/fedimint/pull/9167)

- **What was done this week:** Reviewed readiness checks requiring every expected-running guardian API to answer, in addition to the existing quorum query; deliberately stopped members stay excluded ([review](https://github.com/fedimint/fedimint/pull/9167#pullrequestreview-5538817042); [review](https://github.com/fedimint/fedimint/pull/9167#pullrequestreview-5538818555)).
- **Current status:** Open, not draft; the retained review and approval match the current head. This checks reachability, not equal heights or consensus catch-up.
- **Next:** Suggested: consider the optional command-boundary regression, then obtain maintainer merge disposition.

#### [#9170 — fix(load-test): reject overflowing note totals](https://github.com/fedimint/fedimint/pull/9170)

- **What was done this week:** Moved the load-test overflow fix to ready for review and received a passing source review of checked note-count multiplication before initialization ([review](https://github.com/fedimint/fedimint/pull/9170#pullrequestreview-5537940104)).
- **Current status:** Open. The branch was force-pushed after the reviewed revision; the retained review is not proof of current-head approval.
- **Next:** Suggested: verify the refreshed head and complete review of the existing u16 load-size boundary.

#### [#9172 — fix(bitcoind): load existing wallet during startup](https://github.com/fedimint/fedimint/pull/9172)

- **What was done this week:** Reviewed startup wallet handling that reuses an exactly named loaded Bitcoin Core wallet, loads an existing on-disk wallet, or creates an absent wallet; failures propagate ([review](https://github.com/fedimint/fedimint/pull/9172#pullrequestreview-5538814580); [review](https://github.com/fedimint/fedimint/pull/9172#pullrequestreview-5538816028)).
- **Current status:** Open, not draft; the retained review and approval match the current head. Coverage is helper/mock based, not live Bitcoin Core integration.
- **Next:** Suggested: obtain maintainer merge disposition; live constructor integration remains a possible validation follow-up.

#### [#9175 — refactor(core): require nonzero peer counts](https://github.com/fedimint/fedimint/pull/9175)

- **What was done this week:** Clarified zero-peer construction compatibility and reported coverage for empty broadcast-key maps and independent quorum expectations, addressing the points raised in discussion ([discussion](https://github.com/fedimint/fedimint/pull/9175#issuecomment-6221794427); [discussion](https://github.com/fedimint/fedimint/pull/9175#issuecomment-6221847446)).
- **Current status:** Open; the author says the refreshed proposal preserves positive-count APIs. Human review of consensus-adjacent empty-key handling remains.
- **Next:** Complete human review of the empty-key behavior and nonzero-count boundary.

#### [#9202 — fix(wallet-client): retry a deposit the Bitcoin backend cannot prove](https://github.com/fedimint/fedimint/pull/9202)

- **What was done this week:** The author explained how the direct monitor regression exercises an unrelated Bitcoin proof, verifies no claim marker is written, and succeeds after a valid response; requested re-review after the prior blocker fix ([discussion](https://github.com/fedimint/fedimint/pull/9202#issuecomment-6190702666)).
- **Current status:** Open, not draft; current-head review remains requested. The green-check claim is the author's report, not independently verified here.
- **Next:** Arrange review of the current head and the monitor-path regression.

#### [#9203 — fix(bitcoin-rpc): bound the hybrid startup chain identity probes](https://github.com/fedimint/fedimint/pull/9203)

- **What was done this week:** The author requested an explicit choice between bounding hybrid startup probes here and removing them in #9262 ([discussion](https://github.com/fedimint/fedimint/pull/9203#issuecomment-6190734435); [related work](https://github.com/fedimint/fedimint/pull/9262)).
- **Current status:** Still open, not draft, although the competing removal in #9262 subsequently merged on 15 October.
- **Next:** Suggested: reconcile this PR with merged #9262 and explicitly decide whether to close or repurpose it.

#### [#9266 — feature:pending tx cap is an assert! panics instead of erroring](https://github.com/fedimint/fedimint/pull/9266)

- **What was done this week:** Review clarified that the new encoded pending-cap errors can be undecodable by older clients, and requested mixed-version rejection coverage plus a concrete activation plan. The author acknowledged the decode issue and reported exploratory work not yet committed ([review](https://github.com/fedimint/fedimint/pull/9266#pullrequestreview-5513984821); [discussion](https://github.com/fedimint/fedimint/pull/9266#issuecomment-6180032196)).
- **Current status:** Open; the discussion does not establish a committed compatibility fix or completed mixed-version test.
- **Next:** Preserve a decodable terminal rejection or negotiate its representation, add the mixed-version test, and specify activation for existing federations.

#### [#9268 — chore(lint): prefer less-than comparisons for simple values](https://github.com/fedimint/fedimint/pull/9268)

- **What was done this week:** Reviewed the advisory comparison-style lint and operand reversals; source review found the changes behavior-preserving ([review](https://github.com/fedimint/fedimint/pull/9268#pullrequestreview-5552038213)).
- **Current status:** Open; human approval was requested because the changes touch consensus-critical paths.
- **Next:** Obtain human review and approval.

#### [#9269 — chore(lint): warn about silent Result discards](https://github.com/fedimint/fedimint/pull/9269)

- **What was done this week:** Discussion reaffirmed the advisory silent-Result-discard lint review and clarified that human approval is required for the touched consensus-critical paths ([discussion](https://github.com/fedimint/fedimint/pull/9269#issuecomment-6200758910)).
- **Current status:** Open; a later force-push means the reaffirmed review alone does not validate the current head.
- **Next:** Obtain human review of the refreshed head before merging.

#### [#9297 — fix(gateway): claim payment images at intake and harden LNv2 funding and LND payment paths (backport to v0.12) and bump to 0.12.2](https://github.com/fedimint/fedimint/pull/9297)

- **What was done this week:** Re-reviewed the v0.12 gateway backport and clarified that persisted-operation upgrade safety, not Rust source compatibility alone, is the remaining acceptance issue ([review](https://github.com/fedimint/fedimint/pull/9297#pullrequestreview-5553232219)).
- **Current status:** Open; the latest review still requests safe handling of operations persisted before upgrade.
- **Next:** Provide base-version persisted-state regression coverage or an enforceable safe rollout strategy that preserves already-started payments.

#### [#9298 — fix(gateway): LNv2 and LND payment-path fixes (backport to v0.11) and bump to 0.11.4](https://github.com/fedimint/fedimint/pull/9298)

- **What was done this week:** Re-reviewed the v0.11 gateway/LND backport and narrowed the acceptance request to fresh-dispatch orchestration coverage, withdrawing an earlier unconfirmed blocker ([review](https://github.com/fedimint/fedimint/pull/9298#pullrequestreview-5553239527)).
- **Current status:** Open; the latest review requests a focused regression test rather than only a predicate-level test.
- **Next:** Test that dispatch receives the refreshed nonzero budget, zero refuses fresh dispatch, and an already-started payment still resumes.

#### [#9311 — fix(client): handle arithmetic overflow in transaction builder balance calculation](https://github.com/fedimint/fedimint/pull/9311)

- **What was done this week:** Expanded the overflow regression tests to isolate all five checked additions and exact maximum-valid balances; re-review accepted the coverage ([discussion](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6149565956); [review](https://github.com/fedimint/fedimint/pull/9311#pullrequestreview-5520461179); [discussion](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6266004483)).
- **Current status:** Open. A later October 19 maintainer comment asks for failing tests to be fixed.
- **Next:** Fix the failing tests identified by the maintainer, then obtain the final review.

#### [#9312 — Feature:image is 2.5GB: clang/LLVM/gcc toolchain leaks into runtime closure](https://github.com/fedimint/fedimint/pull/9312)

- **What was done this week:** Reviewed the image-size/allocator proposal and identified build, persistence-compatibility, and retry-loop blockers. A separate allocator-preserving debug-reference cleanup was delivered as #9353 ([review](https://github.com/fedimint/fedimint/pull/9312#pullrequestreview-5521680949); [discussion](https://github.com/fedimint/fedimint/pull/9312#issuecomment-6176245159)).
- **Current status:** Open; the original broad PR still has reported blockers. The follow-up reports targeted validation, not a rebuilt arm64 image-size measurement.
- **Next:** Address the original PR's review findings and decide which remaining changes belong in this PR.

#### [#9317 — chore: bump master to v0.14.0-alpha](https://github.com/fedimint/fedimint/pull/9317)

- **What was done this week:** Discussion identified a direct-HTLC backcompat test gate that would admit v0.13 clients lacking the commands after the release branch split ([discussion](https://github.com/fedimint/fedimint/pull/9317#issuecomment-6127948359)).
- **Current status:** The v0.14.0-alpha version-bump PR remains open; the comment proposes a release backport or a v0.14 gate before adding v0.13 clients to the matrix.
- **Next:** Decide between backporting direct-HTLC support to v0.13 and updating the test's version gate.

#### [#9337 — Feature:capture structured Lightning routing failure details in event log](https://github.com/fedimint/fedimint/pull/9337)

- **What was done this week:** Reported implementing bounded LND routing-failure diagnostics in LNv1/LNv2 events, with compatibility and privacy tests; identified limitations in the current LDK integration ([discussion](https://github.com/fedimint/fedimint/pull/9337#issuecomment-6170566841)).
- **Current status:** Open. The author reports unresolved conflict markers and a missing LNURL helper, so the committed branch still needs cleanup and verification.
- **Next:** Clean up and verify the committed branch; obtain feedback on LNv1 diagnostic storage and separate LDK follow-up scope.

#### [#9345 — cancel superseded runs to free self-hosted runners](https://github.com/fedimint/fedimint/pull/9345)

- **What was done this week:** Proposed cancel-in-progress concurrency for superseded Upgrade Tests runs to reduce competition for self-hosted runners.
- **Current status:** Open. This is a mitigation for runner contention, not a verified root-cause fix for #9070.
- **Next:** Suggested: review the concurrency policy and validate that superseded runs release runner capacity.

#### [#9348 — Feature:Periodic rebalancing of e-cash notes](https://github.com/fedimint/fedimint/pull/9348)

- **What was done this week:** Proposed a deterministic MintV2 denomination policy/planner, reserve-aware exact-change selection, durable pending causes, and explicit rebalancing; reported ten passing new unit tests ([discussion](https://github.com/fedimint/fedimint/pull/9348#issuecomment-6170456072)).
- **Current status:** Open. The integration test is written but uncompiled/unrun; scheduling, cooldown/single-flight, fee attribution, and in-flight reporting remain unimplemented.
- **Next:** Compile/run the integration test and confirm MintV2 scope and default policy before expanding to the background service.

#### [#9352 — feature:Gateway Notes tab fails for federations using mintv2](https://github.com/fedimint/fedimint/pull/9352)

- **What was done this week:** Proposed mintv2 note-summary support for the gateway Notes tab. Discussion identified #9350 as a possible existing fix, and the author agreed to check it ([discussion](https://github.com/fedimint/fedimint/pull/9352#issuecomment-6170357312); [discussion](https://github.com/fedimint/fedimint/pull/9352#issuecomment-6219275383); [discussion](https://github.com/fedimint/fedimint/pull/9352#issuecomment-6247209466)).
- **Current status:** Open; duplication with #9350 has not been resolved in the retained discussion.
- **Next:** Compare with #9350 and verify whether it already covers the reported mintv2-only federation behavior.

#### [#9353 — fix(nix): sanitize store references in container debug sections](https://github.com/fedimint/fedimint/pull/9353)

- **What was done this week:** Proposed container-only DWARF reference sanitization. Discussion favored evaluating a simpler release-profile change and requested a small closure guard; these became #9362 and #9361 ([discussion](https://github.com/fedimint/fedimint/pull/9353#issuecomment-6201168044); [discussion](https://github.com/fedimint/fedimint/pull/9353#issuecomment-6201373601); [discussion](https://github.com/fedimint/fedimint/pull/9353#issuecomment-6201763229)).
- **Current status:** Open, not draft; the sanitizer branch remains unchanged while both alternative/follow-up PRs remain open.
- **Next:** Suggested: decide between the sanitizer and #9362's diagnostic tradeoff; review #9361's independent closure guard.

#### [#9354 — feat(ui): show compact guardian availability observations](https://github.com/fedimint/fedimint/pull/9354)

- **What was done this week:** Opened a compact guardian-availability dashboard panel with local activity averages, observation coverage, last-message times, and synthetic desktop/mobile previews. Discussion separated an unrelated audit failure into PR #9357 ([discussion](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6184890382); [discussion](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6185028702)).
- **Current status:** Open, non-draft; the UI follow-up remains unmerged.
- **Next:** Suggested: review the compact UI and confirm the audit follow-up clears the affected checks.

#### [#9356 — fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9356)

- **What was done this week:** Proposed returning TooLarge instead of panicking when parsed amounts exceed 21M BTC, with boundary regression tests; addresses issue #9355.
- **Current status:** Open, non-draft.
- **Next:** Suggested: review the parser change and its public error-enum addition.

#### [#9361 — ci(nix): reject build tools in production binary closures](https://github.com/fedimint/fedimint/pull/9361)

- **What was done this week:** Opened an inline Nix runtime-closure check rejecting known compiler/vendor/development dependencies while allowing runtime libraries, independently of the debug-policy decision.
- **Current status:** Open, not draft; retains existing release/tag platform gates rather than introducing a PR-build job.
- **Next:** Suggested: review the bounded dependency matcher and existing-platform CI integration.

#### [#9362 — build: disable release debuginfo](https://github.com/fedimint/fedimint/pull/9362)

- **What was done this week:** Opened the simpler release-only debuginfo change. The PR reports real x86_64 package/image reductions while retaining panic-origin locations and named frames; dev/CI line tables stay unchanged.
- **Current status:** Open, not draft. Removing DWARF sacrifices per-frame source-line capability; ARM64 savings remain unverified after an existing cross-build failure.
- **Next:** Suggested: review the release diagnostic tradeoff and validate ARM64 outputs before claiming cross-platform savings.

#### [#9363 — feat(mintv2): add `dev decode` CLI command](https://github.com/fedimint/fedimint/pull/9363)

- **What was done this week:** Opened a mintv2 module CLI command to decode ecash into JSON without receiving it, exposing public note information rather than secret spend keys.
- **Current status:** Open; the author reports no automated tests and no end-to-end execution of the final command.
- **Next:** Suggested: add automated coverage and verify the final CLI command end to end, including its documented invite-output behavior.

### abandoned

#### [#8117 — refactor: retire immutable meta and immutable federation name](https://github.com/fedimint/fedimint/pull/8117)

- **What was done this week:** Closed the immutable-metadata/name retirement proposal as superseded by #9288, which incorporates legacy-read behavior ([discussion](https://github.com/fedimint/fedimint/pull/8117#issuecomment-6197675341); [related work](https://github.com/fedimint/fedimint/pull/9288)).
- **Current status:** Closed unmerged on 15 October; the replacement #9288 is independently verified open and unmerged, so the underlying goal is not complete.
- **Next:** Review the replacement #9288; underlying #7889 and setup-code compatibility questions remain relevant.

#### [#8334 — feat(client): add pkarr fallback for guardian metadata refresh](https://github.com/fedimint/fedimint/pull/8334)

- **What was done this week:** Review identified that the Pkarr fallback bypassed guardian request hooks and configured discovery routing. The proposal was then closed, with reopening left possible ([review](https://github.com/fedimint/fedimint/pull/8334#pullrequestreview-5513954637); [discussion](https://github.com/fedimint/fedimint/pull/8334#issuecomment-6198854701)).
- **Current status:** Closed unmerged on 15 October; no completed replacement is identified in the closure evidence.
- **Next:** Unknown — needs maintainer clarification on whether to reopen and address the request-hook, routing, and endpoint-trust questions.

#### [#8452 — chore: external side onion service API](https://github.com/fedimint/fedimint/pull/8452)

- **What was done this week:** Closed the external/onion API-advertisement override proposal because it had lost urgency, explicitly leaving reopening possible ([discussion](https://github.com/fedimint/fedimint/pull/8452#issuecomment-6198409293)).
- **Current status:** Closed unmerged on 15 October; the proposed startup metadata override was not delivered by this PR.
- **Next:** None scheduled — the closure explicitly permits reopening.

#### [#9137 — fix(server): drain active peer I/O before retiring connections](https://github.com/fedimint/fedimint/pull/9137)

- **What was done this week:** Closed the connection-retirement drain draft after reassessing that it did not establish the DKG reconnect guarantee motivating the work ([discussion](https://github.com/fedimint/fedimint/pull/9137#issuecomment-6197778751)).
- **Current status:** Closed unmerged on 15 October. #9140 tracks the documentation alternative; the retirement-liveness limitation is not claimed solved.
- **Next:** Suggested: follow the documentation alternative in #9140; no implementation continuation is committed in this closure.

#### [#9154 — fix(ln): poll preimage decryption status](https://github.com/fedimint/fedimint/pull/9154)

- **What was done this week:** Closed the proposed LNv1 preimage-status polling workaround after discussion concluded that the observed stall did not demonstrate a gap in existing Iroh failure/reconnection handling ([discussion](https://github.com/fedimint/fedimint/pull/9154#issuecomment-6204317167)).
- **Current status:** Closed unmerged October 15; the closure did not establish that the underlying incident was fixed.
- **Next:** Diagnose and reproduce the concrete failure before replacing notifications with polling.

### unimportant

#### [#9182 — fix(lnurl): validate both address halves against the LUD-16 charset](https://github.com/fedimint/fedimint/pull/9182)

- **What was done this week:** Only stale-Audit/rebase coordination was observed; the author said master already had the dependency update and asked whether to refresh the approved branch ([discussion](https://github.com/fedimint/fedimint/pull/9182#issuecomment-6190636399)).
- **Current status:** Open, not draft; no rebase push is established by this discussion.
- **Next:** Decide who should refresh the branch and reassess review/checks after any update.

#### [#9216 — fix(wallet-client): stop an interrupted recovery from bricking every later open](https://github.com/fedimint/fedimint/pull/9216)

- **What was done this week:** The author requested review and restated the existing recovery-finalization marker fix; no new implementation or review was observed in-window ([discussion](https://github.com/fedimint/fedimint/pull/9216#issuecomment-6190658884)).
- **Current status:** Open, not draft; green checks are author-reported and review is still requested.
- **Next:** Review the recovery fix, or clarify whether it should be split, as requested.

#### [#9293 — feat(lnv2): rebase direct HTLC/PTLC client APIs](https://github.com/fedimint/fedimint/pull/9293)

- **What was done this week:** Closed the compatibility-rebase replacement of #8913; no new implementation or review activity was observed in-window ([related work](https://github.com/fedimint/fedimint/pull/8913)).
- **Current status:** Closed unmerged October 12. The original direct-HTLC/PTLC feature PR #8913 had already merged October 9, before this reporting window.
- **Next:** No action identified for this redundant replacement.

#### [#9329 — fix(server): say which peer the DKG is waiting for](https://github.com/fedimint/fedimint/pull/9329)

- **What was done this week:** Only CI/review-status follow-up and an auto-merge toggle were observed: the author attributed the stale markdown failure to a link already removed on master ([discussion](https://github.com/fedimint/fedimint/pull/9329#issuecomment-6190680752)).
- **Current status:** Open, not draft; the DKG progress-logging proposal still requires human review according to the discussion.
- **Next:** Refresh the stale check/branch as needed and obtain human review.

#### [#9333 — chore(deps): bump getrandom from 0.3.3 to 0.4.2](https://github.com/fedimint/fedimint/pull/9333)

- **What was done this week:** Only a force-push was observed in-window on the existing getrandom dependency bump.
- **Current status:** Open.
- **Next:** Unknown — needs maintainer clarification.

#### [#9334 — chore(deps): bump tempfile from 3.20.0 to 3.27.0](https://github.com/fedimint/fedimint/pull/9334)

- **What was done this week:** Only an automated branch refresh was observed for the tempfile dependency update.
- **Current status:** Open; proposes tempfile 3.20.0 → 3.27.0.
- **Next:** Unknown — needs maintainer clarification.

## Issues

### done

#### [#9347 — Gateway Notes tab fails for federations using mintv2 ("No modules found of kind mint"), possibly upstream gatewayd](https://github.com/fedimint/fedimint/issues/9347)

- **What was done this week:** Reported that the gateway Notes tab fails for MintV2-only federations and linked the corresponding fix #9350 ([review](https://github.com/fedimint/fedimint/pull/9350#pullrequestreview-5506278647)).
- **Current status:** Closed October 14 when #9350 merged; that PR explicitly fixes this issue and includes the MintV2 module-selection correction.
- **Next:** None — resolved.

### updated

#### [#9063 — CI: walletv2 unit test timed out waiting for deposit auto-claim](https://github.com/fedimint/fedimint/issues/9063)

- **What was done this week:** Recorded another 90-second walletv2 CI timeout, now in receive_reports_confirmation_progress, broadening the original deposit-auto-claim timeout investigation ([discussion](https://github.com/fedimint/fedimint/issues/9063#issuecomment-6199931705)).
- **Current status:** Open; the recurrence report does not establish a regression caused by the queued gateway PR.
- **Next:** Suggested: investigate shared walletv2 receive/deposit waits, including mempool detection, block-count advancement, completion, and auto-claim.

#### [#9070 — CI: Upgrade Tests merge queue job not acquired by self-hosted runner](https://github.com/fedimint/fedimint/issues/9070)

- **What was done this week:** Reviewed recent Upgrade Tests runs and found no repeat of the earlier runner-acquisition cancellation in that sample; linked the contention-reduction proposal #9345 ([discussion](https://github.com/fedimint/fedimint/issues/9070#issuecomment-6129032851)).
- **Current status:** Open. The discussion suggests a one-off availability problem, but does not verify resolution or establish the root cause.
- **Next:** Have a maintainer confirm whether runner availability has a recurring problem; review the separate concurrency mitigation #9345.

#### [#9100 — Lightning clients reject valid BOLT11 invoices on Testnet4](https://github.com/fedimint/fedimint/issues/9100)

- **What was done this week:** A contributor rechecked LNv1/LNv2 invoice currency comparisons, reported that the Testnet4 compatibility problem remains, and offered to implement a shared helper and regression tests ([discussion](https://github.com/fedimint/fedimint/issues/9100#issuecomment-6214232656)).
- **Current status:** Open; ownership and the scope of related chain-ID/gateway changes are not settled in the selected discussion.
- **Next:** Clarify ownership and whether chain-ID/gateway changes belong with the shared invoice-compatibility fix.

#### [#9344 — CI: nix-installer-action post-job cleanup crash under Node 24](https://github.com/fedimint/fedimint/issues/9344)

- **What was done this week:** Tracked the Nix installer action's Node-24 failure signature and recorded a recurrence in the main installer step, before upgrade-test commands ran ([discussion](https://github.com/fedimint/fedimint/issues/9344#issuecomment-6176651300)).
- **Current status:** Open; the original tracker concerns post-job cleanup, while the recurrence demonstrates the same signature during setup.
- **Next:** Suggested: update or otherwise repair the installer action's Node-24 compatibility, then validate affected workflows.

#### [#9355 — core: Amount::from_str panics on values above 21M BTC instead of returning an error](https://github.com/fedimint/fedimint/issues/9355)

- **What was done this week:** Documented amount-parser panics above 21M BTC, including boundary examples and CLI impact; linked proposed fix #9356.
- **Current status:** Open; #9356 is also open.
- **Next:** Review and land the linked parser fix with its boundary regressions.

#### [#9358 — iroh 0.35 can block async runtime](https://github.com/fedimint/fedimint/issues/9358)

- **What was done this week:** Reported that iroh 0.35 can block the async runtime and lock up fedimintd, linking an upstream commit for details.
- **Current status:** Open; creation on October 15 is the observed in-window activity.
- **Next:** Suggested: assess applicability of the linked upstream change and determine the required Fedimint fix.

#### [#9359 — CI: fedimint-ln peer_availability_reports_the_offline_peer timed out in merge queue](https://github.com/fedimint/fedimint/issues/9359)

- **What was done this week:** Opened a tracker for peer_availability_reports_the_offline_peer timing out after 90 seconds in merge-queue CI, with repeated peer-3 connection refusal in the log.
- **Current status:** Open; the cause is not established.
- **Next:** Suggested: reproduce the focused test under the same CI settings and inspect shutdown/reconnect waits and test-level deadlines.

### abandoned

None.

### unimportant

None.
