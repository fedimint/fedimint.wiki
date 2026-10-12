# Week summary: 12 October, 2026

> **Bounded retrospective from retained evidence.** Statuses reflect the
> snapshots identified below, not a fresh live-state or merge-readiness assessment.

- Repository: [fedimint/fedimint](https://github.com/fedimint/fedimint)
- Activity window (UTC): 2026-10-04T21:00:58Z <= time < 2026-10-12T13:00:58Z
- Lookback: 184 hours (7 days plus 16 hours); overlap is intentional.
- Recovery synthesis: October 12, 2026, from retained captures only.
- Generated (UTC): 2026-10-12T16:49:00Z.
- Current status: original 116 item snapshots were captured October 12 at
  13:04:04Z–13:05:49Z; eleven additional item details come from later retained
  October 12 recovery reads. This is not a newly refreshed live-status report.
  Targeted later recovery snapshots verify #9316 merged at 13:09:34Z and #9338
  at 14:37:24Z, both after the activity window; those two entries use that outcome.
- Coverage: 127 selected active items (107 PRs, 20 issues), each included once.
  Discovery originally used a legacy all-state inventory and selected 116 items
  by parent updated time; an overbroad historical scan exposed eleven additional
  reference-active items already known before this recovery. This was **not**
  the new bounded recent-updated search protocol. Recovery is limited to those
  127 selected items; no historical-completeness claim or new discovery is made.
  All selected items have retained timeline, discussion and detail evidence;
  selected PRs also have retained reviews, inline comments and commits. Commit
  dates alone are not used as push evidence. Zero selected items are omitted
  for missing captures. Others are outside this bounded retrospective, not
  asserted to have had no activity.
- Collection limitations: earlier collection exceeded the present request/time
  budgets and encountered actual failed reads, including an established
  rate-limit response. Successful retained recovery captures resolve the five
  specifically reported endpoint gaps; none concerns these 127 selected items.
  No new collection or retry occurred during this audit, and budgets were not
  reset. This does not certify unrelated historical scan endpoints.
- Normal limitations: not an exhaustive activity ledger; reference-only events
  on other old items, search indexing delays, deleted/inaccessible events and
  unavailable edit/push history may be missed. References alone do not prove a
  fix. Review approval does not establish current CI or merge readiness.

## Overview

- Retained activity spans client and gateway correctness, walletv2 and mintv2
  performance, database/event ordering, release preparation, CI fixes,
  dependency maintenance and disposition of older proposals.
- The eleven additional items had reference-only activity in the consulted
  target sources; they are included under unimportant, not credited with new
  implementation or resolution.
- Next actions below reflect retained discussion and status, not a fresh
  readiness assessment. Unknown actions are labeled rather than inferred.

## Pull requests

### done

#### [#8913 — feat: direct HTLC/PTLC API using LNv2 OutgoingContract](https://github.com/fedimint/fedimint/pull/8913)

- **What was done this week:** Reworked and reviewed the direct HTLC/PTLC client API, integrating bounded secret input and adding the consensus-readiness guard for funding verification; the final re-review verified that the readiness blocker was resolved ([review](https://github.com/fedimint/fedimint/pull/8913#pullrequestreview-5462411540)).
- **Current status:** Merged October 9. The API adds operation-metadata variants; the review did not claim old typed readers can decode them.
- **Next:** Suggested follow-up from review: add a narrow mockable API-response test seam for zero-consensus rejection and positive-count lifetime; the requested focused regression was not added.

#### [#9116 — fix(recurringdv2): make LNURL responses spec compliant](https://github.com/fedimint/fedimint/pull/9116)

- **What was done this week:** Re-reviewed and merged LNURL interoperability improvements, including exact-metadata invoice-description-hash binding and response-field handling ([review](https://github.com/fedimint/fedimint/pull/9116#pullrequestreview-5456834568)). The review qualified the stronger specification attribution for the hash binding.
- **Current status:** Merged October 8; this is not a claim of complete LUD-21 compliance.
- **Next:** Optional review follow-ups: clarify specification attribution and add a legacy verify-response fixture without `status`.

#### [#9277 — chore(deps): bump korthout/backport-action from 4.6.0 to 4.7.0](https://github.com/fedimint/fedimint/pull/9277)

- **What was done this week:** Reviewed the workflow update's fix for already-present cherry-picks: it skips those commits rather than falsely treating them as conflicts, including the all-skipped case ([review](https://github.com/fedimint/fedimint/pull/9277#pullrequestreview-5409571671)).
- **Current status:** Merged October 5; review verified compatibility with the workflow's failure reporting and preserved pins/permissions.
- **Next:** None — merged.

#### [#9278 — chore(deps): bump the patch group with 3 updates](https://github.com/fedimint/fedimint/pull/9278)

- **What was done this week:** Completed dependency-specific reviews for thiserror, tokio-rustls and tokio-test. The tokio-rustls review verified retention/reporting of read errors previously discarded after returning plaintext ([review](https://github.com/fedimint/fedimint/pull/9278#issuecomment-5987324036)); the roll-up records compatibility/provenance results for all units ([roll-up](https://github.com/fedimint/fedimint/pull/9278#pullrequestreview-5409599725)).
- **Current status:** Merged October 5.
- **Next:** None — merged.

#### [#9280 — fix: LNv1 cap min CLTV](https://github.com/fedimint/fedimint/pull/9280)

- **What was done this week:** Added and reviewed an LNv1 minimum-final-CLTV cap to limit refund waiting. The [review](https://github.com/fedimint/fedimint/pull/9280#pullrequestreview-5416863598) identifies the deliberate policy change: external invoices above 941 blocks are rejected.
- **Current status:** Merged October 6; this tightens client payment acceptance, not consensus or wire format.
- **Next:** None — merged.

#### [#9281 — fix: dont panic get_invoice when invoice is in flight](https://github.com/fedimint/fedimint/pull/9281)

- **What was done this week:** Added and re-reviewed a panic fix for missing or malformed LND preimage data. The final [review](https://github.com/fedimint/fedimint/pull/9281#pullrequestreview-5459946880) verified that non-32-byte data produces `preimage: None`, while exactly 32 bytes keep the prior result regardless of invoice status.
- **Current status:** Merged October 8; invoice-status mapping and lookup-RPC error classification are unchanged.
- **Next:** None — merged.

#### [#9283 — fix(core): prevent lost notifications in database waiters](https://github.com/fedimint/fedimint/pull/9283)

- **What was done this week:** Proposed a fix with deterministic race tests; review identified the subtle first-poll contract and prompted an [alternative with explicit registration](https://github.com/fedimint/fedimint/pull/9283#issuecomment-6007599412).
- **Current status:** Closed without merge, but the fix and adapted regression coverage landed through [#9286](https://github.com/fedimint/fedimint/pull/9286), merged October 6. That replacement deliberately changes the public Rust `IDatabase::register` API, not database encoding or consensus rules.
- **Next:** None for the race fix — landed via #9286; external API implementers/direct callers must adapt to explicit registration followed by notification waiting.

#### [#9284 — test(mint): isolate repair wallet gap from OOB refunds](https://github.com/fedimint/fedimint/pull/9284)

- **What was done this week:** Delivered a test-only fix for #8995: disabled unrelated automatic OOB refunds in the gap-index scenario and added exact index assertions, without weakening the repair-count/balance checks ([PR](https://github.com/fedimint/fedimint/pull/9284)).
- **Current status:** Merged October 9; production repair/refund behavior is unchanged. The diagnosis does not claim deterministic reproduction of the original CI interleaving.
- **Next:** Monitor for recurrence, as requested on [#8995](https://github.com/fedimint/fedimint/issues/8995#issuecomment-6071311199).

#### [#9286 — Separate database registration from notification waiting](https://github.com/fedimint/fedimint/pull/9286)

- **What was done this week:** Landed the alternative to #9283: explicitly await notification registration before taking a database snapshot, with race/lifetime regression coverage ([PR](https://github.com/fedimint/fedimint/pull/9286)).
- **Current status:** Merged October 6. This changes the public Rust database-registration API.
- **Next:** None — merged.

#### [#9294 — Move cryptographic work off async workers](https://github.com/fedimint/fedimint/pull/9294)

- **What was done this week:** Moved share verification, note aggregation and related BLS work onto a WASM-aware blocking pool, with an async verification interface; implementation review passed ([review](https://github.com/fedimint/fedimint/pull/9294#pullrequestreview-5429172095)).
- **Current status:** Merged October 7.
- **Next:** None — merged; optional documentation/test suggestions were explicitly nonblocking.

#### [#9295 — Iroh 1.3.0 upgrade and DNS-policy review](https://github.com/fedimint/fedimint/pull/9295)

- **What was done this week:** Upgraded the Iroh 1.x stack to 1.3.0. Dependency/integration review highlighted changed public-DNS fallback behavior and source-review coverage limits; the maintainer dismissed that review and approved the update ([review](https://github.com/fedimint/fedimint/pull/9295#pullrequestreview-5429614233), [approval](https://github.com/fedimint/fedimint/pull/9295#pullrequestreview-5432388044)).
- **Current status:** Merged October 7. The exact prior lockfile already had the patched rustls version, so this is not a newly fixed locked-build security vulnerability.
- **Next:** Suggested follow-up: clarify resolver policy/documentation and consider the discussed relaxation of exact 1.x pins ([discussion](https://github.com/fedimint/fedimint/pull/9295#issuecomment-6034257068)).

#### [#9296 — Harden gateway payment intake and Lightning paths](https://github.com/fedimint/fedimint/pull/9296)

- **What was done this week:** Landed payment-image claims before payout and LNv2/LND hardening, including federation-availability checks, fresh send budgets and HTLC deadline handling ([PR](https://github.com/fedimint/fedimint/pull/9296)).
- **Current status:** Merged October 7; release backports #9297 and #9298 remain open in the captured evidence.
- **Next:** Complete the independently reviewed release backports; master work itself is merged.

#### [#9303 — Typed insufficient-balance error in LNv2](https://github.com/fedimint/fedimint/pull/9303)

- **What was done this week:** Landed `SendPaymentError::InsufficientFunds` with requested/available amounts through the shared funding path, with a regression ensuring the invoice is not attempted; review passed ([review](https://github.com/fedimint/fedimint/pull/9303#pullrequestreview-5435712171)).
- **Current status:** Merged October 7; resolves #9300's insufficient-balance case.
- **Next:** None — merged.

#### [#9304 — Await an operation having no active state machines](https://github.com/fedimint/fedimint/pull/9304)

- **What was done this week:** Added notification-driven `await_no_active_states` APIs for clients/modules, including refund and last-active-state coverage. Re-review confirmed the earlier readiness-test finding was resolved ([re-review](https://github.com/fedimint/fedimint/pull/9304#pullrequestreview-5442059311)).
- **Current status:** Merged October 7. This waits for inactivity, not a successful operation outcome.
- **Next:** None — merged.

#### [#9307 — Long-poll Mint v2 signature shares](https://github.com/fedimint/fedimint/pull/9307)

- **What was done this week:** Changed the signature-share endpoint to wait for its range's shares and advertised API version 0.2. Re-review confirmed checked range bounds and endpoint-test fixes resolved the previous blockers ([re-review](https://github.com/fedimint/fedimint/pull/9307#pullrequestreview-5440326794)).
- **Current status:** Merged October 7. Existing clients still request after acceptance; a client follow-up is needed to save the issuance round trip.
- **Next:** Suggested: add the version-gated client parallel request described in the PR.

#### [#9308 — Add slack to walletv2 block-count votes](https://github.com/fedimint/fedimint/pull/9308)

- **What was done this week:** Made votes trail the local backend by one extra block, avoiding processing stalls caused by backend lag/stale status. Human review accepted the consensus-proposal change ([approval](https://github.com/fedimint/fedimint/pull/9308#pullrequestreview-5455014014)).
- **Current status:** Merged October 8.
- **Next:** None — merged.

#### [#9314 — Wake transaction submissions from watch channels](https://github.com/fedimint/fedimint/pull/9314)

- **What was done this week:** Replaced session-position database scans in transaction submission with accepted-item and completed-session watch notifications; the replacement design received [review](https://github.com/fedimint/fedimint/pull/9314#pullrequestreview-5454634153) and merged.
- **Current status:** Merged October 8.
- **Next:** None — merged. Optional follow-up from review: regression coverage for notification races and coalesced completions.

#### [#9316 — Defer mintv2 spendable-note signature decoding](https://github.com/fedimint/fedimint/pull/9316)

- **What was done this week:** Added an undecoded note representation for scans and balance queries. Updated migration-test consumers after review; [re-review found the previous blocker resolved](https://github.com/fedimint/fedimint/pull/9316#pullrequestreview-5454610989).
- **Current status:** Merged 2026-10-12T13:09:34Z, after the activity window; this later outcome does not count as in-window activity.
- **Next:** None — merged.

#### [#9321 — Ignore mismatched-value LNv2 HTLC notifications](https://github.com/fedimint/fedimint/pull/9321)

- **What was done this week:** Changed the registered-invoice/no-circuit amount-mismatch branch to ignore the notification rather than cancel the HOLD invoice; received [review](https://github.com/fedimint/fedimint/pull/9321#pullrequestreview-5459710205) and merged.
- **Current status:** Merged October 8.
- **Next:** None — merged. Review suggested optional focused handler regression coverage.

#### [#9322 — Refund refused LNv1 contracts](https://github.com/fedimint/fedimint/pull/9322)

- **What was done this week:** Added cancellation/refund handling for newly funded LNv1 contracts refused by an existing invoice-hash reservation, with integration coverage; received [review](https://github.com/fedimint/fedimint/pull/9322#pullrequestreview-5471850918) and merged.
- **Current status:** Merged October 9. The v0.13 backport #9327 remains open; the v0.12 automated backport failed and is tracked by #9328.
- **Next:** Finish the release-branch backports, including manual conflict resolution for v0.12.

#### [#9324 — Fix Linux bundle smoke tests on Ubuntu runners](https://github.com/fedimint/fedimint/pull/9324)

- **What was done this week:** Adjusted the smoke-test job's user-namespace policy to address the failure preventing Linux release assets; received [review](https://github.com/fedimint/fedimint/pull/9324#pullrequestreview-5469315001), merged and spawned backport #9326.
- **Current status:** Merged October 9; #9326 also merged. The release tracker records beta.1 shipping the previously missing assets.
- **Next:** Review's nonblocking follow-up — document the existing Ubuntu user-namespace prerequisite and a narrowly scoped application-profile alternative in installation guidance/release notes.

#### [#9326 — Backport Linux bundle smoke-test fix to v0.13](https://github.com/fedimint/fedimint/pull/9326)

- **What was done this week:** Backported #9324 to `releases/v0.13`; [review verified the matching patch](https://github.com/fedimint/fedimint/pull/9326#pullrequestreview-5471250114), and it merged.
- **Current status:** Merged October 9; #9319 records beta.1 delivering the Linux assets.
- **Next:** None — merged. The shared nonblocking installation-guidance/release-notes follow-up remains in #9319.

#### [#9338 — Commit walletv2 operations and payment events atomically](https://github.com/fedimint/fedimint/pull/9338)

- **What was done this week:** Combined operation creation and event insertion in one database transaction for send/receive. After review identified a WASM generic-bound issue, the revision changed `MaybeSend` to `Send`; [re-review confirmed the blocker resolved](https://github.com/fedimint/fedimint/pull/9338#pullrequestreview-5490264968).
- **Current status:** Merged 2026-10-12T14:37:24Z, after the activity window; this later outcome does not count as in-window activity.
- **Next:** None — merged. Other modules' analogous two-commit paths remain outside this fix.

### updated

#### [#8117 — Retire immutable metadata and federation name](https://github.com/fedimint/fedimint/pull/8117)

- **What was done this week:** Requirements were clarified and an alternative [#9288](https://github.com/fedimint/fedimint/pull/9288) was delivered, retaining legacy read-only name fallback while stopping immutable metadata writes ([delivery](https://github.com/fedimint/fedimint/pull/8117#issuecomment-6015892567)). Discussion also identified an unresolved setup-code compatibility-policy boundary.
- **Current status:** Original open, non-draft, with captured merge conflicts; replacement #9288 is open and non-draft. No completion established.
- **Next:** Clarify the scope of the setup-code compatibility nonguarantee before documenting it ([question](https://github.com/fedimint/fedimint/pull/8117#issuecomment-6027877465)); suggested: review the replacement rather than duplicate implementation.

#### [#8334 — Pkarr fallback for guardian metadata refresh](https://github.com/fedimint/fedimint/pull/8334)

- **What was done this week:** Discussion distinguished stable Iroh node discovery from this fallback's cached guardian identity → replacement API URL lookup, narrowing its possible justification to returning-client endpoint migration ([analysis](https://github.com/fedimint/fedimint/pull/8334#issuecomment-6015768799)). These were architectural use cases, not verified demand.
- **Current status:** Open, non-draft; captured mergeability is blocked, not an identified specific blocker.
- **Next:** Suggested: establish a concrete supported legacy or endpoint-migration use case before accepting the additional recovery path.

#### [#8452 — External onion-service API](https://github.com/fedimint/fedimint/pull/8452)

- **What was done this week:** A reported four-guardian mutinynet deployment exercised Iroh consensus with Tor API overrides, metadata publication and restart behavior. It also identified onion-only client requirements and first-URL selection limitations ([test report](https://github.com/fedimint/fedimint/pull/8452#issuecomment-6015814868)). The branch was subsequently force-pushed.
- **Current status:** Open, non-draft. Deployment results concern the earlier tested head, not proof that the latest head passed those checks.
- **Next:** Suggested: document Tor/URL-selection limitations and verify the current head against the deployment findings.

#### [#8497 — Exact-denomination spending RPC](https://github.com/fedimint/fedimint/pull/8497)

- **What was done this week:** Review found the denomination-count feature distinct from existing exact-total reissuance, and requested durable issuance recovery, backup/restore integration, balance notifications and stronger coverage ([review](https://github.com/fedimint/fedimint/pull/8497#pullrequestreview-5428046990)).
- **Current status:** Open, non-draft, with changes requested against the captured current head; captured merge conflicts remain.
- **Next:** Address the four review outcomes and obtain re-review.

#### [#8543 — Devimint process visibility and kill command](https://github.com/fedimint/fedimint/pull/8543)

- **What was done this week:** Review confirmed the named-daemon workflow remains distinct and requested cancellation-safe process ownership, an accurate safe restart contract, and wrapper-aware process identity with regressions ([review](https://github.com/fedimint/fedimint/pull/8543#pullrequestreview-5428048384)).
- **Current status:** Open, non-draft; changes requested on the captured head, with captured merge conflicts. The requested conditional rebase was not performed because review failed.
- **Next:** Correct the three review outcomes and request re-review before rebasing for acceptance.

#### [#8561 — Opt-in Taproot and ROAST wallets](https://github.com/fedimint/fedimint/pull/8561)

- **What was done this week:** The author reported fixes, documentation and recovery/liveness coverage; a renewed static review found remaining Taproot recovery-key correctness and deterministic selected-signer stall-test blockers ([re-review](https://github.com/fedimint/fedimint/pull/8561#pullrequestreview-5472592165)).
- **Current status:** Open, non-draft. The renewed comment-only review failed on the captured current head; it is neither approval nor a cryptographic audit.
- **Next:** Correct recovery key derivation and add deterministic stall/advance/reselection coverage, then seek renewed expert review.

#### [#8765 — Cache LNv2 gateways for synchronous selection](https://github.com/fedimint/fedimint/pull/8765)

- **What was done this week:** A supersession comparison found that recurringd and older gateway-map work do not provide this LNv2 client cache. It also identified a mismatch between the draft's startup in-memory cache and its persisted-row description ([comparison](https://github.com/fedimint/fedimint/pull/8765#issuecomment-6015792446)).
- **Current status:** Open draft, with captured merge conflicts; formal review deferred.
- **Next:** Update the description to match the implementation and prepare the draft for review if pursued.

#### [#8774 — Custodial receive design for notify-only backends](https://github.com/fedimint/fedimint/pull/8774)

- **What was done this week:** Discussion connected the draft to a similar idea while expressing concern about a custodial bridge and acknowledging possible edge-case benefits ([design feedback](https://github.com/fedimint/fedimint/pull/8774#issuecomment-6015493953)).
- **Current status:** Open draft; no design acceptance or implementation completion established.
- **Next:** Suggested: clarify the custody tradeoff and concrete edge cases before advancing the design.

#### [#8782 — Lightning destination in outgoing payment events](https://github.com/fedimint/fedimint/pull/8782)

- **What was done this week:** A supersession check found the feature absent, followed by a reported rebase resolving gateway API and test-interface drift; focused checks were reported and CI started ([update](https://github.com/fedimint/fedimint/pull/8782#issuecomment-6015809791)).
- **Current status:** Open draft, with captured merge conflicts after that rebase; the reported local checks do not establish current merge readiness.
- **Next:** Suggested: reconcile current conflicts and prepare the feature for formal review.

#### [#8800 — Tolerate pegin monitor reuse race in tests](https://github.com/fedimint/fedimint/pull/8800)

- **What was done this week:** Source analysis found the scheduling-dependent assertion still present and distinguished it from merged wallet API and deposit-marker fixes ([analysis](https://github.com/fedimint/fedimint/pull/8800#issuecomment-6015794645)).
- **Current status:** Open draft; not shown superseded. This was source analysis, not runtime reproduction or formal fix review.
- **Next:** Mark ready when prepared, then obtain formal review of the proposed fix.

#### [#8813 — Lightning route failure details](https://github.com/fedimint/fedimint/pull/8813)

- **What was done this week:** A draft replacement [#9291](https://github.com/fedimint/fedimint/pull/9291) was delivered on current master, with reported fixes and regressions for uncertain LND channel attribution and cancelled-waiter failure retention ([delivery](https://github.com/fedimint/fedimint/pull/8813#issuecomment-6016307314)).
- **Current status:** Original and replacement remain open drafts; original has captured conflicts. Reported engineering checks do not constitute formal draft approval.
- **Next:** Suggested: advance the replacement when ready, retaining its operator-local privacy and persisted-format compatibility caveats.

#### [#8822 — Deterministic repository guardrails](https://github.com/fedimint/fedimint/pull/8822)

- **What was done this week:** A draft replacement [#9290](https://github.com/fedimint/fedimint/pull/9290) carried the guardrails onto current master, preserving newer safeguards and aligning hook generation; local validation and independent engineering review were reported ([delivery](https://github.com/fedimint/fedimint/pull/8822#issuecomment-6016219216)).
- **Current status:** Both remain open drafts; original has captured merge conflicts. Formal review is deferred while draft.
- **Next:** Suggested: advance the replacement for formal review when ready.

#### [#8869 — actions/checkout 7.0.1](https://github.com/fedimint/fedimint/pull/8869)

- **What was done this week:** A requested supply-chain review examined upstream source, bundled JavaScript and dependency metadata, reporting no malicious change or blocking compatibility issue within its stated static-review limits; an approval followed ([review](https://github.com/fedimint/fedimint/pull/8869#pullrequestreview-5428065284)).
- **Current status:** Open, non-draft; approval is not proof of current CI success or merge readiness.
- **Next:** Suggested: verify current required checks and human acceptance before merging.

#### [#8899 — Fedimint relay defaults for Iroh 1.0](https://github.com/fedimint/fedimint/pull/8899)

- **What was done this week:** Comparison found the change still outstanding; draft replacement [#9289](https://github.com/fedimint/fedimint/pull/9289) preserved explicit overrides and connection settings, added networking documentation, and reported engineering review and focused validation ([delivery](https://github.com/fedimint/fedimint/pull/8899#issuecomment-6016144837)).
- **Current status:** Both remain open drafts; original has captured merge conflicts. Full unfiltered tests and live relay/deployment checks were not reported as run.
- **Next:** Suggested: advance the replacement for formal review when ready and verify live relay behavior before deployment.

#### [#8902 — refactor(server): brand aleph node index validation](https://github.com/fedimint/fedimint/pull/8902)

- **What was done this week:** Compared the branded-index design with the existing adapter; the comparison found modest type/provenance clarity but no additional runtime protection, and recommended retaining the simpler adapter ([discussion](https://github.com/fedimint/fedimint/pull/8902#issuecomment-6015967766)).
- **Current status:** Open draft; the design choice remains unresolved.
- **Next:** Maintainer to clarify whether the modest API benefit warrants keeping the proposal or closing it.

#### [#9211 — chore(deps): bump bitcoin-units from 0.1.2 to 0.5.0](https://github.com/fedimint/fedimint/pull/9211)

- **What was done this week:** Clarified that no compatible replacement PR had been delivered: attempted error-type fixes did not compile, and removing the conversion would change the public error API ([follow-up](https://github.com/fedimint/fedimint/pull/9211#issuecomment-5987758096)).
- **Current status:** Open, not draft; a compatible dependency-alignment approach and the outstanding dependency review remain unestablished.
- **Next:** Suggested: establish a compatible approach and finish dependency review before proposing a replacement; the failed approaches do not prove a fix impossible.

#### [#9218 — fix(core): prevent TieredMulti::total_amount overflow](https://github.com/fedimint/fedimint/pull/9218)

- **What was done this week:** Identified why decoder round-trip fuzz targets missed accessor overflow, and proposed a focused target that decodes `TieredMulti<Note>` and calls `total_amount` ([discussion](https://github.com/fedimint/fedimint/pull/9218#issuecomment-6098967665)).
- **Current status:** Open, not draft; the commenter reported a locally type-checked fuzz target but had not submitted it.
- **Next:** Decide whether to add the proposed regression fuzz target after the overflow fix lands.

#### [#9285 — Mint input refund recovery](https://github.com/fedimint/fedimint/pull/9285)

- **What was done this week:** Proposed Mint v2 refund-settlement/retry states; the author reported updates and promised focused regression tests. Review also raised walletv2 encoded-error and consensus compatibility questions ([author update](https://github.com/fedimint/fedimint/pull/9285#issuecomment-6015852930), [review](https://github.com/fedimint/fedimint/pull/9285#pullrequestreview-5421763401)).
- **Current status:** Open, not draft. The review predates the captured head; current resolution of its findings and CI were not verified.
- **Next:** Author's stated next step: focused regression tests and investigation of the pending-transaction-cap alternative; suggested: obtain human compatibility review on the current diff.

#### [#9287 — LNURL improvements](https://github.com/fedimint/fedimint/pull/9287)

- **What was done this week:** Proposed HTTP-client injection, validation, typed errors and optional metadata-hash verification. Review identified additional wallet wire/consensus and mint persistence changes beyond the LNURL scope ([author update](https://github.com/fedimint/fedimint/pull/9287#issuecomment-6015804602), [review](https://github.com/fedimint/fedimint/pull/9287#pullrequestreview-5427948815)).
- **Current status:** Open, not draft; the captured head is newer than the review. Current resolution of compatibility findings and CI were not verified.
- **Next:** Suggested: reconcile the actual diff with the stated scope, verify the historical findings against the current head, and seek human compatibility review.

#### [#9288 — Retire immutable federation names, retain legacy reads](https://github.com/fedimint/fedimint/pull/9288)

- **What was done this week:** Opened an alternative to #8117 that stops setting immutable names during setup, uses Meta-module names and preserves legacy name reads, including dashboard/gateway fallback behavior ([PR](https://github.com/fedimint/fedimint/pull/9288)).
- **Current status:** Open, not draft; mixed-version setup compatibility is not claimed. No formal reviews appear in the captured evidence.
- **Next:** Suggested: review setup compatibility and cached name fallback behavior before deciding on acceptance.

#### [#9289 — Fedimint relays for Iroh 1.x endpoints](https://github.com/fedimint/fedimint/pull/9289)

- **What was done this week:** Opened a replacement for draft #8899 carrying Fedimint-operated relay selection to current master, preserving explicit P2P overrides and current timeouts and adapting the relay tests ([PR](https://github.com/fedimint/fedimint/pull/9289)).
- **Current status:** Open draft; formal review deferred.
- **Next:** Suggested: maintainer to decide when the relay change should leave draft, then review the current implementation.

#### [#9290 — Deterministic repository guardrails](https://github.com/fedimint/fedimint/pull/9290)

- **What was done this week:** Opened the draft replacement for #8822, carrying tracked-YAML validation, actionlint/ShellCheck, Compose checks and watch-API lint enforcement onto current master with compatibility fixes ([PR](https://github.com/fedimint/fedimint/pull/9290)).
- **Current status:** Open draft; captured mergeability reports conflicts. Formal review deferred.
- **Next:** Suggested: resolve current conflicts when advancing the proposal; keep draft until its retained policy choices are ready for review.

#### [#9291 — Lightning route-failure diagnostics](https://github.com/fedimint/fedimint/pull/9291)

- **What was done this week:** Opened a draft replacement for #8813, adapting LND/LDK failure diagnostics to newer payment handling and preserving persisted variant indices and cancellation/completion behavior ([PR](https://github.com/fedimint/fedimint/pull/9291)).
- **Current status:** Open draft; captured mergeability reports conflicts. The proposal documents operator-log privacy and downgrade-compatibility concerns.
- **Next:** Suggested: resolve current conflicts when advancing the proposal, then review persistence and cancellation races before leaving draft.

#### [#9292 — Read-only weekly dev-call agenda drafts](https://github.com/fedimint/fedimint/pull/9292)

- **What was done this week:** Proposed a deterministic, paginated agenda collector and read-only workflow producing Markdown/evidence artifacts, with explicit reporting-window and incomplete-evidence handling ([PR](https://github.com/fedimint/fedimint/pull/9292)).
- **Current status:** Open draft. This is artifact generation only, not completion of #8824's automatic wiki-publication request; publication requires an approved publisher.
- **Next:** Suggested: review the read-only collector for delivery; separately resolve the operator-approved publication path.

#### [#9293 — Direct HTLC/PTLC client APIs](https://github.com/fedimint/fedimint/pull/9293)

- **What was done this week:** Opened a replacement for #8913 carrying direct HTLC/PTLC APIs, CLI commands, documentation and integration coverage, adapting typed CLI errors and current test interfaces ([PR](https://github.com/fedimint/fedimint/pull/9293)).
- **Current status:** Open, not draft; captured mergeability reports conflicts. The PR notes nonblocking follow-ups, including safer CLI input for sensitive claim material.
- **Next:** Suggested: resolve current conflicts and obtain current-head review; consider the documented sensitive-input follow-up.

#### [#9297 — Gateway fixes for v0.12.2](https://github.com/fedimint/fedimint/pull/9297)

- **What was done this week:** Proposed the v0.12 backport and 0.12.2 bump. Release-specific review requested safe handling of already-persisted payment operations during upgrade, with focused regression coverage or an enforceable rollout strategy ([review](https://github.com/fedimint/fedimint/pull/9297#pullrequestreview-5430125741)).
- **Current status:** Open, not draft; changes requested on the captured current head. Clean mergeability does not resolve the acceptance finding.
- **Next:** Establish safe upgrade behavior for existing operations and cover it as requested before re-review.

#### [#9298 — Gateway fixes for v0.11.4](https://github.com/fedimint/fedimint/pull/9298)

- **What was done this week:** Proposed v0.11 Lightning-path backports and a 0.11.4 bump. Release-specific review requested funded-operation reconciliation across admission failures and a regression for fresh versus already-started send budgets ([review](https://github.com/fedimint/fedimint/pull/9298#pullrequestreview-5430126069)).
- **Current status:** Open, not draft; changes requested on the captured current head. The intake-claim fix is intentionally not part of this backport.
- **Next:** Address the two release-specific acceptance items and request re-review.

#### [#9301 — Explicit gateway-capability selection](https://github.com/fedimint/fedimint/pull/9301)

- **What was done this week:** Proposed a unified gateway search using `GatewaySelection::{Send, Receive, Any}` to address #9299 and make capability requirements explicit ([PR](https://github.com/fedimint/fedimint/pull/9301)).
- **Current status:** Open, not draft; no formal reviews appear in the captured evidence. The proposal changes the public selection API.
- **Next:** Suggested: review the API and receive-disabled-gateway behavior, then complete #9299 if verified.

#### [#9302 — Optional Rust allocator and scope review](https://github.com/fedimint/fedimint/pull/9302)

- **What was done this week:** Proposed experimental `rusty_alloc` opt-in. Review found unrelated LNURL, mint recovery/persistence and wallet compatibility changes; discussion distinguished author-reported allocator benchmarks from Fedimint validation ([review](https://github.com/fedimint/fedimint/pull/9302#pullrequestreview-5435895804), [assessment](https://github.com/fedimint/fedimint/pull/9302#issuecomment-6027805713)).
- **Current status:** Open, not draft; changes-requested review is against an older head. The latest author update reports an unpushed LNURL fix, branch conflict markers and several still-unaddressed review points; those local claims are not verified current-head fixes ([update](https://github.com/fedimint/fedimint/pull/9302#issuecomment-6072883219)).
- **Next:** Author's suggested sequence: repair the branch/LNURL code, validate it, then address scope separation, persistence/retry and wallet compatibility coverage; obtain current-head re-review.

#### [#9305 — Encode Mint v2 module instance in ecash](https://github.com/fedimint/fedimint/pull/9305)

- **What was done this week:** Proposed module-instance fields on newly created ecash and receive-side validation, with encoding/legacy-compatibility tests described by the author ([update](https://github.com/fedimint/fedimint/pull/9305#issuecomment-6028085428)).
- **Current status:** Open, not draft; no formal reviews appear in the captured evidence. Compatibility and routing claims remain proposals, not verified completion.
- **Next:** Suggested: review encoded-field compatibility, legacy ecash handling and instance-selection behavior.

#### [#9311 — Handle transaction-builder amount overflow](https://github.com/fedimint/fedimint/pull/9311)

- **What was done this week:** Added a typed overflow error and regression coverage, fixed review findings and simplified the test fixtures. October 12 discussion still requested a smaller isolated test or use of an existing test ([passed re-review](https://github.com/fedimint/fedimint/pull/9311#pullrequestreview-5469661011), [latest feedback](https://github.com/fedimint/fedimint/pull/9311#discussion_r4247423595)).
- **Current status:** Open, not draft. The earlier passing re-review is for the previous head and its approval was dismissed; latest feedback asks for further test simplification. Current CI was not verified.
- **Next:** Simplify/isolate the overflow test as requested, or incorporate the check into an existing test ([alternative](https://github.com/fedimint/fedimint/pull/9311#discussion_r4247437779)), then seek current-head re-review.

#### [#9312 — Remove build-toolchain references from container closures](https://github.com/fedimint/fedimint/pull/9312)

- **What was done this week:** Proposed extra C/C++ toolchain-reference cleanup for container package groups to address reported arm64 image bloat ([author update](https://github.com/fedimint/fedimint/pull/9312#issuecomment-6049904944)).
- **Current status:** Open, not draft; captured mergeability reports conflicts. No formal reviews appear in the captured evidence; claimed image-size/root-cause results were not independently verified.
- **Next:** Suggested: resolve conflicts and validate closure size and runtime dependencies on arm64 before accepting the cleanup.

#### [#9313 — Retry concurrent guardian metadata updates](https://github.com/fedimint/fedimint/pull/9313)

- **What was done this week:** Proposed autocommit retry handling and deterministic conflict regressions instead of panicking on concurrent metadata writes. Discussion questioned the test burden and suggested a broader fallible `commit_tx` API ([PR](https://github.com/fedimint/fedimint/pull/9313), [discussion](https://github.com/fedimint/fedimint/pull/9313#issuecomment-6052767299)).
- **Current status:** Open, not draft; no formal reviews appear in the captured evidence. The narrower fix versus broader database-API direction remains unsettled.
- **Next:** Suggested: agree on the scoped retry fix/test coverage versus a separate fallible-commit API follow-up, then review the implementation.

#### [#9315 — Seek event-log scans past already-ordered events](https://github.com/fedimint/fedimint/pull/9315)

- **What was done this week:** Added seeking scans with periodic full scans. Review caught a deadline reset; the revision added an absolute deadline and regression test, and [re-review confirmed the old blocker resolved](https://github.com/fedimint/fedimint/pull/9315#pullrequestreview-5489983695).
- **Current status:** Open, not draft; current-head approvals recorded. Fresh checks and merge readiness were not verified.
- **Next:** Suggested — verify current checks and remaining merge requirements before landing.

#### [#9318 — Retry a racy devimint invite-code parse](https://github.com/fedimint/fedimint/pull/9318)

- **What was done this week:** Proposed moving invite-code parsing inside the existing retry loop, with a focused retry test, to address CI flake #9309; received [approval](https://github.com/fedimint/fedimint/pull/9318#pullrequestreview-5457701499).
- **Current status:** Open, not draft. A second open proposal, #9320, addresses the same race; neither is shown merged in this capture.
- **Next:** Suggested — choose one proposal for #9309 and verify current checks before landing.

#### [#9320 — Retry invite-code parsing during DKG wait](https://github.com/fedimint/fedimint/pull/9320)

- **What was done this week:** Opened another fix for #9309, moving parsing into `poll_simple` and adding a retry-contract test ([proposal](https://github.com/fedimint/fedimint/pull/9320)).
- **Current status:** Open, not draft; no reviews in the capture. #9318 is another open proposal for the same race.
- **Next:** Suggested — reconcile the two proposals and obtain review/current checks for the chosen fix.

#### [#9323 — Investigate mintv2 recovery across the scan boundary](https://github.com/fedimint/fedimint/pull/9323)

- **What was done this week:** Proposed a regression test for a note minted before the recovery bound and spent afterward; [discussion](https://github.com/fedimint/fedimint/pull/9323#issuecomment-6072434731) explicitly leaves the suspected bug unconfirmed while the test result is pending.
- **Current status:** Open, not draft; no review or confirming test result in the capture.
- **Next:** Report the test result and obtain feedback on recovery-boundary behavior before choosing a fix.

#### [#9325 — Diagnose gateway iroh heap growth](https://github.com/fedimint/fedimint/pull/9325)

- **What was done this week:** Opened a diagnostic proposal adding per-stack dial counters and documenting investigation of DISCO ping state and dual-stack reconnects ([proposal](https://github.com/fedimint/fedimint/pull/9325)). The description explicitly does not establish the cause of memory growth.
- **Current status:** Open, not draft; no reviews in the capture. Description notes in-flight losing dials can be undercounted and no live-gateway observation is available.
- **Next:** The proposal requests deploying the diagnostics on a gateway and comparing stack outcomes with reconnect rates; obtain runtime evidence before attributing the growth to dual dialing.

#### [#9327 — Backport refused-LNv1 refunds to v0.13](https://github.com/fedimint/fedimint/pull/9327)

- **What was done this week:** Opened the v0.13 backport of #9322 and received [passing static review](https://github.com/fedimint/fedimint/pull/9327#pullrequestreview-5472538550) and approval.
- **Current status:** Open, not draft; fresh checks and merge readiness unverified.
- **Next:** Suggested — verify current release-branch checks and remaining merge requirements.

#### [#9329 — Name the peer a stalled DKG is waiting for](https://github.com/fedimint/fedimint/pull/9329)

- **What was done this week:** Routed both DKG rounds through the existing progress-reporting receiver; [review](https://github.com/fedimint/fedimint/pull/9329#pullrequestreview-5473305763) found no actionable issue and emphasized that this adds logs, not a timeout.
- **Current status:** Open, not draft; passing comment-only review, without bot approval because the paths are consensus-critical.
- **Next:** Suggested — obtain human review and verify current checks.

#### [#9332 — Review tracing/OpenTelemetry update compatibility](https://github.com/fedimint/fedimint/pull/9332)

- **What was done this week:** Dependency review [identified a tracer-type incompatibility](https://github.com/fedimint/fedimint/pull/9332#pullrequestreview-5477881363): tracing-opentelemetry 0.34 requires the newer API while the workspace SDK/exporter family remains 0.28. A [replacement #9336](https://github.com/fedimint/fedimint/pull/9332#issuecomment-6094583103) was opened with coherent versions.
- **Current status:** Original and replacement are both open; the original head retains the identified incompatibility. The replacement is not yet shown landed.
- **Next:** Use the compatible replacement path and reconcile the original PR after the replacement's checks/review and disposition.

#### [#9336 — Align the OpenTelemetry family with tracing 0.34](https://github.com/fedimint/fedimint/pull/9336)

- **What was done this week:** Opened a compatible replacement for #9332, aligning API/SDK/exporter dependencies at 0.33.1. The [review roll-up](https://github.com/fedimint/fedimint/pull/9336#issuecomment-6094610413) records passing source/integration review and the description records pinned checks.
- **Current status:** Open, not draft. Operator migration notes cover timeout environment values changing from seconds to milliseconds and schemeless endpoint behavior; fresh CI/merge requirements unverified.
- **Next:** Suggested — review the operator migration notes and verify current checks and remaining review requirements before landing.

#### [#9337 — Add structured Lightning routing-failure diagnostics](https://github.com/fedimint/fedimint/pull/9337)

- **What was done this week:** Proposed structured backend failure details in gateway event logs. [Current-head review](https://github.com/fedimint/fedimint/pull/9337#pullrequestreview-5479016433) also identifies walletv2 changes requiring scrutiny: encoded-error discriminants, consensus-version gating, persisted-state compatibility, upgrade refund state and retry behavior.
- **Current status:** Open, not draft; critical inline feedback applies to the captured head, with no response or resolving revision in the capture.
- **Next:** Address or clarify the compatibility/retry findings and obtain human consensus-path review.

#### [#9340 — Preserve URL credentials, query and fragment during path joining](https://github.com/fedimint/fedimint/pull/9340)

- **What was done this week:** Proposed path-segment mutation and tests for #9339. Review highlighted empty/trailing path-segment semantics; the [reply records preserving them and adding coverage](https://github.com/fedimint/fedimint/pull/9340#discussion_r4239696739).
- **Current status:** Open, not draft; no approval in the capture. The response addresses the warning, but no subsequent confirming review is recorded.
- **Next:** Suggested — re-review the revised path behavior and verify current checks.

#### [#9342 — Size the RocksDB cache to retain index blocks](https://github.com/fedimint/fedimint/pull/9342)

- **What was done this week:** Proposed a 64 MiB default single-shard block cache instead of 2 MiB so large index blocks can remain cached; [review](https://github.com/fedimint/fedimint/pull/9342#pullrequestreview-5490102917) passed with a nonblocking memory/concurrency follow-up.
- **Current status:** Open, not draft; current-head approvals recorded. Reported performance gains and RSS impact were not independently measured; fresh checks unavailable.
- **Next:** Suggested — verify current checks and remaining merge requirements. Review also recommends characterizing warm RSS and concurrency on memory-constrained and multi-database deployments.

### abandoned

#### [#8517 — Fixing panic on recovery](https://github.com/fedimint/fedimint/pull/8517)

- **What was done this week:** The v1 recovery-fix proposal was closed because v2 modules are the future ([closure explanation](https://github.com/fedimint/fedimint/pull/8517#issuecomment-6015371307)).
- **Current status:** Closed unmerged; the proposed v1 implementation did not land. Related issue #8004 was separately resolved on the stated basis that v2 fixes the problem.
- **Next:** None requested for the retired v1 proposal.

#### [#8574 — Gateway without a Lightning node](https://github.com/fedimint/fedimint/pull/8574)

- **What was done this week:** The experiment was explicitly retired as not worth further cycles at present ([explanation](https://github.com/fedimint/fedimint/pull/8574#issuecomment-6015410920)).
- **Current status:** Closed unmerged, still marked draft.
- **Next:** None requested for this experiment.

#### [#8766 — Per-UTXO wallet receive operations](https://github.com/fedimint/fedimint/pull/8766)

- **What was done this week:** The v1 proposal was closed because wallet v1 is now legacy ([explanation](https://github.com/fedimint/fedimint/pull/8766#issuecomment-6015437088)).
- **Current status:** Closed unmerged. Related replacement #8801 is also closed unmerged, not evidence of completion elsewhere.
- **Next:** None requested for the retired v1 work.

#### [#8801 — Per-UTXO wallet receive operations](https://github.com/fedimint/fedimint/pull/8801)

- **What was done this week:** The v1 receive-operation proposal was explicitly retired in favor of v2 ([closure](https://github.com/fedimint/fedimint/pull/8801#issuecomment-6015528240)).
- **Current status:** Closed unmerged, still marked draft; predecessor #8766 is likewise closed unmerged.
- **Next:** None requested for the retired v1 implementation.

#### [#8824 — Read-only maintainer digest](https://github.com/fedimint/fedimint/pull/8824)

- **What was done this week:** The daily proposal was closed and redirected to a Monday weekly agenda/wiki workflow. Phase-one draft [#9292](https://github.com/fedimint/fedimint/pull/9292) was delivered for read-only collection and artifacts ([delivery](https://github.com/fedimint/fedimint/pull/8824#issuecomment-6016382142)).
- **Current status:** Original closed unmerged; replacement remains open draft. Automatic wiki publication was explicitly incomplete, with no schedule activated by the draft.
- **Next:** Confirm an approved durable publication path and maintained milestone/release planning source; suggested: review phase one separately from the still-incomplete wiki requirement.

#### [#8846 — Differential state-convergence fuzzing proof of concept](https://github.com/fedimint/fedimint/pull/8846)

- **What was done this week:** Review argued that a negligible-probability error should remain a panic, then the proposal was closed ([inline feedback](https://github.com/fedimint/fedimint/pull/8846#discussion_r4194923338)).
- **Current status:** Closed unmerged; no completed counterpart established in the captured discussion.
- **Next:** None recorded for this closed proof of concept.

#### [#8897 — Gateway operation-log API and UI](https://github.com/fedimint/fedimint/pull/8897)

- **What was done this week:** The proposal was closed in favor of payment events. Analysis confirmed an existing authenticated cursor-based payment-log API, distinguished polling from live/forward streaming, and noted a pagination regression-test need ([analysis](https://github.com/fedimint/fedimint/pull/8897#issuecomment-6015958991)).
- **Current status:** Closed unmerged; the distinct operation-log UI/API proposal was not shown completed elsewhere. Existing payment-log reads cover a related use case, not the full proposal.
- **Next:** Add pagination coverage before promising lossless backlog catch-up; a direct forward-sync addition needs maintainer confirmation.

#### [#9306 — Walletv2 receive-address reservations](https://github.com/fedimint/fedimint/pull/9306)

- **What was done this week:** Implemented and revised per-operation receive-address reservations and recovery behavior. Maintainer discussion rejected multiple unused addresses because of scanner complexity, bounded address support and integrator burden ([Concept NACK](https://github.com/fedimint/fedimint/pull/9306#issuecomment-6061889845)).
- **Current status:** Closed unmerged October 8. The author explicitly chose to follow walletv2's existing one-unused-address model instead ([closure](https://github.com/fedimint/fedimint/pull/9306#issuecomment-6070350710)).
- **Next:** Use the existing walletv2 model; no continuation of this proposal is stated.

### unimportant

#### [#8683 — Invite-code expiry and user limits](https://github.com/fedimint/fedimint/pull/8683)

- **What was done this week:** A brief invitation to revive the older draft; no implementation or substantive review in the captured window ([comment](https://github.com/fedimint/fedimint/pull/8683#issuecomment-6015417612)).
- **Current status:** Open draft, with captured merge conflicts.
- **Next:** Suggested: clarify whether revival is wanted before resuming work.

#### [#8768 — Optimistic sends and expiration long-polling](https://github.com/fedimint/fedimint/pull/8768)

- **What was done this week:** A brief question about returning to the older work, without captured implementation or substantive review ([comment](https://github.com/fedimint/fedimint/pull/8768#issuecomment-6015456641)).
- **Current status:** Open draft, with captured merge conflicts.
- **Next:** Unknown — needs maintainer clarification on revival.

#### [#8814 — Distilled-diff CI job](https://github.com/fedimint/fedimint/pull/8814)

- **What was done this week:** The older proposal was closed and auto-merge disabled; no substantive in-window discussion or implementation was captured ([PR](https://github.com/fedimint/fedimint/pull/8814)).
- **Current status:** Closed unmerged.
- **Next:** None recorded.

#### [#8817 — serde_with dependency bump](https://github.com/fedimint/fedimint/pull/8817)

- **What was done this week:** The old dependency PR was closed, its branch deleted, and Dependabot posted its routine acknowledgement ([acknowledgement](https://github.com/fedimint/fedimint/pull/8817#issuecomment-6015549021)).
- **Current status:** Closed unmerged.
- **Next:** None recorded for this update.

#### [#8823 — Risk-aware Codex review](https://github.com/fedimint/fedimint/pull/8823)

- **What was done this week:** Only closure of the older draft was captured ([PR](https://github.com/fedimint/fedimint/pull/8823)).
- **Current status:** Closed unmerged, still marked draft; no closure reason established.
- **Next:** None recorded.

#### [#8845 — Lazy memory-database prefix streaming](https://github.com/fedimint/fedimint/pull/8845)

- **What was done this week:** The older proposal was closed and its branch deleted; no substantive in-window discussion or implementation was captured ([PR](https://github.com/fedimint/fedimint/pull/8845)).
- **Current status:** Closed unmerged.
- **Next:** None recorded.

#### [#8912 — chore(client): derive terminal operation states](https://github.com/fedimint/fedimint/pull/8912)

- **What was done this week:** Closed the older derive-macro prototype; no substantive discussion or review was observed in the window.
- **Current status:** Closed without merge.
- **Next:** Unknown — no follow-up was recorded.

#### [#9095 — fix(recurringd): serve recipient invoices only after the offer is final](https://github.com/fedimint/fedimint/pull/9095)

- **What was done this week:** Received a [review reminder](https://github.com/fedimint/fedimint/pull/9095#issuecomment-6038801124); no substantive new progress was observed.
- **Current status:** Open, not draft.
- **Next:** Maintainer review was requested.

#### [#9096 — fix(ln): wait for the offer before recording a recurring receive](https://github.com/fedimint/fedimint/pull/9096)

- **What was done this week:** The branch was force-updated; the captured window contains no accompanying substantive discussion or review.
- **Current status:** Open, not draft.
- **Next:** Suggested: review the current revision; no explicit new next action was recorded.

#### [#9097 — fix(server): drive the p2p send and receive halves concurrently](https://github.com/fedimint/fedimint/pull/9097)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-08T19:40:25Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32820000637)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-09T09:58:25Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9114 — chore(net): tighten iroh keep-alive and idle timeout to 1s/5s](https://github.com/fedimint/fedimint/pull/9114)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-09T13:03:03Z ([#9325](https://github.com/fedimint/fedimint/pull/9325)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-05T17:29:20Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9121 — fix(server): drive p2p I/O concurrently with bounded retirement](https://github.com/fedimint/fedimint/pull/9121)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-08T19:40:25Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32820000741)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; unmerged (no completion inference), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9128 — chore(wallet): replace anyhow with typed errors in the public API (#8821)](https://github.com/fedimint/fedimint/pull/9128)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T12:01:51Z ([#8800](https://github.com/fedimint/fedimint/pull/8800)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-12T17:49:44Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9145 — feat(gateway): Disable Lightning receives](https://github.com/fedimint/fedimint/pull/9145)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T14:12:49Z ([#9299](https://github.com/fedimint/fedimint/issues/9299)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-15T17:18:28Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9168 — fix(devimint): export second LDK port distinctly](https://github.com/fedimint/fedimint/pull/9168)

- **What was done this week:** Moved the existing port-export fix out of draft, received review sign-off, and merged it; no new implementation was observed in the window.
- **Current status:** Merged October 10.
- **Next:** None — merged.

#### [#9180 — chore(deps): bump strum_macros from 0.27.1 to 0.28.0](https://github.com/fedimint/fedimint/pull/9180)

- **What was done this week:** Rebasing, reapproval and merge-queue handling completed the older dependency update; a queue failure was separately tracked in #8995.
- **Current status:** Merged October 5.
- **Next:** None — merged.

#### [#9190 — [Backport releases/v0.12] fix(connectors): preserve reconnect progress across cancellation](https://github.com/fedimint/fedimint/pull/9190)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T14:06:24Z ([#9297](https://github.com/fedimint/fedimint/pull/9297)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-29T19:12:11Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9198 — fix(server): stop the p2p receive half between frames instead of dropping it](https://github.com/fedimint/fedimint/pull/9198)

- **What was done this week:** Queued and merged the previously developed receive-half fix; no substantive new discussion or review was observed in the window.
- **Current status:** Merged October 8.
- **Next:** None — merged; the historical description leaves send-side delivery-policy work outside this change.

#### [#9206 — chore: automatically sync fedimint-priv on tagged releases](https://github.com/fedimint/fedimint/pull/9206)

- **What was done this week:** Converted the existing proposal to draft; no substantive discussion or review was observed.
- **Current status:** Open draft.
- **Next:** Unknown — no new action was recorded.

#### [#9212 — chore(deps): bump jsonrpsee-types from 0.24.9 to 0.26.1](https://github.com/fedimint/fedimint/pull/9212)

- **What was done this week:** The older dependency bump was renamed/branch-updated and closed as [superseded by #9335](https://github.com/fedimint/fedimint/pull/9212#issuecomment-6094431258).
- **Current status:** Closed without merge; the captured replacement #9335 is open, not draft.
- **Next:** Continue evaluation on #9335; its approval is not proof of merge readiness.

#### [#9219 — ci: smoke test Linux bundles on clean Ubuntu runner](https://github.com/fedimint/fedimint/pull/9219)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-09T09:16:58Z ([#9319](https://github.com/fedimint/fedimint/issues/9319)); 2026-10-09T11:09:15Z ([#9324](https://github.com/fedimint/fedimint/pull/9324)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; merged 2026-09-29T19:36:11Z (before this window), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9266 — feature:pending tx cap is an assert! panics instead of erroring](https://github.com/fedimint/fedimint/pull/9266)

- **What was done this week:** Received a [request for another look](https://github.com/fedimint/fedimint/pull/9266#issuecomment-5991946620); the reminder says feedback was addressed but does not establish new implementation activity in the window.
- **Current status:** Open, not draft.
- **Next:** Re-review was requested.

#### [#9271 — feat(cli): add bounded file and stdin secret-input helpers](https://github.com/fedimint/fedimint/pull/9271)

- **What was done this week:** Discussed branch-update handling, received approvals and merged the previously developed secret-input prerequisite; no substantive new implementation or technical review was observed in-window.
- **Current status:** Merged October 8.
- **Next:** None for this prerequisite — merged; callers remain responsible for integrating its input/redaction guards.

#### [#9279 — chore(deps): bump serde_with from 3.23.0 to 3.24.0](https://github.com/fedimint/fedimint/pull/9279)

- **What was done this week:** Reviewed and merged the dependency update; [review](https://github.com/fedimint/fedimint/pull/9279#pullrequestreview-5409570330) found the direct LNURL hex-adapter use unchanged and no compatibility fix required.
- **Current status:** Merged October 5.
- **Next:** None — merged.

#### [#9317 — Bump master to v0.14.0-alpha](https://github.com/fedimint/fedimint/pull/9317)

- **What was done this week:** Opened and [reviewed](https://github.com/fedimint/fedimint/pull/9317#pullrequestreview-5457776452) the routine workspace version bump after the v0.13 release branch was cut.
- **Current status:** Open, not draft; approvals recorded. Timeline records removal from the merge queue October 11 after an earlier entry; fresh checks unavailable.
- **Next:** Suggested — clarify the queue removal and finish normal merge evaluation; the release tracker records this bump as outstanding.

#### [#9330 — Update upload-artifact to 7.0.2](https://github.com/fedimint/fedimint/pull/9330)

- **What was done this week:** Opened the routine Actions patch update and completed [static dependency review](https://github.com/fedimint/fedimint/pull/9330#pullrequestreview-5477818420).
- **Current status:** Open, not draft; approvals recorded, fresh checks unavailable.
- **Next:** Suggested — finish normal CI/merge evaluation.

#### [#9331 — Update download-artifact to 8.0.2](https://github.com/fedimint/fedimint/pull/9331)

- **What was done this week:** Opened the routine Actions patch update; later [completed review](https://github.com/fedimint/fedimint/pull/9331#pullrequestreview-5477818934) superseded the initial incomplete-review comment.
- **Current status:** Open, not draft; approval recorded, fresh checks unavailable.
- **Next:** Suggested — finish normal CI/merge evaluation.

#### [#9333 — Update getrandom dependencies](https://github.com/fedimint/fedimint/pull/9333)

- **What was done this week:** Opened the routine getrandom update and completed [dependency/integration review](https://github.com/fedimint/fedimint/pull/9333#pullrequestreview-5477911828).
- **Current status:** Open, not draft; approval recorded. Later completed review supersedes the initial incomplete-review comment; fresh checks unavailable.
- **Next:** Suggested — finish normal CI/merge evaluation.

#### [#9334 — Update tempfile and transitive dependencies](https://github.com/fedimint/fedimint/pull/9334)

- **What was done this week:** Opened the routine update and completed [dependency/integration review](https://github.com/fedimint/fedimint/pull/9334#pullrequestreview-5477904901).
- **Current status:** Open, not draft; approval recorded, fresh checks unavailable.
- **Next:** Suggested — finish normal CI/merge evaluation.

#### [#9335 — Update jsonrpsee-types](https://github.com/fedimint/fedimint/pull/9335)

- **What was done this week:** Opened the routine dependency update and completed [review](https://github.com/fedimint/fedimint/pull/9335#pullrequestreview-5477927283), which found no required compatibility fix.
- **Current status:** Open, not draft; approval recorded. Later completed review supersedes the initial incomplete-review comment; fresh checks unavailable.
- **Next:** Suggested — finish normal CI/merge evaluation.

#### [#9341 — Bump v0.13 beta.1 to rc.0](https://github.com/fedimint/fedimint/pull/9341)

- **What was done this week:** Opened the version-only release-candidate bump; [static review](https://github.com/fedimint/fedimint/pull/9341#pullrequestreview-5484736618) passed and approval followed.
- **Current status:** Open, not draft; fresh checks and release readiness not verified. The approval supersedes #9319's older checklist wording that one review is needed.
- **Next:** Follow #9319's release process after merge; tagging, release tests and publication remain separate work.

## Issues

### done

#### [#8004 — Reissue on recovery causes panic](https://github.com/fedimint/fedimint/issues/8004)

- **What was done this week:** The maintainer stated that v2 fixes the recovery panic and closed the issue ([resolution](https://github.com/fedimint/fedimint/issues/8004#issuecomment-6015375881)).
- **Current status:** Closed as completed October 6, with an explicit resolution statement.
- **Next:** None — resolved according to the maintainer.

#### [#8995 — CI: repair_wallet mint test intermittently reports wrong used index count](https://github.com/fedimint/fedimint/issues/8995)

- **What was done this week:** Recorded further failures and diagnosed interference from the test's automatic OOB refund; delivered a test-isolation fix in #9284 ([diagnosis](https://github.com/fedimint/fedimint/issues/8995#issuecomment-5998980764)). The original CI interleaving was not deterministically reproduced.
- **Current status:** Closed as completed when #9284 merged October 9.
- **Next:** Monitor trunk for recurrence, as requested in [discussion](https://github.com/fedimint/fedimint/issues/8995#issuecomment-6071311199).

#### [#9300 — Typed LNv2 funding errors](https://github.com/fedimint/fedimint/issues/9300)

- **What was done this week:** Reported loss of structured funding-failure information. #9303 landed a typed insufficient-funds variant carrying requested/available amounts ([issue](https://github.com/fedimint/fedimint/issues/9300), [fix](https://github.com/fedimint/fedimint/pull/9303)).
- **Current status:** Closed as completed after #9303 merged October 7; other string-cause variants listed in the issue remain unchanged by that fix.
- **Next:** None — resolved for the insufficient-balance case.

### updated

#### [#9205 — walletv2 client panics on first start when the address search outlives the db write history](https://github.com/fedimint/fedimint/issues/9205)

- **What was done this week:** Reported a 90-second timeout in the issue's first-address-search regression test during merge-queue CI ([report](https://github.com/fedimint/fedimint/issues/9205#issuecomment-6112263642)); the captured output showed consensus progress before termination, not proof of the original panic repeating.
- **Current status:** Open; the latest report leaves the timeout cause unresolved.
- **Next:** Suggested in discussion: stress-run the regression in its nextest environment and determine whether it is progressing but waiting too long for `wallet.receive()`.

#### [#9263 — CI: Upgrade Tests cancelled during v0.10.1 upgrade setup on master and merge queue](https://github.com/fedimint/fedimint/issues/9263)

- **What was done this week:** Rechecked public logs, queue timelines and workflow settings, identifying correlated interruptions across runner-name groups while excluding several simple timeout/concurrency explanations ([diagnosis](https://github.com/fedimint/fedimint/issues/9263#issuecomment-5998569890)).
- **Current status:** Open; interruptions are confirmed, but neither their initiator nor a repository fix is established. A common cause with #9264 is not proven.
- **Next:** Runner operator to correlate sanitized listener/controller/service events for the recorded September 29 interruption windows, verifying host mapping and distinguishing cancellation from process/service shutdown.

#### [#9264 — CI: merge-queue wasm cross-compile canceled during actions/checkout](https://github.com/fedimint/fedimint/issues/9264)

- **What was done this week:** Established from public evidence that the WASM build never started: checkout was interrupted before compilation, and later queue removal cannot explain the initial interruption ([diagnosis](https://github.com/fedimint/fedimint/issues/9264#issuecomment-5998571984)).
- **Current status:** Open; no cancellation initiator or justified repository fix is identified.
- **Next:** Runner operator to inspect sanitized events around September 29, 23:47:02–08 UTC and compare with #9263, without assuming a shared host or root cause.

#### [#9282 — CI: guardian_metadata_test flakes with LNv2 over iroh during shutdown](https://github.com/fedimint/fedimint/issues/9282)

- **What was done this week:** Filed a concrete merge-queue failure report: `guardian_metadata_test` failed during shutdown, with Iroh endpoint-drop errors and an LND-gateway Tokio runtime-drop panic ([report](https://github.com/fedimint/fedimint/issues/9282)).
- **Current status:** Open; no fix or confirmed root cause is recorded. This is distinct from the externally interrupted runs investigated in #9263/#9264.
- **Next:** Suggested: isolate shutdown ordering and identify which reported error causes the test's failure before proposing a fix.

#### [#9299 — Public receive-capable gateway selection](https://github.com/fedimint/fedimint/issues/9299)

- **What was done this week:** Reported that the public selector can choose a receive-disabled gateway even when an enabled one exists; linked implementation #9301 introduces explicit capability selection ([issue](https://github.com/fedimint/fedimint/issues/9299), [PR](https://github.com/fedimint/fedimint/pull/9301)).
- **Current status:** Open; #9301 is also open in the captured evidence.
- **Next:** Suggested: review and complete #9301, then verify the reported receive-selection case.

#### [#9309 — Walletv2 gateway-liquidity invite-code CI flake](https://github.com/fedimint/fedimint/issues/9309)

- **What was done this week:** Recorded a merge-queue liquidity-test setup failure parsing a generated invite code, with run/job evidence, and linked proposed fixes #9318/#9320. The report explicitly lacked evidence to attribute it to queued #9307 ([issue](https://github.com/fedimint/fedimint/issues/9309)).
- **Current status:** Open; linked #9318 and #9320 are also open and unmerged in the retained October 12 snapshots.
- **Next:** Suggested: review/validate the linked fix proposals against the setup failure before resolving the issue.

#### [#9310 — Transaction-builder arithmetic overflow](https://github.com/fedimint/fedimint/issues/9310)

- **What was done this week:** Reported ignored checked-add failures that can leave incomplete input/output/fee totals, and linked typed-error fix #9311 ([issue](https://github.com/fedimint/fedimint/issues/9310), [fix](https://github.com/fedimint/fedimint/pull/9311)).
- **Current status:** Open; #9311 is also open, with test-simplification discussion continuing October 12.
- **Next:** Complete the reviewed overflow fix and verify the issue before closure.

#### [#9319 — Release v0.13](https://github.com/fedimint/fedimint/issues/9319)

- **What was done this week:** Opened the release tracker. Its updated checklist records beta.0 and beta.1 publication, the Linux smoke-test fix/backport, all 24 beta.1 assets, the 13-version compatibility matrix and 84 upgrade jobs, and 79 published crates ([tracker](https://github.com/fedimint/fedimint/issues/9319)).
- **Current status:** Open; rc.0 bump #9341 is also open. The checklist still requests release notes/operator guidance, downstream compatibility confirmation and backport triage. Its request for an approving review on #9341 is stale relative to that PR's captured October 11 approval.
- **Next:** Complete remaining release preparation, then merge the rc.0 bump and perform the listed tagging, release-build, compatibility/upgrade-test and publishing steps.

#### [#9328 — Backport refused-LNv1 refunds after automatic failure](https://github.com/fedimint/fedimint/issues/9328)

- **What was done this week:** Created a follow-up requesting a manual backport of #9322 after the [v0.12 cherry-pick failed](https://github.com/fedimint/fedimint/pull/9322#issuecomment-6084447774).
- **Current status:** Open; no discussion or completed v0.12 counterpart in this capture. #9327 targets v0.13, not this failed branch.
- **Next:** Open the requested v0.12 backport with conflicts resolved.

#### [#9339 — SafeUrl path joining corrupts credentials and drops URL components](https://github.com/fedimint/fedimint/issues/9339)

- **What was done this week:** Reported `join_path` re-parsing redacted display output and losing query/fragment data, with a proposed path-mutation approach; linked implementation #9340 was opened ([report](https://github.com/fedimint/fedimint/issues/9339)).
- **Current status:** Open; #9340 is also open, so resolution is not yet established.
- **Next:** Review and complete #9340, then verify resolution of the reported behavior.

### abandoned

#### [#4691 — Refactoring ideas](https://github.com/fedimint/fedimint/issues/4691)

- **What was done this week:** A contributor offered to reorganize CLI options; the maintainer declined revival because the issue is stale ([discussion](https://github.com/fedimint/fedimint/issues/4691#issuecomment-6091870442)).
- **Current status:** Closed October 10 without evidence that the proposed refactor was completed; the explicit stale-work explanation outweighs the generic completed state reason.
- **Next:** None requested; the proposal was retired.

#### [#9101 — Walletv2 receive should reserve a fresh address and return a stable operation](https://github.com/fedimint/fedimint/issues/9101)

- **What was done this week:** Discussed the proposed reservation API and its implementation in #9306. The proposal received a [concept NACK](https://github.com/fedimint/fedimint/pull/9306#issuecomment-6061889845) over scanner complexity, the small address limit, and integrator interaction.
- **Current status:** Closed as not planned; #9306 was closed without merge. The author explicitly withdrew both and chose to follow walletv2's existing one-unused-address model ([closure explanation](https://github.com/fedimint/fedimint/pull/9306#issuecomment-6070350710)).
- **Next:** The SDK will follow the existing walletv2 model: one unused address, with a receive operation created after payment discovery.

### unimportant

#### [#9074 — CI: devimint_cli_test_single times out with LNv2 over iroh](https://github.com/fedimint/fedimint/issues/9074)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-05T16:10:32Z ([#9282](https://github.com/fedimint/fedimint/issues/9282)). No target implementation or resolution is inferred from a reference.
- **Current status:** Open, in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9098 — Allow transaction finalization to enforce an atomic maximum net debit](https://github.com/fedimint/fedimint/issues/9098)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T18:50:51Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32628405011)). No target implementation or resolution is inferred from a reference.
- **Current status:** Open, in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9099 — Mint input refund recovery can terminate without restoring recoverable notes](https://github.com/fedimint/fedimint/issues/9099)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T23:52:52Z ([#444](https://github.com/fedimint/fedimint-sdk/pull/444)); 2026-10-07T20:02:50Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32722276854)); 2026-10-07T23:50:38Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32735269367)); 2026-10-09T16:49:18Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32893347106)). No target implementation or resolution is inferred from a reference.
- **Current status:** Open, in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9124 — lnv2 client: no way to pay an invoice under terms the caller already checked](https://github.com/fedimint/fedimint/issues/9124)

- **What was done this week:** Reference-only activity in the consulted target sources: 2026-10-06T18:50:51Z ([commit reference](https://api.github.com/repos/fedimint/fedimint/issues/events/32628404935)). No target implementation or resolution is inferred from a reference.
- **Current status:** Closed; recorded state reason `completed` (not independent proof of resolution), in the retained October 12 detail snapshot.
- **Next:** Unknown — needs maintainer clarification; the reference events establish no new action or owner.

#### [#9259 — CI: macOS workspaceBuild runs out of disk while archiving target.tar.zst](https://github.com/fedimint/fedimint/issues/9259)

- **What was done this week:** Received a [brief suggestion to look at Gradient](https://github.com/fedimint/fedimint/issues/9259#issuecomment-6036791591), without diagnosis or a demonstrated fix.
- **Current status:** Open.
- **Next:** Unknown — no actionable investigation plan was established this week.
