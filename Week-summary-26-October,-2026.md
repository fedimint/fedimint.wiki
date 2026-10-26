# Week summary: 26 October, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-10-18T21:00:12Z <= activity < 2026-10-26T13:00:12Z` (half-open).
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-10-26T13:12:38Z.
- **Current status checked (UTC):** 2026-10-26T13:03:32Z through 2026-10-26T13:09:26Z; these checks are after the activity window.

## Coverage

This is a bounded recent-development report, not an exhaustive activity ledger.
Discovery used one all-state, recently-updated search each for issues and pull requests, with `updated:>=2026-10-18T21:00:12Z`, newest-updated first, no upper update cutoff, and a limit of 150 per type. Neither search hit its cap.

- **Pull requests:** 66 discovered and inspected; 63 with observed in-window activity (25 done, 22 updated, 4 abandoned, 12 unimportant); 3 with no observed in-window activity in consulted sources; 0 uninspected; 0 failed.
  No observed timestamped in-window activity: [#9305](https://github.com/fedimint/fedimint/pull/9305), [#9312](https://github.com/fedimint/fedimint/pull/9312), [#9323](https://github.com/fedimint/fedimint/pull/9323). In-window `updated_at` values alone do not establish a discussion or push event.
- **Issues:** 18 discovered and inspected; 18 with observed in-window activity (3 done, 13 updated, 0 abandoned, 2 unimportant); 0 with no observed in-window activity in consulted sources; 0 uninspected; 0 failed.
- **Sources and budget:** complete timestamped timelines and current details for all 84 candidates; submitted reviews and review dismissals in those timelines supply reviewer credits. 190 estimated requests charged, including discovery and current-state reads; 0 retries; lowest observed core quota remaining 4811. No collection failures or budget stops. Limits were 1,000 estimated requests, including 100 reserved for status verification, a 1,000-request core quota floor, and 30 minutes of collection.
- **Scope limits:** no whole-history repository scan; older items were eligible only through recent-update discovery. Reference-only events on old, non-updated items, search-index delays, deleted or inaccessible events, and unavailable historical edits or pushes can be missed. Commit author/committer dates were not treated as push times. Separate inline-review-comment, commit-diff and CI-check collections were not read unless specifically noted; this report does not assert CI success or merge readiness. 32 additional linked items were retained as reference-only context, not counted as activity entries; current details for #9262 and #9350 were additionally checked to verify completion of superseded work.
- **Credits:** reviewer handles come from submitted reviews across the observed PR history, not just this window. **Approved by** lists recorded, non-dismissed approvals; it does not establish approval of the current head or merge readiness.

## Overview

- **Main progress:** Landed transaction-balance and amount-parser overflow fixes ([#9311](https://github.com/fedimint/fedimint/pull/9311), [#9356](https://github.com/fedimint/fedimint/pull/9356)); bounded Iroh handlers and reduced session/iterator/decoder/consensus-item allocation work ([#9395](https://github.com/fedimint/fedimint/pull/9395), [#9398](https://github.com/fedimint/fedimint/pull/9398), [#9397](https://github.com/fedimint/fedimint/pull/9397), [#9401](https://github.com/fedimint/fedimint/pull/9401), [#9402](https://github.com/fedimint/fedimint/pull/9402)). Modern TLS security floors and removal of aquamarine landed ([#9393](https://github.com/fedimint/fedimint/pull/9393), [#9390](https://github.com/fedimint/fedimint/pull/9390)). These are scoped results, not proof of production RSS improvement or complete TLS remediation.
- **Main blockers / next actions:** Review the replacement wallet-recovery fix [#9404](https://github.com/fedimint/fedimint/pull/9404) and compatibility-safe CLI migration [#9403](https://github.com/fedimint/fedimint/pull/9403); settle legacy TLS package/release ownership in [#9381](https://github.com/fedimint/fedimint/issues/9381) and upstream LDK persistence corrections in [#9388](https://github.com/fedimint/fedimint/issues/9388). Iroh 0.35 package preparation still needs publication/downstream validation ([#9358](https://github.com/fedimint/fedimint/issues/9358)). Logical-notification work needs architectural decisions before migration ([#9400](https://github.com/fedimint/fedimint/issues/9400)); performance proposals retain measurement and correctness gates.

## Pull requests

### done

#### [#9148 — feat(gateway): Disable Swaps between federations](https://github.com/fedimint/fedimint/pull/9148)

- **Author:** @m1sterc001guy.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Re-reviewed the gateway receive-policy fix that prevents inter-federation swaps from bypassing disabled receives. The review checked its interaction with the newer HOLD-invoice deduplication lock and found no outstanding blockers.
- **Current status:** Merged on October 20, 2026.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9148); [2](https://github.com/fedimint/fedimint/pull/9148#issuecomment-6294837893); [3](https://github.com/fedimint/fedimint/pull/9148#pullrequestreview-5587713177); [4](https://github.com/fedimint/fedimint/pull/9148#pullrequestreview-5587716050).

#### [#9167 — fix(devimint): await every running federation peer](https://github.com/fedimint/fedimint/pull/9167)

- **Author:** @dpc.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Merged devimint readiness checks requiring replies from every expected-running guardian, in addition to the quorum query.
- **Current status:** Merged 19 October. Deliberately stopped peers remain excluded; this does not require identical block heights or establish consensus catch-up.
- **Next:** None — merged
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9167).

#### [#9170 — fix(load-test): reject overflowing note totals](https://github.com/fedimint/fedimint/pull/9170)

- **Author:** @dpc.
- **Reviewers:** @fedimint-tau, @m1sterc001guy.
- **Approved by (recorded approvals):** @m1sterc001guy.
- **What was done this week:** The checked note-total overflow fix received a renewed approval and merged, rejecting unrepresentable load-test totals before coordinator initialization.
- **Current status:** Merged October 26 at 03:43:53 UTC. The substantive source-review narrative dates to October 15, before the window; this week records renewed approval and completion.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9170); [2](https://github.com/fedimint/fedimint/pull/9170#pullrequestreview-5588408281).

#### [#9182 — fix(lnurl): validate both address halves against the LUD-16 charset](https://github.com/fedimint/fedimint/pull/9182)

- **Author:** @Atishyy27.
- **Reviewers:** @dpc, @fedimint-tau.
- **Approved by (recorded approvals):** @dpc, @fedimint-tau.
- **What was done this week:** Targeted reassessment accepted the LUD-16 input-validation tradeoff and approved the unchanged head, followed by merge.
- **Current status:** Merged 19 October. Review clarified continued punycode support; optional documentation could explain the ASCII/punycode domain policy.
- **Next:** None — merged; optional documented follow-up is to clarify the ASCII/punycode domain-input policy.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9182); [2](https://github.com/fedimint/fedimint/pull/9182#pullrequestreview-5575171925); [3](https://github.com/fedimint/fedimint/pull/9182#pullrequestreview-5575174609).

#### [#9203 — fix(bitcoin-rpc): bound the hybrid startup chain identity probes](https://github.com/fedimint/fedimint/pull/9203)

- **Author:** @Atishyy27.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **What was done this week:** Closed the bounded hybrid-startup-probe proposal after the project chose #9262, which removes the constructor probes instead of adding timeouts.
- **Current status:** Closed unmerged on 19 October. Replacement #9262 independently verified merged 15 October (before this window); it eliminates the constructor-probe startup dependency, not all wallet/monitor startup waits.
- **Next:** None — constructor-probe concern addressed by merged #9262.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9203); [2](https://github.com/fedimint/fedimint/pull/9203#issuecomment-6272152527); [3](https://github.com/fedimint/fedimint/pull/9262).

#### [#9311 — fix(client): handle arithmetic overflow in transaction builder balance calculation](https://github.com/fedimint/fedimint/pull/9311)

- **Author:** @bhuvan-somisetty.
- **Reviewers:** @Christopherdominic, @fedimint-tau, @zeenix.
- **Approved by (recorded approvals):** @Christopherdominic, @fedimint-tau.
- **What was done this week:** Re-reviewed transaction-builder overflow handling, preserving five isolated overflow cases and exact-boundary coverage. Discussion addressed formatting/audit/CI maintenance and rebases before the fix merged.
- **Current status:** Merged on October 20, 2026. The fix returns typed AmountOverflow errors instead of continuing with incomplete transaction totals.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9311); [2](https://github.com/fedimint/fedimint/pull/9311#pullrequestreview-5520465734); [3](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6265982959); [4](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6266004483); [5](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6272692351); [6](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6272802644); [7](https://github.com/fedimint/fedimint/pull/9311#pullrequestreview-5575181426); [8](https://github.com/fedimint/fedimint/pull/9311#pullrequestreview-5575183791); [9](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6290013602); [10](https://github.com/fedimint/fedimint/pull/9311#issuecomment-6290857756).

#### [#9329 — fix(server): say which peer the DKG is waiting for](https://github.com/fedimint/fedimint/pull/9329)

- **Author:** @Atishyy27.
- **Reviewers:** @fedimint-tau, @m1sterc001guy.
- **Approved by (recorded approvals):** @m1sterc001guy.
- **What was done this week:** Received approval and merged DKG progress logging that names the peer awaited during both DKG rounds, extending the existing receive-progress helper to the otherwise silent phase.
- **Current status:** Merged on October 20, 2026. This changes diagnostics, not setup timeouts or retry policy.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9329); [2](https://github.com/fedimint/fedimint/pull/9329#pullrequestreview-5587914603).

#### [#9338 — fix(walletv2-client): commit an operation and its event together](https://github.com/fedimint/fedimint/pull/9338)

- **Author:** @zeenix.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Requested and completed a bounded V2 event-atomicity audit, producing separate GatewayV2, LNv2 and MintV2 follow-up fixes with reported focused validation.
- **Current status:** This PR merged 12 October, before the activity window. This week's work was the audit/follow-up discussion; #9365, #9366 and #9367 remain open.
- **Next:** Review the three follow-up fixes #9365, #9366 and #9367; historical event backfill was not addressed.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9338); [2](https://github.com/fedimint/fedimint/pull/9338#issuecomment-6271807376); [3](https://github.com/fedimint/fedimint/pull/9338#issuecomment-6272245812).

#### [#9345 — cancel superseded runs to free self-hosted runners](https://github.com/fedimint/fedimint/pull/9345)

- **Author:** @afurious.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Reviewed and merged Upgrade Tests concurrency cancellation for superseded runs, reducing self-hosted runner contention.
- **Current status:** Merged 19 October; discussion explicitly treats this as mitigation, not a proven root-cause fix for runner-acquisition failures.
- **Next:** None — merged
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9345); [2](https://github.com/fedimint/fedimint/pull/9345#issuecomment-6272338640); [3](https://github.com/fedimint/fedimint/pull/9345#pullrequestreview-5574863827); [4](https://github.com/fedimint/fedimint/pull/9345#pullrequestreview-5574866473).

#### [#9352 — feature:Gateway Notes tab fails for federations using mintv2](https://github.com/fedimint/fedimint/pull/9352)

- **Author:** @nzubepolycap-hub.
- **What was done this week:** Closed the duplicate Gateway Notes mintv2 fallback proposal after discussion reported that #9350 had merged.
- **Current status:** Closed unmerged on 19 October because the Notes-tab work landed in #9350, independently verified merged 14 October (before this activity window).
- **Next:** None — fixed by merged #9350.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9352); [2](https://github.com/fedimint/fedimint/pull/9352#issuecomment-6272461177); [3](https://github.com/fedimint/fedimint/pull/9350).

#### [#9356 — fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9356)

- **Author:** @bhuvan-somisetty.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Reviewed and merged an oversized BTC/satoshi parsing guard returning TooLarge rather than panicking; requested related-input audit and prepared release backports after automatic v0.11/v0.12 cherry-picks failed.
- **Current status:** Merged 19 October. The retained discussion records separate v0.11, v0.12 and v0.13 backport PRs, all currently open in their own retained details.
- **Next:** Review the open release backports #9373, #9375 and #9376.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9356); [2](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6272571604); [3](https://github.com/fedimint/fedimint/pull/9356#pullrequestreview-5575056097); [4](https://github.com/fedimint/fedimint/pull/9356#pullrequestreview-5575058736); [5](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6272946897); [6](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6273602509); [7](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6275322679); [8](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6275323590); [9](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6275325579); [10](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6276931941); [11](https://github.com/fedimint/fedimint/pull/9356#issuecomment-6277208235).

#### [#9363 — feat(mintv2): add `dev decode` CLI command](https://github.com/fedimint/fedimint/pull/9363)

- **Author:** @elsiribot.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Reviewed and merged mintv2 module dev decode, exposing public note information and embedded invite without receiving/reissuing notes.
- **Current status:** Merged 19 October. Module CLI still opens a joined client before dispatch; output is not a redacted public-safe object.
- **Next:** None — merged. Suggested follow-up — consider standalone mintv2 decoding under the general dev decoder, as noted in the PR.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9363); [2](https://github.com/fedimint/fedimint/pull/9363#issuecomment-6272656097); [3](https://github.com/fedimint/fedimint/pull/9363#pullrequestreview-5575064046); [4](https://github.com/fedimint/fedimint/pull/9363#pullrequestreview-5575066967).

#### [#9364 — ci: replace complexity baseline with a ceiling and refactor top five](https://github.com/fedimint/fedimint/pull/9364)

- **Author:** @dpc.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Resolved an approval-policy concern on the unchanged reviewed head and merged the CLI/devimint refactors plus replacement of the per-function exception baseline by an absolute complexity ceiling.
- **Current status:** Merged 19 October. The ceiling intentionally permits below-threshold per-function regressions; it is not equivalent to the previous policy.
- **Next:** None — merged. Lowering the ceiling further is identified as separate work.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9364); [2](https://github.com/fedimint/fedimint/pull/9364#issuecomment-6260658218); [3](https://github.com/fedimint/fedimint/pull/9364#issuecomment-6260700672); [4](https://github.com/fedimint/fedimint/pull/9364#pullrequestreview-5567462164).

#### [#9371 — fix(gateway): reject oversupply withdrawal previews](https://github.com/fedimint/fedimint/pull/9371)

- **Author:** @fedimint-tau.
- **Reviewers:** @m1sterc001guy.
- **Approved by (recorded approvals):** @m1sterc001guy.
- **What was done this week:** Added and merged a maximum-Bitcoin-supply guard for gateway withdrawal previews before client selection or fee lookup, preserving ordinary amounts and all. The description reports focused and broader pinned checks, and the timeline records approval.
- **Current status:** Merged on October 20, 2026. The separately opened #9384 covers withdrawal execution, which this preview-only fix does not change.
- **Next:** None — merged; execution-path follow-up is tracked separately in #9384.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9371); [2](https://github.com/fedimint/fedimint/pull/9356); [3](https://github.com/fedimint/fedimint/pull/9371#pullrequestreview-5587686844); [4](https://github.com/fedimint/fedimint/issues/9383); [5](https://github.com/fedimint/fedimint/pull/9384).

#### [#9372 — fix: handle zero-sized collection decoding without panicking](https://github.com/fedimint/fedimint/pull/9372)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Added and merged conservative zero-sized Vec/VecDeque decoding: empty collections succeed; nonempty collections return an error without invoking element decoders.
- **Current status:** Merged 19 October. Ordinary element decoding and encoded bytes remain unchanged.
- **Next:** None — merged
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9372); [2](https://github.com/fedimint/fedimint/pull/9372#pullrequestreview-5576646873); [3](https://github.com/fedimint/fedimint/pull/9372#issuecomment-6275541194).

#### [#9380 — fix(api-client): shorten config download retry delays in tests](https://github.com/fedimint/fedimint/pull/9380)

- **Author:** @dpc.
- **Reviewers:** @dpc, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Shortened client-config download retry delays only in test environments while retaining production backoff behavior. PR-specific tests were removed during revision; the final revision received a fresh passing review.
- **Current status:** Merged on October 20, 2026. The final description reports existing-library tests and SelfCI passing; these are author-reported results, not a fresh CI observation.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9380); [2](https://github.com/fedimint/fedimint/pull/9380#pullrequestreview-5588704338); [3](https://github.com/fedimint/fedimint/pull/9380#pullrequestreview-5588705779); [4](https://github.com/fedimint/fedimint/pull/9380#pullrequestreview-5589418489); [5](https://github.com/fedimint/fedimint/pull/9380#issuecomment-6301707155); [6](https://github.com/fedimint/fedimint/pull/9380#pullrequestreview-5591926411); [7](https://github.com/fedimint/fedimint/pull/9380#pullrequestreview-5591928210).

#### [#9382 — fix(ln-client): stop truncating the LNv1 gateway preimage and validate it against the payment hash](https://github.com/fedimint/fedimint/pull/9382)

- **Author:** @m1sterc001guy.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Fixed truncation of LNv1 gateway-returned preimages and validated them against the invoice payment hash. Review led to correcting the mixed-version test gate to >=0.14.0-alpha; follow-up review passed. A v0.13 backport was created as #9385.
- **Current status:** Merged on October 20, 2026; the separately captured backport #9385 also merged October 21.
- **Next:** None — merged (backport also merged).
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9382); [2](https://github.com/fedimint/fedimint/pull/9382#pullrequestreview-5590297460); [3](https://github.com/fedimint/fedimint/pull/9382#issuecomment-6299882936); [4](https://github.com/fedimint/fedimint/pull/9382#pullrequestreview-5590861509); [5](https://github.com/fedimint/fedimint/pull/9382#pullrequestreview-5590863522); [6](https://github.com/fedimint/fedimint/pull/9385); [7](https://github.com/fedimint/fedimint/pull/9382#issuecomment-6305178539).

#### [#9385 — \[Backport releases/v0.13\] fix(ln-client): stop truncating the LNv1 gateway preimage and validate it against the payment hash](https://github.com/fedimint/fedimint/pull/9385)

- **Author:** @fedimint-bot.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Backported the LNv1 gateway-preimage decoding and payment-hash validation fix to releases/v0.13. Independent backport review passed with a nonblocking compatibility-comment nit.
- **Current status:** Merged on October 21, 2026.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9385); [2](https://github.com/fedimint/fedimint/pull/9382); [3](https://github.com/fedimint/fedimint/pull/9385#pullrequestreview-5593660017); [4](https://github.com/fedimint/fedimint/pull/9385#pullrequestreview-5593661113).

#### [#9390 — chore: remove aquamarine while preserving Mermaid source documentation](https://github.com/fedimint/fedimint/pull/9390)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Removed aquamarine and unreachable macro dependencies plus obsolete audit exceptions while preserving all 19 Mermaid diagrams as source text.
- **Current status:** Merged October 22 at 08:01:59 UTC. Rustdoc now shows readable Mermaid source, not rendered graphics; remaining proc-macro-error2 paths were explicitly out of scope.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9390).

#### [#9393 — chore: enforce fixed modern WebPKI and trust-root versions](https://github.com/fedimint/fedimint/pull/9393)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Updated compatible modern WebPKI/trust-root packages and enforced downstream-effective verifier/root floors, with scoped dependency/security validation.
- **Current status:** Merged October 22 at 18:40:27 UTC. Reported audit entries fell from six to three; legacy TLS remediation remains incomplete and audit was not green.
- **Next:** Follow-up — finish the legacy TLS remediation tracked in #9381.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9393).

#### [#9395 — fix: bound Iroh API handlers by the shared endpoint deadline](https://github.com/fedimint/fedimint/pull/9395)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Applied the shared 60-second endpoint deadline to Iroh API handlers. Investigated failing checks, distinguished infrastructure/audit failures from the patch, and rebased onto the merged modern TLS fix.
- **Current status:** Merged October 22 at 20:17:22 UTC. Immediate disconnect cancellation remains separate (#8993); this PR does not claim full TLS remediation or production RSS improvement.
- **Next:** Follow-up remains separate — complete legacy TLS remediation under #9381 and immediate-disconnect cancellation under #8993.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9395); [2](https://github.com/fedimint/fedimint/pull/9395#issuecomment-6348915369).

#### [#9397 — perf(db): reuse owned iterator byte buffers](https://github.com/fedimint/fedimint/pull/9397)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Merged iterator-buffer reuse that avoids replacement vector allocations/copies. Follow-up research identified further DB allocation opportunities, and a maintainer requested a PR for each.
- **Current status:** Merged October 23 at 18:21:13 UTC; benefits are local allocation/copy elimination, not measured guardian RSS or throughput.
- **Next:** Explicit follow-up — prepare focused PRs for the additional allocation opportunities requested in the discussion; #9401 addresses decoder metadata borrowing.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9397); [2](https://github.com/fedimint/fedimint/pull/9397#issuecomment-6348922429); [3](https://github.com/fedimint/fedimint/pull/9397#issuecomment-6370421244).

#### [#9398 — perf(server): cache latest session API outcomes and count](https://github.com/fedimint/fedimint/pull/9398)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Added a coherent guardian cache for the latest session signed/unsigned API response and count, published only after durable commit, with historical DB fallback.
- **Current status:** Merged October 22 at 21:25:09 UTC. PR reports deterministic tests and synthetic hot-path timings, not production/RocksDB/RSS measurements; broader check limitations were disclosed.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9398).

#### [#9401 — perf(core): borrow decoder metadata on transaction reborrows](https://github.com/fedimint/fedimint/pull/9401)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Introduced borrowed decoder metadata for transaction reborrows, avoiding four outer-registry clone sites; rebased and revalidated on October 26, then merged.
- **Current status:** Merged October 26 at 08:09:13 UTC. Reported benchmark isolates clone work, not end-to-end RSS/throughput.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9401); [2](https://github.com/fedimint/fedimint/pull/9401#issuecomment-6409929945).

#### [#9402 — refactor(server): borrow consensus items during processing](https://github.com/fedimint/fedimint/pull/9402)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Removed two unnecessary consensus-item copies by moving decoded items and borrowing the private processing-helper input, while retaining retries and per-item audits.
- **Current status:** Merged October 26 at 07:01:29 UTC. PR reports tests/WASM/Nextest passing separately, with aggregate final-check blocked by reproduced trunk doctest linking.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9402).

### updated

#### [#9175 — refactor(core): require nonzero peer counts](https://github.com/fedimint/fedimint/pull/9175)

- **Author:** @dpc.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **What was done this week:** Re-review confirmed the empty-broadcast-key panic and missing independent quorum cases were addressed; the older changes-requested review was dismissed as fixed.
- **Current status:** Open. The 19 October review passed with comment-only feedback; consensus-adjacent empty-key handling still requires human review.
- **Next:** Human review of explicit empty-key rejection in session-signature and Aleph completeness verification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9175); [2](https://github.com/fedimint/fedimint/pull/9175#pullrequestreview-5324544527); [3](https://github.com/fedimint/fedimint/pull/9175#pullrequestreview-5574776224).

#### [#9202 — fix(wallet-client): retry a deposit the Bitcoin backend cannot prove](https://github.com/fedimint/fedimint/pull/9202)

- **Author:** @Atishyy27.
- **Reviewers:** @dpc, @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Re-review resolved the prior monitor-test blocker: a proof-swapping backend regression now drives the real pegin monitor and verifies no claimed marker before later successful recovery.
- **Current status:** Open. The 19 October source review passed with a nonblocking suggestion to bound the final recovery wait; the separate deposit state-machine concern remains outside this PR.
- **Next:** Suggested — maintainer disposition; optionally give the recovery wait its own timeout.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9202); [2](https://github.com/fedimint/fedimint/pull/9202#pullrequestreview-5574778164); [3](https://github.com/fedimint/fedimint/pull/9202#pullrequestreview-5574781310).

#### [#9216 — fix(wallet-client): stop an interrupted recovery from bricking every later open](https://github.com/fedimint/fedimint/pull/9216)

- **Author:** @Atishyy27.
- **Reviewers:** @douglaz, @dpc, @fedimint-tau.
- **Approved by (recorded approvals):** @dpc, @fedimint-tau.
- **What was done this week:** Reviewed the recovery-finalization marker fix; discussion identified legacy wallets with committed records/cursor but no marker. A replacement incorporating the rescue and earlier completion check was published as #9404.
- **Current status:** Open; original branch was not rewritten or closed. Reviews distinguished prevention of new failures from rescue of already-stuck wallets.
- **Next:** Suggested — review #9404 and decide how to disposition this original PR.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9216); [2](https://github.com/fedimint/fedimint/pull/9216#pullrequestreview-5645386205); [3](https://github.com/fedimint/fedimint/pull/9216#issuecomment-6410157212); [4](https://github.com/fedimint/fedimint/pull/9216#issuecomment-6411534471).

#### [#9348 — Feature:Periodic rebalancing of e-cash notes](https://github.com/fedimint/fedimint/pull/9348)

- **Author:** @nzubepolycap-hub.
- **What was done this week:** Maintainer requested removing unrelated Docker/allocator changes from the ecash-rebalancing PR; author agreed to separate them. Discussion linked the existing rebalancing tracker #8313.
- **Current status:** Open. Author has committed to narrowing scope; retained evidence does not establish that cleanup or integration verification has happened.
- **Next:** Explicit action — author to remove unrelated changes and keep the PR focused on #8313.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9348); [2](https://github.com/fedimint/fedimint/pull/9348#issuecomment-6272374628); [3](https://github.com/fedimint/fedimint/pull/9348#issuecomment-6338011951).

#### [#9365 — fix(gwv2-client): commit incoming starts with their funding operations](https://github.com/fedimint/fedimint/pull/9365)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened atomic GatewayV2 incoming operation/start-event commits covering HTLC relays and direct swaps. Follow-up diagnosed a red upgrade job as installer cleanup failure after the upgrade-test step passed.
- **Current status:** Open. The 19 October investigation attributes the red job to existing installer-cleanup issue #9344, not an upgrade assertion; no fresh current-CI claim.
- **Next:** Suggested — review the atomic-commit implementation and distinguish installer cleanup failures from test failures during CI follow-up.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9365); [2](https://github.com/fedimint/fedimint/pull/9365#issuecomment-6273399396); [3](https://github.com/fedimint/fedimint/pull/9365#issuecomment-6273556410).

#### [#9366 — fix(lnv2-client): commit send operation and event together](https://github.com/fedimint/fedimint/pull/9366)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened an LNv2 send fix committing funding operations and SendPaymentEvent in one retry-safe module transaction.
- **Current status:** Open. Durable event enqueue is atomic, while ordered visibility remains asynchronous; the broader draft #8442 is unchanged.
- **Next:** Suggested — review funding/error compatibility and atomic-commit regression coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9366).

#### [#9367 — fix(mintv2-client): commit receive operation and event together](https://github.com/fedimint/fedimint/pull/9367)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened a MintV2 receive fix committing the operation/state machines and ReceivePaymentEvent together; regressions inspect real commit boundaries, rollback and conflict retry.
- **Current status:** Open. Uses a module-local autocommit without changing shared event APIs or schemas; does not backfill historical missing events.
- **Next:** Suggested — review atomicity and cancellation/commit-conflict regression coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9367).

#### [#9368 — docs(walletv2): explain why the pending-stack assert is unreachable](https://github.com/fedimint/fedimint/pull/9368)

- **Author:** @joschisan.
- **Reviewers:** @fedimint-tau.
- **What was done this week:** Opened a walletv2 pending-stack explanation. Review requested distinguishing the exponential fee floor from the actual charged fee and qualifying the default-configuration economic deterrent rather than asserting a hard invariant. The author reported addressing both points in bec3f9d.
- **Current status:** Open at bec3f9d. The timeline has the author's response but no subsequent review verdict; no runtime vulnerability was confirmed by this documentation review.
- **Next:** Suggested — re-review the revised explanation against the two documentation corrections.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9368); [2](https://github.com/fedimint/fedimint/pull/9266); [3](https://github.com/fedimint/fedimint/pull/9368#pullrequestreview-5574991266); [4](https://github.com/fedimint/fedimint/pull/9368#issuecomment-6294407137).

#### [#9369 — fix(gateway): reject overflowing channel amounts](https://github.com/fedimint/fedimint/pull/9369)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened checked channel-amount conversions: reject unrepresentable LND fields and LDK satoshi-to-millisatoshi overflow with ordinary backend errors.
- **Current status:** Open. This checks representation limits, not new monetary or liquidity policy; author reports 23 adapter-library tests passed.
- **Next:** Suggested — review backend conversion boundaries and rejection coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9369).

#### [#9370 — fix(cli): validate dev wait duration during argument parsing](https://github.com/fedimint/fedimint/pull/9370)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened CLI dev wait duration validation during argument parsing, rejecting nonfinite, negative and out-of-range values before client initialization.
- **Current status:** Open. Author reports actual-parser regressions and full CLI-library tests passed.
- **Next:** Suggested — review argument-compatibility behavior and parser regression coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9370).

#### [#9373 — \[Backport releases/v0.13\] fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9373)

- **Author:** @fedimint-bot.
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Opened and reviewed the v0.13 backport of the amount-parser panic fix; the review checked the release-specific conversion limit and boundary tests.
- **Current status:** Open with recorded approval; review was static and did not rerun tests. No merge-readiness claim.
- **Next:** Suggested — maintainer disposition of the reviewed release backport.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9373); [2](https://github.com/fedimint/fedimint/pull/9373#pullrequestreview-5576625203); [3](https://github.com/fedimint/fedimint/pull/9373#pullrequestreview-5576627171).

#### [#9375 — \[Backport releases/v0.12\] fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9375)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened the manual v0.12 backport of the oversized-amount parse fix after automatic cherry-picking failed; adapted regression-test imports for the older branch.
- **Current status:** Open. Author reports eight focused amount tests, 107 core-library tests and final-lint passed; these are reported results, not a fresh CI assessment.
- **Next:** Suggested — review the release-specific backport and validation.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9375).

#### [#9376 — \[Backport releases/v0.11\] fix(core): reject amounts above 21M BTC instead of panicking on parse](https://github.com/fedimint/fedimint/pull/9376)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened the manual v0.11 backport of the oversized-amount parse fix after automatic cherry-picking failed; adapted regression-test imports for the older branch.
- **Current status:** Open. Author reports eight focused amount tests and 99 core-library tests plus release-native lint/Clippy/sorting checks passed; these are reported results, not a fresh CI assessment.
- **Next:** Suggested — review the release-specific backport and validation.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9376).

#### [#9377 — fix(connectors): disable iroh-next port mapping on ios](https://github.com/fedimint/fedimint/pull/9377)

- **Author:** @otech47.
- **What was done this week:** Opened an iOS-only iroh-next change disabling port mapping at the endpoint builder even if another dependency re-enables the Cargo feature. The author reports simulator testing without router probes across joins, invoices and app launches; other platforms retain the mapper.
- **Current status:** Open. The retained timeline has no submitted review verdict. Author-reported simulator results are not independently reproduced here.
- **Next:** Suggested — review the iOS endpoint-builder change and platform-specific validation.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9377).

#### [#9384 — fix(gateway): reject oversupply amounts in handle_withdraw_msg](https://github.com/fedimint/fedimint/pull/9384)

- **Author:** @bhuvan-somisetty.
- **What was done this week:** Opened a follow-up gateway fix to reject above-maximum-supply withdrawal execution amounts before client selection or wallet execution, matching the preview guard from #9371. The description adds boundary/all and oversupply regression cases.
- **Current status:** Open; no submitted-review verdict was observed in the retained timeline.
- **Next:** Suggested — review the execution-path range guard and regression coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9384).

#### [#9387 — chore: update fedimint-ldk-node to 0.7.1](https://github.com/fedimint/fedimint/pull/9387)

- **Author:** @m1sterc001guy.
- **Reviewers:** @fedimint-tau.
- **What was done this week:** Proposed fedimint-ldk-node 0.7.1 with CLTV 144, SQLite changes and wallet-birthday handling. Review identified two configured-gateway persistence blockers: loading legacy fulfilled-HTLC state and out-of-order durable event-queue snapshots. Follow-up review retained both blockers after the rebase and linked tracking issue #9388.
- **Current status:** Open. The latest review did not approve the dependency selection; the author subsequently requested manual approval from @dpc and @joschisan.
- **Next:** Use corrected dependencies or safely exclude the two active failure paths, then obtain focused re-review; the author also requested manual maintainer approval.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9387); [2](https://github.com/fedimint/fedimint/pull/9387#pullrequestreview-5601268267); [3](https://github.com/fedimint/fedimint/pull/9387#issuecomment-6318514205); [4](https://github.com/fedimint/fedimint/pull/9387#issuecomment-6318628531); [5](https://github.com/fedimint/fedimint/issues/9388); [6](https://github.com/fedimint/fedimint/pull/9387#pullrequestreview-5601620786); [7](https://github.com/fedimint/fedimint/pull/9387#issuecomment-6322952335); [8](https://github.com/fedimint/fedimint/pull/8198); [9](https://github.com/fedimint/fedimint/pull/9389).

#### [#9389 — chore: remove impl-tools with explicit wallet input deref impls](https://github.com/fedimint/fedimint/pull/9389)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Proposed explicit wallet-input Deref implementations to remove impl-tools; diagnosed failing audit as inherited TLS advisories and linked separate modern fixes/mitigation documentation.
- **Current status:** Open; branch left unchanged during audit diagnosis. Separate #9393 merged, but that is not evidence this branch audit is now green or legacy TLS is fixed.
- **Next:** Explicit decision requested — wait for TLS remediation or establish ownership/publication route for a separately validated legacy transport backport under #9381.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9389); [2](https://github.com/fedimint/fedimint/pull/9389#issuecomment-6343882050); [3](https://github.com/fedimint/fedimint/pull/9389#issuecomment-6345173526).

#### [#9391 — feat: ROAST with BIP445](https://github.com/fedimint/fedimint/pull/9391)

- **Author:** @m1sterc001guy.
- **What was done this week:** Opened a draft ROAST alternative retaining Taproot/FROST descriptors but replacing the ZCash signing library with fedimint-bip445.
- **Current status:** Open draft; builds on #9031 and is an alternative to #8561. No substantive discussion or review is present in the retained timeline.
- **Next:** Suggested — review the draft signing-library substitution and its relationship to #8561/#9031.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9391).

#### [#9394 — docs: document interim LDK Bitcoind TLS mitigation](https://github.com/fedimint/fedimint/pull/9394)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Opened interim LDK operator-mitigation documentation using existing Bitcoin Core configuration over a trusted local connection or protected tunnel instead of legacy HTTPS Esplora.
- **Current status:** Open; documentation-only partial progress on #9381. Does not fix dependencies, change defaults, or establish deployment of a fixed release.
- **Next:** Suggested — maintainer review of the operational migration and transport safeguards; complete remediation remains in #9381.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9394).

#### [#9399 — perf(db): add writes that discard previous values](https://github.com/fedimint/fedimint/pull/9399)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **What was done this week:** Added explicit database writes that discard previous values, optimized RocksDB without bypassing conflict tracking, and applied them to validated mint-audit consolidation. Rebased and reported fresh tests on October 26.
- **Current status:** Open. October 26 report lists 914 Nextest passes, scoped database/RocksDB/mint tests, WASM and independent review; workspace doctest linking still fails as reproduced on trunk, not a green aggregate final-check.
- **Next:** Suggested — maintainer review of new write semantics and mint-audit validation/conflict invariants.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9399); [2](https://github.com/fedimint/fedimint/pull/9399#issuecomment-6411197856).

#### [#9403 — refactor(devimint): migrate backward-compatible module CLI calls](https://github.com/fedimint/fedimint/pull/9403)

- **Author:** @fedimint-tau.
- **Reviewers:** @dpc.
- **Approved by (recorded approvals):** @dpc.
- **What was done this week:** Opened a focused migration of 11 devimint deprecated global CLI calls to module commands supported by all default historical test versions. Incompatible older-version replacements remain untouched.
- **Current status:** Open; partial progress on #8644, not completion. PR reports CLI compatibility tests for current, v0.10.1, v0.11.2 and v0.12.0, plus focused upgrade/replay checks, not the full CI matrix.
- **Next:** Suggested — review command equivalence and historical-client compatibility before extending the migration.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9403).

#### [#9404 — fix(wallet-client): resume after committed recovery finalization](https://github.com/fedimint/fedimint/pull/9404)

- **Author:** @fedimint-tau.
- **What was done this week:** Opened the replacement for #9216, preserving original authorship/provenance and adding atomic finalization plus early marker-or-cursor completion detection and regression coverage.
- **Current status:** Open. PR body reports six wallet tests, 914 Nextest passes, WASM and both recovery integration scripts; aggregate final-check was not green due to a reproduced trunk doctest linker failure.
- **Next:** Suggested — maintainer review of the replacement recovery behavior and compatibility tests.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9404).

### abandoned

#### [#8198 — chore: Update Lightning dependencies](https://github.com/fedimint/fedimint/pull/8198)

- **Author:** @m1sterc001guy.
- **What was done this week:** Closed the older Lightning dependency-update draft explicitly in favor of #9387.
- **Current status:** Closed unmerged October 21. Retained current detail for #9387 remains open/unmerged, so supersession is not evidence the work completed elsewhere.
- **Next:** Explicit follow-up — continue replacement work in #9387.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8198); [2](https://github.com/fedimint/fedimint/pull/8198#issuecomment-6322964786); [3](https://github.com/fedimint/fedimint/pull/9387).

#### [#8774 — docs: custodial receive for notify-only gateway backends (draft LNv2 design + implementation specs)](https://github.com/fedimint/fedimint/pull/8774)

- **Author:** @douglaz.
- **What was done this week:** Author closed the custodial-receive design draft, explicitly saying the specification had drifted too far from master and was not currently needed.
- **Current status:** Closed unmerged October 25; author said the documents remain on the fork branch.
- **Next:** None stated; documentation is retained on the author's fork.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8774); [2](https://github.com/fedimint/fedimint/pull/8774#issuecomment-6394206606).

#### [#9266 — feature:pending tx cap is an assert! panics instead of erroring](https://github.com/fedimint/fedimint/pull/9266)

- **Author:** @nzubepolycap-hub.
- **Reviewers:** @fedimint-tau.
- **What was done this week:** Closed the proposed pending-stack error-path change in favor of documenting the existing fee-growth invariant in #9368.
- **Current status:** Closed unmerged. Closure explicitly rejects extra consensus surface/version changes for the asserted condition; reference #9368 remains open, so documentation has not been established as landed.
- **Next:** Follow the documentation alternative #9368; the original error-path proposal is closed.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9266); [2](https://github.com/fedimint/fedimint/pull/9266#issuecomment-6272452620).

#### [#9396 — perf(core): target database notifications with bounded key tracking](https://github.com/fedimint/fedimint/pull/9396)

- **Author:** @fedimint-tau.
- **What was done this week:** Proposed bounded exact-key database notification tracking; maintainer rejected its drop-based unregister/allocation tradeoffs in favor of logical in-memory notification channels. Closed the PR and created #9400 with a usage/redesign inventory.
- **Current status:** Closed unmerged October 22. The inventory is source-derived with explicitly guessed utilization scores, not production telemetry.
- **Next:** Explicit follow-up — maintainer architectural judgment on #9400 before notification migrations; no resubmission of the keyed-registry variant.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9396); [2](https://github.com/fedimint/fedimint/pull/9396#issuecomment-6349077581); [3](https://github.com/fedimint/fedimint/pull/9396#issuecomment-6349746515).

### unimportant

#### [#8561 — Opt-in Taproot and ROAST Wallets](https://github.com/fedimint/fedimint/pull/8561)

- **Author:** @m1sterc001guy.
- **Reviewers:** @fedimint-bot, @fedimint-tau, @m1sterc001guy.
- **What was done this week:** The only timestamped in-window timeline activity was an automatic cross-reference from #9391; no new implementation, review or design discussion was observed on this PR in the window.
- **Current status:** Open; the existing opt-in Taproot/ROAST wallet proposal is not newly completed.
- **Next:** Unknown — needs maintainer clarification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8561); [2](https://github.com/fedimint/fedimint/pull/9391).

#### [#9015 — fix(mint): validate decoded fee consensus](https://github.com/fedimint/fedimint/pull/9015)

- **Author:** @dpc.
- **Reviewers:** @elsirion, @fedimint-tau, @m1sterc001guy.
- **What was done this week:** Requested another review; no substantive in-window discussion, review, or source-update event is observed.
- **Current status:** Open. The substantive 15 October decoder review and 16 October conflict refresh predate this window; do not report them as this week's progress.
- **Next:** Suggested — obtain review of the current head and its narrowed configuration-decoding domain.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9015).

#### [#9301 — fix(lnv2): make select_receive_gateway public](https://github.com/fedimint/fedimint/pull/9301)

- **Author:** @AlphaSparrow.
- **What was done this week:** Only observed timestamped in-window activity is a force-push on October 24; retained discussion does not establish substantive progress from that push.
- **Current status:** Open. Current proposal unifies gateway selection using explicit Send/Receive/Any capability requirements and changes the Rust API; that body alone does not date new work to this week.
- **Next:** Unknown — needs maintainer clarification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9301).

#### [#9317 — chore: bump master to v0.14.0-alpha](https://github.com/fedimint/fedimint/pull/9317)

- **Author:** @elsirion.
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-bot, @fedimint-tau.
- **What was done this week:** Merged the routine master workspace version bump from 0.13.0-alpha to 0.14.0-alpha.
- **Current status:** Merged on October 20, 2026.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9317).

#### [#9332 — chore(deps): bump tracing-opentelemetry from 0.29.0 to 0.34.0](https://github.com/fedimint/fedimint/pull/9332)

- **Author:** @dependabot[bot].
- **Reviewers:** @fedimint-tau.
- **What was done this week:** The observed in-window activity was a head force-push on the existing tracing-opentelemetry update; no new substantive discussion or review was observed.
- **Current status:** Open. Historical discussion identified an OpenTelemetry-family mismatch and linked compatibility replacement #9336; that older verdict is not a fresh review of the force-pushed head.
- **Next:** Suggested — resolve the original update versus compatibility replacement #9336; do not infer this head is merge-ready.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9332).

#### [#9333 — chore(deps): bump getrandom from 0.3.3 to 0.4.2](https://github.com/fedimint/fedimint/pull/9333)

- **Author:** @dependabot[bot].
- **Reviewers:** @fedimint-bot, @fedimint-tau, @m1sterc001guy.
- **Approved by (recorded approvals):** @m1sterc001guy.
- **What was done this week:** The getrandom update received a recorded approval, entered the merge queue and was later removed from it on October 20; no substantive new analysis was observed in-window.
- **Current status:** Open. Merge-queue removal does not establish its cause, current CI result or merge readiness.
- **Next:** Suggested — inspect the current checks and queue disposition before deciding the next step.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9333); [2](https://github.com/fedimint/fedimint/pull/9333#pullrequestreview-5587834990).

#### [#9334 — chore(deps): bump tempfile from 3.20.0 to 3.27.0](https://github.com/fedimint/fedimint/pull/9334)

- **Author:** @dependabot[bot].
- **Reviewers:** @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** The tempfile dependency PR received head force-pushes on October 19 and 20, without observed in-window substantive discussion or new review.
- **Current status:** Open. Earlier source-review conclusions are historical and do not establish current-head approval or CI.
- **Next:** Suggested — check the updated head and hosted checks before a maintainer decision.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9334); [2](https://github.com/fedimint/fedimint/pull/9334#pullrequestreview-5477905671).

#### [#9335 — chore(deps): bump jsonrpsee-types from 0.24.9 to 0.26.1](https://github.com/fedimint/fedimint/pull/9335)

- **Author:** @dependabot[bot].
- **Reviewers:** @fedimint-bot, @fedimint-tau.
- **Approved by (recorded approvals):** @fedimint-tau.
- **What was done this week:** Routine dependency-update maintenance: a rebase was requested for markdown CI; bot replies explained why it left the Dependabot branch unchanged. The jsonrpsee-types bump subsequently merged.
- **Current status:** Merged October 26 at 05:04:52 UTC. The October 10 source review predates this window and is not new weekly review activity.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9335); [2](https://github.com/fedimint/fedimint/pull/9335#issuecomment-6295539445); [3](https://github.com/fedimint/fedimint/pull/9335#issuecomment-6296101139).

#### [#9336 — chore(deps): align OpenTelemetry family with tracing 0.34](https://github.com/fedimint/fedimint/pull/9336)

- **Author:** @fedimint-tau.
- **Reviewers:** @m1sterc001guy.
- **Approved by (recorded approvals):** @m1sterc001guy.
- **What was done this week:** Rebased the OpenTelemetry-family compatibility replacement without changing its dependency patch. The dated rebase comment reports local Markdown checking and pinned logging/daemon checks passing, correcting an earlier tooling-block statement.
- **Current status:** Open. The October 20 comment reported separate GitHub CI would run; current CI completion is not established by that comment.
- **Next:** Suggested — inspect current hosted checks and obtain the maintainer decision on the rebased head.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9336); [2](https://github.com/fedimint/fedimint/pull/9336#issuecomment-6295545081); [3](https://github.com/fedimint/fedimint/pull/9336#issuecomment-6295687136); [4](https://github.com/fedimint/fedimint/pull/9336#issuecomment-6296168811); [5](https://github.com/fedimint/fedimint/pull/9336#pullrequestreview-5589595730).

#### [#9337 — Feature:capture structured Lightning routing failure details in event log](https://github.com/fedimint/fedimint/pull/9337)

- **Author:** @nzubepolycap-hub.
- **Reviewers:** @fedimint-bot.
- **What was done this week:** Only observed in-window activity is review-request bookkeeping on October 19; substantive implementation narrative and review predate the window.
- **Current status:** Open. Existing proposal captures Lightning payment failure diagnostics; no newly submitted review or discussion was observed this week.
- **Next:** Unknown — needs maintainer clarification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9337).

#### [#9341 — chore: bump releases/v0.13 to v0.13.0-rc.0](https://github.com/fedimint/fedimint/pull/9341)

- **Author:** @elsirion.
- **Reviewers:** @fedimint-tau, @m1sterc001guy.
- **Approved by (recorded approvals):** @fedimint-tau, @m1sterc001guy.
- **What was done this week:** Merged the routine releases/v0.13 workspace version bump from beta.1 to 0.13.0-rc.0.
- **Current status:** Merged on October 20, 2026. The PR description calls for tagging v0.13.0-rc.0 from the merge result; tag creation is not established by these PR captures.
- **Next:** Tag v0.13.0-rc.0 from the merge result per the PR description, if not already completed (tag state unknown).
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9341); [2](https://github.com/fedimint/fedimint/pull/9341#pullrequestreview-5588066722).

#### [#9354 — feat(ui): show compact guardian availability observations](https://github.com/fedimint/fedimint/pull/9354)

- **Author:** @fedimint-tau.
- **What was done this week:** Rebased the compact guardian-availability UI proposal, preserving the feature patch. The October 20 publication comment reports pinned local UI/server checks and exact-head review passing; an earlier tooling-block statement was corrected.
- **Current status:** Open. Hosted CI was queued in the dated publication comment; no current CI result is established here.
- **Next:** Suggested — inspect current hosted CI and obtain maintainer review of the rebased head.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9354); [2](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6295571197); [3](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6295689353); [4](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6296173388).

## Issues

### done

#### [#9070 — CI: Upgrade Tests merge queue job not acquired by self-hosted runner](https://github.com/fedimint/fedimint/issues/9070)

- **What was done this week:** Closed after #9345 merged a concurrency/cancel-superseded-runs mitigation for Upgrade Tests runner contention.
- **Current status:** Closed as completed on October 19; the linked PR explicitly calls this a mitigation, not a confirmed root-cause fix.
- **Next:** Suggested: monitor for recurring runner-acquisition failures; no further action is explicitly assigned.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9070); [2](https://github.com/fedimint/fedimint/pull/9345).

#### [#9310 — client: transaction_builder_get_balance silently drops amounts on arithmetic overflow](https://github.com/fedimint/fedimint/issues/9310)

- **What was done this week:** Resolved transaction-builder amount/fee overflow handling through merged #9311; overflow now returns a typed error instead of continuing with incomplete totals.
- **Current status:** Closed as completed on October 20, immediately after the linked fix merged.
- **Next:** None — resolved.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9310); [2](https://github.com/fedimint/fedimint/pull/9311).

#### [#9355 — core: Amount::from_str panics on values above 21M BTC instead of returning an error](https://github.com/fedimint/fedimint/issues/9355)

- **What was done this week:** Resolved oversupply string parsing through merged #9356, returning a range error rather than panicking above 21M BTC.
- **Current status:** Closed as completed on October 19; backport work is tracked separately.
- **Next:** None — resolved on the main development branch; release-branch backports remain separate.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9355); [2](https://github.com/fedimint/fedimint/pull/9356).

### updated

#### [#8573 — Gateway/LND failures reach client as opaque `ErrorMessage: Invalid request`](https://github.com/fedimint/fedimint/issues/8573)

- **What was done this week:** Agreed that a length-capped HTTP text fallback on top of #9018 is welcome, with the Iroh half kept separate.
- **Current status:** Open; this is scoped diagnostics follow-up, not evidence of a landed fix.
- **Next:** Implement/review the capped text fallback; keep the Iroh change separate.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/8573); [2](https://github.com/fedimint/fedimint/issues/8573#issuecomment-6414562518); [3](https://github.com/fedimint/fedimint/pull/9018).

#### [#8644 — Migrate devimint tests off deprecated global CLI commands](https://github.com/fedimint/fedimint/issues/8644)

- **What was done this week:** Corrected the compatibility blocker to v0.10.1 and delivered #9403 migrating 11 safe CLI call sites after checking all three baseline parsers.
- **Current status:** Open; spend, withdraw, list-gateways and await-invoice remain gated on the compatibility baseline.
- **Next:** Review #9403; retain the remaining legacy calls until their replacements are available in supported baseline versions.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/8644); [2](https://github.com/fedimint/fedimint/issues/8644#issuecomment-6367045473); [3](https://github.com/fedimint/fedimint/issues/8644#issuecomment-6406882528); [4](https://github.com/fedimint/fedimint/issues/8644#issuecomment-6409855554); [5](https://github.com/fedimint/fedimint/pull/9403).

#### [#8908 — wallet: interrupted recover_from_slices permanently bricks recovery (insert_new_entry panics on re-run)](https://github.com/fedimint/fedimint/issues/8908)

- **What was done this week:** Confirmed the finalization-marker approach and identified a gap for wallets already stuck on shipped releases. Related PR discussion delivered replacement #9404 with legacy-cursor rescue and top-level recovery checks.
- **Current status:** Open; #9216 remains open and the replacement has been delivered, not merged.
- **Next:** Review #9404, including already-finalized markerless recovery coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/8908); [2](https://github.com/fedimint/fedimint/issues/8908#issuecomment-6403489776); [3](https://github.com/fedimint/fedimint/pull/9216); [4](https://github.com/fedimint/fedimint/pull/9404).

#### [#9025 — fedimintd RSS grows ~9 MB per active client (allocator/thread churn retention, not a data-structure leak)](https://github.com/fedimint/fedimint/issues/9025)

- **What was done this week:** Advanced the guardian-memory investigation through focused deadline, session-cache, buffer, write and ownership PRs; withdrew keyed notifications in favor of a logical-notification inventory. Bloom results did not justify changing defaults.
- **Current status:** Open. #9395, #9397, #9398, #9401 and #9402 merged; #9399 remains open, and other proposals retain design/measurement gates. No reproduced end-to-end guardian RSS improvement is claimed.
- **Next:** Choose acceptable revalidation semantics and notification direction in #9400; obtain integrated backpressure/retention evidence before P2P encode-once changes.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9025); [2](https://github.com/fedimint/fedimint/issues/9025#issuecomment-6347022334); [3](https://github.com/fedimint/fedimint/issues/9025#issuecomment-6348939209); [4](https://github.com/fedimint/fedimint/issues/9025#issuecomment-6350121198); [5](https://github.com/fedimint/fedimint/issues/9025#issuecomment-6408060827); [6](https://github.com/fedimint/fedimint/pull/9395); [7](https://github.com/fedimint/fedimint/pull/9396); [8](https://github.com/fedimint/fedimint/pull/9397); [9](https://github.com/fedimint/fedimint/pull/9398); [10](https://github.com/fedimint/fedimint/pull/9399); [11](https://github.com/fedimint/fedimint/issues/9400); [12](https://github.com/fedimint/fedimint/pull/9401); [13](https://github.com/fedimint/fedimint/pull/9402).

#### [#9358 — iroh 0.35 can block async runtime](https://github.com/fedimint/fedimint/issues/9358)

- **What was done this week:** A production report described a persistent Iroh 0.35 livelock. Follow-up investigated upstream behavior and delivered a minimal 0.35-compatible iroh-fedimint release-preparation PR.
- **Current status:** Open. The retained delivery comment reports prepared package/dry-run and tests, but no registry upload, tag, release, merge or Fedimint dependency update.
- **Next:** Maintainer package publication and downstream integration/validation remain; optional responsiveness/shutdown backports are separate.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9358); [2](https://github.com/fedimint/fedimint/issues/9358#issuecomment-6272878051); [3](https://github.com/fedimint/fedimint/issues/9358#issuecomment-6383277462); [4](https://github.com/fedimint/fedimint/issues/9358#issuecomment-6410165683); [5](https://github.com/fedimint/fedimint/issues/9358#issuecomment-6411156631); [6](https://github.com/fedimint/iroh/pull/1).

#### [#9378 — iroh-next port mapper raises the Local Network prompt on iOS](https://github.com/fedimint/fedimint/issues/9378)

- **What was done this week:** Reported that Iroh-next port mapping triggers the iOS Local Network prompt even when connector defaults disable the feature; linked fix #9377 disables it explicitly on iOS.
- **Current status:** Open; linked #9377 is also open in retained current detail.
- **Next:** Suggested: review #9377 and validate iOS prompt behavior.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9378); [2](https://github.com/fedimint/fedimint/pull/9377).

#### [#9379 — RFC: in-tree multisig module for accounts owned by k-of-n keys](https://github.com/fedimint/fedimint/issues/9379)

- **What was done this week:** Proposed an in-tree k-of-n account module and discussed FROST as an alternative, multi-unit support, coordination complexity and end-to-end UX.
- **Current status:** Open RFC; implementation, fee handling, recovery and privacy/API decisions remain unresolved.
- **Next:** Evaluate FROST/UX and multi-unit design; settle the RFC’s fee, recovery and query-privacy questions before implementation.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9379); [2](https://github.com/fedimint/fedimint/issues/9379#issuecomment-6322189000); [3](https://github.com/fedimint/fedimint-sdk/issues/485).

#### [#9381 — Track eMudhra TLS dependency mitigations, including the legacy LDK gateway stack](https://github.com/fedimint/fedimint/issues/9381)

- **What was done this week:** Coordinated TLS remediation: delivered modern verifier/root security floors (#9393), interim gateway mitigation docs (#9394), and assessed minimal legacy transport backports without a channel-state migration.
- **Current status:** Open; #9393 merged, #9394 remains open. Legacy package delivery/ownership is unresolved, so this is partial remediation, not a complete TLS fix or green audit.
- **Next:** Decide repositories/release ownership for corrected legacy packages (or explicit downstream ownership); validate final resolved versions and affected TLS/runtime compatibility.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9381); [2](https://github.com/fedimint/fedimint/issues/9381#issuecomment-6344076171); [3](https://github.com/fedimint/fedimint/issues/9381#issuecomment-6344662044); [4](https://github.com/fedimint/fedimint/issues/9381#issuecomment-6345052389); [5](https://github.com/fedimint/fedimint/pull/9393); [6](https://github.com/fedimint/fedimint/pull/9394); [7](https://github.com/fedimint/fedimint/pull/9389).

#### [#9383 — gateway: handle_withdraw_msg fails to reject oversupply withdrawal amounts](https://github.com/fedimint/fedimint/issues/9383)

- **What was done this week:** Reported that withdrawal execution lacks the oversupply validation already present in preview, with an early-validation guard and boundary tests proposed; linked #9384 implements the fix.
- **Current status:** Open; #9384 remains open in retained detail.
- **Next:** Suggested: review #9384 and verify oversupply rejection before wallet/client selection.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9383); [2](https://github.com/fedimint/fedimint/pull/9371); [3](https://github.com/fedimint/fedimint/pull/9384).

#### [#9386 — aquamarine and impl-tools pull in the unmaintained proc-macro-error and proc-macro-error2](https://github.com/fedimint/fedimint/issues/9386)

- **What was done this week:** Researched replacements and delivered dependency-free removals: explicit wallet deref impls in #9389 and preserved Mermaid source docs in #9390.
- **Current status:** Open; #9390 merged, #9389 remains open. The independent Tor/getset proc-macro-error2 path remains, and rendered diagrams became readable source.
- **Next:** Suggested: review #9389 and clarify whether the independent Tor dependency path needs follow-up.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9386); [2](https://github.com/fedimint/fedimint/issues/9386#issuecomment-6322307908); [3](https://github.com/fedimint/fedimint/issues/9386#issuecomment-6322324380); [4](https://github.com/fedimint/fedimint/issues/9386#issuecomment-6322803553); [5](https://github.com/fedimint/fedimint/pull/9389); [6](https://github.com/fedimint/fedimint/pull/9390).

#### [#9388 — Track upstream LDK persistence fixes needed by the node 0.7.1 upgrade](https://github.com/fedimint/fedimint/issues/9388)

- **What was done this week:** Created a dependency-fix tracker for the node 0.7.1 upgrade, recording two active gateway persistence compatibility/durability findings and required upstream corrections.
- **Current status:** Open; source-level findings are tracked, not fixed. No executable migration fixtures or runtime reproduction were claimed.
- **Next:** Record corrected upstream revisions/releases, add old-writer/new-reader and deterministic persistence/restart coverage, then select and re-review corrected dependencies.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9388); [2](https://github.com/fedimint/fedimint/pull/9387).

#### [#9392 — Iroh API: long-poll handlers outlive their client and pile up; each wake re-reads RocksDB](https://github.com/fedimint/fedimint/issues/9392)

- **What was done this week:** Diagnosed abandoned Iroh long-poll accumulation; delivered the shared deadline fix and session-cache proposal. A controlled Bloom experiment supported keeping current defaults until the post-fix request mix is measured.
- **Current status:** Open; #9395 and #9398 merged. Immediate disconnect cancellation remains a distinct complementary proposal; no production RSS improvement is established.
- **Next:** Evaluate logical-notification direction in #9400 and profile the remaining hit/miss mix before a Bloom policy or connector-retirement proposal.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9392); [2](https://github.com/fedimint/fedimint/issues/9392#issuecomment-6347178998); [3](https://github.com/fedimint/fedimint/issues/9392#issuecomment-6348918611); [4](https://github.com/fedimint/fedimint/issues/9392#issuecomment-6350023690); [5](https://github.com/fedimint/fedimint/pull/9395); [6](https://github.com/fedimint/fedimint/pull/9398); [7](https://github.com/fedimint/fedimint/pull/8993); [8](https://github.com/fedimint/fedimint/issues/9400).

#### [#9400 — Inventory database-key wakeups and logical notification replacements](https://github.com/fedimint/fedimint/issues/9400)

- **What was done this week:** Published a read-only inventory of 18 production wait expressions and 18 notify-enabled record types, with logical producers/consumers, estimated utilization, migration difficulty and lifecycle/test constraints.
- **Current status:** Open; this is an inventory/proposal, not an implemented notification migration or measured performance result.
- **Next:** Maintainers choose logical-channel migrations; preserve post-commit publication, durable catch-up, snapshot and cancellation semantics.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9400); [2](https://github.com/fedimint/fedimint/pull/9396); [3](https://github.com/fedimint/fedimint/pull/9398).

### abandoned

None.

### unimportant

#### [#9100 — Lightning clients reject valid BOLT11 invoices on Testnet4](https://github.com/fedimint/fedimint/issues/9100)

- **What was done this week:** Only a handle ping and its mention/subscription events were observed; no new technical diagnosis or implementation in this window.
- **Current status:** Open; the Testnet4 invoice compatibility defect remains tracked.
- **Next:** Unknown — needs maintainer clarification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9100); [2](https://github.com/fedimint/fedimint/issues/9100#issuecomment-6272821747).

#### [#9374 — Backport PR `#9356` fix(core): reject amounts above 21M BTC ...](https://github.com/fedimint/fedimint/issues/9374)

- **What was done this week:** The backport bot opened a routine failure tracker for #9356.
- **Current status:** Open; existing backport PRs #9373 (v0.13), #9375 (v0.12) and #9376 (v0.11) are all open in retained current details.
- **Next:** Suggested: review the existing backport PRs #9373, #9375 and #9376, and reconcile this failure tracker with their coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9374); [2](https://github.com/fedimint/fedimint/pull/9356); [3](https://github.com/fedimint/fedimint/pull/9373); [4](https://github.com/fedimint/fedimint/pull/9375); [5](https://github.com/fedimint/fedimint/pull/9376).
