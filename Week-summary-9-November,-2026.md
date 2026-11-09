# Week summary: 9 November, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-11-01T22:00:23Z <= activity < 2026-11-09T14:00:23Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-11-09T14:12:00Z
- **Current status checked (UTC):** 2026-11-09T14:02:20Z–2026-11-09T14:03:39Z for discovered items; supplementary duplicate-resolution check at 2026-11-09T14:05:54Z.

**Coverage:** Bounded, all-state issue and PR searches for `updated:>=2026-11-01T22:00:23Z`, sorted by most recently updated, with no upper updated cutoff. Discovery returned **11 issues and 36 PRs** against caps of 150 each; neither cap was hit. All 47 candidates were inspected using complete paginated timelines and current details. **44 items had observed in-window activity: 34 PRs and 10 issues.** PR categories contain 6 done, 22 updated, 0 abandoned, and 6 unimportant; issue categories contain 3 done, 7 updated, 0 abandoned, and 0 unimportant. No timestamped in-window activity was observed in the consulted sources for PRs #8213 and #8442 or issue #9319; an updated discovery timestamp alone was not treated as evidence of an edit's content or timing. No candidates were left uninspected for budget reasons. One additional PR, #9093, was checked only to resolve #9467's duplicate closure, not included as new weekly activity. Other cross-referenced items are context, not an expansion into historical inventory. Inline review comments were additionally consulted for #9468. Timeline comments and submitted reviews supplied discussion and attribution; no bulk commit/check collection was needed.

No collection requests failed and no budget stop occurred. Collection used 100 estimated API requests of the 1,000-request budget, including a conservative discovery allowance, and approximately five minutes of the 30-minute collection budget; no retries were used. The latest observed core quota was 4,771, above the 1,000-request reserve. Discovery commands did not expose quota headers. This is not an exhaustive repository history or an atomic snapshot: search-index delays, reference-only activity on older non-discovered items, deleted/inaccessible events, and unavailable edit or push history can omit activity. Commit dates were not treated as push dates. Test and review outcomes below are attributed reports, not tests rerun for this summary.

PR credits cover the consulted submitted-review history, not just this window. **Approved by (recorded approvals)** excludes dismissed reviews and does not establish current-head approval or merge readiness.

## Overview

**Main progress:** Mint recovery's output polling fix landed, along with database removal-write tracking, the legacy Iroh transport fork, smaller release builds, and replacement macOS CI runners. New proposals address gateway reliability, deposit/payment history completeness, Testnet4 invoices, guardian setup validation, and cached client API versions.

**Main blockers / next actions:** Retest the affected gateway's memory growth independently of the now-resolved Iroh runtime-spin issue. Review the open recovery and payment fixes, resolve dependency-upgrade compatibility findings, and investigate recurring CI failures. The Testnet4 client proposal also needs a decision on Simnet invoices.

## Pull requests

### done

#### [#9362 — build: disable release debuginfo](https://github.com/fedimint/fedimint/pull/9362)

- **Author:** @fedimint-tau
- **Reviewers:** @dpc
- **Approved by (recorded approvals):** @dpc
- **What was done this week:** Merged November 2. Release builds disable DWARF debuginfo to reduce package/image size while preserving panic-origin locations and ordinary function symbols; development and CI profiles retain their existing line tables.
- **Current status:** Merged. The documented tradeoff is loss of DWARF-backed source-line resolution for individual stack frames; this does not claim all compiler/vendor references disappear from images.
- **Next:** None — merged.

#### [#9407 — fix(iroh): use the published Fedimint transport fork](https://github.com/fedimint/fedimint/pull/9407)

- **Author:** @fedimint-tau
- **Reviewers:** @dpc
- **Approved by (recorded approvals):** @dpc
- **What was done this week:** Adopted the published `iroh-fedimint =0.35.0` fork for the legacy transport's backpressure fix and merged November 8. [Queue troubleshooting](https://github.com/fedimint/fedimint/pull/9407#issuecomment-6716983557) identified retired macOS runners; after the separate CI repair, [another attempt exposed a Nix-installer connection/retry failure](https://github.com/fedimint/fedimint/pull/9407#issuecomment-6725032683).
- **Current status:** Merged after queue retries. The later [best-effort diagnosis](https://github.com/fedimint/fedimint/pull/9407#issuecomment-6725286828) distinguishes the installer retry bug from an unproven infrastructure culprit. The fork does not guarantee immediate progress under sustained backpressure.
- **Next:** Suggested follow-up — harden installer connection/retry handling separately; the PR itself is merged.

#### [#9415 — fix(core): update commit_tracker.has_writes on remove operations](https://github.com/fedimint/fedimint/pull/9415)

- **Author:** @bhuvan-somisetty
- **Reviewers:** @fedimint-tau
- **Approved by (recorded approvals):** @fedimint-tau
- **What was done this week:** Merged November 2, making single-entry database removals mark transactions as having writes so dropping deletion-only transactions without committing no longer bypasses the warning.
- **Current status:** Merged.
- **Next:** None — merged.

#### [#9465 — fix(mint-client): wait for tx acceptance before polling output outcomes](https://github.com/fedimint/fedimint/pull/9465)

- **Author:** @maan2003
- **Reviewers:** @dpc, @fedimint-tau
- **Approved by (recorded approvals):** @dpc, @fedimint-tau
- **What was done this week:** Opened and merged the recovery fix that waits for transaction acceptance before opening output-outcome long polls. Restored notes without accepted transactions use backed-off blind-nonce checks instead of indefinitely occupying request slots. [Review](https://github.com/fedimint/fedimint/pull/9465#pullrequestreview-5756502031) noted optional regression-coverage and advertised-API clarifications.
- **Current status:** Merged November 3; resolves #9464 without changing state-machine encoding.
- **Next:** None — merged.

#### [#9467 — feat(walletv2): serve pending receives with their confirmations](https://github.com/fedimint/fedimint/pull/9467)

- **Author:** @maan2003
- **What was done this week:** Proposed a pending-deposit confirmation endpoint, then [closed the duplicate](https://github.com/fedimint/fedimint/pull/9467#issuecomment-6607237200) after identifying existing coverage.
- **Current status:** Closed unmerged November 3; the work was already delivered by [#9093](https://github.com/fedimint/fedimint/pull/9093), merged October 14, before this window. Categorized as done because completion elsewhere was verified, not because this PR merged.
- **Next:** None — functionality already landed.

#### [#9485 — fix(ci): replace retired macOS 14 runners](https://github.com/fedimint/fedimint/pull/9485)

- **Author:** @fedimint-tau
- **Reviewers:** @dpc
- **Approved by (recorded approvals):** @dpc
- **What was done this week:** Replaced three `macos-14` matrix entries with `macos-15` after runner retirement prevented #9407's macOS jobs from starting. The change retained architecture, gates, and test coverage; [approval](https://github.com/fedimint/fedimint/pull/9485#pullrequestreview-5817533806) preceded merge.
- **Current status:** Merged November 8. This addresses a concrete CI execution blocker, not merely routine pin churn.
- **Next:** Suggested — monitor hosted macOS execution; no broader CI fix is implied.

### updated

#### [#9031 — feat(bip445): add FROST threshold signatures and a secp256k1 DKG](https://github.com/fedimint/fedimint/pull/9031)

- **Author:** @joschisan
- **Reviewers:** @fedimint-tau
- **What was done this week:** The author [reported fixes](https://github.com/fedimint/fedimint/pull/9031#issuecomment-6659195312) for cancelling-contribution DKG panics, secret-share-bound nonce derivation, and the 128-participant bound, then [updated vectors to draft v0.12.1](https://github.com/fedimint/fedimint/pull/9031#issuecomment-6659362105), including the 128-participant case and a public-share harness correction.
- **Current status:** Open draft. This prepares walletv2 threshold BIP340 signing; the new library and DKG are not yet called. The author notes that explicit n=129 vector error cases cannot be represented by the signing API, with bounds instead covered in DKG/identity unit tests.
- **Next:** Suggested follow-up — re-review the reported blocker fixes and current vectors before progressing the draft.

#### [#9090 — feat(client): five accounts per federation](https://github.com/fedimint/fedimint/pull/9090)

- **Author:** @joschisan
- **What was done this week:** [Design discussion](https://github.com/fedimint/fedimint/pull/9090#issuecomment-6638000755) compared five client-side balances in one client against sharing fetches between independent clients. @dpc [supported the scoped design while requesting UX investigation](https://github.com/fedimint/fedimint/pull/9090#issuecomment-6640286052); the author [explained account-specific addresses and automatic recovery](https://github.com/fedimint/fedimint/pull/9090#issuecomment-6687646000). The head was also force-pushed.
- **Current status:** Open. Accounts share a root seed, database, and lifecycle rather than providing independent-wallet isolation; the set is fixed at five and the API requires explicit account selection. No submitted reviews are recorded in the retained timeline.
- **Next:** Continue the requested UX evaluation, including naming and how account visibility/recovery is presented.

#### [#9202 — fix(wallet-client): retry a deposit the Bitcoin backend cannot prove](https://github.com/fedimint/fedimint/pull/9202)

- **Author:** @Atishyy27
- **Reviewers:** @fedimint-bot, @dpc, @fedimint-tau
- **Approved by (recorded approvals):** @dpc, @fedimint-tau
- **What was done this week:** After the walletv2 timeout fix landed, the author [asked to return this deposit-retry fix to the queue](https://github.com/fedimint/fedimint/pull/9202#issuecomment-6693488054) on November 6.
- **Current status:** Open. The fix propagates failed proof construction so the pegin monitor retries rather than panicking or silently recording the output as claimed. It only addresses the pegin-monitor portion of #8976; the separate deposit-state-machine site remains outside this change. Recorded approvals follow earlier changes-requested reviews; they are not a current-head readiness guarantee.
- **Next:** Maintainers to decide whether to return it to the merge queue, as requested.

#### [#9368 — docs(walletv2): explain why the pending-stack assert is unreachable](https://github.com/fedimint/fedimint/pull/9368)

- **Author:** @joschisan
- **Reviewers:** @fedimint-tau
- **Approved by (recorded approvals):** @fedimint-tau
- **What was done this week:** [Re-review](https://github.com/fedimint/fedimint/pull/9368#pullrequestreview-5802525067) reported that the revised explanation resolved earlier blocking documentation findings by distinguishing the exponential floor from the selected feerate and limiting the economic argument to generated/default configuration. A recorded approval followed; timeline events show queue entry at 15:33:27 UTC and removal at 16:14:34 UTC on November 6.
- **Current status:** Open. This changes explanatory comments, not runtime behavior. The re-review retained an optional precision nit: strong economic deterrence is not mathematical impossibility. The consulted evidence does not explain the queue removal.
- **Next:** Suggested follow-up — determine why the queue removed it and whether to retry; optionally tighten the comment as suggested in review.

#### [#9454 — fix(server-core): recognise testnet4 by its chain id](https://github.com/fedimint/fedimint/pull/9454)

- **Author:** @amartya1523
- **Reviewers:** @Christopherdominic
- **Approved by (recorded approvals):** @Christopherdominic
- **What was done this week:** [Review and approval](https://github.com/fedimint/fedimint/pull/9454#pullrequestreview-5784615280) confirmed the Testnet4 block-1 mapping and table-test coverage, addressing guardians incorrectly reporting Regtest, failing wallet network checks, and choosing the fixed regtest fee rate.
- **Current status:** Open. The review explicitly separates this server-side fix from the client invoice-currency problem; the reviewer reported source review without local execution.
- **Next:** Suggested follow-up — maintainer merge consideration; track the separate client-side invoice fix independently.

#### [#9463 — feat(server): allow resetting availability observations for one peer](https://github.com/fedimint/fedimint/pull/9463)

- **Author:** @shaurya947
- **Reviewers:** @fedimint-tau
- **Approved by (recorded approvals):** @fedimint-tau
- **What was done this week:** Proposed guardian-local resets of one peer's availability history and received review, updates, and a renewed [approval](https://github.com/fedimint/fedimint/pull/9463#pullrequestreview-5759675328). Queue attempts did not result in a merge; a November 3 failure was [reported as the existing Node 24 cleanup problem](https://github.com/fedimint/fedimint/issues/9344#issuecomment-6617111713).
- **Current status:** Open. An earlier approval was dismissed; the subsequent recorded approval is listed. These diagnostics are not a change to consensus rules.
- **Next:** Suggested — resolve the applicable queue/CI failures and retry the integration path.

#### [#9466 — fix(devimint): reserve global ports with a single port_alloc call](https://github.com/fedimint/fedimint/pull/9466)

- **Author:** @Markadrian6399
- **What was done this week:** Opened a proposal to reserve global ports as one contiguous range, reducing repeated contention on the shared allocator lock. The proposal includes range-boundary and allocation-size tests.
- **Current status:** Open; the underlying allocator's blocking lock remains unchanged.
- **Next:** Suggested — review the range allocation and test the motivating startup-timeout scenario.

#### [#9468 — fix(mint-client): prevent stuck output state machines on recovery and timeout (#9464)](https://github.com/fedimint/fedimint/pull/9468)

- **Author:** @afurious
- **Reviewers:** @fedimint-bot
- **What was done this week:** Proposed recovery pruning and timeout abortion. [Inline review](https://github.com/fedimint/fedimint/pull/9468#discussion_r4457224985) warned that treating a timeout as rejection can leave a later-accepted note unrecorded; the same concern was raised for multiple outputs.
- **Current status:** Open. The underlying issue was separately resolved by merged #9465; this alternative has not merged.
- **Next:** Address the distinction between never-submitted and still-pending transactions; suggested — reconcile whether any follow-up remains after #9465.

#### [#9469 — fix(mint-client): make NoteIndex::prev return the previous index](https://github.com/fedimint/fedimint/pull/9469)

- **Author:** @coolstack-coder
- **What was done this week:** Opened a fix changing subtraction by zero to subtraction by one, with regression coverage for recovery resuming at the backed-up next note index.
- **Current status:** Open. The proposal describes an unnecessary skipped recovery index, not loss of funds.
- **Next:** Suggested — review the recovery index semantics and regression test.

#### [#9470 — fix(walletv2-client): ignore blind guardians when merging the pending tip](https://github.com/fedimint/fedimint/pull/9470)

- **Author:** @coolstack-coder
- **What was done this week:** Proposed excluding zero-height responses from pending-tip voting so guardians without backend visibility do not incorrectly reduce displayed deposit confirmations to zero.
- **Current status:** Open, with tests covering partial visibility, threshold visibility, and all guardians blind.
- **Next:** Suggested — review the fallback and confirmation-progress behavior.

#### [#9471 — fix(lightning): keep the path of an LDK Esplora URL with a port](https://github.com/fedimint/fedimint/pull/9471)

- **Author:** @coolstack-coder
- **What was done this week:** Proposed preserving paths such as `/api` when rebuilding an Esplora URL containing an explicit port, instead of stripping the path with the trailing slash.
- **Current status:** Open, with URL-shape regression tests.
- **Next:** Suggested — review and verify against a path-prefixed Esplora endpoint.

#### [#9472 — fix(gateway): read every event in payment_log pagination](https://github.com/fedimint/fedimint/pull/9472)

- **Author:** @coolstack-coder
- **What was done this week:** Proposed inclusive end-position handling and reading the oldest batch, preventing missing payment events at page boundaries and in sparse histories.
- **Current status:** Open; the proposed tests exercise complete traversal, sparse filtering, and page-size stopping.
- **Next:** Suggested — review the pagination contract against the UI's next-page requests.

#### [#9473 — fix(bitcoind): page through listtransactions for the full script history](https://github.com/fedimint/fedimint/pull/9473)

- **Author:** @coolstack-coder
- **What was done this week:** Proposed paginating beyond Bitcoin Core's default ten returned entries, deduplicating transactions, and matching the existing 1,000-transaction history limit rather than silently returning incomplete deposit history.
- **Current status:** Open, with mock-RPC pagination and limit tests.
- **Next:** Suggested — review history ordering, deduplication, and deposit-recovery behavior.

#### [#9474 — fix(ci): measure the full Nix closure size in release builds](https://github.com/fedimint/fedimint/pull/9474)

- **Author:** @Markadrian6399
- **What was done this week:** Proposed using `closureSize`, quoted comparisons, and explicit invalid-value failure instead of a runner-dependent filter that could skip the release-size gate.
- **Current status:** Open. The proposal notes ordinary PR CI does not exercise this tag-only step.
- **Next:** Validate the gate with an RC tag; consider #9362 alongside any backport to release branches with larger closures.

#### [#9477 — fix(server): reject duplicate guardian names in setup API and DKG](https://github.com/fedimint/fedimint/pull/9477)

- **Author:** @bhuvan-somisetty
- **What was done this week:** Proposed rejecting local/peer guardian-name collisions, preserving identical-code idempotence, and defensively checking uniqueness before DKG, with unit tests.
- **Current status:** Open; targets #9476.
- **Next:** Suggested — review validation and idempotence behavior.

#### [#9478 — chore(deps): bump rcgen from 0.13.2 to 0.14.10](https://github.com/fedimint/fedimint/pull/9478)

- **Author:** @dependabot[bot]
- **Reviewers:** @fedimint-bot, @fedimint-tau
- **What was done this week:** The dependency proposal received a [compatibility finding](https://github.com/fedimint/fedimint/pull/9478#pullrequestreview-5810408298): the server's certificate-key access needs updating for the changed rcgen API. A later automated force-push was observed.
- **Current status:** Open. The review's published-source verification was incomplete; that is a limitation of that dependency review, not a failed read in this report. The historical finding is not represented as a fresh validation of the later head.
- **Next:** Update the consumer API and verify the server build and dependency-source checks.

#### [#9479 — chore(deps): bump opentelemetry-otlp from 0.28.0 to 0.33.1](https://github.com/fedimint/fedimint/pull/9479)

- **Author:** @dependabot[bot]
- **Reviewers:** @fedimint-bot, @fedimint-tau
- **What was done this week:** [Review](https://github.com/fedimint/fedimint/pull/9479#pullrequestreview-5810427626) identified an exporter/SDK trait-version mismatch when upgrading the exporter alone.
- **Current status:** Open. Review reported a source-supported compile-time incompatibility, not a reproduced compiler diagnostic; its upstream package verification also remained incomplete.
- **Next:** Update the OpenTelemetry family and consumers together, or retain the compatible exporter, then verify the telemetry-enabled build and package checks.

#### [#9481 — fix(ln-client): accept tb BOLT11 invoices on testnet4 federations](https://github.com/fedimint/fedimint/pull/9481)

- **Author:** @Christopherdominic
- **What was done this week:** Proposed explicit network/currency helpers shared by both Lightning clients and Testnet4 receive invoices with the `lntb` prefix. [Review request](https://github.com/fedimint/fedimint/pull/9481#issuecomment-6705543252) highlighted an unresolved Simnet behavior choice.
- **Current status:** Open; targets #9100. Server chain identification is separately proposed in #9454.
- **Next:** Review the helpers and decide whether regtest should retain acceptance of Simnet (`sb`) invoices.

#### [#9482 — fix(connectors): show plain-text gateway error bodies](https://github.com/fedimint/fedimint/pull/9482)

- **Author:** @Atishyy27
- **What was done this week:** Proposed exposing a capped, control-character-sanitized plain-text error excerpt instead of only an HTTP status, while retaining bounded reads and structured-error handling.
- **Current status:** Open; the author states it builds on #9018 and only the final commit is new.
- **Next:** Suggested — review the dependent change and error-display behavior.

#### [#9483 — fix(client): heal a cached api version set that lacks supported modules](https://github.com/fedimint/fedimint/pull/9483)

- **Author:** @Atishyy27
- **Reviewers:** @fedimint-bot
- **Approved by (recorded approvals):** @fedimint-bot
- **What was done this week:** Proposed filling missing supported modules from stored peer API summaries before returning a cached version set, while preserving already-cached entries. Received [approval](https://github.com/fedimint/fedimint/pull/9483#pullrequestreview-5811568729).
- **Current status:** Open; targets #9105.
- **Next:** Suggested — complete maintainer review and integration checks.

#### [#9484 — fix(gateway): report the spendable on-chain balance](https://github.com/fedimint/fedimint/pull/9484)

- **Author:** @maan2003
- **Reviewers:** @fedimint-tau
- **What was done this week:** Proposed exposing funds available for on-chain sends, then revised the approach to keep total balance and add an optional spendable-balance field. [Review of the earlier head](https://github.com/fedimint/fedimint/pull/9484#pullrequestreview-5814651641) clarified pending-change and fee semantics.
- **Current status:** Open. The earlier approval was dismissed after an update and is not counted. The current description preserves total balance for restore compatibility.
- **Next:** Suggested — review the revised optional-field approach and both LDK/LND balance semantics.

#### [#9486 — fix(lnv2-client): retry failed gateway requests](https://github.com/fedimint/fedimint/pull/9486)

- **Author:** @maan2003
- **Reviewers:** @fedimint-tau
- **What was done this week:** Proposed retries for routing-info and invoice requests, using a fresh incoming contract for each invoice attempt. [Source review](https://github.com/fedimint/fedimint/pull/9486#pullrequestreview-5825135281) passed and clarified that backoff time is not an overall request deadline.
- **Current status:** Open. A later force-push dismissed the recorded approval; no approval is credited here.
- **Next:** Suggested — review the latest head and finish integration checks.

### abandoned

None.

### unimportant

#### [#9333 — chore(deps): bump getrandom from 0.3.3 to 0.4.2](https://github.com/fedimint/fedimint/pull/9333)

- **Author:** @dependabot[bot]
- **Reviewers:** @fedimint-bot, @fedimint-tau, @m1sterc001guy
- **What was done this week:** Routine automated force-push November 8; no meaningful in-window review or discussion was observed.
- **Current status:** Open. Previously recorded approvals are dismissed and therefore excluded from approval credits.
- **Next:** Suggested follow-up — review the refreshed head before deciding on merge.

#### [#9423 — fix(client): quote mintv2 fees without creating change notes](https://github.com/fedimint/fedimint/pull/9423)

- **Author:** @otech47
- **Reviewers:** @fedimint-tau
- **What was done this week:** Routine force-push and renewed review request November 2–3; the retained timeline does not establish a meaningful new implementation change this week.
- **Current status:** Open. The earlier recorded approval is dismissed.
- **Next:** Review the revised head, as requested.

#### [#9424 — fix(lnv2): check invoice expiry with the wasm clock](https://github.com/fedimint/fedimint/pull/9424)

- **Author:** @otech47
- **Reviewers:** @fedimint-tau
- **What was done this week:** Routine force-push, dismissal of the earlier approval, and renewed review request November 2–3; no new substantive review was observed.
- **Current status:** Open; the earlier approval is dismissed.
- **Next:** Review the revised head, as requested.

#### [#9430 — docs: use the direct developer discord invite](https://github.com/fedimint/fedimint/pull/9430)

- **Author:** @otech47
- **Reviewers:** @fedimint-tau
- **What was done this week:** Routine documentation-link maintenance discussion: @dpc [reported that the chat redirect still seemed broken](https://github.com/fedimint/fedimint/pull/9430#issuecomment-6583861439) on November 2.
- **Current status:** Closed unmerged since October 29, before the reporting window. Retained evidence does not establish whether equivalent changes landed elsewhere.
- **Next:** Suggested follow-up — confirm the current chat-link behavior and decide whether a documentation or redirect repair is still needed.

#### [#9475 — chore(core): replace vendored format_hex with hex-conservative](https://github.com/fedimint/fedimint/pull/9475)

- **Author:** @Christopherdominic
- **What was done this week:** Proposed routine removal of a vendored hex formatter in favor of existing dependencies and [requested review](https://github.com/fedimint/fedimint/pull/9475#issuecomment-6658195970).
- **Current status:** Open; the proposal discloses public-helper removal and a minimum-width formatting difference.
- **Next:** Requested review by @tvolk131 and @elsirion; suggested — check downstream compatibility.

#### [#9480 — fix(ui): name guardian backup downloads by date and peer](https://github.com/fedimint/fedimint/pull/9480)

- **Author:** @dpc
- **Reviewers:** @fedimint-tau
- **Approved by (recorded approvals):** @fedimint-tau
- **What was done this week:** Proposed a small download-naming improvement using UTC date and a sanitized guardian name; [review](https://github.com/fedimint/fedimint/pull/9480#pullrequestreview-5811249136) found no actionable issue.
- **Current status:** Open; archive contents and authentication are unchanged.
- **Next:** Suggested — complete integration and verify an actual browser download.

## Issues

### done

#### [#9358 — iroh 0.35 can block async runtime](https://github.com/fedimint/fedimint/issues/9358)

- **What was done this week:** [Resolution discussion](https://github.com/fedimint/fedimint/issues/9358#issuecomment-6725598246) confirmed the adopted legacy Iroh fork addresses the non-yielding blocked-send loop; the issue was closed after #9407 merged.
- **Current status:** Closed as completed November 8. This does not establish deployment in existing releases or resolution of the separate heap-growth report.
- **Next:** None — resolved on master.

#### [#9414 — core(db): raw_remove_entry and raw_remove_entry_no_previous do not update commit_tracker.has_writes](https://github.com/fedimint/fedimint/issues/9414)

- **What was done this week:** [Follow-up](https://github.com/fedimint/fedimint/issues/9414#issuecomment-6583930274) tied both removal methods and regression coverage to #9415; the issue closed after that PR merged.
- **Current status:** Closed as completed November 2.
- **Next:** None — resolved.

#### [#9464 — mint-client: recovery restores pending notes as output state machines that never finish, which can starve the client's API connection](https://github.com/fedimint/fedimint/issues/9464)

- **What was done this week:** Reported a recovery-related request-slot starvation problem, including an observed wallet with 53 stuck polls. The discussion generated competing proposals; [#9465](https://github.com/fedimint/fedimint/pull/9465) landed an acceptance gate before output polling.
- **Current status:** Closed as completed November 3. The alternative #9468 remains open with review concerns.
- **Next:** None — resolved by #9465.

### updated

#### [#9099 — Mint input refund recovery can terminate without restoring recoverable notes](https://github.com/fedimint/fedimint/issues/9099)

- **What was done this week:** [Diagnosis](https://github.com/fedimint/fedimint/issues/9099#issuecomment-6583976415) distinguished input refunds from the recent backup gap-window fixes. @sadeeqrabiu [offered a scoped v1/v2 implementation](https://github.com/fedimint/fedimint/issues/9099#issuecomment-6584153702) with backward-compatible state additions and bounded recovery transitions.
- **Current status:** Open; the discussion did not establish a landed input-refund fix.
- **Next:** @sadeeqrabiu proposed implementing both mint versions and shared regression coverage while preserving database compatibility.

#### [#9100 — Lightning clients reject valid BOLT11 invoices on Testnet4](https://github.com/fedimint/fedimint/issues/9100)

- **What was done this week:** [Follow-up](https://github.com/fedimint/fedimint/issues/9100#issuecomment-6657505791) confirmed the lossy network/currency conversion remained and separated the client fix from server chain identification. Client PR #9481 was subsequently opened.
- **Current status:** Open; both client #9481 and server #9454 proposals remain open.
- **Next:** Review #9481 and resolve its Simnet compatibility question.

#### [#9120 — gatewayd v0.12.0: sustained heap growth in iroh DISCO ping state — ~200 MiB/h, OOMKilled daily](https://github.com/fedimint/fedimint/issues/9120)

- **What was done this week:** [Updated assessment](https://github.com/fedimint/fedimint/issues/9120#issuecomment-6725643390) separated the merged runtime-spin fix from unresolved DISCO ping-state growth and set out a concrete verification plan.
- **Current status:** Open. No measurement in the consulted discussion establishes that #9407 fixes this heap-growth problem.
- **Next:** Retest the affected gateway on a build containing #9407 through the previous failure window; if growth persists, compare an opt-in no-hole-punch experiment while measuring connectivity and relay costs.

#### [#9344 — CI: nix-installer-action post-job cleanup crash under Node 24](https://github.com/fedimint/fedimint/issues/9344)

- **What was done this week:** [Another occurrence](https://github.com/fedimint/fedimint/issues/9344#issuecomment-6617111713) was reported after #9463's Linux build/test work completed, with failure in the install action's post-job cleanup.
- **Current status:** Open; the report distinguished the cleanup failure from the PR's code changes.
- **Next:** Refresh or replace the pinned installer action with a Node-24-compatible revision, using publication authority capable of updating the workflow.

#### [#9359 — CI: fedimint-ln peer_availability_reports_the_offline_peer timed out in merge queue](https://github.com/fedimint/fedimint/issues/9359)

- **What was done this week:** [A recurrence](https://github.com/fedimint/fedimint/issues/9359#issuecomment-6611816711) timed out during #9407's queue run with `iroh: false`; the report pointed to existing test-focused work rather than blaming the transport dependency change.
- **Current status:** Open. The weekly collection did not independently inspect #9426's current state.
- **Next:** Follow the report's recommendation to review #9426 or reproduce the focused offline-peer wait under the same test mode.

#### [#9461 — Client cannot route all traffic through Tor: iroh, HTTP gateways and pkarr bypass the tor feature](https://github.com/fedimint/fedimint/issues/9461)

- **What was done this week:** The issue was assigned and @dpc [requested a deep-dive discussion](https://github.com/fedimint/fedimint/issues/9461#issuecomment-6583782944), involving @elsirion.
- **Current status:** Open; the consulted activity records a design discussion request, not an implemented routing change.
- **Next:** Discuss the intended Tor traffic-routing policy on a deep-dive call.

#### [#9476 — config(setup): SetupApi::add_peer_setup_code does not enforce unique guardian names](https://github.com/fedimint/fedimint/issues/9476)

- **What was done this week:** Opened a report of duplicate guardian names during setup, with reproduction steps and a proposed uniqueness check. [#9477](https://github.com/fedimint/fedimint/pull/9477) proposes validation and tests.
- **Current status:** Open; the linked fix has not merged.
- **Next:** Review #9477's local-name, peer-name, idempotence, and DKG checks.

### abandoned

None.

### unimportant

None.
