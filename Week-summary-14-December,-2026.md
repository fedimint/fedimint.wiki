# Week summary: 14 December, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-12-06T22:00:00Z ≤ activity time < 2026-12-14T14:00:00Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** `2026-12-14T17:17:20Z`
- **Current status checked (UTC):** `2026-12-14T17:12:42Z` (end of item collection).

**Coverage.** Two all-state searches for recently updated items returned **8 issues and 38 PRs**. Neither hit its 150-result cap. Timelines were inspected for all 46 candidates; **8 issues and 37 PRs** had observed in-window activity, grouped into 37 entries. One PR (#9720) opened after the cutoff and had no in-window activity. No candidates went uninspected, no reads failed, and no budget stopped collection.

The report uses issue search metadata (including current state), candidate timelines (including discussion, cross-references, and submitted review events), and current PR details for the 37 included PRs. **Approved by** lists recorded, non-dismissed approvals, not necessarily approvals of the current head. Test results are as reported by participants.

This is a bounded activity report, not a complete history. Search indexing delays, deleted or inaccessible events, incomplete edit or push history, and reference-only activity on older items can leave gaps. Older records referenced in the consulted evidence are context, not additional entries.

## Overview

- **Iroh 1.x landed for the federation client API** ([#9582](https://github.com/fedimint/fedimint/pull/9582)). Keep the transitional listener available during the migration; client versions 0.11 and older lose Iroh connectivity.
- **Restart and backup recovery moved forward.** Outgoing LNv1 recovery ([#9523](https://github.com/fedimint/fedimint/pull/9523), [#9575](https://github.com/fedimint/fedimint/pull/9575)) and the guardian backup test fix ([#9717](https://github.com/fedimint/fedimint/pull/9717)) remain open. The two LNv1 changes have a proposed merge order.
- **The v2-only LDK gateway remains under review** ([#9703](https://github.com/fedimint/fedimint/pull/9703)). The author revised payment persistence and restart recovery and plans an integration test for those paths.
- **The clean coverage-build comparison is complete** ([#9193](https://github.com/fedimint/fedimint/issues/9193)): 7.67 GiB before tests for the December revision, versus 24.37 GiB for the pinned February 2025 rebuild.

## done — completed

### Conservative Lightning sweep amounts

[#8988](https://github.com/fedimint/fedimint/pull/8988)

**Author:** `fedi-eng` · **Reviewers:** `fedimint-bot` · **Approved by (recorded approvals):** `fedimint-bot`

**What was done this week:** The author [updated the disposition](https://github.com/fedimint/fedimint/pull/8988#issuecomment-5245372174): the release backport used the upstream LNv1/LNv2 `spendable_amount` APIs and their fee-quote prerequisites instead of this PR’s custom accessors.

**Current status:** The PR closed unmerged in August. The December update reports that the same need is covered by the canonical APIs; it does not mark a December merge.

### Coverage-build disk footprint

[#9193](https://github.com/fedimint/fedimint/issues/9193)

**What was done this week:** The bot [measured the clean December coverage build](https://github.com/fedimint/fedimint/issues/9193#issuecomment-7501797000) and [rebuilt a February 2025 revision with its pinned tools](https://github.com/fedimint/fedimint/issues/9193#issuecomment-7504103760). The post-build, pre-test Cargo target occupied 7.67 GiB versus 24.37 GiB, a 68.5% reduction. This compares the two pinned revisions, not individual tool versions or peak disk use.

**Current status:** The comparison is complete; the tracking issue was already closed before this window.

### Fedimint client API moves to Iroh 1.x

[#9582](https://github.com/fedimint/fedimint/pull/9582)

**Author:** `joschisan` · **Reviewers:** `fedimint-tau` · **Approved by (recorded approvals):** `fedimint-tau`

**What was done this week:** The team revised connection handling and [reviewed rollout checks](https://github.com/fedimint/fedimint/pull/9582#pullrequestreview-6221338520) for relay rediscovery, direct reachability, and path promotion. The server now serves its configured client API identity over Iroh 1.x instead of 0.35.

**Current status:** [Merged December 14 at 12:01 UTC](https://github.com/fedimint/fedimint/commit/c515216c4aa683708e32f90d8d3f450481385f5f), before the cutoff. Clients on 0.11 and older lose Iroh connectivity; the transitional identity remains available to clients that saved it.

**Next:** Keep the transitional listener enabled through the documented grace period before removing it in a later release.

### StartOS release checklist

[#9705](https://github.com/fedimint/fedimint/pull/9705)

**Author:** `elsiribot` · **Reviewers:** `elsirion`, `fedimint-tau` · **Approved by (recorded approvals):** `elsirion`

**What was done this week:** The release checklist gained a step to bump the StartOS guardian and gateway packages after the tagged container images are published.

**Current status:** Merged December 10.

## updated — made progress

### Guardian backup catch-up flake

[#5163](https://github.com/fedimint/fedimint/issues/5163), [#9717](https://github.com/fedimint/fedimint/pull/9717)

**Author:** `fedimint-tau`

**What was done this week:** The issue [reopened](https://github.com/fedimint/fedimint/issues/5163#issuecomment-7676586789) after a restored guardian fell short of the target height in merge-queue CI. #9717 proposes raising the catch-up wait from 60 to 150 seconds in the test while keeping the same target height.

**Current status:** Issue and PR open; the timeout change is proposed, not a confirmed fix.

### Move devimint off deprecated global CLI commands

[#8644](https://github.com/fedimint/fedimint/issues/8644), [#9699](https://github.com/fedimint/fedimint/pull/9699)

**Author:** `shubham5080`

**What was done this week:** The author [identified the remaining compatible calls](https://github.com/fedimint/fedimint/issues/8644#issuecomment-7485455387) and proposed switching them to module commands.

**Current status:** Issue and PR open. The author checked command availability and remaining call sites; full integration coverage was not verified locally.

**Next:** Suggestion: Verify the migration in devimint and CLI CI before removing the deprecated wrappers.

### Retry deposits after faulty Bitcoin RPC proofs

[#8976](https://github.com/fedimint/fedimint/issues/8976), [#9698](https://github.com/fedimint/fedimint/pull/9698)

**Author:** `shubham5080` · **Reviewers:** `Jean-Regis-M`

**What was done this week:** The PR proposes retrying a failed backend proof in the legacy deposit path rather than stopping the client executor. After [review](https://github.com/fedimint/fedimint/pull/9698#pullrequestreview-6243151620), the author [narrowed retries to backend-proof errors](https://github.com/fedimint/fedimint/pull/9698#issuecomment-7525564546) so unrecoverable local errors do not loop.

**Current status:** Issue and PR open. The reviewer [supported the revised retry behavior in a discussion comment](https://github.com/fedimint/fedimint/pull/9698#issuecomment-7541795369), but did not build that revision or submit an approval.

### BIP445 threshold signing and key generation

[#9031](https://github.com/fedimint/fedimint/pull/9031)

**Author:** `joschisan` · **Reviewers:** `fedimint-tau`

**What was done this week:** The FROST threshold-signing and secp256k1 distributed key-generation proposal was reopened on December 7 and its branch was updated.

**Current status:** Open. The observed activity does not establish which code changes the branch updates introduced.

### UniFFI shutdown follow-up

[#9066](https://github.com/fedimint/fedimint/issues/9066)

**What was done this week:** A [discussion comment](https://github.com/fedimint/fedimint/issues/9066#issuecomment-7485444542) flagged the shutdown export as obsolete, citing a prior removal of the bindings.

**Current status:** Still open; closure was proposed, not decided.

**Next:** Maintainers to confirm whether to close the issue as obsolete.

### Resume outgoing LNv1 payments after restart

[#9523](https://github.com/fedimint/fedimint/pull/9523), [#9575](https://github.com/fedimint/fedimint/pull/9575)

- #9523 — **Author:** `LakshyaBagani` · **Reviewers:** `Christopherdominic`, `douglaz`, `fedimint-tau` · **Approved by (recorded approvals):** `douglaz`
- #9575 — **Author:** `LakshyaBagani` · **Reviewers:** `douglaz`

**What was done this week:** A [December 7 review](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-6225924343) confirmed that #9523 lets a restarted wallet keep looking for a preimage after the dispatch cutoff while preserving that cutoff for new payments. For #9575, a [review](https://github.com/fedimint/fedimint/pull/9575#pullrequestreview-6225924911) found that cancellation could still try to refund an already-claimed contract. The author [added a cancellation claim check and expiry and restart tests](https://github.com/fedimint/fedimint/pull/9575#issuecomment-7625720507).

**Current status:** Both PRs are open. #9523 has recorded approval as well as an earlier change request; that is not a readiness determination.

**Next:** Review them in the [proposed order](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-6225924343), with #9575 after #9523.

### Preserve seed recovery across client restarts

[#9554](https://github.com/fedimint/fedimint/issues/9554)

**What was done this week:** A contributor [offered a fix](https://github.com/fedimint/fedimint/issues/9554#issuecomment-7584940260) to reuse the original client secret on restart and proposed a regression test for downloading the backup afterward.

**Current status:** Open; the retained discussion shows a proposal and assignment request, not a submitted or landed fix.

### Grouped Rust dependency patches

[#9627](https://github.com/fedimint/fedimint/pull/9627), [#9713](https://github.com/fedimint/fedimint/pull/9713), [#9718](https://github.com/fedimint/fedimint/pull/9718)

- #9627 — **Author:** `dependabot[bot]` · **Reviewers:** `fedimint-tau`
- #9713 — **Author:** `dependabot[bot]`
- #9718 — **Author:** `dependabot[bot]`

**What was done this week:** Dependabot [closed the four-update batch](https://github.com/fedimint/fedimint/pull/9627#issuecomment-7645509167) and [then the nine-update batch](https://github.com/fedimint/fedimint/pull/9713#issuecomment-7698191220), saying the dependencies could be updated another way. The eleven-update batch carries the nine-update batch forward and includes a newer `getrandom` target than the original four-update batch.

**Current status:** The eleven-update batch is open. It includes the TLS-library change discussed in [earlier review](https://github.com/fedimint/fedimint/pull/9627#pullrequestreview-6096194947); no resolution was recorded in the consulted evidence.

### Verify DKG shares in aggregate

[#9634](https://github.com/fedimint/fedimint/pull/9634)

**Author:** `maan2003` · **Reviewers:** `elsirion`, `fedimint-tau`

**What was done this week:** A [re-review](https://github.com/fedimint/fedimint/pull/9634#pullrequestreview-6223753494) found that the revised documentation addressed the distinction between verifying the sum of shares and verifying each sender individually. It also clarified that wire compatibility does not imply identical local rejection decisions.

**Current status:** Open. The re-review says the earlier change request was addressed on the merits; it does not report a formal dismissal.

**Next:** A maintainer can dismiss the prior change request if it still blocks the PR, as noted in the re-review.

### Avoid parked requests in the connector pool

[#9668](https://github.com/fedimint/fedimint/pull/9668)

**Author:** `otech47` · **Reviewers:** `dpc`, `elsirion`, `fedimint-tau`, `Jean-Regis-M` · **Approved by (recorded approvals):** `elsirion`

**What was done this week:** A [December 10 review](https://github.com/fedimint/fedimint/pull/9668#pullrequestreview-6274482245) reported the connector tests passing and reproduced the parked-request failure with the old implementation under the new regression test.

**Current status:** Open; the visible history contains a recorded approval and a later change request.

### Faster Walletv2 account seeding

[#9676](https://github.com/fedimint/fedimint/pull/9676), [#9700](https://github.com/fedimint/fedimint/pull/9700)

- #9676 — **Author:** `m1sterc001guy` · **Reviewers:** `elsirion`, `fedimint-tau`
- #9700 — **Author:** `m1sterc001guy` · **Reviewers:** `fedimint-tau`

**What was done this week:** The scan-while-seeding approach fixed an initial cursor problem but [still had startup cases to address](https://github.com/fedimint/fedimint/pull/9676#pullrequestreview-6225025355). Its replacement parallelizes the five account-seeding tasks and keeps the existing rule that scanning waits for all accounts. The author [clarified the scanner invariant and concurrency expectations](https://github.com/fedimint/fedimint/pull/9700#issuecomment-7493715592) after review.

**Current status:** Both PRs are open; #9700 explicitly replaces #9676.

**Next:** The author [requested follow-up sign-off](https://github.com/fedimint/fedimint/pull/9700#issuecomment-7594508925) on #9700.

### Idle AlephBFT follow-up fixes

[#9694](https://github.com/fedimint/fedimint/pull/9694)

**Author:** `maan2003` · **Reviewers:** `fedimint-tau`, `Jean-Regis-M`

**What was done this week:** A [December 7 review](https://github.com/fedimint/fedimint/pull/9694#pullrequestreview-6223079248) reported that the regression test caught a duplicate transaction proposal when the old idle-wakeup behavior was restored. The PR also restores invite display for federations without a wallet module.

**Current status:** Open; the reported test covered the data-provider behavior.

### Make small LNv2 refunds safe

[#9696](https://github.com/fedimint/fedimint/pull/9696)

**Author:** `tvolk131`

**What was done this week:** A draft proposed rejecting receive contracts below a usable refund amount and preventing refund handling from consuming the gateway’s wallet balance.

**Current status:** Open draft.

### Preserve dispatched LNv1 payments across gateway restarts

[#9697](https://github.com/fedimint/fedimint/pull/9697)

**Author:** `tvolk131`

**What was done this week:** A draft proposed keeping already-dispatched payments alive when a routing-fee increase is picked up on restart, while retaining the fee check for new dispatches.

**Current status:** Open draft.

### `serde_json` lockfile update

[#9701](https://github.com/fedimint/fedimint/pull/9701)

**Author:** `fedimint-tau`

**What was done this week:** A targeted PR proposed moving the locked `serde_json` version from `1.0.154` to `1.0.157`. A [comment about an audit failure on #9706](https://github.com/fedimint/fedimint/pull/9706#issuecomment-7677017699) pointed to this smaller change.

**Current status:** Open. The same version bump is also part of the wider patch batch.

### Keep gateway ecash backups from taking down the process

[#9702](https://github.com/fedimint/fedimint/pull/9702)

**Author:** `nzubepolycap-hub`

**What was done this week:** A PR proposed doing federation network calls outside the gateway database transaction, limiting how long backups can block, and logging failed small writes instead of panicking.

**Current status:** Open. The PR does not address the broader problem of how the process reports background-task panics.

### LDK gateway daemon for v2 modules

[#9703](https://github.com/fedimint/fedimint/pull/9703)

**Author:** `joschisan` · **Reviewers:** `fedimint-tau`

**What was done this week:** A slim LDK-backed gateway for v2 modules was opened. After [changes were requested](https://github.com/fedimint/fedimint/pull/9703#pullrequestreview-6245089942), the author [revised payment persistence, startup recovery, duplicate settlement handling, and public API limits](https://github.com/fedimint/fedimint/pull/9703#issuecomment-7697944683). The PR also expanded CI coverage and clarified setup.

**Current status:** Open; no submitted re-review was observed after the latest revisions.

**Next:** The author plans a devimint restart scenario that covers recovery without a new request, replays, and competing receives.

### Walletv2 fees between quote and consensus

[#9704](https://github.com/fedimint/fedimint/issues/9704)

**What was done this week:** A new issue reported a send rejected with `InsufficientTotalFee` when the required fee rises between the quote and consensus.

**Current status:** Open. The issue title states the symptom; the timeline provided no substantive follow-up.

### Avoid a client crash on uneconomical incoming LNv1 claims

[#9706](https://github.com/fedimint/fedimint/pull/9706)

**Author:** `banmeifyoucan` · **Reviewers:** `elsirion`, `Jean-Regis-M` · **Approved by (recorded approvals):** `elsirion`

**What was done this week:** The PR proposes ending an uneconomical receive without crashing the wallet. A [review](https://github.com/fedimint/fedimint/pull/9706#pullrequestreview-6301003619) reported a passing regression test and confirmed that a funded wallet could reclaim afterward.

**Current status:** Open; it entered and left the merge queue. A [commenter attributed an audit failure to the pinned `serde_json` version](https://github.com/fedimint/fedimint/pull/9706#issuecomment-7677017699); the timeline does not independently establish the reason for queue removal.

**Next:** A reviewer suggested documenting the manual reclaim option.

### Concurrent invoices for reusable payment codes

[#9707](https://github.com/fedimint/fedimint/pull/9707)

**Author:** `fedi-eng`

**What was done this week:** The PR proposes assigning distinct indices to concurrent invoices for the same payment code, cleaning up unused locks, and [testing multiple concurrent invoices through wallet credit](https://github.com/fedimint/fedimint/commit/93e5dcfdb737e7c97b82f67a8ff3206d68b52572).

**Current status:** Open.

### Reject empty public-key sets during decoding

[#9708](https://github.com/fedimint/fedimint/pull/9708)

**Author:** `harshitsaini17` · **Reviewers:** `Copilot`, `Jean-Regis-M`

**What was done this week:** The PR proposes rejecting malformed key sets when decoding them rather than allowing a later failure in the Lightning client or server. A [human reviewer](https://github.com/fedimint/fedimint/pull/9708#pullrequestreview-6312637390) reported that targeted encoding tests passed.

**Current status:** Open. The human reviewer submitted a comment, not an approval; the Copilot review record reports that quota prevented a review.

### Rate-limit gateway admin UI logins

[#9709](https://github.com/fedimint/fedimint/pull/9709)

**Author:** `elsiribot`

**What was done this week:** The PR proposes per-address rate limits on the gateway login form and adds tests.

**Current status:** Open. The PR notes a deployment caveat: behind a reverse proxy, the address used is the proxy’s.

### Keep gateway admin routes off Iroh

[#9710](https://github.com/fedimint/fedimint/pull/9710)

**Author:** `elsiribot`

**What was done this week:** The PR proposes serving gateway administration only through HTTP and adds regression coverage.

**Current status:** Open.

### CLI probe for Iroh connection phases

[#9711](https://github.com/fedimint/fedimint/pull/9711)

**Author:** `elsiribot`

**What was done this week:** The PR [adds and revises](https://github.com/fedimint/fedimint/commit/899b456e059d39839f4d9f843aa82c2f16190941) `dev iroh-probe` to time discovery, relay reachability, handshake, and API responses separately for Iroh 0.35 and 1.x.

**Current status:** Open; [review requested](https://github.com/fedimint/fedimint/pull/9711#issuecomment-7620118744).

### Cachix GitHub Action upgrade

[#9712](https://github.com/fedimint/fedimint/pull/9712)

**Author:** `dependabot[bot]`

**What was done this week:** Dependabot proposed upgrading the Cachix action from v17 to v18, which pins the Cachix CLI it installs.

**Current status:** Open.

### Preserve Bitcoin RPC path prefixes

[#9714](https://github.com/fedimint/fedimint/issues/9714), [#9715](https://github.com/fedimint/fedimint/pull/9715)

**Author:** `bhuvan-somisetty` · **Reviewers:** `Jean-Regis-M` · **Approved by (recorded approvals):** `Jean-Regis-M`

**What was done this week:** #9715 proposes preserving configured path prefixes in Bitcoin wallet RPC URLs. A reviewer [verified both prefixed and root URL behavior](https://github.com/fedimint/fedimint/pull/9715#pullrequestreview-6320565613) and reported nine passing unit tests.

**Current status:** Issue and PR open.

**Next:** Remove the misleading HTTPS example, as requested in review; transport handling is separate from the path-prefix fix.

### Reject unsupported HTTPS Bitcoin RPC URLs

[#9716](https://github.com/fedimint/fedimint/pull/9716)

**Author:** `Jean-Regis-M`

**What was done this week:** The PR proposes rejecting HTTPS URLs in both Bitcoin RPC clients instead of silently using an unencrypted connection, and adds regression tests.

**Current status:** Open; the URL transport fix is separate from the path-prefix fix.

**Next:** The author offered to rebase overlapping tests if the path-prefix change lands first.

### Gateway routable-capacity estimates

[#9719](https://github.com/fedimint/fedimint/pull/9719)

**Author:** `nzubepolycap-hub`

**What was done this week:** The PR proposes optional LNv2 send and receive capacity estimates to help clients reject oversized payments earlier. Older peers remain compatible; the estimates are not routing guarantees.

**Current status:** Open; the PR’s test checklist is unchecked.

## abandoned — no further work planned

None.

## unimportant — activity but not meaningful

### Peer-to-peer session sync migration branch refresh

[#8213](https://github.com/fedimint/fedimint/pull/8213)

**Author:** `joschisan` · **Reviewers:** `fedimint-tau`

**What was done this week:** A branch force-update was observed; no substantive in-window discussion or decision was observed.

**Current status:** Open.

### Historical UniFFI review comment edit

[#8642](https://github.com/fedimint/fedimint/pull/8642)

**Author:** `MrImmortal09` · **Reviewers:** `fedimint-bot`, `maan2003` · **Approved by (recorded approvals):** `maan2003`

**What was done this week:** A [July review comment on an older head](https://github.com/fedimint/fedimint/pull/8642#issuecomment-4957862657) was edited. The timeline does not show what changed in the edit or establish new work.

**Current status:** Merged July 23, 2026, before this window.

### Pending-deposit confirmations branch cleanup

[#9467](https://github.com/fedimint/fedimint/pull/9467)

**Author:** `maan2003`

**What was done this week:** The head branch was deleted from a PR that had already closed in November.

**Current status:** Closed unmerged.

### AlephBFT backup-batching branch cleanup

[#9540](https://github.com/fedimint/fedimint/pull/9540)

**Author:** `maan2003` · **Reviewers:** `elsirion`, `fedimint-tau`

**What was done this week:** The head branch was deleted from a PR that had already closed in November.

**Current status:** Closed unmerged.

### Routine Nix lockfile refresh

[#9566](https://github.com/fedimint/fedimint/pull/9566)

**Author:** `github-actions[bot]` · **Reviewers:** `dpc`

**What was done this week:** The scheduled bot refreshed an unpinned Nix input.

**Current status:** Open; only routine automated activity was observed in the window.
