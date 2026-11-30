# Week summary: 30 November, 2026

**Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)

**Activity window (UTC):** `2026-11-22T22:00:28Z` ≤ activity time < `2026-11-30T14:00:28Z`

**Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional

**Generated (UTC):** `2026-11-30T14:15:07Z`

**Current status checked (UTC):** `2026-11-30T14:10:24Z` (last of the item reads)

## Coverage

Two all-state searches for recently updated items returned **150 issues** (the search cap) and **120 PRs** (below the cap). All 270 candidates were inspected; 148 issues and 120 PRs had observable activity. Neither a recent search timestamp nor a current state by itself counted as an event. Two issues, [#4750](https://github.com/fedimint/fedimint/issues/4750) and [#7125](https://github.com/fedimint/fedimint/issues/7125), had no qualifying event in the sources consulted.

The timelines also surfaced three active issues and one active PR outside those search results. Including them, this page covers **151 issues and 121 PRs** in **232 entries**. The three additional issues were assessed from embedded issue snapshots and dated references, not their full histories. Other referenced items are context only. No search was split or extended; no discovered candidate was left uninspected, no read failed, and no quota or time limit stopped collection.

Sources were item details and paginated timelines, including discussion, submitted reviews, references, and merge or closure events. Commit dates are not push timestamps. The issue search was capped, search indexing can lag, and deleted or inaccessible events, edits, force-push history, inline review threads, and references on items not returned by the searches may be missing. Checks were not independently verified. **Approved by** lists recorded, non-dismissed approvals in the review history, not necessarily approval of the current head or readiness to merge.

## Overview

Fedimint [released v0.13.1](https://github.com/fedimint/fedimint/issues/9319#issuecomment-7199850268). Mint v2 now rejects notes for unissued denominations before reissue, and the guardian message decoder fix reached both the v0.12 and v0.13 release branches. The compatibility tests now exercise v0.13.1.

Two changes aim to reduce guardian disk writes: RocksDB now reuses write-ahead logs, which lowered idle writes in a benchmark, and Aleph batches backup writes. The original deployment still needs a [before-and-after measurement](https://github.com/fedimint/fedimint/issues/8660#issuecomment-7242727763). Other open work includes making mint key generation faster and recovering the outcome of Lightning payments after the client loses contact with a gateway.

## done — completed

### Isolate the pooled wallet reuse test from its monitor

[PR #8800](https://github.com/fedimint/fedimint/pull/8800), [PR #9601](https://github.com/fedimint/fedimint/pull/9601)

**PR #8800:** **Author:** @fedimint-bot

**PR #9601:** **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** The revised test stops background tasks before seeding its schedule, avoiding a race without weakening assertions or changing production behavior. The [queue failure](https://github.com/fedimint/fedimint/pull/9601#issuecomment-7172102033) was a separate Linux timeout.

**Current status:** Merged, replacing the older approach that tolerated the race.

### Close the v0.12 release tracker

[Issue #8810](https://github.com/fedimint/fedimint/issues/8810)

**What was done this week:** The [closure note](https://github.com/fedimint/fedimint/issues/8810#issuecomment-7242743891) confirmed v0.12.0 and v0.12.2 had shipped before this week and retired the release checklist.

**Current status:** Closed for a shipped release, not as verification of every smoke test or publication step.

### Patch the CI checkout action

[PR #8869](https://github.com/fedimint/fedimint/pull/8869)

**Author:** @dependabot[bot] · **Reviewers:** @dpc, @elsirion, @fedimint-tau · **Approved by:** @dpc

**What was done this week:** Updated actions/checkout from 7.0.0 to 7.0.1 after [upstream review](https://github.com/fedimint/fedimint/pull/8869#pullrequestreview-5942724181) confirmed ref and configuration handling fixes.

**Current status:** Merged.

### Backport the Aleph peer-index panic fix

[Issue #8918](https://github.com/fedimint/fedimint/issues/8918)

**What was done this week:** The [closure note](https://github.com/fedimint/fedimint/issues/8918#issuecomment-7242743092) confirmed the manual backport in [PR 8909](https://github.com/fedimint/fedimint/pull/8909) was already in v0.12.0.

**Current status:** Backport tracker closed as completed.

### Accept valid Testnet4 invoices in Lightning clients

[Issue #9100](https://github.com/fedimint/fedimint/issues/9100), [PR #9481](https://github.com/fedimint/fedimint/pull/9481)

**PR #9481:** **Author:** @Christopherdominic · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @dpc

**What was done this week:** [PR 9481](https://github.com/fedimint/fedimint/pull/9481) landed support for the shared testnet invoice prefix in both Lightning clients and corrected LNv1 receive invoices on Testnet4.

**Current status:** Client issue closed. Server-side chain identification is distinct and remains open in [PR 9454](https://github.com/fedimint/fedimint/pull/9454).

### Retry deposits that the Bitcoin backend cannot prove

[PR #9202](https://github.com/fedimint/fedimint/pull/9202)

**Author:** @Atishyy27 · **Reviewers:** @dpc, @fedimint-bot, @fedimint-tau · **Approved by:** @dpc

**What was done this week:** The wallet’s peg-in monitor now propagates an invalid deposit proof as a retryable error rather than panicking or recording an unclaimed deposit as claimed.

**Current status:** Merged into master. This fixes the peg-in monitor case, not every case tracked in #8976.

### Read daemon credentials and recovery keys from files

[PR #9272](https://github.com/fedimint/fedimint/pull/9272)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Merged file-based secret inputs for guardian and recurring daemons and recovery tools; updated examples keep recovery descriptors out of process arguments. A [separate validation change](https://github.com/fedimint/fedimint/pull/9272#issuecomment-7202420414) was requested after [review identified empty-file handling](https://github.com/fedimint/fedimint/pull/9272#issuecomment-7195864843).

**Current status:** Credential inputs landed; the follow-up was not in this merge.

### Keep gateway secrets out of process arguments

[PR #9273](https://github.com/fedimint/fedimint/pull/9273)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Gateway tools gained file and stdin options for secrets. After rebasing, an [environment-sensitive test was isolated](https://github.com/fedimint/fedimint/pull/9273#issuecomment-7171711590) so the backend harness’s credentials do not contaminate the file-only case.

**Current status:** Merged. Tor help text was handled in a [separate documentation PR](https://github.com/fedimint/fedimint/pull/9606).

### Pass load-test and database-tool inputs outside process arguments

[PR #9274](https://github.com/fedimint/fedimint/pull/9274)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** The tools now accept protected files or stdin for bearer ecash, invite secrets and raw database inputs while preserving direct arguments.

**Current status:** Merged.

### Use Fedimint relay defaults for Iroh 1.x

[PR #9289](https://github.com/fedimint/fedimint/pull/9289)

**Author:** @fedimint-tau · **Reviewers:** @dpc, @elsirion · **Approved by:** @dpc, @elsirion

**What was done this week:** Merged Fedimint relay defaults for 1.x clients and guardians. [Review](https://github.com/fedimint/fedimint/pull/9289#pullrequestreview-6039308154) confirmed the two requested fedimint.org hostnames were reserved for future relays, not live capacity.

**Current status:** Merged; the Iroh 0.35 relay set remains distinct.

### Ship v0.13.1 and update compatibility testing

[Issue #9319](https://github.com/fedimint/fedimint/issues/9319), [PR #9597](https://github.com/fedimint/fedimint/pull/9597), [PR #9607](https://github.com/fedimint/fedimint/pull/9607), [PR #9608](https://github.com/fedimint/fedimint/pull/9608)

**PR #9597:** **Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion, @fedimint-tau

**PR #9607:** **Author:** @elsiribot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**PR #9608:** **Author:** @elsiribot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** The [release announcement](https://github.com/fedimint/fedimint/issues/9319#issuecomment-7199850268) closed the v0.13 tracker after v0.13.1 shipped. [PR 9597](https://github.com/fedimint/fedimint/pull/9597) prepared the release candidate; [PR 9607](https://github.com/fedimint/fedimint/pull/9607) advanced the branch to v0.13.2-alpha and [PR 9608](https://github.com/fedimint/fedimint/pull/9608) switched compatibility tests to v0.13.1.

**Current status:** Release shipped and both follow-up PRs merged.

**Next:** The closure listed binary signing and crate publication separately; neither was confirmed there.

### Update getrandom

[PR #9333](https://github.com/fedimint/fedimint/pull/9333)

**Author:** @dependabot[bot] · **Reviewers:** @dpc, @fedimint-bot, @fedimint-tau, @m1sterc001guy · **Approved by:** @dpc, @fedimint-tau

**What was done this week:** Migrated workspace users to getrandom 0.4 while keeping the Iroh dependency on a compatible 0.3 version. [Review](https://github.com/fedimint/fedimint/pull/9333#pullrequestreview-6033305566) covered the lockfile and WASI dependencies.

**Current status:** Merged into master.

### fix(core): preserve auth and query in SafeUrl::join_path

[Issue #9339](https://github.com/fedimint/fedimint/issues/9339), [PR #9604](https://github.com/fedimint/fedimint/pull/9604)

**PR #9604:** **Author:** @shubham5080 · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Preserved auth and query in SafeUrl path joins; the author addressed a slash-normalization regression and [re-review](https://github.com/fedimint/fedimint/pull/9604#pullrequestreview-6096190696) passed before merge.

**Current status:** The fix merged and the issue closed.

### Avoid offline-peer waits in the availability test

[PR #9426](https://github.com/fedimint/fedimint/pull/9426)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Readiness polling now queries online guardians only, then exercises the real merged client API once; assertions for offline peers remain.

**Current status:** Test-harness change merged; the original timeout was not reproduced locally.

### Validate Mint v2 notes before reissue

[PR #9436](https://github.com/fedimint/fedimint/pull/9436), [PR #9598](https://github.com/fedimint/fedimint/pull/9598)

**PR #9436:** **Author:** @amartya1523 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion, @fedimint-tau

**PR #9598:** **Author:** @elsiribot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** The receive path rejects unissued denominations and invalid signatures before starting a reissue. [Re-review](https://github.com/fedimint/fedimint/pull/9436#pullrequestreview-6055447864) covered the added signature validation and regression tests.

**Current status:** Merged on master and backported to v0.13.

### Skip the direct HTLC test on older versions

[PR #9440](https://github.com/fedimint/fedimint/pull/9440)

**Author:** @SeekerErebus · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** A [patch comparison](https://github.com/fedimint/fedimint/pull/9440#issuecomment-7209494973) found that #9541 had already installed the same version guard; there is no remaining change to merge.

**Current status:** The guard is on master; the redundant PR remains open.

**Next:** Close the superseded PR.

### Detect unit tests in the calling crate

[PR #9451](https://github.com/fedimint/fedimint/pull/9451)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Changed the test-environment and polling-delay helpers to macros so each crate’s own unit tests select test behavior. Production polling intervals and runtime test signals are unchanged.

**Current status:** Merged into master. Downstream callers must use macro syntax.

### Extend the mint recovery search window on v0.13

[PR #9452](https://github.com/fedimint/fedimint/pull/9452)

**Author:** @fedimint-bot · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Backported the change that starts the recovery gap window at the newest used index.

**Current status:** Merged into `releases/v0.13`.

### Retire automated Codex PR review

[PR #9519](https://github.com/fedimint/fedimint/pull/9519), [PR #9590](https://github.com/fedimint/fedimint/pull/9590), [PR #9593](https://github.com/fedimint/fedimint/pull/9593), [PR #9595](https://github.com/fedimint/fedimint/pull/9595)

**PR #9519:** **Author:** @fedimint-tau

**PR #9590:** **Author:** @dpc

**PR #9593:** **Author:** @dpc

**PR #9595:** **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Maintainers [chose to remove automated PR reviews](https://github.com/fedimint/fedimint/pull/9590#issuecomment-7143118699) instead of changing the trigger or switching artifact and metadata reads to the job token. The three alternatives closed, and #9595 removed the reviewer workflow, prompt and generic agent launcher.

**Current status:** Merged; Codex CI Debug was not removed.

### Deduplicate stalled-session Aleph backups on v0.13

[PR #9535](https://github.com/fedimint/fedimint/pull/9535)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Landed a v0.13 backport that skips writing duplicate backup units on restart and loads only one copy of each existing unit, preserving order and database format.

**Current status:** Merged into `releases/v0.13`.

### Update Iroh relay security and robustness fixes

[PR #9550](https://github.com/fedimint/fedimint/pull/9550)

**Author:** @maan2003 · **Reviewers:** @dpc, @elsirion, @fedimint-tau · **Approved by:** @dpc, @elsirion

**What was done this week:** Moved the newer Iroh transport dependencies to 1.4.2, which includes upstream relay frame validation and connection-handling fixes.

**Current status:** Merged into master.

### Allow lower mint fees on v0.13

[PR #9555](https://github.com/fedimint/fedimint/pull/9555), [PR #9570](https://github.com/fedimint/fedimint/pull/9570)

**PR #9555:** **Author:** @m1sterc001guy · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @dpc

**PR #9570:** **Author:** @fedimint-tau · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** The main change had already merged before the window. A maintainer [requested the v0.13 backport](https://github.com/fedimint/fedimint/pull/9555#issuecomment-7106150184) and the author [opened it with boundary tests](https://github.com/fedimint/fedimint/pull/9555#issuecomment-7107230075).

**Current status:** The backport landed in #9570.

### Clear four transitive dependency audit findings

[PR #9558](https://github.com/fedimint/fedimint/pull/9558)

**Author:** @fedimint-tau · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Updated `libz-sys`, `event-listener`, `memmap2` and `rustix` within existing dependency requirements, removing one vulnerability report and three unsoundness warnings without audit exceptions.

**Current status:** Merged into master. This change alone did not clear the daily audit.

### Resolve the cookie dependency advisory

[PR #9572](https://github.com/fedimint/fedimint/pull/9572)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Updated the locked transitive `cookie` crate to 0.18.3 to address RUSTSEC-2026-0594.

**Current status:** Merged into master.

### Report confirmation progress for unclaimed deposits

[PR #9576](https://github.com/fedimint/fedimint/pull/9576)

**Author:** @otech47 · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Wallet clients now report deposit progress directly. Following [review](https://github.com/fedimint/fedimint/pull/9576#pullrequestreview-6027922938), the [revision](https://github.com/fedimint/fedimint/pull/9576#issuecomment-7113196251) deduplicates v1 outpoints and distinguishes incomplete mempool visibility from an empty result in wallet v2.

**Current status:** Merged; a [fee-filter policy question](https://github.com/fedimint/fedimint/pull/9576#issuecomment-7147315532) remains separate.

### Fix legacy Iroh transport backpressure on v0.13

[PR #9580](https://github.com/fedimint/fedimint/pull/9580)

**Author:** @elsiribot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Backported the published Fedimint transport fork so legacy Iroh does not immediately retry a blocked send. The API and wire format are unchanged.

**Current status:** Merged into `releases/v0.13`.

### Smaller v0.13 release builds

[PR #9581](https://github.com/fedimint/fedimint/pull/9581)

**Author:** @elsiribot · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Disabled line-table debug information in v0.13 release builds to reduce image and package sizes. Stack frames retain function names but lose per-frame source lines.

**Current status:** Merged into `releases/v0.13`.

### Disable Iroh-next port mapping on iOS

[PR #9585](https://github.com/fedimint/fedimint/pull/9585)

**Author:** @elsiribot · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Backported the iOS-only change that avoids probing the local router on app startup. [Review](https://github.com/fedimint/fedimint/pull/9585#pullrequestreview-6048986736) noted the direct-connectivity trade-off.

**Current status:** Merged into releases/v0.13; other platforms retain port mapping.

### Load an existing Bitcoin Core wallet at startup

[PR #9586](https://github.com/fedimint/fedimint/pull/9586)

**Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**What was done this week:** Backported startup handling that distinguishes an already-loaded wallet from one present only on disk. The [backport review](https://github.com/fedimint/fedimint/pull/9586#pullrequestreview-6055438977) checked it against the original wallet fix.

**Current status:** Merged into releases/v0.13.

### Retain cached federation metadata during outages

[PR #9587](https://github.com/fedimint/fedimint/pull/9587)

**Author:** @elsiribot · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Backported the fix that preserves previously fetched metadata when guardians cannot be reached. [Review](https://github.com/fedimint/fedimint/pull/9587#pullrequestreview-6050110325) distinguished a stored revision from a fresh client that can still use legacy metadata.

**Current status:** Merged into releases/v0.13.

### Run backport jobs only for labeled, merged PRs

[PR #9591](https://github.com/fedimint/fedimint/pull/9591)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** CI now admits a backport when a matching label is present at merge or added afterwards. [Review](https://github.com/fedimint/fedimint/pull/9591#pullrequestreview-6048936500) confirmed that separate PRs no longer cancel each other’s backport jobs.

**Current status:** Merged.

### chore: assign recurringd review to lightning

[PR #9594](https://github.com/fedimint/fedimint/pull/9594)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Assigned recurring-payment review ownership to the Lightning team.

**Current status:** Merged 2026-11-27.

### chore: assign lightning client code owners

[PR #9605](https://github.com/fedimint/fedimint/pull/9605)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Assigned Lightning client code ownership to the Lightning team.

**Current status:** Merged 2026-11-27.

### docs(gateway): clarify Tor request preference

[PR #9606](https://github.com/fedimint/fedimint/pull/9606)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Clarified the gateway Tor request preference.

**Current status:** Merged 2026-11-27.

### Bound legacy guardian message decoding

[PR #9610](https://github.com/fedimint/fedimint/pull/9610), [PR #9619](https://github.com/fedimint/fedimint/pull/9619), [PR #9620](https://github.com/fedimint/fedimint/pull/9620)

**PR #9610:** **Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**PR #9619:** **Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**PR #9620:** **Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** TLS and both Iroh transports now use the received frame length to bound legacy decoding. [Review](https://github.com/fedimint/fedimint/pull/9610#pullrequestreview-6080963505) discussed additional coverage for variable-length messages.

**Current status:** Merged on master and backported to v0.12 and v0.13.

### fix(mintv2): check amounts in CLI decode output

[PR #9618](https://github.com/fedimint/fedimint/pull/9618)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Added checked amount conversion and summation to Mint V2 CLI decode output; [review](https://github.com/fedimint/fedimint/pull/9618#pullrequestreview-6083350287) found the change limited to that command.

**Current status:** Merged 2026-11-27.

### ci: alert Discord when a backport fails

[PR #9622](https://github.com/fedimint/fedimint/pull/9622)

**Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Added Discord alerts for failed backports; a delivery-failure visibility issue raised in review was fixed and [re-reviewed](https://github.com/fedimint/fedimint/pull/9622#pullrequestreview-6084593024).

**Current status:** Merged 2026-11-27.

### fix(deps): update curve25519-dalek 5.x to 5.1.0

[PR #9631](https://github.com/fedimint/fedimint/pull/9631)

**Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by:** @dpc

**What was done this week:** Updated curve25519-dalek 5.x to 5.1.0.

**Current status:** Merged 2026-11-30.

## updated — made progress

### Guardian profiles in signed metadata

[Issue #3124](https://github.com/fedimint/fedimint/issues/3124), [PR #9574](https://github.com/fedimint/fedimint/pull/9574)

**PR #9574:** **Author:** @fedimint-tau

**What was done this week:** Proposed an optional profile map in existing signed guardian metadata so a guardian could update its public profile without a consensus or client-config change. Signatures identify the publisher, not the truth of the profile.

**Current status:** Open documentation proposal; no implementation was delivered.

### Maintain a gateway e-cash target range

[Issue #3980](https://github.com/fedimint/fedimint/issues/3980)

**What was done this week:** The [design discussion](https://github.com/fedimint/fedimint/issues/3980#issuecomment-7242732892) established that existing balance and transfer controls do not automatically maintain a target per federation.

**Current status:** Automatic rebalancing is still a proposal.

**Next:** Decide whether gatewayd or an external operator service should maintain the range.

### Replace vendored hex formatting

[Issue #6323](https://github.com/fedimint/fedimint/issues/6323), [PR #9475](https://github.com/fedimint/fedimint/pull/9475)

**PR #9475:** **Author:** @Christopherdominic · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** The tracker for replacing fedimint-core’s vendored format_hex with hex-conservative was closed under the [six-month inactivity policy](https://github.com/fedimint/fedimint/issues/6323#issuecomment-7113998293). The implementation was [revalidated for formatting precision](https://github.com/fedimint/fedimint/pull/9475#issuecomment-7209525151) and entered the merge queue, then dropped out after a gateway peg-in test timeout.

**Current status:** #6323 is closed as not planned, but the implementation [PR #9475 remains open after leaving the merge queue](https://github.com/fedimint/fedimint/pull/9475#issuecomment-7210376145).

**Next:** The author [asked for it to be requeued](https://github.com/fedimint/fedimint/pull/9475#issuecomment-7212821722).

### Adding modules after guardian setup

[Issue #6710](https://github.com/fedimint/fedimint/issues/6710), [Issue #8819](https://github.com/fedimint/fedimint/issues/8819)

**What was done this week:** The tracker for supporting modules added after the first guardian setup was closed under the [six-month inactivity policy](https://github.com/fedimint/fedimint/issues/6710#issuecomment-7114031690). The [follow-up discussion](https://github.com/fedimint/fedimint/issues/8819#issuecomment-7242738512) confirmed the setup limitation and narrowed the design question to activation with or without a coordinated restart.

**Current status:** #6710 is closed as not planned. [Discussion in #8819](https://github.com/fedimint/fedimint/issues/8819#issuecomment-7242738512) confirms module DKG still runs during setup, before consensus; the follow-up design remains open.

**Next:** Decide whether adding a module after a coordinated restart is a useful first milestone or whether activation must be restart-free.

### Record Lightning routing failures for gateway operators

[Issue #8592](https://github.com/fedimint/fedimint/issues/8592), [PR #8813](https://github.com/fedimint/fedimint/pull/8813), [PR #9291](https://github.com/fedimint/fedimint/pull/9291), [PR #9337](https://github.com/fedimint/fedimint/pull/9337)

**PR #8813:** **Author:** @fedimint-bot · **Reviewers:** @elsiribot

**PR #9291:** **Author:** @fedimint-tau

**PR #9337:** **Author:** @nzubepolycap-hub · **Reviewers:** @fedimint-bot

**What was done this week:** The issue and [PR 8813](https://github.com/fedimint/fedimint/pull/8813) closed during inactivity cleanup, but work continued in [PR 9291](https://github.com/fedimint/fedimint/pull/9291). Its [rebase update](https://github.com/fedimint/fedimint/pull/9291#issuecomment-7109728361) identified a privacy decision about sending route details back to callers. A parallel implementation (#9337) incorporated master.

**Current status:** The replacement draft remains open. The reported rebase was local, not pushed.

**Next:** Decide whether to redact route details from debug HTTP responses while retaining them in the operator payment log.

### Retire hidden global CLI commands

[Issue #8645](https://github.com/fedimint/fedimint/issues/8645)

**What was done this week:** The [compatibility check](https://github.com/fedimint/fedimint/issues/8645#issuecomment-7242731364) found remaining callers of four global commands; their replacements were unavailable on the v0.10.1 client used in compatibility tests.

**Current status:** The wrappers remain in place.

**Next:** Migrate the remaining callers and allow the deprecation period to finish before removal.

### Reduce idle guardian disk writes

[Issue #8660](https://github.com/fedimint/fedimint/issues/8660), [PR #9539](https://github.com/fedimint/fedimint/pull/9539), [PR #9540](https://github.com/fedimint/fedimint/pull/9540), [PR #9602](https://github.com/fedimint/fedimint/pull/9602)

**PR #9539:** **Author:** @maan2003 · **Reviewers:** @elsirion · **Approved by:** @elsirion

**PR #9540:** **Author:** @maan2003 · **Reviewers:** @elsirion, @fedimint-tau

**PR #9602:** **Author:** @joschisan · **Reviewers:** @dpc, @fedimint-tau, @maan2003 · **Approved by:** @dpc

**What was done this week:** [PR 9539](https://github.com/fedimint/fedimint/pull/9539) reduced RocksDB writes in a benchmark; [PR 9602](https://github.com/fedimint/fedimint/pull/9602) landed round-level batching of Aleph backups in place of [PR 9540](https://github.com/fedimint/fedimint/pull/9540). The [measurement request](https://github.com/fedimint/fedimint/issues/8660#issuecomment-7242727763) asks whether both changes help the original deployment. The RocksDB benchmark measured idle writes falling from 4.93 to 1.27 MB/s on ext4.

**Current status:** Both optimizations landed; the reported disk load has not been remeasured.

**Next:** Compare idle writes on the original storage setup with both fixes present.

### Separate sending and receiving Lightning nodes

[Issue #8688](https://github.com/fedimint/fedimint/issues/8688)

**What was done this week:** The [design discussion](https://github.com/fedimint/fedimint/issues/8688#issuecomment-7242731862) distinguished clients choosing directional gateways from one gateway using two Lightning backends.

**Current status:** A gateway still uses one backend.

**Next:** Clarify which deployment model operators need.

### Recognize prior federation use without a full backup

[Issue #8759](https://github.com/fedimint/fedimint/issues/8759)

**What was done this week:** The [tracker update](https://github.com/fedimint/fedimint/issues/8759#issuecomment-7242732345) identified a gap: slice recovery does not cheaply answer whether a seed has used a federation.

**Current status:** A lightweight registration record has not been defined.

**Next:** Define the minimum record and account for the privacy implications.

### Reduce idle consensus work without stalling progress

[Issue #8787](https://github.com/fedimint/fedimint/issues/8787), [PR #9043](https://github.com/fedimint/fedimint/pull/9043)

**PR #9043:** **Author:** @joschisan · **Reviewers:** @fedimint-bot, @fedimint-tau

**What was done this week:** Discussion examined how parking affects single-guardian submissions and scheduled shutdown. A [fork experiment](https://github.com/fedimint/fedimint/pull/9043#issuecomment-7179007763) compared parking with slowing idle rounds and favored the latter to keep rounds advancing.

**Current status:** The upstream parking proposal and idle-consensus tracker remain open; the slower-round prototypes are not merged.

### Measure initial LDK Node sync

[Issue #8791](https://github.com/fedimint/fedimint/issues/8791)

**What was done this week:** The [diagnostic update](https://github.com/fedimint/fedimint/issues/8791#issuecomment-7242737537) separated the earlier fresh-wallet change from the unused Bitcoin Core REST sync path.

**Current status:** It is not known whether slow initial sync persists on LDK Node 0.7.1.

**Next:** Measure a fresh gateway and report its backend and time spent in each startup phase.

### Configurable LDK gateway routing timeout

[Issue #8811](https://github.com/fedimint/fedimint/issues/8811)

**What was done this week:** The [dependency check](https://github.com/fedimint/fedimint/issues/8811#issuecomment-7242738007) found that upstream now supports a custom retry strategy, but Fedimint still uses an older LDK Node version.

**Current status:** Only the LND backend exposes the setting.

**Next:** After updating LDK Node, wire up the timeout and document the default for each backend.

### Iroh timeout in Lightning payment tests

[Issue #8812](https://github.com/fedimint/fedimint/issues/8812)

**What was done this week:** The [triage](https://github.com/fedimint/fedimint/issues/8812#issuecomment-7242745142) distinguished the Iroh connection timeout from the peg-in timeout seen with Iroh disabled in [issue 9623](https://github.com/fedimint/fedimint/issues/9623).

**Current status:** The Iroh variant remains in CI; its timeout has not been shown to be fixed.

**Next:** Link a current failing Iroh-enabled run if the timeout recurs.

### Check state-machine outcomes across execution orders

[Issue #8847](https://github.com/fedimint/fedimint/issues/8847)

**What was done this week:** The [scope discussion](https://github.com/fedimint/fedimint/issues/8847#issuecomment-7242728260) distinguished ordinary decoding fuzz tests from comparing outcomes across different execution orders.

**Current status:** The proof of concept did not merge.

**Next:** Choose a concrete transition invariant for a smaller follow-up.

### Identify the issuing mint instance on e-cash

[Issue #8870](https://github.com/fedimint/fedimint/issues/8870), [PR #9305](https://github.com/fedimint/fedimint/pull/9305)

**PR #9305:** **Author:** @nzubepolycap-hub

**What was done this week:** [PR 9305](https://github.com/fedimint/fedimint/pull/9305) closed unmerged after a maintainer [asked for an actual use case](https://github.com/fedimint/fedimint/pull/9305#issuecomment-7108906754) beyond routing by asset unit. The [issue discussion](https://github.com/fedimint/fedimint/issues/8870#issuecomment-7242725508) narrowed the question to distinct mint instances issuing the same unit.

**Current status:** The PR was declined, but the routing question remains open.

**Next:** Identify a deployment where routing by unit is insufficient.

### Migrate persisted timestamps without rewriting old data

[Issue #8927](https://github.com/fedimint/fedimint/issues/8927), [PR #9636](https://github.com/fedimint/fedimint/pull/9636)

**PR #9636:** **Author:** @fedimint-tau · **Reviewers:** @dpc

**What was done this week:** The team identified the records still using legacy timestamp codecs. [PR 9636](https://github.com/fedimint/fedimint/pull/9636) replaces those fields with validated integers; the author [reported compatibility tests](https://github.com/fedimint/fedimint/issues/8927#issuecomment-7268620481) covering existing data. After [review](https://github.com/fedimint/fedimint/pull/9636#pullrequestreview-6108876528), the author [reported fixes and a regression test](https://github.com/fedimint/fedimint/pull/9636#issuecomment-7273407212).

**Current status:** The migration is proposed, not merged.

### Retry failed module recovery without restarting

[Issue #8968](https://github.com/fedimint/fedimint/issues/8968)

**What was done this week:** A contributor [offered to implement](https://github.com/fedimint/fedimint/issues/8968#issuecomment-7277447688) a bounded retry loop so a transient failure need not strand recovery until the client reopens.

**Current status:** The retry policy is undecided.

**Next:** Decide whether recovery should retry in-process before implementation starts.

### Confirm outgoing contracts before starting LNv1 gateway payments

[PR #9013](https://github.com/fedimint/fedimint/pull/9013), [PR #9573](https://github.com/fedimint/fedimint/pull/9573)

**PR #9013:** **Author:** @vsoons

**PR #9573:** **Author:** @fedimint-tau

**What was done this week:** The original draft was [rebased onto master as #9573](https://github.com/fedimint/fedimint/pull/9013#issuecomment-7109652293) with its authorship preserved; focused gateway and project checks passed on the replacement commit.

**Current status:** Original closed; replacement #9573 is open for review.

### Review ownership for recurring invoice work

[PR #9095](https://github.com/fedimint/fedimint/pull/9095)

**Author:** @otech47 · **Reviewers:** @elsirion

**What was done this week:** A maintainer requested Lightning-team ownership for recurringd paths; a [separate CODEOWNERS PR was opened](https://github.com/fedimint/fedimint/pull/9095#issuecomment-7147263756). The invoice-finality patch itself was not changed by that follow-up.

**Current status:** The proposal to wait for offer finality before serving a resumed invoice remains open.

### fix(server-core): recognise testnet4 by its chain id

[PR #9454](https://github.com/fedimint/fedimint/pull/9454)

**Author:** @amartya1523 · **Reviewers:** @Christopherdominic, @fedimint-tau · **Approved by:** @Christopherdominic, @fedimint-tau

**What was done this week:** Rechecked the Testnet4 server classifier fix; [comment](https://github.com/fedimint/fedimint/pull/9454#issuecomment-7209533272) says it remained open with auto-merge enabled.

**Current status:** Open.

### fix(connectors): show plain-text gateway error bodies

[PR #9482](https://github.com/fedimint/fedimint/pull/9482)

**Author:** @Atishyy27 · **Reviewers:** @fedimint-tau

**What was done this week:** A maintainer requested Lightning team input on the plain-text gateway error fallback ([discussion](https://github.com/fedimint/fedimint/pull/9482#issuecomment-7273544321)).

**Current status:** Open.

### fix(client): heal a cached api version set that lacks supported modules

[PR #9483](https://github.com/fedimint/fedimint/pull/9483)

**Author:** @Atishyy27 · **Reviewers:** @fedimint-bot · **Approved by:** @fedimint-bot

**What was done this week:** Merged master into the branch; the author requested workflow approval and queueing ([comment](https://github.com/fedimint/fedimint/pull/9483#issuecomment-7273518184)).

**Current status:** Open.

### fix(ln-client): keep asking the gateway for the preimage after a restart

[PR #9523](https://github.com/fedimint/fedimint/pull/9523)

**Author:** @LakshyaBagani · **Reviewers:** @Christopherdominic, @douglaz, @fedimint-tau

**What was done this week:** A [review](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-6048598691) questioned starting new payments after the cutoff; the author pushed a recovery-only version and requested another review ([reply](https://github.com/fedimint/fedimint/pull/9523#issuecomment-7233849619)).

**Current status:** Open.

### Resolve the certificate-policy question before updating rustls-webpki

[PR #9563](https://github.com/fedimint/fedimint/pull/9563), [PR #9627](https://github.com/fedimint/fedimint/pull/9627)

**PR #9563:** **Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**PR #9627:** **Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**What was done this week:** The standalone patch update [closed as superseded](https://github.com/fedimint/fedimint/pull/9563#issuecomment-7234898558). The grouped replacement includes the same update; [review](https://github.com/fedimint/fedimint/pull/9627#pullrequestreview-6096194947) identified an unresolved certificate-verification policy question.

**Current status:** The grouped update remains open.

### Account for input fees when rebalancing Mint v2 change

[PR #9567](https://github.com/fedimint/fedimint/pull/9567)

**Author:** @Jean-Regis-M · **Reviewers:** @fedimint-tau

**What was done this week:** A [review of the fee arithmetic](https://github.com/fedimint/fedimint/pull/9567#pullrequestreview-6026765385) verified that spending an extra wallet note contributes its value minus its input fee. The reviewer traced the arithmetic rather than reproducing a client panic.

**Current status:** Open. The test checks that available funds cover outputs and fees.

### Wait for terminal LDK offer-payment results

[PR #9569](https://github.com/fedimint/fedimint/pull/9569)

**Author:** @LakshyaBagani · **Reviewers:** @fedimint-tau

**What was done this week:** A [restart review](https://github.com/fedimint/fedimint/pull/9569#pullrequestreview-6026792167) distinguished a lost RPC reply from a failed payment. The [revision](https://github.com/fedimint/fedimint/pull/9569#issuecomment-7109881771) keeps event-driven notification but also checks stored status once a second, documents restart behavior and adds waiter regression tests.

**Current status:** Open. Retrying an offer starts a new payment; the separate BOLT11 deadline question remains outside this PR.

### Recover an LNv1 payment result when the gateway was unreachable

[Issue #9571](https://github.com/fedimint/fedimint/issues/9571), [PR #9575](https://github.com/fedimint/fedimint/pull/9575)

**PR #9575:** **Author:** @LakshyaBagani

**What was done this week:** The issue reported a paid invoice being shown as failed when the client lost contact with its gateway. Opened a fix to check the outgoing contract balance after its timelock. When the gateway has claimed the contract, the client continues fetching the preimage rather than reporting a rejected refund; unclaimed contracts still refund. The author [requested review](https://github.com/fedimint/fedimint/pull/9575#issuecomment-7110729093).

**Current status:** Open. This is distinct from #9523, which resumes gateway polling after a client restart.

**Next:** Review how the client distinguishes a claimed contract from one it can refund.

### Update audited dependencies without hiding unresolved findings

[PR #9578](https://github.com/fedimint/fedimint/pull/9578)

**Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau

**What was done this week:** Proposed lockfile updates and advisory-specific exceptions. [Review](https://github.com/fedimint/fedimint/pull/9578#pullrequestreview-6049011519) identified an unsupported global exception and a newly dangling deployment-guide link.

**Current status:** Open with review concerns.

**Next:** Remove the unsupported exception or explicitly track and time-limit acceptance; repair the guide link.

### Replace direct chrono dependencies

[Issue #9579](https://github.com/fedimint/fedimint/issues/9579), [PR #9603](https://github.com/fedimint/fedimint/pull/9603)

**PR #9603:** **Author:** @elsiribot · **Reviewers:** @fedimint-tau

**What was done this week:** [issue 9579](https://github.com/fedimint/fedimint/issues/9579) tracks retiring the dependency rather than relying on an audit exception. [PR 9603](https://github.com/fedimint/fedimint/pull/9603) proposes migrating direct users to jiff.

**Current status:** The migration is open.

### Move the configured client API identity to Iroh 1.x

[PR #9582](https://github.com/fedimint/fedimint/pull/9582)

**Author:** @joschisan · **Reviewers:** @fedimint-tau

**What was done this week:** The revision restored custom relay selection and documented retaining the transitional listener for offline clients. [Re-review](https://github.com/fedimint/fedimint/pull/9582#pullrequestreview-6064057262) found gaps for direct-only discovery and mixed-version relay migrations.

**Current status:** Open; compatibility with v0.11 Iroh clients ends under the proposal.

**Next:** Test direct-only discovery and document a rolling upgrade that keeps the old relay reachable.

### Upgrade Iroh to 1.5 without breaking custom relays

[PR #9583](https://github.com/fedimint/fedimint/pull/9583)

**Author:** @joschisan · **Reviewers:** @fedimint-tau

**What was done this week:** The proposed upgrade added migration guidance for relay URL prefixes. [Re-review](https://github.com/fedimint/fedimint/pull/9583#pullrequestreview-6064071025) found remaining concerns with preserving query-based authentication and keeping relay URLs out of logs.

**Current status:** Open; relay compatibility and redaction concerns remain.

**Next:** Preserve query authentication, verify redacted logging, and test the actual relay route during migration.

### Tolerate unavailable guardians when listing gateways

[PR #9588](https://github.com/fedimint/fedimint/pull/9588), [PR #9599](https://github.com/fedimint/fedimint/pull/9599), [PR #9600](https://github.com/fedimint/fedimint/pull/9600)

**PR #9588:** **Author:** @elsiribot · **Reviewers:** @elsirion, @fedimint-tau · **Approved by:** @elsirion

**PR #9599:** **Author:** @fedimint-tau · **Reviewers:** @elsirion · **Approved by:** @elsirion

**PR #9600:** **Author:** @fedimint-tau

**What was done this week:** Backported quorum-based gateway listing to v0.13. [Review requested a hanging-guardian regression test](https://github.com/fedimint/fedimint/pull/9588#pullrequestreview-6055462888), which landed on the release branch.

**Current status:** Fix and regression coverage merged on v0.13; the same test is open for master.

### Reconsider gateway retries on the v0.13 release branch

[PR #9589](https://github.com/fedimint/fedimint/pull/9589)

**Author:** @elsiribot · **Reviewers:** @fedimint-tau

**What was done this week:** [Review](https://github.com/fedimint/fedimint/pull/9589#pullrequestreview-6055463519) found that sequential retries can delay fallback to a healthy gateway. A maintainer [requested parallel probes on master](https://github.com/fedimint/fedimint/pull/9589#issuecomment-7164878554) instead.

**Current status:** Backport closed unmerged and listed as on hold in the release tracker.

**Next:** Develop the parallel gateway-probe change on master.

### Document staged GitHub Actions policy changes

[PR #9592](https://github.com/fedimint/fedimint/pull/9592)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed a rollout and rollback checklist. [Review](https://github.com/fedimint/fedimint/pull/9592#pullrequestreview-6048991464) requested testing on fresh merge groups and deciding which old release-tag workflows must remain rerunnable.

**Current status:** Documentation PR open; these checks are not yet established policy.

### Reject blank legacy guardian UI passwords

[PR #9609](https://github.com/fedimint/fedimint/pull/9609), [Issue #9621](https://github.com/fedimint/fedimint/issues/9621)

**PR #9609:** **Author:** @dpc · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** The daemon now rejects a blank legacy password file without changing explicit credentials or behavior when the file is absent. [Review](https://github.com/fedimint/fedimint/pull/9609#pullrequestreview-6080934733) confirmed the distinctions; automated backports failed on [v0.12](https://github.com/fedimint/fedimint/pull/9609#issuecomment-7207507578) and [v0.13](https://github.com/fedimint/fedimint/pull/9609#issuecomment-7207508078).

**Current status:** Merged on master; release-branch backports remain outstanding.

**Next:** Resolve the cherry-pick conflicts and submit the release backports.

### fix(ui): protect Guardian setup and restore

[PR #9611](https://github.com/fedimint/fedimint/pull/9611)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Guardian setup and restore protection was revised; [re-review](https://github.com/fedimint/fedimint/pull/9611#pullrequestreview-6103442173) says the prior two blockers were addressed.

**Current status:** Open.

### fix(gateway): validate LNv1 contracts before reserving payment hashes

[PR #9612](https://github.com/fedimint/fedimint/pull/9612)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed validating LNv1 contracts before reserving payment hashes while preserving authenticated retries; [source review](https://github.com/fedimint/fedimint/pull/9612#pullrequestreview-6083359245) found no blocking issues.

**Current status:** Open.

### fix(walletv2): withhold fee quotes without enough supporting votes

[PR #9613](https://github.com/fedimint/fedimint/pull/9613)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed withholding wallet fee quotes without sufficient supporting votes while retaining validation and replay rules; [review](https://github.com/fedimint/fedimint/pull/9613#pullrequestreview-6083350775) suggested an additional endpoint test.

**Current status:** Open.

### fix(lnv2): reject identity ciphertext points before funding

[PR #9614](https://github.com/fedimint/fedimint/pull/9614)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed rejecting identity ciphertext points at fresh LNv2 admission while preserving historical consensus handling; [review](https://github.com/fedimint/fedimint/pull/9614#pullrequestreview-6083348000) suggested a regression test for the distinction.

**Current status:** Open.

### fix(lnv1): pad block-count votes to the configured peer count

[PR #9615](https://github.com/fedimint/fedimint/pull/9615)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed padding LNv1 block-count votes to federation size after consensus-version activation; [review](https://github.com/fedimint/fedimint/pull/9615#pullrequestreview-6083359735) notes the consensus change needs human approval.

**Current status:** Open.

### fix(api): bound mint and wallet recovery pages

[PR #9616](https://github.com/fedimint/fedimint/pull/9616)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed bounds on mint and wallet recovery pages; [source review](https://github.com/fedimint/fedimint/pull/9616#pullrequestreview-6083360127) says limits match existing clients.

**Current status:** Open.

### fix(server): decode P2P outcomes with configured modules

[PR #9617](https://github.com/fedimint/fedimint/pull/9617)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed carrying configured decoders through P2P catch-up; [review](https://github.com/fedimint/fedimint/pull/9617#issuecomment-7212167410) notes that the consensus-processing path requires human maintainer approval.

**Current status:** Open.

### Diagnose an LDK peg-in timeout in the merge queue

[Issue #9623](https://github.com/fedimint/fedimint/issues/9623)

**What was done this week:** The [failure analysis](https://github.com/fedimint/fedimint/issues/9623#issuecomment-7210586756) located the timeout in a wait for the first LDK gateway peg-in event, not the earlier LND errors. Iroh was disabled.

**Current status:** It remains unclear whether the deposit stalled or its event was missing.

**Next:** At recurrence, capture the deposit operation, matching payment events and guardian heights.

### fix(client): rebuild with the original root secret on restart

[PR #9624](https://github.com/fedimint/fedimint/pull/9624)

**Author:** @Christopherdominic · **Reviewers:** @Jean-Regis-M

**What was done this week:** Proposed rebuilding a restarted client with its original root secret to avoid double derivation; [review](https://github.com/fedimint/fedimint/pull/9624#pullrequestreview-6097023233) agreed with the fix.

**Current status:** Open.

### fix(selfci): missing `.gitignore`

[PR #9628](https://github.com/fedimint/fedimint/pull/9628)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Added local self-CI ignore patterns; [review](https://github.com/fedimint/fedimint/pull/9628#pullrequestreview-6096488486) found no blocking issues.

**Current status:** Open.

### chore(codeowners): do not use firehose except for the default

[PR #9629](https://github.com/fedimint/fedimint/pull/9629)

**Author:** @dpc · **Reviewers:** @fedimint-tau

**What was done this week:** Proposed narrowing explicit firehose CODEOWNERS assignments; [review](https://github.com/fedimint/fedimint/pull/9629#pullrequestreview-6096536715) found remaining explicit assignments.

**Current status:** Open.

### Reduce mint key generation time

[Issue #9632](https://github.com/fedimint/fedimint/issues/9632), [PR #9633](https://github.com/fedimint/fedimint/pull/9633), [PR #9634](https://github.com/fedimint/fedimint/pull/9634), [PR #9635](https://github.com/fedimint/fedimint/pull/9635)

**PR #9633:** **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**PR #9634:** **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**PR #9635:** **Author:** @maan2003 · **Reviewers:** @fedimint-tau

**What was done this week:** [issue 9632](https://github.com/fedimint/fedimint/issues/9632) measured denomination-by-denomination key generation as the main setup cost. Three proposals cache commitments ([PR 9633](https://github.com/fedimint/fedimint/pull/9633)), check shares together ([PR 9634](https://github.com/fedimint/fedimint/pull/9634)), and generate denomination keys in one protocol run ([PR 9635](https://github.com/fedimint/fedimint/pull/9635)). Review questioned the [share-verification guarantee](https://github.com/fedimint/fedimint/pull/9634#pullrequestreview-6106752502) and the [decoding bound for batched keys](https://github.com/fedimint/fedimint/pull/9635#pullrequestreview-6106754597). The author reported revisions to both proposals.

**Current status:** All three proposals remain open.

### fix(core): redact DKG shares in Debug output

[PR #9637](https://github.com/fedimint/fedimint/pull/9637)

**Author:** @fedimint-tau

**What was done this week:** Opened a fix to redact DKG shares in debug output.

**Current status:** Open.

### fix(lnurl): reuse HTTP client and enforce request timeouts (#9064)

[PR #9638](https://github.com/fedimint/fedimint/pull/9638)

**Author:** @banmeifyoucan

**What was done this week:** Opened a change to reuse the LNURL HTTP client and enforce request timeouts.

**Current status:** Open.

### Preserve IPv6 brackets in displayed URLs

[Issue #9639](https://github.com/fedimint/fedimint/issues/9639), [PR #9640](https://github.com/fedimint/fedimint/pull/9640)

**PR #9640:** **Author:** @bhuvan-somisetty

**What was done this week:** [issue 9639](https://github.com/fedimint/fedimint/issues/9639) traced malformed IPv6 URLs to SafeUrl formatting; [PR 9640](https://github.com/fedimint/fedimint/pull/9640) retains the brackets around literal addresses.

**Current status:** The fix is open.

## abandoned — no further work planned

### Define safe client departure from a federation

[Issue #3272](https://github.com/fedimint/fedimint/issues/3272)

**What was done this week:** [issue 3272](https://github.com/fedimint/fedimint/issues/3272), the proposal to clean up pending contracts before leaving a federation, was closed as not planned.

**Current status:** The closure did not report an implementation.

### Migrate the in-repository StartOS package

[Issue #7989](https://github.com/fedimint/fedimint/issues/7989), [Issue #8332](https://github.com/fedimint/fedimint/issues/8332)

**What was done this week:** The [closure note](https://github.com/fedimint/fedimint/issues/7989#issuecomment-7242724511) explained that the package was removed from this repository and pointed users to the community-maintained guardian package. The second tracker for the same v0.4 migration also closed.

**Current status:** The in-repository migration is no longer planned; this does not establish that the community package has reached parity.

### Expose the gateway’s per-federation operation log

[Issue #8896](https://github.com/fedimint/fedimint/issues/8896)

**What was done this week:** The [closure note](https://github.com/fedimint/fedimint/issues/8896#issuecomment-7242742344) identified Payment Events and the paginated payment-log API as the supported way to see a federation’s payments.

**Current status:** The request to expose the internal operation log was closed as superseded, not implemented.

### Write decoded notes to a file

[Issue #9546](https://github.com/fedimint/fedimint/issues/9546), [PR #9630](https://github.com/fedimint/fedimint/pull/9630)

**PR #9630:** **Author:** @shubham5080

**What was done this week:** A contributor implemented an output-file flag in [PR 9630](https://github.com/fedimint/fedimint/pull/9630). A maintainer [preferred shell redirection](https://github.com/fedimint/fedimint/pull/9630#issuecomment-7260154724), and the PR closed unmerged.

**Current status:** The implementation was declined; the request itself remains open.

### Keep escrow outside the core repository

[PR #9596](https://github.com/fedimint/fedimint/pull/9596)

**Author:** @Harshdev098

**What was done this week:** A new escrow module was proposed, but a [maintainer declined inclusion in core](https://github.com/fedimint/fedimint/pull/9596#issuecomment-7166913307). The [author agreed to external development](https://github.com/fedimint/fedimint/pull/9596#issuecomment-7181840899) and asked about SDK support.

**Current status:** Closed unmerged; the decision is about core inclusion, not abandonment of escrow work elsewhere.

## unimportant — activity but not meaningful

### Consensus on block hash, not just block height

[Issue #2645](https://github.com/fedimint/fedimint/issues/2645)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/2645#issuecomment-7114174580).

### Clarify the removal of `PendingTransactionKey` from DB once bitcoin tx confirms

[Issue #3270](https://github.com/fedimint/fedimint/issues/3270)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/3270#issuecomment-7114176459).

### Custom Esplora URL not reflected in guardian UI

[Issue #3525](https://github.com/fedimint/fedimint/issues/3525)

**What was done this week:** The guardian UI tracker was marked not planned on November 23. No substantive implementation or design decision was visible in the [related timeline](https://github.com/fedimint/fedimint/issues/7235).

**Current status:** Closed; no fix was verified.

### Wallet won't detect spends constructed outside of federation's wallet

[Issue #3802](https://github.com/fedimint/fedimint/issues/3802)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/3802#issuecomment-7114178393).

### Withdrawing all may fail due to tx weight difference

[Issue #3938](https://github.com/fedimint/fedimint/issues/3938)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/3938#issuecomment-7114120950).

### Make audit functionality more useful

[Issue #4283](https://github.com/fedimint/fedimint/issues/4283)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/4283#issuecomment-7114180262).

### Create `network_timeout` variable in the API client

[Issue #4398](https://github.com/fedimint/fedimint/issues/4398)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/4398#issuecomment-7114182278).

### miniscript deprecated call warning

[Issue #4590](https://github.com/fedimint/fedimint/issues/4590)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/4590#issuecomment-7114186257).

### In meta module module commit to a hash of the value, not the value

[Issue #4878](https://github.com/fedimint/fedimint/issues/4878)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/4878#issuecomment-7114125059).

### Expose number of ecash backups in guardian UI

[Issue #5094](https://github.com/fedimint/fedimint/issues/5094)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5094#issuecomment-7114089680).

### Transaction submission error reporting

[Issue #5238](https://github.com/fedimint/fedimint/issues/5238)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5238#issuecomment-7114055602).

### Lightning Gateway state-machine metrics

[Issue #5737](https://github.com/fedimint/fedimint/issues/5737)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5737#issuecomment-7113964333).

### 11 member federation failed to setup

[Issue #5784](https://github.com/fedimint/fedimint/issues/5784)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5784#issuecomment-7114187970).

### tokio-rustls v0.26 upgrade

[Issue #5793](https://github.com/fedimint/fedimint/issues/5793)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5793#issuecomment-7113966532).

### Safer BlockHash formatting

[Issue #5815](https://github.com/fedimint/fedimint/issues/5815)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5815#issuecomment-7113968653).

### Lightning Module Backupability

[Issue #5839](https://github.com/fedimint/fedimint/issues/5839)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5839#issuecomment-7114091642).

### Allow transaction overpayment

[Issue #5845](https://github.com/fedimint/fedimint/issues/5845)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5845#issuecomment-7113970722).

### Federation client-version telemetry

[Issue #5847](https://github.com/fedimint/fedimint/issues/5847)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5847#issuecomment-7113972745).

### Use VSS for backing up LDK Gateway's channel state

[Issue #5870](https://github.com/fedimint/fedimint/issues/5870)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5870#issuecomment-7114127030).

### Legacy format and module removal tracker

[Issue #5885](https://github.com/fedimint/fedimint/issues/5885)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5885#issuecomment-7113974847).

### List all MetaService entries

[Issue #5934](https://github.com/fedimint/fedimint/issues/5934)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/5934#issuecomment-7113976955).

### Unified Lightning payment subscription API

[Issue #6007](https://github.com/fedimint/fedimint/issues/6007)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6007#issuecomment-7113979192).

### Gateway APIs for converting external ecash to Lightning

[Issue #6026](https://github.com/fedimint/fedimint/issues/6026)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6026#issuecomment-7113981337).

### Tonic denial-of-service advisory tracking

[Issue #6117](https://github.com/fedimint/fedimint/issues/6117)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6117#issuecomment-7113983507).

### database doesn't use NOTIFY_ON_MODIFY constant

[Issue #6131](https://github.com/fedimint/fedimint/issues/6131)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6131#issuecomment-7114115307).

### Zero-knowledge ecash spending conditions

[Issue #6143](https://github.com/fedimint/fedimint/issues/6143)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6143#issuecomment-7113985790).

### Pay-to-public-key ecash

[Issue #6194](https://github.com/fedimint/fedimint/issues/6194)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6194#issuecomment-7113987940).

### BOLT12 capability roadmap

[Issue #6223](https://github.com/fedimint/fedimint/issues/6223)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6223#issuecomment-7113990036).

### Online ecash spending

[Issue #6232](https://github.com/fedimint/fedimint/issues/6232)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6232#issuecomment-7113992109).

### Remove the persisted server password file

[Issue #6258](https://github.com/fedimint/fedimint/issues/6258)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6258#issuecomment-7113994246).

### Duplicate workspace dependencies

[Issue #6293](https://github.com/fedimint/fedimint/issues/6293)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6293#issuecomment-7113996234).

### Coordinated tower and jsonrpsee upgrade

[Issue #6392](https://github.com/fedimint/fedimint/issues/6392)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6392#issuecomment-7114000561).

### Event logging for new client operations

[Issue #6435](https://github.com/fedimint/fedimint/issues/6435)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6435#issuecomment-7114002853).

### Client state-machine stress testing

[Issue #6520](https://github.com/fedimint/fedimint/issues/6520)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6520#issuecomment-7114005078).

### Replace output-specific operation waits

[Issue #6546](https://github.com/fedimint/fedimint/issues/6546)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6546#issuecomment-7114007178).

### Arti dependency updates

[Issue #6580](https://github.com/fedimint/fedimint/issues/6580)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6580#issuecomment-7114009516).

### Latency trends after merges

[Issue #6620](https://github.com/fedimint/fedimint/issues/6620)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6620#issuecomment-7114011934).

### Automatically determine max supported module API version

[Issue #6650](https://github.com/fedimint/fedimint/issues/6650)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6650#issuecomment-7114205883).

### Operation creation time by ID

[Issue #6654](https://github.com/fedimint/fedimint/issues/6654)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6654#issuecomment-7114016562).

### Atomic devimint environment variables

[Issue #6658](https://github.com/fedimint/fedimint/issues/6658)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6658#issuecomment-7114018863).

### Move encoding to standalone crate, independent of `fedimint-core`

[Issue #6666](https://github.com/fedimint/fedimint/issues/6666)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6666#issuecomment-7114093495).

### Retire module output outcomes

[Issue #6671](https://github.com/fedimint/fedimint/issues/6671)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6671#issuecomment-7114021372).

### Remove legacy deposit state machine logic

[Issue #6675](https://github.com/fedimint/fedimint/issues/6675)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6675#issuecomment-7114184284).

### Federation setup docs and Dockerfile usability

[Issue #6676](https://github.com/fedimint/fedimint/issues/6676)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6676#issuecomment-7114023848).

### Use wallet consensus version to retire RBF withdrawals

[Issue #6688](https://github.com/fedimint/fedimint/issues/6688)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6688#issuecomment-7114026676).

### Public REST API documentation

[Issue #6699](https://github.com/fedimint/fedimint/issues/6699)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6699#issuecomment-7114029305).

### Round-robin routing among LNv1 gateways

[Issue #6715](https://github.com/fedimint/fedimint/issues/6715)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6715#issuecomment-7114033938).

### Wallet consensus version voting followups

[Issue #6736](https://github.com/fedimint/fedimint/issues/6736)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6736#issuecomment-7114204078).

### Set up a federation before the Bitcoin node finishes syncing

[Issue #6810](https://github.com/fedimint/fedimint/issues/6810), [Issue #6814](https://github.com/fedimint/fedimint/issues/6814)

**What was done this week:** The setup tracker and its [proposed AssumeUTXO demo](https://github.com/fedimint/fedimint/issues/6810#issuecomment-2641354878) both closed under the six-month inactivity policy.

**Current status:** Neither closure reports a working demo.

### Guardian peer-to-peer RPC design

[Issue #6828](https://github.com/fedimint/fedimint/issues/6828)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/6828#issuecomment-7114040625).

### v0.8 release planning tracker

[Issue #7038](https://github.com/fedimint/fedimint/issues/7038)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7038#issuecomment-7114043161).

### Allow uploading guardian backup at setup time

[Issue #7047](https://github.com/fedimint/fedimint/issues/7047)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7047#issuecomment-7114113521).

### Flaky gateway back-compat

[Issue #7164](https://github.com/fedimint/fedimint/issues/7164)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7164#issuecomment-7114095399).

### Faster LDK restarts in upgrade tests

[Issue #7180](https://github.com/fedimint/fedimint/issues/7180)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7180#issuecomment-7114045362).

### Leader-configured wallet finality delay

[Issue #7184](https://github.com/fedimint/fedimint/issues/7184)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7184#issuecomment-7114057724).

### Gateway ecash exposure limits

[Issue #7214](https://github.com/fedimint/fedimint/issues/7214)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7214#issuecomment-7114047474).

### Standalone primitive types

[Issue #7233](https://github.com/fedimint/fedimint/issues/7233)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7233#issuecomment-7114049635).

### Client blockchain API selection

[Issue #7235](https://github.com/fedimint/fedimint/issues/7235)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7235#issuecomment-7114051570).

### BIP353 support

[Issue #7274](https://github.com/fedimint/fedimint/issues/7274)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7274#issuecomment-7114075694).

### BOLT12 payments without a client Lightning node

[Issue #7276](https://github.com/fedimint/fedimint/issues/7276)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7276#issuecomment-7114053532).

### Full-reserve attestation prototype

[Issue #7291](https://github.com/fedimint/fedimint/issues/7291)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7291#issuecomment-7114014212).

### Resilience against `bitcoind` outages

[Issue #7354](https://github.com/fedimint/fedimint/issues/7354)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7354#issuecomment-7114097425).

### CI enforcement of banned method calls

[Issue #7380](https://github.com/fedimint/fedimint/issues/7380)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7380#issuecomment-7114061575).

### Database dump CLI improvements

[Issue #7383](https://github.com/fedimint/fedimint/issues/7383)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7383#issuecomment-7114059683).

### Missing Lightning input contract

[Issue #7391](https://github.com/fedimint/fedimint/issues/7391)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7391#issuecomment-7114065634).

### Tor privacy guarantees and connection audit

[Issue #7401](https://github.com/fedimint/fedimint/issues/7401)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7401#issuecomment-7114063695).

### LDK channel-close transaction IDs

[Issue #7447](https://github.com/fedimint/fedimint/issues/7447)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7447#issuecomment-7114067844).

### Client registration on consensus

[Issue #7482](https://github.com/fedimint/fedimint/issues/7482)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7482#issuecomment-7114079695).

### Federation and gateway fee display

[Issue #7487](https://github.com/fedimint/fedimint/issues/7487)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7487#issuecomment-7114069735).

### Shared Multimint client crate

[Issue #7488](https://github.com/fedimint/fedimint/issues/7488)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7488#issuecomment-7114071822).

### Flaky wasm test_ecash

[Issue #7501](https://github.com/fedimint/fedimint/issues/7501)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7501#issuecomment-7114073780).

### Server to send clients unique chain id

[Issue #7504](https://github.com/fedimint/fedimint/issues/7504)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7504#issuecomment-7114077897).

### Panick on I/O errors

[Issue #7506](https://github.com/fedimint/fedimint/issues/7506)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7506#issuecomment-7114081633).

### Unify LN subscribe update functions

[Issue #7512](https://github.com/fedimint/fedimint/issues/7512)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7512#issuecomment-7114085575).

### Consider hardening backup

[Issue #7515](https://github.com/fedimint/fedimint/issues/7515)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7515#issuecomment-7114083700).

### Share a prune node and assumeutxo snapshot with bittorrent

[Issue #7522](https://github.com/fedimint/fedimint/issues/7522)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7522#issuecomment-7114087608).

### Reduce containers job timeout back to 60m

[Issue #7561](https://github.com/fedimint/fedimint/issues/7561)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7561#issuecomment-7114099322).

### lnurl/Recurringd operation stuck in `created` state

[Issue #7572](https://github.com/fedimint/fedimint/issues/7572)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7572#issuecomment-7114101373).

### Flaky `receive_and_pay` wasm test

[Issue #7573](https://github.com/fedimint/fedimint/issues/7573)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7573#issuecomment-7114109733).

### Flaky `gateway-cli open-channel`

[Issue #7575](https://github.com/fedimint/fedimint/issues/7575)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7575#issuecomment-7114111649).

### Invoices generated by gatewayd with another gateway on route hint fails

[Issue #7590](https://github.com/fedimint/fedimint/issues/7590)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7590#issuecomment-7114105468).

### `recurringd`: Validate returned invoices

[Issue #7594](https://github.com/fedimint/fedimint/issues/7594)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7594#issuecomment-7114103471).

### Investigate self-hosted iroh DNS server slow connection times

[Issue #7603](https://github.com/fedimint/fedimint/issues/7603)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7603#issuecomment-7114107463).

### 0.8 release binaries non-deterministc

[Issue #7688](https://github.com/fedimint/fedimint/issues/7688)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7688#issuecomment-7114119064).

### Document backup/restore process

[Issue #7699](https://github.com/fedimint/fedimint/issues/7699)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7699#issuecomment-7114117272).

### Admin dashboard or something similar has to be online during DKG

[Issue #7739](https://github.com/fedimint/fedimint/issues/7739)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7739#issuecomment-7114122927).

### CI Flake: RocksDB "Resource busy" error during gateway restart in devimint_cli_test

[Issue #7777](https://github.com/fedimint/fedimint/issues/7777)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7777#issuecomment-7114129035).

### Client panics with "primary module must be present"

[Issue #7794](https://github.com/fedimint/fedimint/issues/7794)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7794#issuecomment-7114130868).

### Check if iroh override settings work properly

[Issue #7802](https://github.com/fedimint/fedimint/issues/7802)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7802#issuecomment-7114135013).

### Recovery, Nonce Derivation, Key Reuse and Amount Blinded Ecash

[Issue #7856](https://github.com/fedimint/fedimint/issues/7856)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7856#issuecomment-7114132972).

### Replace `bitcoin` with `bitcoin_primitives` where possible

[Issue #7868](https://github.com/fedimint/fedimint/issues/7868)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7868#issuecomment-7114138706).

### Gateway CLI command showing in-flight payments

[Issue #7878](https://github.com/fedimint/fedimint/issues/7878)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7878#issuecomment-7114136817).

### Version Bump Investigations

[Issue #7882](https://github.com/fedimint/fedimint/issues/7882)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7882#issuecomment-7114190035).

### Retire config meta

[Issue #7889](https://github.com/fedimint/fedimint/issues/7889)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7889#issuecomment-7114160891).

### TODO: rename "event log" (non-trimable) to "historical event log" and "trimable event log" to just "event log"

[Issue #7940](https://github.com/fedimint/fedimint/issues/7940)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7940#issuecomment-7114140729).

### Panics in `recurringd` API handlers

[Issue #7959](https://github.com/fedimint/fedimint/issues/7959)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7959#issuecomment-7114142481).

### Flake: `fedimint-cli ... start-dkg`

[Issue #7963](https://github.com/fedimint/fedimint/issues/7963)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7963#issuecomment-7114144350).

### Investigate multiple `fedimintd` instances startos v0.4.0

[Issue #7991](https://github.com/fedimint/fedimint/issues/7991)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/7991#issuecomment-7114191982).

### Publish api announcements on pkarr

[Issue #8032](https://github.com/fedimint/fedimint/issues/8032)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8032#issuecomment-7114148281).

### Flaky `repair_wallet` test db write conflict

[Issue #8040](https://github.com/fedimint/fedimint/issues/8040)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8040#issuecomment-7114146376).

### Consider preventing uneconomical notes

[Issue #8081](https://github.com/fedimint/fedimint/issues/8081)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8081#issuecomment-7114150804).

### Wind down iroh infra

[Issue #8082](https://github.com/fedimint/fedimint/issues/8082)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8082#issuecomment-7114193912).

### Investigate potential race condition in LNv1 reucrringd registration

[Issue #8101](https://github.com/fedimint/fedimint/issues/8101)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8101#issuecomment-7114153068).

### Revamp on-chain deposit client UX

[Issue #8123](https://github.com/fedimint/fedimint/issues/8123)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8123#issuecomment-7114155078).

### Register userid with the Federation (restore vs join)

[Issue #8128](https://github.com/fedimint/fedimint/issues/8128)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8128#issuecomment-7114157159).

### Reissue ecash notes after recovery to detect OOB-spent notes

[Issue #8131](https://github.com/fedimint/fedimint/issues/8131)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8131#issuecomment-7114159019).

### Support Zaps in `recurringd`?

[Issue #8132](https://github.com/fedimint/fedimint/issues/8132)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8132#issuecomment-7114162822).

### Release v0.11.0

[Issue #8200](https://github.com/fedimint/fedimint/issues/8200)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8200#issuecomment-7114207997).

### Formalizing making technical changes in Fedimint

[Issue #8236](https://github.com/fedimint/fedimint/issues/8236)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8236#issuecomment-7114166743).

### Pre-release external module testing

[Issue #8238](https://github.com/fedimint/fedimint/issues/8238)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8238#issuecomment-7114164856).

### Automatically replenish denominations in the background

[Issue #8245](https://github.com/fedimint/fedimint/issues/8245)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8245#issuecomment-7114168541).

### LNURL test vectors

[Issue #8283](https://github.com/fedimint/fedimint/issues/8283)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8283#issuecomment-7114170549).

### In-flight balance API

[Issue #8316](https://github.com/fedimint/fedimint/issues/8316)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8316#issuecomment-7114172617).

### fedimintd: fedimintd startup panics when bitcion fee rate is unavailable

[Issue #8411](https://github.com/fedimint/fedimint/issues/8411)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8411#issuecomment-7114201989).

### Event log events for operations should be a superset of legacy update stream

[Issue #8421](https://github.com/fedimint/fedimint/issues/8421)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8421#issuecomment-7114197967).

### Fix atomicity bugs in event system

[Issue #8425](https://github.com/fedimint/fedimint/issues/8425)

**What was done this week:** The tracker was [closed after six months without activity](https://github.com/fedimint/fedimint/issues/8425#issuecomment-7114199942).

### Expiring, use-limited invite codes

[PR #8683](https://github.com/fedimint/fedimint/pull/8683)

**Author:** @joschisan

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/8683#issuecomment-7121253383), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Dynamic fee consensus

[PR #8758](https://github.com/fedimint/fedimint/pull/8758)

**Author:** @elsiribot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/8758#issuecomment-7121966145), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Lightning destination in outgoing payment events

[PR #8782](https://github.com/fedimint/fedimint/pull/8782)

**Author:** @fedimint-bot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/8782#issuecomment-7121257617), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Typed validation for Aleph node indices

[PR #8902](https://github.com/fedimint/fedimint/pull/8902)

**Author:** @fedimint-bot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/8902#issuecomment-7121262400), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### feat(bip445): add FROST threshold signatures and a secp256k1 DKG

[PR #9031](https://github.com/fedimint/fedimint/pull/9031)

**Author:** @joschisan · **Reviewers:** @fedimint-tau

**What was done this week:** The inactive FROST and secp256k1 DKG draft was closed during maintenance; [comment](https://github.com/fedimint/fedimint/pull/9031#issuecomment-7241154515) invites reopening when ready for review.

**Current status:** Closed without merge.

### Stop the federation before a recovery-tool test scan

[PR #9057](https://github.com/fedimint/fedimint/pull/9057)

**Author:** @fedimint-bot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9057#issuecomment-7121240769), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Skip gateway sweep with old federations

[PR #9104](https://github.com/fedimint/fedimint/pull/9104)

**Author:** @fedimint-bot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9104#issuecomment-7121245606), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Gateway forwarding solvency check

[PR #9144](https://github.com/fedimint/fedimint/pull/9144)

**Author:** @elsiribot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9144#issuecomment-7121243635), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Shared federation API cache across accounts

[PR #9184](https://github.com/fedimint/fedimint/pull/9184)

**Author:** @elsiribot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9184#issuecomment-7121250626), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Origin attribution for bot pull requests

[PR #9185](https://github.com/fedimint/fedimint/pull/9185)

**Author:** @fedimint-bot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9185#issuecomment-7121248527), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Private-repository sync on release tags

[PR #9206](https://github.com/fedimint/fedimint/pull/9206)

**Author:** @m1sterc001guy · **Reviewers:** @fedimint-tau

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9206#issuecomment-7121272900), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Patch the artifact upload action

[PR #9330](https://github.com/fedimint/fedimint/pull/9330)

**Author:** @dependabot[bot] · **Reviewers:** @dpc, @elsirion, @fedimint-bot, @fedimint-tau · **Approved by:** @dpc, @elsirion, @fedimint-bot, @fedimint-tau

**What was done this week:** Updated actions/upload-artifact from 7.0.1 to 7.0.2.

**Current status:** Merged.

### Retire the duplicate OpenTelemetry bump

[PR #9332](https://github.com/fedimint/fedimint/pull/9332)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**What was done this week:** Closed the isolated tracing dependency update after a maintainer [confirmed its replacement had landed](https://github.com/fedimint/fedimint/pull/9332#issuecomment-7123610307).

**Current status:** Closed without merging; #9336 had already aligned the OpenTelemetry dependencies before this window.

### Update tempfile without unrelated lockfile changes

[PR #9334](https://github.com/fedimint/fedimint/pull/9334), [PR #9577](https://github.com/fedimint/fedimint/pull/9577)

**PR #9334:** **Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**PR #9577:** **Author:** @fedimint-tau · **Reviewers:** @elsirion · **Approved by:** @elsirion

**What was done this week:** Replaced the conflicting update with a lockfile-only change from `tempfile` 3.20.0 to 3.27.0.

**Current status:** Merged into master.

### ROAST signing with BIP445

[PR #9391](https://github.com/fedimint/fedimint/pull/9391)

**Author:** @m1sterc001guy

**What was done this week:** The inactive ROAST signing draft was [closed during PR maintenance](https://github.com/fedimint/fedimint/pull/9391#issuecomment-7121967060), with an invitation to reopen it when ready.

**Current status:** Closed without merging.

### CLI consensus-history stream

[PR #9416](https://github.com/fedimint/fedimint/pull/9416)

**Author:** @elsiribot

**What was done this week:** The inactive draft was [closed during maintenance](https://github.com/fedimint/fedimint/pull/9416#issuecomment-7121281059), with an invitation to reopen when ready for review.

**Current status:** Draft closed without merging; the closure explicitly allows reopening.

### Update action-gh-release

[PR #9560](https://github.com/fedimint/fedimint/pull/9560)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated `action-gh-release` from 3.0.3 to 3.0.4.

**Current status:** Merged into master.

### Update reminder-action

[PR #9561](https://github.com/fedimint/fedimint/pull/9561)

**Author:** @dependabot[bot] · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @dpc

**What was done this week:** Updated `reminder-action` from 1.0.21 to 1.0.23.

**Current status:** Merged into master.

### Update backport-action

[PR #9562](https://github.com/fedimint/fedimint/pull/9562)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated `backport-action` from 4.7.0 to 5.0.0.

**Current status:** Merged into master.

### Update tower-http

[PR #9564](https://github.com/fedimint/fedimint/pull/9564)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated `tower-http` from 0.6.8 to 0.7.1.

**Current status:** Merged into master.

### chore(nix): flake.lock update

[PR #9566](https://github.com/fedimint/fedimint/pull/9566)

**Author:** @github-actions[bot]

**What was done this week:** Updated the Nix flake lockfile.

**Current status:** Open.

### chore(deps): bump sarisia/actions-status-discord from 1.16.0 to 1.16.1

[PR #9625](https://github.com/fedimint/fedimint/pull/9625)

**Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau · **Approved by:** @fedimint-tau

**What was done this week:** Updated the Discord status action from 1.16.0 to 1.16.1.

**Current status:** Merged 2026-11-28.

### chore(deps): bump docker/login-action from 4.6.0 to 4.8.0

[PR #9626](https://github.com/fedimint/fedimint/pull/9626)

**Author:** @dependabot[bot] · **Reviewers:** @dpc, @fedimint-tau · **Approved by:** @dpc, @fedimint-tau

**What was done this week:** Updated docker/login-action from 4.6.0 to 4.8.0.

**Current status:** Merged 2026-11-28.
