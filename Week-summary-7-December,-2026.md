# Week summary: 7 December, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-11-29T22:00:28Z ≤ activity time < 2026-12-07T14:00:28Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** `2026-12-07T14:08:44Z`
- **Current status checked (UTC):** `2026-12-07T14:05:30Z` (end of detail collection).

**Coverage.** Two all-state searches for recently updated issues and PRs returned 47 issues and 89 PRs; neither reached its 150-result cap. All 136 candidates were inspected and had observed in-window activity (47 issues, 89 PRs). No candidate was skipped; no reads failed, and no budget stopped collection. Related records are grouped below into 94 entries.

The report uses current issue and PR details, complete candidate timelines (including discussions and submitted reviews), and, where relevant, commit records corroborated by PR updates. A commit date alone is not a push time. **Approved by** lists recorded, non-dismissed approvals, not necessarily approvals of the current head. Test and rollout results attributed to participants are not independent test runs.

Search indexing delays, deleted or inaccessible events, incomplete edit or push history, and reference-only activity on older items can leave gaps. Historical references outside discovery are context, not additional active entries.

## Overview

- **Idle guardians now produce fewer consensus units.** The bounded slowdown landed without removing the session watchdog. A follow-up covers the transaction that wakes a guardian and invite display on walletless federations.
- **Gateway and client fixes landed.** The recurring-payment daemon now enforces its advertised LNURL amount range, and the client RPC returns an error rather than panicking on an invalid client-name length. Restart recovery for outgoing LNv1 payments is still under review.
- **Master moved ahead of release branches.** Recovery-page limits, configured-module decoding for peer catch-up, and LNv1 block-count voting landed on master. Their backports need manual work or compatibility review.
- **CI failures had different causes.** Switching a pinned skills dependency to its GitHub mirror restored affected macOS builds. Using preinstalled Nix removed cleanup failures from selected self-hosted jobs; neither change fixes hosted macOS runner shortages.

## done — completed

### Initial LDK node sync time

Issue [#8791](https://github.com/fedimint/fedimint/issues/8791)

**What was done this week:** [Closed as likely fixed](https://github.com/fedimint/fedimint/issues/8791#issuecomment-7286924385), referring to the earlier discussion of changes to fresh wallet initialization.

**Current status:** Closed as completed; the retained discussion does not include timing from a fresh gateway confirming that the sync delay is gone.

### Retire the in-repository Start9 build on release branches

Issue [#8940](https://github.com/fedimint/fedimint/issues/8940)

**What was done this week:** [Verified and closed](https://github.com/fedimint/fedimint/issues/8940#issuecomment-7441826831) the tracking issue after confirming that [#8956](https://github.com/fedimint/fedimint/pull/8956) carried the requested s9pk build removal to `releases/v0.12`.

**Current status:** Closed as completed; no further backport identified.

### Preserve the full gateway payment preimage

Issue [#8969](https://github.com/fedimint/fedimint/issues/8969)

**What was done this week:** [Closed](https://github.com/fedimint/fedimint/issues/8969#issuecomment-7441820092) after verifying the fix and v0.13.0 backport; the LNv1 client validates gateway-returned preimages without trimming.

**Current status:** Closed as completed; [#9382](https://github.com/fedimint/fedimint/issues/9382) fixed it and [#9385](https://github.com/fedimint/fedimint/issues/9385) backported it.

### Metrics for v2 modules

Issue [#9001](https://github.com/fedimint/fedimint/issues/9001)

**What was done this week:** [Verified and closed](https://github.com/fedimint/fedimint/issues/9001#issuecomment-7441836592) after checking that mintv2, walletv2 and lnv2 register distinct Prometheus metrics at startup.

**Current status:** Closed as completed by [#9002](https://github.com/fedimint/fedimint/pull/9002).

### Select the gateway mint by asset

Issue [#9088](https://github.com/fedimint/fedimint/issues/9088)

**What was done this week:** [Verified and closed](https://github.com/fedimint/fedimint/issues/9088#issuecomment-7441838057) after confirming [#9143](https://github.com/fedimint/fedimint/pull/9143) selects the Bitcoin mintv2 by amount unit for both gateway ecash spend and receive.

**Current status:** Closed as completed; broader helper cleanup is separate.

### Prevent large peer messages from blocking the connection

Issue [#9091](https://github.com/fedimint/fedimint/issues/9091)

**What was done this week:** [Verified and closed](https://github.com/fedimint/fedimint/issues/9091#issuecomment-7441818615) after confirming independent send/receive progress and a retained regression test.

**Current status:** Closed as completed by [#9097](https://github.com/fedimint/fedimint/pull/9097).

### Gateway payment backports for 0.11 and 0.12

PR [#9297](https://github.com/fedimint/fedimint/pull/9297), PR [#9298](https://github.com/fedimint/fedimint/pull/9298)

**PR #9297** · **Author:** @elsirion · **Reviewers:** @fedimint-bot, @fedimint-tau

**PR #9298** · **Author:** @elsirion · **Reviewers:** @fedimint-tau

**What was done this week:** [Verified](https://github.com/fedimint/fedimint/pull/9297#issuecomment-7322114374) that the already released v0.12.2 tag matched the PR head during release-branch cleanup. The v0.11 subset in [#9298](https://github.com/fedimint/fedimint/pull/9298) merged this week. The v0.11 branch version moved to 0.11.4; a separate release was not verified.

**Current status:** The v0.12 changes shipped in v0.12.2 according to the discussion; [#9297](https://github.com/fedimint/fedimint/pull/9297) itself remains open for branch cleanup. The acknowledgment did not settle the earlier upgrade review.

### Pin WebPKI and trust roots on the 0.12 release line

PR [#9421](https://github.com/fedimint/fedimint/pull/9421)

**Author:** @elsirion · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Manually backported the fixed WebPKI and trust-root versions to `releases/v0.12` after the automatic cherry-pick failed. The backport updates the bundled trust roots and corresponding certificate controls.

**Current status:** Merged December 1.

### Enforce the advertised LNURL invoice amount range

PR [#9435](https://github.com/fedimint/fedimint/pull/9435), PR [#9684](https://github.com/fedimint/fedimint/pull/9684)

**PR #9435** · **Author:** @amartya1523 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**PR #9684** · **Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** An approved but conflicting patch was [rebased and checked](https://github.com/fedimint/fedimint/pull/9435#issuecomment-7415032265), then [superseded](https://github.com/fedimint/fedimint/pull/9435#issuecomment-7415694776) by [#9684](https://github.com/fedimint/fedimint/pull/9684). The replacement makes the recurringd LNURL invoice callback enforce its advertised bounds before invoice creation.

**Current status:** [#9435](https://github.com/fedimint/fedimint/pull/9435) closed unmerged; replacement [#9684](https://github.com/fedimint/fedimint/pull/9684) merged on December 4.

### Version-gate the LNv2 direct payment test

PR [#9440](https://github.com/fedimint/fedimint/pull/9440)

**Author:** @SeekerErebus · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** The author [closed the duplicate test-gate PR](https://github.com/fedimint/fedimint/pull/9440#issuecomment-7290410951), reporting that [#9541](https://github.com/fedimint/fedimint/issues/9541) already added the same guard to skip the direct-HTLC test below v0.14.0-alpha.

**Current status:** [#9440](https://github.com/fedimint/fedimint/pull/9440) closed unmerged November 30. The replacement was not a discovery candidate; its outcome is attributed to the closing comment rather than an independently checked merge.

### Account for LNv1 incoming gateway fees

PR [#9443](https://github.com/fedimint/fedimint/pull/9443)

**Author:** @amartya1523 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion, @fedimint-tau

**What was done this week:** Corrected the fee shown in LNv1 incoming gateway statistics: subtract the contract amount from the HTLC amount, rather than the reverse.

**Current status:** Merged December 1.

### Return an RPC error for invalid client names

PR [#9445](https://github.com/fedimint/fedimint/pull/9445), PR [#9665](https://github.com/fedimint/fedimint/pull/9665)

**PR #9445** · **Author:** @amartya1523 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @fedimint-tau

**PR #9665** · **Author:** @fedimint-tau · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Review [asked for a simpler error and explicit documentation](https://github.com/fedimint/fedimint/pull/9445#pullrequestreview-6137285338). The [replacement](https://github.com/fedimint/fedimint/pull/9445#issuecomment-7322325031) returns an RPC error instead of panicking on names of the wrong length, and distinguishes the expected UUID format from the byte-length check actually enforced.

**Current status:** [#9445](https://github.com/fedimint/fedimint/pull/9445) closed unmerged; [#9665](https://github.com/fedimint/fedimint/pull/9665) merged December 1.

### Replace the vendored hex formatter

PR [#9475](https://github.com/fedimint/fedimint/pull/9475)

**Author:** @Christopherdominic · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Replaced the vendored `format_hex` helper with `hex-conservative`'s `DisplayHex` and removed the local copy.

**Current status:** Merged November 30.

### Restore dependency audit checks

PR [#9568](https://github.com/fedimint/fedimint/pull/9568), PR [#9578](https://github.com/fedimint/fedimint/pull/9578)

**PR #9568** · **Author:** @fedimint-tau

**PR #9578** · **Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Fixed [the dependency audit failure affecting daily and merge-queue CI](https://github.com/fedimint/fedimint/pull/9578#issuecomment-7290255633) by updating affected dependencies including `url` and documenting specific audit exceptions for dependencies that could not yet be upgraded. That update also superseded the standalone `url` PR.

**Current status:** [#9568](https://github.com/fedimint/fedimint/pull/9568) closed unmerged December 2; its changes were included in [#9578](https://github.com/fedimint/fedimint/pull/9578) on December 1.

**Next:** Upgrade the Hickory crates and remove their temporary exceptions ([#9656](https://github.com/fedimint/fedimint/issues/9656)).

### Report progress on unclaimed deposits

PR [#9576](https://github.com/fedimint/fedimint/pull/9576)

**Author:** @otech47 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** [Discussion clarified](https://github.com/fedimint/fedimint/pull/9576#issuecomment-7286991377) that the already-landed feature is not redundant: Walletv2 adds a wallet-wide deposit progress lookup using one guardian snapshot, and Walletv1 gains per-operation progress.

**Current status:** Merged November 24, before this window; only the clarification occurred in-window.

### Update the Iroh 1.x dependency

PR [#9583](https://github.com/fedimint/fedimint/pull/9583)

**Author:** @joschisan · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated the Iroh 1.x dependencies from 1.4.2 to 1.6.0. Review [refined the relay rollout](https://github.com/fedimint/fedimint/pull/9583#pullrequestreview-6203463253) to keep old routes working during the upgrade and register all externally dialed URLs for v3 relays behind TLS-terminating proxies, with or without a path prefix.

**Current status:** Merged December 5. The review did not test a live relay rollout.

**Next:** During rollout, confirm the first upgraded guardian actually negotiates v3, not just that it connects.

### Restore the selfci ignore file

PR [#9628](https://github.com/fedimint/fedimint/pull/9628)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Reviewed and landed three ignore rules for local-only SelfCI files.

**Current status:** Merged November 30.

### Redact DKG shares in debug output

PR [#9637](https://github.com/fedimint/fedimint/pull/9637)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Redacted G1 and G2 DKG shares in compact and pretty debug output without changing message encoding or the display of public commitments. [Review discussion clarified the difference between private per-recipient shares and public commitments](https://github.com/fedimint/fedimint/pull/9637#issuecomment-7290043889).

**Current status:** Merged December 1.

### Preserve IPv6 brackets in displayed URLs

Issue [#9639](https://github.com/fedimint/fedimint/issues/9639), PR [#9640](https://github.com/fedimint/fedimint/pull/9640)

**Author:** @bhuvan-somisetty · **Reviewers:** @fedimint-tau, @Jean-Regis-M · **Approved by:** @fedimint-tau

**What was done this week:** The [reported IPv6 bracket loss was ruled out](https://github.com/fedimint/fedimint/issues/9639#issuecomment-7287038249): the locked URL library already preserves the brackets; IPv6 regression tests were retained in [#9640](https://github.com/fedimint/fedimint/pull/9640).

**Current status:** Issue closed November 30 as not a bug; the test coverage landed.

### Backport the RocksDB checkpoint wake-up fix

PR [#9641](https://github.com/fedimint/fedimint/pull/9641)

**Author:** @dpc · **Reviewers:** @fedimint-tau, @maan2003 · **Approved by:** @maan2003

**What was done this week:** Backported the upstream RocksDB checkpoint wakeup fix into both the vendored release build and the external Linux development-shell package. [Independent review confirmed both paths](https://github.com/fedimint/fedimint/pull/9641#pullrequestreview-6117565101).

**Current status:** Merged November 30.

### Shut down CLI networking after the wait command

PR [#9648](https://github.com/fedimint/fedimint/pull/9648)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Fixed `dev wait` shutdown on an offline federation by retaining ownership in the command and letting the background request hold the API rather than the owning client handle; [review confirmed the ownership change and offline CLI regression](https://github.com/fedimint/fedimint/pull/9648#pullrequestreview-6121740058).

**Current status:** Merged December 1. The linked gateway flake was separate from this fix.

### Isolate wallet voting environment tests

PR [#9649](https://github.com/fedimint/fedimint/pull/9649)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Isolated the wallet's automatic voting-flag tests in child processes so they cannot race on the environment. [Review confirmed each named test must actually execute its assertion](https://github.com/fedimint/fedimint/pull/9649#pullrequestreview-6120551077).

**Current status:** Merged December 1. Its earlier queue failure was separately diagnosed as Nix installer cleanup, not a voting-test regression.

### Verify automated backport creation

PR [#9654](https://github.com/fedimint/fedimint/pull/9654)

**Author:** @fedimint-bot

**What was done this week:** Confirmed that automated backport PR creation worked again using the SafeUrl test-only change as a probe. [The author closed the probe because a v0.13 backport was not needed](https://github.com/fedimint/fedimint/pull/9654#issuecomment-7309101480).

**Current status:** Closed unmerged December 1; bot verification succeeded and no release change was intended.

### Keep historical Nix binaries available during upgrade tests

PR [#9672](https://github.com/fedimint/fedimint/pull/9672)

**Author:** @fedimint-bot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Added temporary Nix GC roots for historical binaries so they remain available throughout parallel upgrade tests. [Follow-up review](https://github.com/fedimint/fedimint/pull/9672#issuecomment-7360316747) clarified that CI job roots are temporary, while a persistent local override retains outputs until its roots are removed.

**Current status:** Merged December 2.

### Update the release upload action

PR [#9688](https://github.com/fedimint/fedimint/pull/9688)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated six release workflow action pins to `softprops/action-gh-release` 3.0.5. [Static review](https://github.com/fedimint/fedimint/pull/9688#pullrequestreview-6200948168) checked the pinned source and shipped bundle, with no change to workflow permissions, inputs or runtime.

**Current status:** Merged December 5.

### Clarify which Iroh relay URLs are public

PR [#9691](https://github.com/fedimint/fedimint/pull/9691)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Updated environment-variable and CLI help to make clear that Iroh API relay URLs are public and must not contain credentials or tokens.

**Current status:** Merged December 6.

### Restore linked skills downloads on macOS CI

Issue [#9692](https://github.com/fedimint/fedimint/issues/9692), PR [#9693](https://github.com/fedimint/fedimint/pull/9693)

**Author:** @fedimint-bot · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Diagnosed macOS merge-queue jobs failing before builds or tests because the Radicle-hosted skills input returned HTTP 502. [#9693](https://github.com/fedimint/fedimint/pull/9693) switched the same pinned revision to its GitHub mirror; [review](https://github.com/fedimint/fedimint/issues/9692#issuecomment-7450611265) checked lock consistency and Linux Nix evaluation.

**Current status:** [#9693](https://github.com/fedimint/fedimint/pull/9693) merged and the issue [closed as resolved](https://github.com/fedimint/fedimint/issues/9692#issuecomment-7450996738) after passing follow-up merge-queue and master CI runs.

## updated — made progress

### Guardian API authentication

Issue [#8277](https://github.com/fedimint/fedimint/issues/8277)

**What was done this week:** [Authentication audit](https://github.com/fedimint/fedimint/issues/8277#issuecomment-7441831136) distinguished prior credential-comparison and configuration changes from the original hashing proposal.

**Current status:** Open; no decision on the original proposal.

**Next:** Decide which parts of the hashing proposal, if any, are still wanted.

### Recover outgoing LNv1 payments after restart

Issue [#8825](https://github.com/fedimint/fedimint/issues/8825), PR [#9523](https://github.com/fedimint/fedimint/pull/9523), PR [#9575](https://github.com/fedimint/fedimint/pull/9575)

**PR #9523** · **Author:** @LakshyaBagani · **Reviewers:** @Christopherdominic, @douglaz, @fedimint-tau

**PR #9575** · **Author:** @LakshyaBagani

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8825#issuecomment-7441844429) separated the earlier outcome-cache fix from the unresolved LNv1 payment recovery path after restart. Review [found that restarting after the timelock still needed handling](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-6138755882) and the author [agreed to land the recovery changes in order](https://github.com/fedimint/fedimint/pull/9523#issuecomment-7325131162), stacking [#9575](https://github.com/fedimint/fedimint/pull/9575) on this PR and sharing its claim check.

**Current status:** Both PRs remain open. The follow-up handles payments already claimed by the gateway and depends on the first recovery change.

**Next:** Land [#9523](https://github.com/fedimint/fedimint/pull/9523) first; review [#9575](https://github.com/fedimint/fedimint/pull/9575) and cover restart reconciliation with a regression test.

### Receiving LNv1 payments through a different gateway

Issue [#8828](https://github.com/fedimint/fedimint/issues/8828)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8828#issuecomment-7441845910) established that earlier failure-handling and diagnostic changes do not verify cross-gateway receive completion.

**Current status:** Open; no verified fix in the discussion.

**Next:** Verify whether a later release or PR covers the cross-gateway case.

### Require an accepted offer for recurring LNv1 invoices

Issue [#8894](https://github.com/fedimint/fedimint/issues/8894)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8894#issuecomment-7441845147) distinguished earlier recurringd memory and orphaned-index fixes from recovery of a receive whose offer was not accepted.

**Current status:** Open; receive recovery remains unverified.

**Next:** Cover the unaccepted-offer case with a recovery test.

### Store timestamps as validated integers

Issue [#8927](https://github.com/fedimint/fedimint/issues/8927), PR [#9636](https://github.com/fedimint/fedimint/pull/9636)

**Author:** @fedimint-tau · **Reviewers:** @dpc

**What was done this week:** Proposed completing the migration of persisted timestamps to validated integers while preserving existing encodings. [Review flagged gateway backup scheduling and oplog paging regressions](https://github.com/fedimint/fedimint/pull/9636#pullrequestreview-6108876528); the [author reported fixes and regression tests](https://github.com/fedimint/fedimint/pull/9636#issuecomment-7273407212).

**Current status:** Issue and PR are open; implementation is proposed, not merged.

**Next:** Review compatibility with existing wire and database formats.

### Restore pending LNv2 receives from seed

Issue [#8934](https://github.com/fedimint/fedimint/issues/8934)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8934#issuecomment-7441828300) identified the stacked proposals for rediscovering direct receives from seed and rescanning already-processed history.

**Current status:** Open; neither [#8935](https://github.com/fedimint/fedimint/pull/8935) nor [#8936](https://github.com/fedimint/fedimint/pull/8936) had landed according to the discussion.

**Next:** Verify the proposed fix with the recovery test in [#8936](https://github.com/fedimint/fedimint/pull/8936).

### Amount arithmetic and consensus compatibility

Issue [#8939](https://github.com/fedimint/fedimint/issues/8939)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8939#issuecomment-7441822757) distinguished the existing arithmetic fix from the unresolved mixed-version upgrade question.

**Current status:** Open; compatibility work depends on whether mixed v0.11.x/v0.12 guardians are supported.

**Next:** Document the supported upgrade path.

### Default API secrets for private Iroh federations

Issue [#8952](https://github.com/fedimint/fedimint/issues/8952)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8952#issuecomment-7441831887) confirmed the prior configuration check did not choose defaults for private Iroh federations.

**Current status:** Open; default access policy is still undecided.

**Next:** Choose defaults for new private deployments and how operators opt into public access.

### Retry interrupted client module recovery

Issue [#8968](https://github.com/fedimint/fedimint/issues/8968)

**What was done this week:** [Agreed on explicit in-process recovery retries](https://github.com/fedimint/fedimint/issues/8968#issuecomment-7297571579): a failed module remains visibly failed and waits for a retry signal; the API starts one fresh attempt per failed module without restarting the client. [Atishyy27 took the implementation](https://github.com/fedimint/fedimint/issues/8968#issuecomment-7303878587).

**Current status:** Open; the design was agreed, but no implementation was linked in the retained discussion.

**Next:** Implement explicit retries from saved progress, leaving running and completed modules alone.

### Time limits for LDK payments

Issue [#8971](https://github.com/fedimint/fedimint/issues/8971)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/8971#issuecomment-7441846778) separated the earlier event-driven BOLT11 waiter from the unresolved BOLT12 path and overall wait policy.

**Current status:** Open; timeout behavior is still unspecified.

**Next:** Specify how both waiters report a timeout distinctly from definitive payment failure.

### Keep one state-machine panic from stopping the client

Issue [#8974](https://github.com/fedimint/fedimint/issues/8974), PR [#9683](https://github.com/fedimint/fedimint/pull/9683)

**Author:** @banmeifyoucan · **Reviewers:** @Jean-Regis-M

**What was done this week:** [#9683 was opened](https://github.com/fedimint/fedimint/issues/8974#issuecomment-7383426929) to isolate a panicking transition from the rest of the client; [review independently checked the regression test](https://github.com/fedimint/fedimint/pull/9683#pullrequestreview-6212251706).

**Current status:** Issue and first PR are open; avoiding repeated retries of the panicked state after restart is separate remaining work.

**Next:** Decide how to mark the panicked state inactive on restart and implement that follow-up separately.

### Make gateway receive funding and completion atomic

Issue [#9000](https://github.com/fedimint/fedimint/issues/9000)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9000#issuecomment-7441847678) clarified that atomic recording at funding start does not demonstrate HTLC completion after a gateway restart.

**Current status:** Open; restart recovery of completion is unverified.

**Next:** Add a restart test that covers completion.

### Denomination privacy and note consolidation

Issue [#9029](https://github.com/fedimint/fedimint/issues/9029)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9029#issuecomment-7441832628) confirmed that the mint still targets two notes per tier and keeps four after consolidation; requested simulation evidence for changing the defaults.

**Current status:** Open; new defaults are not selected.

**Next:** Share the simulator or inputs to compare privacy, wallet size and consolidation frequency.

### Threshold signing for BIP 445

PR [#9031](https://github.com/fedimint/fedimint/pull/9031)

**Author:** @joschisan · **Reviewers:** @fedimint-tau

**What was done this week:** The threshold-signature PR reopened on December 7. The updated branch includes work on BIP 445 key tweaking, and the author requested fresh reviews.

**Current status:** Open and marked ready for review.

### Reduce idle consensus traffic

PR [#9043](https://github.com/fedimint/fedimint/pull/9043), PR [#9643](https://github.com/fedimint/fedimint/pull/9643), PR [#9644](https://github.com/fedimint/fedimint/pull/9644), PR [#9694](https://github.com/fedimint/fedimint/pull/9694)

**PR #9043** · **Author:** @joschisan · **Reviewers:** @dpc, @fedimint-bot, @fedimint-tau · **Approved by:** @dpc

**PR #9643** · **Author:** @joschisan · **Reviewers:** @fedimint-tau, @maan2003

**PR #9644** · **Author:** @joschisan · **Reviewers:** @fedimint-tau

**PR #9694** · **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**What was done this week:** Review moved the idle slowdown to a bounded 500 ms wait while preserving the existing watchdog; separate proposals for [indefinite quiescence](https://github.com/fedimint/fedimint/pull/9643#issuecomment-7413218932) and [removing the timeout](https://github.com/fedimint/fedimint/pull/9644#issuecomment-7413219969) were closed in favor of that design. [#9043](https://github.com/fedimint/fedimint/pull/9043) merged on December 6. [Two fixes identified in review](https://github.com/fedimint/fedimint/pull/9043#issuecomment-7450588937) were split into [#9694](https://github.com/fedimint/fedimint/pull/9694).

**Current status:** The slowdown landed: idle guardians produce about two units per second rather than twenty. [#9694](https://github.com/fedimint/fedimint/pull/9694) remains open for wake-up-path transaction deduplication and walletless dashboard invites.

**Next:** Make the wake-up regression test exercise the idle path deterministically; separately, a [faster session-end proposal](https://github.com/fedimint/fedimint/pull/9043#issuecomment-7452041595) would address shutdown waits on idle federations.

### Gateway-info compatibility test

Issue [#9050](https://github.com/fedimint/fedimint/issues/9050)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9050#issuecomment-7441839595) confirmed v0.11.2 rotated out of the compatibility matrix but gateway readiness code remains in use; the report was not closed on the strength of the version change.

**Current status:** Open; recurrence on a current tuple is not established.

**Next:** If it recurs, capture a run and the failing gateway info response to distinguish readiness from parsing.

### LNURL client improvements

Issue [#9064](https://github.com/fedimint/fedimint/issues/9064), PR [#9638](https://github.com/fedimint/fedimint/pull/9638)

**Author:** @banmeifyoucan · **Reviewers:** @fedimint-tau, @Jean-Regis-M

**What was done this week:** [#9638](https://github.com/fedimint/fedimint/pull/9638) proposed shared HTTP-client reuse and request timeouts; [review identified browser timeout classification and test gaps](https://github.com/fedimint/fedimint/pull/9638#pullrequestreview-6138794716). [Umbrella triage](https://github.com/fedimint/fedimint/issues/9064#issuecomment-7441848510) separated already delivered address validation and recurringd response changes from outstanding client-library design.

**Current status:** Umbrella and [#9638](https://github.com/fedimint/fedimint/pull/9638) are open; the narrower request fix does not cover the whole issue.

**Next:** Re-review the revised [#9638](https://github.com/fedimint/fedimint/pull/9638) and decide whether the API should stay pay-only and allow a caller-provided HTTP client.

### Reduce repeated client configuration downloads

Issue [#9069](https://github.com/fedimint/fedimint/issues/9069)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9069#issuecomment-7441833273) confirmed that startup still refreshes the full config from threshold peers and requested the previously discussed hash-first patch for review.

**Current status:** Open; no patch linked in this week's discussion.

**Next:** Share the hash-first patch to verify bandwidth savings and fallback for older guardians.

### Keep compiler toolchains out of ARM64 images

Issue [#9075](https://github.com/fedimint/fedimint/issues/9075), PR [#9312](https://github.com/fedimint/fedimint/pull/9312)

**Author:** @nzubepolycap-hub · **Reviewers:** @fedimint-tau

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9075#issuecomment-7441840218) distinguished x86_64 size measurement and a build-only dependency check from verification of the released ARM64 image. The candidate image-size PR also incorporated the current master branch; no new size measurement was reported.

**Current status:** Open; ARM64 size and contents have not been verified.

**Next:** Compare the newer ARM64 image's uncompressed size and store paths against v0.12.0.

### Cap the net debit when finalizing a transaction

Issue [#9098](https://github.com/fedimint/fedimint/issues/9098)

**What was done this week:** [Triage](https://github.com/fedimint/fedimint/issues/9098#issuecomment-7441849186) clarified that fee quotes do not address enforcement of a caller-supplied limit at finalization.

**Current status:** Open; no atomic finalization limit was shown to have landed.

**Next:** Add a finalization API and test that over-limit transactions are not submitted.

### Wait for a usable invite code in devimint

Issue [#9309](https://github.com/fedimint/fedimint/issues/9309), PR [#9320](https://github.com/fedimint/fedimint/pull/9320)

**Author:** @Romansage6

**What was done this week:** Triage [found the same invite-parse failure in a second gateway test](https://github.com/fedimint/fedimint/issues/9309#issuecomment-7295376483) and identified a file-read race during setup. The hosted logs do not establish which bytes were read; a controlled test in [#9320](https://github.com/fedimint/fedimint/pull/9320) reproduced the failure separately.

**Current status:** Tracker and proposed fix both remain open.

**Next:** Add an invite-specific regression test for retrying the parse after an incomplete file read.

### Isolate the ecash recovery regression test

PR [#9323](https://github.com/fedimint/fedimint/pull/9323)

**Author:** @nzubepolycap-hub

**What was done this week:** Review [asked the author to isolate the recovery regression test](https://github.com/fedimint/fedimint/pull/9323#issuecomment-7440185598) from unrelated Docker image commits and report the focused result.

**Current status:** Open; the retained evidence does not show a focused test result.

**Next:** Separate and run the recovery regression test so it can be reviewed on its own.

### Nix installer cleanup failures on CI

Issue [#9344](https://github.com/fedimint/fedimint/issues/9344), Issue [#9645](https://github.com/fedimint/fedimint/issues/9645), PR [#9646](https://github.com/fedimint/fedimint/pull/9646), PR [#9652](https://github.com/fedimint/fedimint/pull/9652), Issue [#9653](https://github.com/fedimint/fedimint/issues/9653), PR [#9659](https://github.com/fedimint/fedimint/pull/9659), PR [#9660](https://github.com/fedimint/fedimint/pull/9660)

**PR #9646** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**PR #9652** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**PR #9659** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**PR #9660** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Triage [confirmed another Node 24 post-job installer crash after successful checks](https://github.com/fedimint/fedimint/issues/9344#issuecomment-7325146181). Several self-hosted CI jobs switched to the Nix already installed on those runners, starting with upgrade tests and lint and expanding to cross-build and package feature jobs.

**Current status:** Multiple mitigations landed, but the main tracker is still open; they avoid the affected installer on selected jobs rather than fixing it upstream. One fallback incident report closed after the lint change; another remains open.

### macOS runner capacity in the merge queue

Issue [#9411](https://github.com/fedimint/fedimint/issues/9411), Issue [#9647](https://github.com/fedimint/fedimint/issues/9647), Issue [#9650](https://github.com/fedimint/fedimint/issues/9650)

**What was done this week:** Additional merge-queue runs confirmed that hosted macOS ARM64 build or dev-shell jobs can be cancelled before any steps start, blocking the queue. The investigation [captured cases for GitHub Support](https://github.com/fedimint/fedimint/issues/9411#issuecomment-7291953700) and [recorded another occurrence on December 2](https://github.com/fedimint/fedimint/issues/9411#issuecomment-7360745389).

**Current status:** The hosted runner-capacity tracker remains open; this is distinct from failures during the Nix installer cleanup or while fetching dependencies. The two linked fallback reports remain open.

**Next:** Use the documented occurrences in the GitHub Support follow-up.

### Display invite codes too long for Bech32

PR [#9455](https://github.com/fedimint/fedimint/pull/9455)

**Author:** @amartya1523 · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Discussion [favored base32 as the already-supported fallback](https://github.com/fedimint/fedimint/pull/9455#issuecomment-7404128227) for oversized invite codes instead of failing to format them, noting that fallback codes lack the bech32m checksum. The [required lint check identified a formatting change](https://github.com/fedimint/fedimint/pull/9455#issuecomment-7459623062).

**Current status:** Open; the retained discussion identifies a formatting failure on the checked head.

**Next:** Run the project formatter and commit the change.

### Show plain-text gateway error messages

PR [#9482](https://github.com/fedimint/fedimint/pull/9482)

**Author:** @Atishyy27 · **Reviewers:** @fedimint-tau

**What was done this week:** The [request for Lightning-team input](https://github.com/fedimint/fedimint/pull/9482#issuecomment-7273544321) highlighted the distinction between the narrow structured error format and the capped plain-text fallback for gateway responses.

**Current status:** Open; no decision is shown in the retained discussion.

### Refresh a stale client API version cache

PR [#9483](https://github.com/fedimint/fedimint/pull/9483)

**Author:** @Atishyy27 · **Reviewers:** @fedimint-bot, @fedimint-tau

**What was done this week:** The author [changed the cache repair to fill missing modules in memory](https://github.com/fedimint/fedimint/pull/9483#issuecomment-7308462934), leaving database writes to the background refresh. The [follow-up review](https://github.com/fedimint/fedimint/pull/9483#pullrequestreview-6172519475) found the race addressed and confirmed test coverage for repairs when no peers are reachable.

**Current status:** Open. Auto-merge was enabled, but the [author reported that the earlier changes-requested review still blocked merging](https://github.com/fedimint/fedimint/pull/9483#issuecomment-7408150758).

**Next:** Clear the stale review block if it still applies.

### Measure settled volume per guardian

PR [#9488](https://github.com/fedimint/fedimint/pull/9488)

**Author:** @maan2003 · **Reviewers:** @elsiribot, @elsirion, @fedimint-tau · **Approved by:** @elsiribot

**What was done this week:** [Design review](https://github.com/fedimint/fedimint/pull/9488#issuecomment-7321525795) asked whether guardians should expose and backfill historical LNv2 and Walletv2 settled-volume buckets, or whether the consumer should aggregate session outcomes itself.

**Current status:** Open; design questions remain.

### Diagnose consensus liveness after peer forks

Issue [#9510](https://github.com/fedimint/fedimint/issues/9510), PR [#9658](https://github.com/fedimint/fedimint/pull/9658)

**Author:** @banmeifyoucan · **Reviewers:** @fedimint-tau

**What was done this week:** Investigation [identified why replayed items could make inactive peers look active](https://github.com/fedimint/fedimint/issues/9510#issuecomment-7317863045). A partial fix ([#9658](https://github.com/fedimint/fedimint/pull/9658)) addresses contribution tracking for previously accepted items without claiming to solve rejected-item replay or the broader consensus stall.

**Current status:** The tracking issue and partial fix are open; stalled consensus and the rest of the status work are not resolved.

### Verify the LNv1 contract before starting a payment

PR [#9573](https://github.com/fedimint/fedimint/pull/9573)

**Author:** @fedimint-tau

**What was done this week:** [Discussion clarified](https://github.com/fedimint/fedimint/pull/9573#issuecomment-7287369771) that the LNv1 change avoids creating a new gateway payment job before the outgoing contract is confirmed. Existing-job retries and invoice/funding checks remain unchanged.

**Current status:** The proposal is open; this week's update was clarification, not a merge.

### Guardian profiles via the API

PR [#9574](https://github.com/fedimint/fedimint/pull/9574)

**Author:** @fedimint-tau · **Reviewers:** @elsirion

**What was done this week:** The [guardian-profile proposal was narrowed](https://github.com/fedimint/fedimint/pull/9574#issuecomment-7323763930) to a separate public read endpoint and authenticated guardian edits via the API and admin UI. It no longer proposes distributing profile data through pkarr; clients treat it as untrusted display data.

**Current status:** Open; this is a design document, not a shipped API or UI.

### Serve the client API identity over Iroh 1.x

PR [#9582](https://github.com/fedimint/fedimint/pull/9582)

**Author:** @joschisan · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** The Iroh 1.x API migration kept compatibility with clients that stored a transitional guardian identity. Review refined the dual-stack connection diagnostic, fixed connection lifetime during path reporting and [split the rollout checks](https://github.com/fedimint/fedimint/pull/9582#issuecomment-7481916251) into relay rediscovery, direct UDP reachability and automatic promotion to a direct path.

**Current status:** Open. The [December 7 static re-review](https://github.com/fedimint/fedimint/pull/9582#pullrequestreview-6221338520) found the last requested change resolved but did not run the rollout checks. An approval was recorded, and the timeline shows subsequent merge-queue entry and removal without a merge.

**Next:** Verify the documented rollout with an older client and establish why the queue removed the PR.

### Require enough guardian votes for a wallet fee quote

PR [#9613](https://github.com/fedimint/fedimint/pull/9613), PR [#9667](https://github.com/fedimint/fedimint/pull/9667)

**PR #9613** · **Author:** @dpc · **Reviewers:** @elsirion, @fedimint-tau

**PR #9667** · **Author:** @fedimint-tau

**What was done this week:** Review questioned the complexity of the original Walletv2 fee-quote guard. The [alternative #9667](https://github.com/fedimint/fedimint/pull/9613#issuecomment-7323603093) limits vote-support checks to fee quotes, leaving transaction validation and replay unchanged.

**Current status:** Both versions remain open; the alternative has not landed.

### Clarify how LNv2 handles identity-point ciphertexts

PR [#9614](https://github.com/fedimint/fedimint/pull/9614), PR [#9685](https://github.com/fedimint/fedimint/pull/9685)

**PR #9614** · **Author:** @dpc · **Reviewers:** @fedimint-tau

**PR #9685** · **Author:** @fedimint-tau · **Reviewers:** @Jean-Regis-M

**What was done this week:** Review [found no demonstrated guardian key-share exposure](https://github.com/fedimint/fedimint/pull/9614#issuecomment-7319588879) from the reported identity-point behavior and questioned adding admission rules different from consensus. Maintainers [requested an explanation in the code](https://github.com/fedimint/fedimint/pull/9614#issuecomment-7418925938), leading to documentation PR [#9685](https://github.com/fedimint/fedimint/pull/9685) without validation or consensus changes.

**Current status:** Both PRs remain open. The proposed admission change has not landed; the documentation follow-up is open.

### Keep LNv1 block-count voting aligned with the peer count

PR [#9615](https://github.com/fedimint/fedimint/pull/9615), PR [#9663](https://github.com/fedimint/fedimint/pull/9663), Issue [#9664](https://github.com/fedimint/fedimint/issues/9664)

**PR #9615** · **Author:** @dpc · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**PR #9663** · **Author:** @fedimint-bot · **Reviewers:** @fedimint-tau

**What was done this week:** Master gained LNv1 block-count vote padding based on configured federation size, without changing consensus replay before activation. [Backport review](https://github.com/fedimint/fedimint/pull/9663#pullrequestreview-6140247589) flagged compatibility for mixed-patch v0.13 federation setup.

**Current status:** Master merged December 1; the v0.13 backport is open and the v0.12 backport did not apply automatically. Review requested changes to preserve setup compatibility between v0.13 patch versions.

**Next:** Preserve identical setup config generation and test DKG with one guardian on each patch.

### Bound mint and wallet recovery pages

PR [#9616](https://github.com/fedimint/fedimint/pull/9616), Issue [#9666](https://github.com/fedimint/fedimint/issues/9666)

**Author:** @dpc · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Master gained API limits on mint and wallet recovery pages that match existing client requests. The [v0.12](https://github.com/fedimint/fedimint/pull/9616#issuecomment-7322606067) and [v0.13](https://github.com/fedimint/fedimint/pull/9616#issuecomment-7322607218) backports did not apply automatically.

**Current status:** Master merged December 1; the backport tracker remains open.

**Next:** Prepare release-branch backports of the recovery limits.

### Decode peer session outcomes with configured modules

PR [#9617](https://github.com/fedimint/fedimint/pull/9617), PR [#9661](https://github.com/fedimint/fedimint/pull/9661), Issue [#9662](https://github.com/fedimint/fedimint/issues/9662), PR [#9680](https://github.com/fedimint/fedimint/pull/9680)

**PR #9617** · **Author:** @dpc · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**PR #9661** · **Author:** @fedimint-bot · **Reviewers:** @fedimint-tau

**PR #9680** · **Author:** @fedimint-tau

**What was done this week:** Master began using configured module decoders for signed P2P catch-up outcomes. The [replacement v0.13 backport](https://github.com/fedimint/fedimint/pull/9661#issuecomment-7360396783) adapts the regression test to the release branch's constructor; the focused and server library tests were reported passing.

**Current status:** Master merged December 1. Replacement backport [#9680](https://github.com/fedimint/fedimint/pull/9680) remains open, and the v0.12 backport did not apply automatically. The original v0.13 PR remains open but was explicitly replaced.

### Update curve25519-dalek

PR [#9631](https://github.com/fedimint/fedimint/pull/9631), PR [#9642](https://github.com/fedimint/fedimint/pull/9642)

**PR #9631** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**PR #9642** · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Upgraded the connectors' curve25519-dalek 5.x dependency to the fixed 5.1.0 release and updated the lockfile without changing Iroh or Tor versions. A second merged PR narrowed the audit exception for the remaining transitive 4.x copy.

**Current status:** Merged November 30. The separate transitive 4.x copy remains, with a restricted audit exception in [#9642](https://github.com/fedimint/fedimint/pull/9642).

**Next:** Retire the exception once the affected transitive dependency can be removed or updated.

### Speed up mint distributed key generation

Issue [#9632](https://github.com/fedimint/fedimint/issues/9632), PR [#9633](https://github.com/fedimint/fedimint/pull/9633), PR [#9634](https://github.com/fedimint/fedimint/pull/9634), PR [#9635](https://github.com/fedimint/fedimint/pull/9635), PR [#9670](https://github.com/fedimint/fedimint/pull/9670)

**PR #9633** · **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**PR #9634** · **Author:** @maan2003 · **Reviewers:** @elsirion, @fedimint-tau

**PR #9635** · **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**PR #9670** · **Author:** @nzubepolycap-hub

**What was done this week:** Diagnosed mint DKG setup time as primarily sequential rounds across the 42 mintv2 denominations and proposed three related optimizations. [The author later reported metrics from local tests](https://github.com/fedimint/fedimint/pull/9670#issuecomment-7450379446), not production measurements. The open stack would reuse commitments, batch share verification, and generate all mint keys in one run.

**Current status:** Open; the original optimization stack remains open, while overlapping [#9670](https://github.com/fedimint/fedimint/pull/9670) was closed. There is disagreement over the need for the optimization. Mixed-version behavior and setup cost on geographically distributed guardians remain review questions.

**Next:** The author offered to collect setup timings from real geographically distributed guardians if needed to decide.

### Locate the stalled LNURL recovery test step

PR [#9651](https://github.com/fedimint/fedimint/pull/9651)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Added subprocess markers to identify where the Iroh LNURL recovery test stalls without changing its test loop or timeout. [Review reported no blockers in the diagnostic change](https://github.com/fedimint/fedimint/pull/9651#pullrequestreview-6122013934); [hosted Markdown-link and Audit failures were reported separately](https://github.com/fedimint/fedimint/pull/9651#issuecomment-7294614621).

**Current status:** Open; the PR is instrumentation, not a confirmed fix for the recovery stall.

**Next:** Use the markers on a future stalled run to identify the blocked command or pipe operation.

### Read peer consensus frames concurrently

PR [#9655](https://github.com/fedimint/fedimint/pull/9655)

**Author:** @maan2003 · **Reviewers:** @fedimint-tau

**What was done this week:** A lab reproduction traced slow consensus on a lossy link to sequential processing of inbound peer streams. The PR proposes reading concurrent frames so a delayed stream does not block the rest; [review called for an aggregate receive-memory bound](https://github.com/fedimint/fedimint/pull/9655#pullrequestreview-6139887686).

**Current status:** Open; memory-bounding feedback is unresolved in the retained discussion.

**Next:** Bound aggregate receive memory before enabling concurrent reads.

### Upgrade Hickory DNS dependencies

Issue [#9656](https://github.com/fedimint/fedimint/issues/9656)

**What was done this week:** Opened a tracked follow-up to move Hickory off 0.25.2 and retire the temporary RustSec audit exceptions. The issue notes that the fixes are on the 0.26 line, which the legacy Iroh dependency cannot select.

**Current status:** Open; the dependency upgrade and exception removal have not landed.

**Next:** Re-evaluate the exceptions by January 15, 2027 if the upgrade has not landed.

### Handle chunked Bitcoin Core RPC replies

Issue [#9657](https://github.com/fedimint/fedimint/issues/9657), PR [#9681](https://github.com/fedimint/fedimint/pull/9681)

**Author:** @Jean-Regis-M

**What was done this week:** Reported and diagnosed guardian startup failures with bitcoind-compatible backends that return chunked HTTP JSON-RPC responses. [#9681](https://github.com/fedimint/fedimint/pull/9681) proposes accepting chunked responses. The proposed transport change includes a regression test for chunked replies.

**Current status:** Issue and proposed fix both remain open.

### Simplify connection pool locking

PR [#9668](https://github.com/fedimint/fedimint/pull/9668)

**Author:** @otech47 · **Reviewers:** @dpc, @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Diagnosed a connection-pool stall during long mint recoveries and proposed a synchronous mutex for the pool map, whose lock is not held across I/O. [Follow-up review](https://github.com/fedimint/fedimint/pull/9668#pullrequestreview-6176016539) found that the revised regression test could still pass with the old mutex.

**Current status:** Open; the production change looked sound in static review, but changes were requested despite a recorded approval.

**Next:** Make the regression test deterministically establish contention and require another guardian request to complete while the first remains parked.

### Report routable gateway liquidity to clients

Issue [#9669](https://github.com/fedimint/fedimint/issues/9669), PR [#9673](https://github.com/fedimint/fedimint/pull/9673)

**Author:** @nzubepolycap-hub

**What was done this week:** Reported that gateway payments can fail late when the amount exceeds available Lightning capacity. Proposed exposing separate inbound and outbound capacity so clients can reject such payments early, treating capacity as a snapshot rather than a guarantee.

**Current status:** The issue and proposed implementation are open; no routing guarantee has been demonstrated.

### Bound pending peer session outcomes

PR [#9671](https://github.com/fedimint/fedimint/pull/9671)

**Author:** @fedimint-tau · **Reviewers:** @dpc

**What was done this week:** Proposed capping pending peer session outcome replies so they cannot build up while consensus processes them. Added a once-per-session warning for dropped replies and retained the queue-behavior regression test after [removing logging-specific assertions](https://github.com/fedimint/fedimint/pull/9671#issuecomment-7360499398).

**Current status:** Open.

### Run gateway ecash backups without a long-lived transaction

Issue [#9674](https://github.com/fedimint/fedimint/issues/9674), PR [#9675](https://github.com/fedimint/fedimint/pull/9675)

**Author:** @elsirion · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed getting backup metadata in a short transaction, doing federation uploads without a transaction, and recording backup times separately with non-panicking error handling. [Review](https://github.com/fedimint/fedimint/pull/9675#pullrequestreview-6160515899) found that a stale upload might overwrite the backup timestamp after a federation is left and rejoined.

**Current status:** The gateway can exit during ecash backup. Both the incident and the proposed fix remain open, with changes requested.

**Next:** Ensure a stale upload cannot update the wrong backup timestamp after a federation is left and rejoined.

### Discover deposits while seeding wallet accounts

PR [#9676](https://github.com/fedimint/fedimint/pull/9676)

**Author:** @m1sterc001guy · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Proposed scanning for wallet v2 deposits while accounts are still being seeded, rather than delaying all deposits until all accounts are ready. [Review](https://github.com/fedimint/fedimint/pull/9676#pullrequestreview-6160516558) found that a provisional scan can skip an earlier deposit until the final replay; the deposit is delayed, not lost.

**Current status:** Open with changes requested.

**Next:** Rewind the provisional scan when an account becomes searchable and test that its deposit is claimed before the remaining accounts finish seeding.

### Limit simultaneous guardian peer handshakes

PR [#9677](https://github.com/fedimint/fedimint/pull/9677)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed bounded concurrent authentication for guardian P2P connections so a pending handshake or replacement queue does not stall new accepts. [Follow-up](https://github.com/fedimint/fedimint/pull/9677#issuecomment-7361575399) added TLS and Iroh regression tests at the actual accept/authenticate boundary and reported passing server tests and checks.

**Current status:** Open; the author reported addressing the review and requested another look.

### Bound Iroh API transfers

PR [#9678](https://github.com/fedimint/fedimint/pull/9678)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed independent Iroh API request and response transfer deadlines, resetting incomplete responses without reducing endpoint execution or long-polling time. [Static review](https://github.com/fedimint/fedimint/pull/9678#pullrequestreview-6160512116) reported no blocker and suggested testing reset behavior at the transport boundary.

**Current status:** Open.

### Respect coinbase maturity when selecting wallet inputs

PR [#9679](https://github.com/fedimint/fedimint/pull/9679)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed excluding immature mining rewards from wallet v1 peg-out selection and quotes while still crediting deposits. The [revision](https://github.com/fedimint/fedimint/pull/9679#issuecomment-7361928618) separated spendability from custody in the dashboard and maturity-aware summary, preserved the legacy summary, and added coverage across activation and maturity.

**Current status:** Open; the author reported addressing both review requests. Wallet v2 support is deferred.

### Prefer post-quantum key exchange on Iroh 1.x

PR [#9682](https://github.com/fedimint/fedimint/pull/9682)

**Author:** @maan2003 · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed preferring hybrid X25519/ML-KEM key exchange on native Iroh 1.0 guardian and client endpoints while retaining classical interoperability. [Review](https://github.com/fedimint/fedimint/pull/9682#pullrequestreview-6166406000) found the tests proved support, not preference, and a native handshake test would not compile for WASM.

**Current status:** Open with changes requested.

**Next:** Gate the native test appropriately and verify hybrid negotiation preference, not just support.

### Update the Flakebox pin

PR [#9686](https://github.com/fedimint/fedimint/pull/9686)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Proposed a Flakebox pin update that changes Git hook integration, while preserving Fedimint's own CI threshold and existing Nixpkgs/Fenix pins. [Static review](https://github.com/fedimint/fedimint/pull/9686#pullrequestreview-6198285589) found no blockers.

**Current status:** Open with a recorded approval. Android CI diagnosed separately in [#9689](https://github.com/fedimint/fedimint/issues/9689) and a pin mitigation proposed in [#9690](https://github.com/fedimint/fedimint/pull/9690).

### Make the Android SDK input reproducible

Issue [#9689](https://github.com/fedimint/fedimint/issues/9689), PR [#9690](https://github.com/fedimint/fedimint/pull/9690)

**Author:** @fedimint-tau

**What was done this week:** Traced Android merge-queue failures to DNS resolution during the Android SDK builder's external CLI download, including [a second affected queued PR](https://github.com/fedimint/fedimint/issues/9689#issuecomment-7433927805). [#9690](https://github.com/fedimint/fedimint/pull/9690) proposes retaining the SDK revision already on master when updating Flakebox.

**Current status:** Issue and mitigation PR open. A later successful queue run was reported, not a landed fix.

**Next:** Regenerate the Flakebox update's lockfile with the proposed Android SDK override and verify Android CI.

### Respect the floor for small LNv2 refunds

PR [#9696](https://github.com/fedimint/fedimint/pull/9696)

**Author:** @tvolk131

**What was done this week:** A draft proposes a refund floor for small LNv2 contracts. The author reports unit and gateway integration tests covering the proposed behavior.

**Current status:** Open draft.

### Keep already-dispatched LNv1 payments alive after restart

PR [#9697](https://github.com/fedimint/fedimint/pull/9697)

**Author:** @tvolk131

**What was done this week:** Proposed preserving already-dispatched LNv1 payments across a restart after a gateway fee increase, while retaining the fee and principal checks for new payments. The PR reports regression tests for both resumed settlement and fresh-payment rejection.

**Current status:** Open draft.

## abandoned — no further work planned

### Separate send and receive nodes for a Lightning gateway

Issue [#8688](https://github.com/fedimint/fedimint/issues/8688)

**What was done this week:** [Closed](https://github.com/fedimint/fedimint/issues/8688#issuecomment-7286747157) the proposal for separate Lightning send/receive nodes after judging that added complexity and harder rebalancing were not worth it.

**Current status:** Closed without implementation; the comment explains the decision despite GitHub's completed close reason.

### Intermittent Iroh payment-test timeouts

Issue [#8812](https://github.com/fedimint/fedimint/issues/8812)

**What was done this week:** [Re-triaged the historical CI failure](https://github.com/fedimint/fedimint/issues/8812#issuecomment-7287326139): the cited Iroh warnings concerned a guardian deliberately taken offline and did not explain the failure. Original logs had expired.

**Current status:** Closed as not planned; no actionable Iroh defect or confirmed fix was identified.

### Keep Wild as the development linker

PR [#9687](https://github.com/fedimint/fedimint/pull/9687)

**Author:** @dpc

**What was done this week:** Benchmarked Bald, Mold and Wild for incremental Linux development builds. Bald had a small isolated-link advantage, but Wild had lower medians in both edited-build scenarios.

**Current status:** Draft closed unmerged in favor of [keeping Wild](https://github.com/fedimint/fedimint/pull/9687#issuecomment-7427486264).

## unimportant — activity but not meaningful

### Opt-in Taproot and ROAST wallets

PR [#8561](https://github.com/fedimint/fedimint/pull/8561)

**Author:** @m1sterc001guy · **Reviewers:** @fedimint-bot, @fedimint-tau, @m1sterc001guy

**What was done this week:** Recorded a force-push. [#9676](https://github.com/fedimint/fedimint/pull/9676) cited the Taproot branch as motivation for a separate, generally useful walletv2 deposit-scanning optimization.

**Current status:** Open; the retained timeline does not establish substantive changes in the push.

### Identify the mint module in v2 ecash

Issue [#8870](https://github.com/fedimint/fedimint/issues/8870)

**What was done this week:** Administrative closure; the retained timeline records no in-window implementation or explanation.

**Current status:** GitHub marks it closed as completed, but the prior [technical discussion](https://github.com/fedimint/fedimint/issues/8870#issuecomment-7242725508) says the asset unit added in [#9102](https://github.com/fedimint/fedimint/issues/9102) does not identify an exact mint instance. The technical outcome is unverified.

### Repository review bot

Issue [#9193](https://github.com/fedimint/fedimint/issues/9193)

**What was done this week:** One notification-delivery test comment.

**Current status:** Already closed before this window.

### Lightning route failure diagnostics

PR [#9291](https://github.com/fedimint/fedimint/pull/9291)

**Author:** @fedimint-tau

**What was done this week:** The draft rebase of Lightning route-failure diagnostics was closed without an accompanying explanation.

**Current status:** Closed unmerged; the evidence does not show that the underlying work was completed or that follow-up was ruled out.

### Handle unknown mint output versions without a panic

PR [#9444](https://github.com/fedimint/fedimint/pull/9444)

**Author:** @amartya1523 · **Reviewers:** @dpc, @fedimint-tau

**What was done this week:** [Rebased and rechecked](https://github.com/fedimint/fedimint/pull/9444#issuecomment-7322532943) the existing mint-client fix, with formatting/lint and targeted mint tests reported passing. No substantive change was reported.

**Current status:** Open.

### Refresh Nix inputs

PR [#9566](https://github.com/fedimint/fedimint/pull/9566)

**Author:** @github-actions[bot] · **Reviewers:** @dpc

**What was done this week:** The existing automated Nix flake-lock refresh was force-pushed, and auto-merge was enabled; no substantive in-window change was established from the timeline.

**Current status:** Open.

### Count input fees when rebalancing mint notes

PR [#9567](https://github.com/fedimint/fedimint/pull/9567)

**Author:** @Jean-Regis-M · **Reviewers:** @fedimint-tau

**What was done this week:** The branch for accounting for Mintv2 rebalancing input fees was force-pushed; the retained evidence does not establish a substantive patch change.

**Current status:** Open.

### Patch-level dependency updates

PR [#9627](https://github.com/fedimint/fedimint/pull/9627)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**What was done this week:** The existing Dependabot patch-group PR had two automated branch updates on December 5; no substantive in-window discussion was observed.

**Current status:** Open.
