# Week summary: 21 December, 2026

**Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)

**Activity window (UTC):** `2026-12-13T22:00:28Z` ≤ activity time < `2026-12-21T14:00:28Z`

**Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.

**Generated (UTC):** `2026-12-21T14:07:22Z`

**Current status checked (UTC):** `2026-12-21T14:01:50Z`–`2026-12-21T14:03:41Z`.

## Coverage

Two all-state searches for items updated since the window opened found **27 issues and 51 PRs**. Neither reached its 150-item cap. All 78 candidates were inspected and had observed activity; none were left uninspected. No collection failures, retries or budget stops occurred. Historical references to other records provide context only.

Sources: item details, complete timelines (including discussion and submitted reviews), and selected inline review comments. This is not a repository-wide event log: indexing delays, deleted or inaccessible activity, and reference-only events on older items can be missed. Prior edits, exact pushes and replaced commits cannot always be reconstructed. PR credits cover recorded history; **Approved by** means a recorded, non-dismissed approval, not approval of the current head or a statement of merge readiness.

## Overview

Walletv2 now seeds accounts in parallel. The gateway can list joined federations when Lightning is disconnected, and it reports the underlying cause when federation-client creation fails. The v0.13 branch gained configured-module decoding for P2P session outcomes.

Gateway UI work remains split between the draft interface and backend changes for transaction history and opening channels. Guardian backup timeouts recurred in CI, while maintainers and contributors continued to separate resolved issues from problems that still need measurements, regression tests or a release decision.

## done — completed

### CLI bundle without Nix

Issue [#9146](https://github.com/fedimint/fedimint/issues/9146)

**What was done this week:** Triage reported the v0.13.1 Linux bundle passed cold- and warm-cache smoke checks on a runner without /nix/store, then closed the issue. [Discussion](https://github.com/fedimint/fedimint/issues/9146#issuecomment-7871120638).

**Current status:** Closed for the current bundle; the v0.12.1 failure was not diagnosed.

### Remove unmaintained macro dependencies

Issue [#9386](https://github.com/fedimint/fedimint/issues/9386)

**What was done this week:** Triage reported #9390, #9389 and #9578 removed the identified dependency paths and closed the issue. [Discussion](https://github.com/fedimint/fedimint/issues/9386#issuecomment-7871116374).

**Current status:** Closed as completed at the checked revision.

### Wait for the gateway Lightning public key

PR [#9557](https://github.com/fedimint/fedimint/pull/9557)

**Author:** `@fedimint-tau` · **Reviewers:** `@dpc` · **Approved by:** `@dpc`

**What was done this week:** The devimint fix was approved and merged; it retries a disconnected gateway lookup within a deadline.

### Update Nix flake lock

PR [#9566](https://github.com/fedimint/fedimint/pull/9566)

**Author:** `@github-actions[bot]` · **Reviewers:** `@dpc`, `@m1sterc001guy` · **Approved by:** `@m1sterc001guy`

**What was done this week:** The Nix flake lock update was approved and merged.

### Serve client API identity over Iroh 1.x

PR [#9582](https://github.com/fedimint/fedimint/pull/9582)

**Author:** `@joschisan` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The server-side client API identity change was merged.

### Seed walletv2 accounts in parallel

PR [#9676](https://github.com/fedimint/fedimint/pull/9676) · PR [#9700](https://github.com/fedimint/fedimint/pull/9700)

**PR #9676:** **Author:** `@m1sterc001guy` · **Reviewers:** `@elsirion`, `@fedimint-tau`

**PR #9700:** **Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The proposal to scan while seeding was [closed in favor of parallel account seeding](https://github.com/fedimint/fedimint/pull/9676#issuecomment-7750592895). The replacement passed [review](https://github.com/fedimint/fedimint/pull/9700#pullrequestreview-6356367346) and merged. It keeps scanning after seeding, but derives accounts concurrently on native platforms.

### Backport configured module decoding to v0.13

PR [#9680](https://github.com/fedimint/fedimint/pull/9680)

**Author:** `@fedimint-tau` · **Reviewers:** `@dpc` · **Approved by:** `@dpc`

**What was done this week:** The server P2P outcome decoding fix was approved and merged into the v0.13 release branch.

### Update serde_json

PR [#9701](https://github.com/fedimint/fedimint/pull/9701)

**Author:** `@fedimint-tau` · **Reviewers:** `@m1sterc001guy` · **Approved by:** `@m1sterc001guy`

**What was done this week:** The serde_json update was approved and merged.

### Add Umbrel release checklist step

PR [#9720](https://github.com/fedimint/fedimint/pull/9720)

**Author:** `@elsiribot` · **Reviewers:** `@dpc`, `@fedimint-tau` · **Approved by:** `@dpc`

**What was done this week:** The release checklist update was reviewed and merged. [Review](https://github.com/fedimint/fedimint/pull/9720#pullrequestreview-6414975007).

**Current status:** Merged December 18.

### Correct changelog links

PR [#9725](https://github.com/fedimint/fedimint/pull/9725)

**Author:** `@MrcurlyNode` · **Reviewers:** `@Jean-Regis-M`, `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The changelog comparison and connector documentation links were reviewed and corrected. [Discussion](https://github.com/fedimint/fedimint/pull/9725#issuecomment-7893449069).

**Current status:** Merged December 20.

### List federations during Lightning disconnection

PR [#9726](https://github.com/fedimint/fedimint/pull/9726)

**Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The fix was [reviewed](https://github.com/fedimint/fedimint/pull/9726#pullrequestreview-6397696352) and merged, preserving visibility of joined federations when Lightning is disconnected.

### Expose federation client creation errors

PR [#9727](https://github.com/fedimint/fedimint/pull/9727)

**Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** Review flagged unsafe rendering of detailed errors; a revision rendered them as text, was re-reviewed, approved, and merged. [Review](https://github.com/fedimint/fedimint/pull/9727#pullrequestreview-6403880924).

**Current status:** Merged December 18.

### Update GitHub release action

PR [#9735](https://github.com/fedimint/fedimint/pull/9735)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The release action dependency update was reviewed and merged. [Review](https://github.com/fedimint/fedimint/pull/9735#pullrequestreview-6421929588).

**Current status:** Merged December 19.

### Update Discord status action

PR [#9736](https://github.com/fedimint/fedimint/pull/9736)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The action dependency update was reviewed and merged. [Review](https://github.com/fedimint/fedimint/pull/9736#pullrequestreview-6421928662).

**Current status:** Merged December 19.

## updated — made progress

### Guardian backup test still times out during catch-up

Issue [#5163](https://github.com/fedimint/fedimint/issues/5163) · PR [#9717](https://github.com/fedimint/fedimint/pull/9717)

**PR #9717:** **Author:** `@fedimint-tau` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** [Merge-queue failures](https://github.com/fedimint/fedimint/issues/5163#issuecomment-7745127884) recurred, including on Iroh. A [review of the proposed test change](https://github.com/fedimint/fedimint/pull/9717#pullrequestreview-6410953989) checked the longer wait against the time the test federation can spend idle.

**Current status:** The test change is open; the timeout has not been shown to be fixed.

### Gateway liquidity flake

Issue [#7476](https://github.com/fedimint/fedimint/issues/7476)

**What was done this week:** Triage identified #9191 as addressing a later fee-quote race, not the original LDK payment timeout. [Discussion](https://github.com/fedimint/fedimint/issues/7476#issuecomment-7871122071).

**Current status:** Open; original timeout remains unresolved.

### Complete P2P session synchronization migration

PR [#8213](https://github.com/fedimint/fedimint/pull/8213)

**Author:** `@joschisan` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The branch was revised and reviewed again; the latest changes-requested review identified remaining compatibility problems. [Review](https://github.com/fedimint/fedimint/pull/8213#pullrequestreview-6424376380).

**Current status:** Open; changes requested.

**Next:** Resolve the outstanding compatibility issues.

### Guardian idle disk writes

Issue [#8660](https://github.com/fedimint/fedimint/issues/8660)

**What was done this week:** A user tested a branch with the referenced changes and reported high idle write rate and CPU remained on their setup. [Discussion](https://github.com/fedimint/fedimint/issues/8660#issuecomment-7850920831).

**Current status:** Open; reported changes did not resolve that user’s observation.

### Maintainer triage digest

Issue [#8792](https://github.com/fedimint/fedimint/issues/8792)

**What was done this week:** Triage distinguished retrospective weekly summaries from the proposed upcoming-decisions digest and noted two unmerged drafts. [Discussion](https://github.com/fedimint/fedimint/issues/8792#issuecomment-7871120129).

**Current status:** Open; maintainer demand remains unclear.

**Next:** Decide whether a separate digest is wanted.

### Tiered note amount overflow

Issue [#8888](https://github.com/fedimint/fedimint/issues/8888)

**What was done this week:** Triage identified #9218 as an unmerged proposed fix and reported the calculation unchanged at the checked revision. [Discussion](https://github.com/fedimint/fedimint/issues/8888#issuecomment-7871110738).

**Current status:** Open.

### LNv2 rejected-claim recovery

PR [#8935](https://github.com/fedimint/fedimint/pull/8935)

**Author:** `@douglaz` · **Reviewers:** `@fedimint-tau`

**What was done this week:** [Review](https://github.com/fedimint/fedimint/pull/8935#pullrequestreview-6404758521) identified problems in receive and reclaim handling.

**Current status:** Open; changes requested.

### Cancel Iroh long polls when clients disconnect

PR [#8993](https://github.com/fedimint/fedimint/pull/8993) · Issue [#9392](https://github.com/fedimint/fedimint/issues/9392)

**PR #8993:** **Author:** `@douglaz` · **Reviewers:** `@chatgpt-codex-connector[bot]`, `@fedimint-tau`

**What was done this week:** [Issue triage](https://github.com/fedimint/fedimint/issues/9392#issuecomment-7871113755) distinguished the landed deadline and session cache from the still-open cancellation change. [PR review](https://github.com/fedimint/fedimint/pull/8993#pullrequestreview-6404758940) requested a resource-lifetime fix and regression coverage.

**Current status:** The cancellation change has not merged.

### Guardian RSS growth

Issue [#9025](https://github.com/fedimint/fedimint/issues/9025)

**What was done this week:** Triage noted several performance PRs landed but requested comparable operational RSS measurements rather than inferring the issue was fixed. [Discussion](https://github.com/fedimint/fedimint/issues/9025#issuecomment-7871114276).

**Current status:** Open; impact after those merges is unmeasured.

**Next:** Measure RSS on a revision containing the changes.

### Refresh BIP 445 interoperability fixtures

PR [#9031](https://github.com/fedimint/fedimint/pull/9031)

**Author:** `@joschisan` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The branch updated its [test vectors](https://github.com/fedimint/fedimint/commit/273d7fc0d8417e173f227d6f8bc6800a34da400a) to track the draft BIP.

**Current status:** Open; the requested reviewer [did not review the current head](https://github.com/fedimint/fedimint/pull/9031#issuecomment-7864700361).

### UniFFI shutdown lifecycle

Issue [#9066](https://github.com/fedimint/fedimint/issues/9066)

**What was done this week:** A maintainer asked whether the issue remained relevant; analysis said bindings moved to the SDK, but did not establish the underlying shutdown race was fixed. [Discussion](https://github.com/fedimint/fedimint/issues/9066#issuecomment-7707721094).

**Current status:** Open despite recommendation to close as obsolete in this repository.

**Next:** A maintainer can decide closure; SDK lifecycle needs a separate check.

### LNv2 over Iroh CI timeout

Issue [#9074](https://github.com/fedimint/fedimint/issues/9074)

**What was done this week:** A passing December 19 run was checked but does not establish that the intermittent timeout is fixed. [Discussion](https://github.com/fedimint/fedimint/issues/9074#issuecomment-7871121593).

**Current status:** Open.

**Next:** If it recurs, link the failing job and phase.

### Recover missing modules from cached API versions

Issue [#9105](https://github.com/fedimint/fedimint/issues/9105) · PR [#9483](https://github.com/fedimint/fedimint/pull/9483)

**PR #9483:** **Author:** `@Atishyy27` · **Reviewers:** `@fedimint-bot`, `@fedimint-tau`

**What was done this week:** [Issue triage](https://github.com/fedimint/fedimint/issues/9105#issuecomment-7871119190) confirmed that startup can still skip supported modules. The proposed repair has regression coverage; [a contributor](https://github.com/fedimint/fedimint/pull/9483#issuecomment-7868361019) asked for an older review to be dismissed.

**Current status:** Both records remain open. The discussion does not establish that the review was dismissed.

### Walletv2 pending transaction cap

Issue [#9106](https://github.com/fedimint/fedimint/issues/9106)

**What was done this week:** Triage distinguished documenting the assertion from changing its behavior; #9123 remains open. [Discussion](https://github.com/fedimint/fedimint/issues/9106#issuecomment-7871111218).

**Current status:** Open; cap-handling decision outstanding.

### Embedder transaction API

Issue [#9117](https://github.com/fedimint/fedimint/issues/9117)

**What was done this week:** Triage distinguished public transaction helpers from adding an embedder record to built-in module operation creation; #9365 and #9366 address individual modules. [Discussion](https://github.com/fedimint/fedimint/issues/9117#issuecomment-7871119630).

**Current status:** Open; shared versus module-level API undecided.

**Next:** Choose the API direction.

### Walletv2 first-start transaction

Issue [#9205](https://github.com/fedimint/fedimint/issues/9205)

**What was done this week:** Triage identified a transaction-lifetime fix and regression test, but asked whether a subsequent timeout needs separate tracking. [Discussion](https://github.com/fedimint/fedimint/issues/9205#issuecomment-7871112246).

**Current status:** Open; disposition of the later timeout is unresolved.

### Upgrade-test cancellation

Issue [#9263](https://github.com/fedimint/fedimint/issues/9263)

**What was done this week:** Triage noted #9439 removed v0.10.1 from the default matrix and a December 19 scheduled run passed, without explaining the old failures. [Discussion](https://github.com/fedimint/fedimint/issues/9263#issuecomment-7871122654).

**Current status:** Open; prior cancellation cause remains unknown.

**Next:** Obtain runner-side evidence.

### LNv1 refund backport

Issue [#9328](https://github.com/fedimint/fedimint/issues/9328)

**What was done this week:** Triage noted #9327 landed on v0.13, while the v0.12 cherry-pick failed and a replacement could not be verified. [Discussion](https://github.com/fedimint/fedimint/issues/9328#issuecomment-7871114863).

**Current status:** Open; v0.12 scope undecided.

**Next:** Determine whether the v0.12 backport is wanted.

### Multisig module RFC

Issue [#9379](https://github.com/fedimint/fedimint/issues/9379)

**What was done this week:** Triage found no recorded decision or merged implementation and asked whether to proceed or retain it in the backlog. [Discussion](https://github.com/fedimint/fedimint/issues/9379#issuecomment-7871112784).

**Current status:** Open; direction undecided.

### Reject oversupply withdrawals

Issue [#9383](https://github.com/fedimint/fedimint/issues/9383)

**What was done this week:** Triage distinguished preview fix #9371 from the withdrawal-handler bug; a contributor said #9384 was ready for review. [Discussion](https://github.com/fedimint/fedimint/issues/9383#issuecomment-7871111715).

**Current status:** Open; handler fix remains outstanding.

**Next:** Review #9384.

### LDK persistence follow-up

Issue [#9388](https://github.com/fedimint/fedimint/issues/9388)

**What was done this week:** Triage noted the LDK upgrade landed but could not verify the tracked upstream persistence fixes and restart checks. [Discussion](https://github.com/fedimint/fedimint/issues/9388#issuecomment-7871117351).

**Current status:** Open; upstream status unverified.

**Next:** Link upstream fixes or validation results.

### Database wakeup inventory

Issue [#9400](https://github.com/fedimint/fedimint/issues/9400)

**What was done this week:** Triage noted the session-outcome cache covers only one part of the notification inventory. [Discussion](https://github.com/fedimint/fedimint/issues/9400#issuecomment-7871113273).

**Current status:** Open; remaining priorities undecided.

**Next:** Choose remaining notification changes.

### Hosted macOS runner capacity

Issue [#9411](https://github.com/fedimint/fedimint/issues/9411)

**What was done this week:** Several merge-queue jobs were documented as cancelled without acquiring hosted macOS runners. [Discussion](https://github.com/fedimint/fedimint/issues/9411#issuecomment-7743545994).

**Current status:** Open; external runner acquisition remains a reported blocker.

### Mintv2 refund and input-note recovery

PR [#9497](https://github.com/fedimint/fedimint/pull/9497)

**Author:** `@fedimint-tau` · **Reviewers:** `@elsirion`

**What was done this week:** The current branch gained a [change to reconcile refunds and preserve low-value notes](https://github.com/fedimint/fedimint/commit/a085699dcd76431bba449341114ef59b6831040e). The December 15 commit and PR update agree on the date, not the exact push time.

**Current status:** Open; the PR targets more reliable refund settlement and input-note recovery.

### Recover claimed Lightning payments after restart

PR [#9575](https://github.com/fedimint/fedimint/pull/9575)

**Author:** `@LakshyaBagani` · **Reviewers:** `@douglaz`, `@fedimint-tau` · **Approved by:** `@douglaz`

**What was done this week:** Review approved the revised claimed-contract recovery and requested a follow-up issue; a second review found no merge-blocking defect. [Review](https://github.com/fedimint/fedimint/pull/9575#pullrequestreview-6430890688).

**Current status:** Open; described as stacked on #9523.

**Next:** Link the requested follow-up issue.

### Wallet fee quotes require sufficient votes

PR [#9667](https://github.com/fedimint/fedimint/pull/9667)

**Author:** `@fedimint-tau` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** A review tested the fee-vote calculation independently and inspected endpoint wiring. [Review](https://github.com/fedimint/fedimint/pull/9667#pullrequestreview-6436667845).

**Current status:** Open; the reviewer did not build the wallet module.

### Update the Flakebox pin

PR [#9686](https://github.com/fedimint/fedimint/pull/9686)

**Author:** `@dpc` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The merge queue failed during Android SDK assembly; a tested fix was prepared but the attempted push was denied because maintainer edits were disabled. [Discussion](https://github.com/fedimint/fedimint/pull/9686#issuecomment-7855730488).

**Current status:** Open; the proposed fix was not on the PR at the time of the comment.

**Next:** PR author can apply the tested patch or enable maintainer edits.

### Android SDK fetch DNS failures

Issue [#9689](https://github.com/fedimint/fedimint/issues/9689)

**What was done this week:** Two additional merge-queue Android cross-build failures were recorded. [Discussion](https://github.com/fedimint/fedimint/issues/9689#issuecomment-7851467956).

**Current status:** Open; intermittent dependency fetch failure persists.

### Retry deposits with faulty Bitcoin RPC proofs

PR [#9698](https://github.com/fedimint/fedimint/pull/9698)

**Author:** `@shubham5080` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** The author [requested maintainer review](https://github.com/fedimint/fedimint/pull/9698#issuecomment-7797418828) and clarified that only the missing-transaction-in-proof error is retried.

**Current status:** Open.

**Next:** Maintainer review.

### Migrate deprecated devimint CLI calls

PR [#9699](https://github.com/fedimint/fedimint/pull/9699)

**Author:** `@shubham5080` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** Review checked supported versions and remaining callers; the author said the swap test caller will be migrated in this PR. [Discussion](https://github.com/fedimint/fedimint/pull/9699#issuecomment-7901590911).

**Current status:** Open.

**Next:** Finish and review the remaining caller.

### Avoid long gateway backup database transactions

PR [#9702](https://github.com/fedimint/fedimint/pull/9702)

**Author:** `@nzubepolycap-hub` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** Review supported the backup fix but noted an unrelated DKG commit also present on the branch. [Review](https://github.com/fedimint/fedimint/pull/9702#pullrequestreview-6411007440).

**Current status:** Open.

**Next:** Split the unrelated commit for separate review.

### V2 Lightning gateway daemon

PR [#9703](https://github.com/fedimint/fedimint/pull/9703)

**Author:** `@joschisan` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The author [addressed earlier feedback](https://github.com/fedimint/fedimint/pull/9703#issuecomment-7697944683); subsequent [review](https://github.com/fedimint/fedimint/pull/9703#pullrequestreview-6356438186) found further payment-reconciliation concerns.

**Current status:** Open; changes requested.

### Handle incoming claim fee shortfalls

PR [#9706](https://github.com/fedimint/fedimint/pull/9706)

**Author:** `@banmeifyoucan` · **Reviewers:** `@Jean-Regis-M`, `@elsirion` · **Approved by:** `@elsirion`

**What was done this week:** An [audit failure was diagnosed](https://github.com/fedimint/fedimint/pull/9706#issuecomment-7708284938) as dependency-related, with #9701 identified as the update.

**Current status:** Open; #9701 has since merged in the reporting window.

### Serialize recurring invoice requests

PR [#9707](https://github.com/fedimint/fedimint/pull/9707)

**Author:** `@fedi-eng` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** Review discussed the per-code lock and identified a cleanup issue when requests overlap. [Discussion](https://github.com/fedimint/fedimint/pull/9707#issuecomment-7889080762).

**Current status:** Open.

**Next:** Address overlapping-request lock cleanup.

### Gateway login rate limiting

PR [#9709](https://github.com/fedimint/fedimint/pull/9709)

**Author:** `@elsiribot` · **Reviewers:** `@fedimint-tau`

**What was done this week:** [Review](https://github.com/fedimint/fedimint/pull/9709#pullrequestreview-6356258271) requested safeguards around resource bounds, proxy deployment, user feedback and testing.

**Current status:** Open.

### Restrict gateway administration over Iroh

PR [#9710](https://github.com/fedimint/fedimint/pull/9710)

**Author:** `@elsiribot` · **Reviewers:** `@fedimint-tau`

**What was done this week:** [Review](https://github.com/fedimint/fedimint/pull/9710#pullrequestreview-6356223893) requested compatibility-test and operator-documentation updates.

**Current status:** Open.

**Next:** Update compatibility tests and operator guidance.

### Iroh connection timing probe

PR [#9711](https://github.com/fedimint/fedimint/pull/9711)

**Author:** `@elsiribot` · **Reviewers:** `@elsirion`, `@fedimint-tau` · **Approved by:** `@elsirion`

**What was done this week:** The CLI probe received [review feedback](https://github.com/fedimint/fedimint/pull/9711#pullrequestreview-6357106987) about monitoring reliability and connection handling.

**Current status:** Open; an approval is recorded, but later review raised concerns.

**Next:** Resolve the review findings before relying on the probe for monitoring.

### Update Cachix GitHub action

PR [#9712](https://github.com/fedimint/fedimint/pull/9712)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The action update was [reviewed](https://github.com/fedimint/fedimint/pull/9712#pullrequestreview-6356092689) and approved.

**Current status:** Open; approval alone does not establish merge readiness.

### Refresh the Cargo patch dependency group

PR [#9713](https://github.com/fedimint/fedimint/pull/9713) · PR [#9718](https://github.com/fedimint/fedimint/pull/9718) · PR [#9729](https://github.com/fedimint/fedimint/pull/9729) · PR [#9737](https://github.com/fedimint/fedimint/pull/9737)

**PR #9713:** **Author:** `@dependabot[bot]`

**PR #9718:** **Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**PR #9729:** **Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau`

**PR #9737:** **Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau`

**What was done this week:** Dependabot proposed successive batches of 9, 11, 15 and 16 updates for the same Cargo patch group. The first three closed without merging. [Review on the 16-package batch](https://github.com/fedimint/fedimint/pull/9737#pullrequestreview-6421945105) asked for a version choice that preserves certificate validation behavior.

**Current status:** The 16-package PR is open; the earlier batches are not separate landed changes.

### Signal gateway routing capacity

PR [#9719](https://github.com/fedimint/fedimint/pull/9719)

**Author:** `@nzubepolycap-hub` · **Reviewers:** `@Jean-Regis-M`

**What was done this week:** Review discussed the gateway capacity estimate and flagged that rounding can reject an otherwise affordable invoice. [Discussion](https://github.com/fedimint/fedimint/pull/9719#issuecomment-7889081522).

**Current status:** Open.

**Next:** Revisit the gateway capacity check.

### Lint database commit error handling

PR [#9721](https://github.com/fedimint/fedimint/pull/9721)

**Author:** `@banmeifyoucan`

**What was done this week:** The PR was opened and revised from a failure-test wrapper to an ast-grep lint for problematic database commits.

**Current status:** Open.

### Gateway UI remaster

PR [#9722](https://github.com/fedimint/fedimint/pull/9722)

**Author:** `@m1sterc001guy`

**What was done this week:** The new UI PR was opened; the author is [splitting non-UI logic into separate PRs](https://github.com/fedimint/fedimint/pull/9722#issuecomment-7815341269).

**Current status:** Open draft.

**Next:** Merge the split-out changes before advancing the UI PR.

### Add on-chain gateway transaction history

PR [#9728](https://github.com/fedimint/fedimint/pull/9728)

**Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The feature was reviewed and revised; the re-review accepted some fixes but identified remaining LND read-size and LDK concurrency issues. [Review](https://github.com/fedimint/fedimint/pull/9728#pullrequestreview-6415471296).

**Current status:** Open; changes requested.

### Show opening gateway channels

PR [#9730](https://github.com/fedimint/fedimint/pull/9730)

**Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The feature received requested changes concerning pending-channel behavior and an additional availability review. [Review](https://github.com/fedimint/fedimint/pull/9730#pullrequestreview-6415047386).

**Current status:** Open; changes requested.

### Fix gateway payment log reads

PR [#9731](https://github.com/fedimint/fedimint/pull/9731)

**Author:** `@m1sterc001guy` · **Reviewers:** `@fedimint-tau`

**What was done this week:** A fix to read the full payment log and filter by module was proposed and received a nonblocking review. [Review](https://github.com/fedimint/fedimint/pull/9731#pullrequestreview-6415452868).

**Current status:** Open.

### Use one default name per Iroh 1.x relay

Issue [#9732](https://github.com/fedimint/fedimint/issues/9732) · Issue [#9733](https://github.com/fedimint/fedimint/issues/9733) · PR [#9739](https://github.com/fedimint/fedimint/pull/9739)

**PR #9739:** **Author:** `@elsirion` · **Reviewers:** `@Jean-Regis-M`, `@fedimint-tau`, `@m1sterc001guy` · **Approved by:** `@m1sterc001guy`

**What was done this week:** Two issues requested the same relay cleanup. [Initial checks](https://github.com/fedimint/fedimint/issues/9733#issuecomment-7853851496) verified the new domains. The PR proposes one default URL per relay; [cutover testing](https://github.com/fedimint/fedimint/pull/9739#pullrequestreview-6436674037) checked the new names and discussed interoperability with older clients.

**Current status:** The first issue closed; the second issue and the PR remain open. Reviewers recorded both an approval and questions about the cutover.

### Update backport action

PR [#9734](https://github.com/fedimint/fedimint/pull/9734)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by:** `@fedimint-tau`

**What was done this week:** The dependency update was reviewed and approved, and auto-merge was enabled. [Review](https://github.com/fedimint/fedimint/pull/9734#pullrequestreview-6421929104).

**Current status:** Open; recorded approval does not establish merge readiness.

### Federation closure statement tool

PR [#9740](https://github.com/fedimint/fedimint/pull/9740)

**Author:** `@elsirion` · **Reviewers:** `@fedimint-tau`

**What was done this week:** A tool and statement format were proposed; review requested changes including preserving discoverability of a prior threshold-signed statement during correction. [Review](https://github.com/fedimint/fedimint/pull/9740#pullrequestreview-6424070191).

**Current status:** Open; changes requested.

## abandoned — no further work planned

### Backport amount validation to older release branches

Issue [#9374](https://github.com/fedimint/fedimint/issues/9374)

**What was done this week:** The v0.13 backport had already landed. Triage [closed the remaining request as not planned](https://github.com/fedimint/fedimint/issues/9374#issuecomment-7871115383) after the v0.11 and v0.12 backports were declined.

**Current status:** Closed; neither older release is scheduled to receive this backport.

## unimportant — activity but not meaningful

### LNv2 direct-receive recovery

PR [#8936](https://github.com/fedimint/fedimint/pull/8936)

**Author:** `@douglaz`

**What was done this week:** The base branch was updated and review requested.

**Current status:** Open.

### Backport configured module decoding to v0.12

PR [#9695](https://github.com/fedimint/fedimint/pull/9695)

**Author:** `@NginxL`

**What was done this week:** The inactive draft was [closed during housekeeping](https://github.com/fedimint/fedimint/pull/9695#issuecomment-7742751197) with an invitation to reopen when ready.

**Current status:** Closed unmerged; the closure did not establish a decision to abandon the work.

### Protect LNv2 dust refunds

PR [#9696](https://github.com/fedimint/fedimint/pull/9696)

**Author:** `@tvolk131`

**What was done this week:** The inactive draft was [closed during housekeeping](https://github.com/fedimint/fedimint/pull/9696#issuecomment-7742753523) with an invitation to reopen when ready.

**Current status:** Closed unmerged; the closure did not establish a decision to abandon the work.

### Preserve dispatched LNv1 payments on restart

PR [#9697](https://github.com/fedimint/fedimint/pull/9697)

**Author:** `@tvolk131`

**What was done this week:** The inactive draft was [closed during housekeeping](https://github.com/fedimint/fedimint/pull/9697#issuecomment-7742756030) with an invitation to reopen when ready.

**Current status:** Closed unmerged; the closure did not establish a decision to abandon the work.

### Bitcoin RPC URL path

Issue [#9714](https://github.com/fedimint/fedimint/issues/9714)

**What was done this week:** [A contributor offered to take the issue](https://github.com/fedimint/fedimint/issues/9714#issuecomment-7883174000).

**Current status:** Open; no fix or assignment was confirmed.

### Update Nix flake inputs

PR [#9738](https://github.com/fedimint/fedimint/pull/9738)

**Author:** `@github-actions[bot]`

**What was done this week:** Automation proposed the weekly nixpkgs input update.

**Current status:** Open.
