# Week summary: 4 October, 2026

- Repository: [fedimint/fedimint](https://github.com/fedimint/fedimint)
- Activity window (UTC): 2026-09-27T08:00:00Z <= time < 2026-10-05T00:00:00Z
- Lookback: 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- Generated (UTC): 2026-10-06T04:50:42Z
- Current status checked (UTC): 2026-10-06T04:40:26Z–2026-10-06T04:43:03Z.
- Coverage: 14 issues and 87 PRs with observed activity, including older items and metadata-only changes. The all-state inventory contained 9,143 unique items across 92 pages; 101 candidates received complete timeline/discussion inspection and PR review/comment/commit collection (463 collections, 465 pages). Items last updated before the start and items first created at or after the endpoint were excluded; no upper update-time cutoff was used.
- Limitations: deleted/inaccessible activity, full edit history, and force-pushed-away commits cannot be recovered. Current edited text does not establish historical wording, and commit author/committer dates were not treated as push times. Current statuses and next steps can reflect later developments, explicitly distinguished below. GitHub returned unknown mergeability for all 26 currently open PRs; approvals and recorded checks are not assertions of merge readiness.

## Overview

- **Main progress:** 51 PRs merged during the window. The largest group extracted inline Rust modules and tests into standalone files (#9222–#9258), followed by the enforcing lint (#9221). Other merged work improved walletv2 first-start handling and regression coverage, gateway-liquidity test sequencing, clean-runner release smoke tests, CLI feature gating, dependency maintenance, and documentation.
- **Ongoing work:** CLI input improvements were split into a shared helper and four component PRs (#9271–#9275); the requested order is to merge #9271 first. Older metadata, wallet, gateway, and Lightning work received renewed updates or review, with compatibility, reliability, and acceptance decisions still outstanding.
- **Main blockers / next actions:** Review revised heads rather than inheriting stale verdicts; resolve current CI failures and maintainer design decisions. Recurrent wallet/mint/Iroh test failures, macOS disk pressure, and interrupted runner jobs remain separately tracked. The nixpkgs refresh (#9276) landed, but affected PRs still need current-head checks.
- **Current snapshot, not window totals:** The 87 active PRs are now 57 merged, 26 open, and 4 closed without merging; the 14 active issues are 11 open and 3 closed. Later merges and investigations are identified in their entries.

## Pull requests

### [#8117 — Retire immutable metadata and federation names](https://github.com/fedimint/fedimint/pull/8117)

- **What was done this week:** Updated the branch and received a new [review](https://github.com/fedimint/fedimint/pull/8117#pullrequestreview-5362723869) identifying compatibility and naming-workflow corrections.
- **Current status:** Open, not draft; changes requested. Flake self-check fails; mergeability is unknown.
- **Next:** Address setup compatibility, existing-name preservation, gateway naming, and CLI documentation before re-review.

### [#8334 — Client metadata refresh fallback](https://github.com/fedimint/fedimint/pull/8334)

- **What was done this week:** Updated the branch and received a [review requesting changes](https://github.com/fedimint/fedimint/pull/8334#pullrequestreview-5362466296).
- **Current status:** Open, not draft; acceptance findings remain unresolved. Flake self-check fails; mergeability is unknown.
- **Next:** Address recovery and acceptance requirements, including appropriate maintainer handling of confidential findings, before re-review.

### [#8452 — External onion-service API support](https://github.com/fedimint/fedimint/pull/8452)

- **What was done this week:** Updated the branch; [review](https://github.com/fedimint/fedimint/pull/8452#pullrequestreview-5361724362) requested test isolation and module-layout corrections.
- **Current status:** Open, not draft; the recorded changes-requested review predates the revised head, whose commit message reports both corrections addressed. Flake self-check fails; mergeability is unknown.
- **Next:** Suggested: re-review the revised head to confirm both corrections satisfy the earlier requests.

### [#8800 — Stabilize wallet deposit-monitor reuse tests](https://github.com/fedimint/fedimint/pull/8800)

- **What was done this week:** Rebased and extended the test-only repair after another CI recurrence; the [update](https://github.com/fedimint/fedimint/pull/8800#issuecomment-5882409462) reports successful compilation but no full runtime test.
- **Current status:** Open draft; review required. Flake self-check fails; mergeability is unknown.
- **Next:** Suggested: validate the runtime scenario under CI-like conditions and finish review before marking ready.

### [#8801 — Track wallet receives as per-UTXO operations](https://github.com/fedimint/fedimint/pull/8801)

- **What was done this week:** The branch was updated on September 30; no new substantive review or discussion was observed in the window.
- **Current status:** Open draft; review required. Flake self-check fails; mergeability is unknown. Earlier validation comments predate this branch update.
- **Next:** Suggested: validate and review the updated head before advancing the draft.

### [#8913 — Direct HTLC/PTLC API](https://github.com/fedimint/fedimint/pull/8913)

- **What was done this week:** Discussion led to separate component-scoped CLI-input improvements in #9271–#9275; the [delivery summary](https://github.com/fedimint/fedimint/pull/8913#issuecomment-5957556632) distinguishes those changes from this feature branch.
- **Current status:** Open, not draft; review required. The feature's own input-handling follow-up remains outstanding and markdown-link-check fails; mergeability is unknown.
- **Next:** Apply the shared input helper to this feature, fix the documentation check, and obtain re-review.

### [#9015 — Mint configuration validation](https://github.com/fedimint/fedimint/pull/9015)

- **What was done this week:** Updated the branch; [review](https://github.com/fedimint/fedimint/pull/9015#pullrequestreview-5361229573) requested moving new regression tests into standalone files and keeping compatibility claims appropriately scoped.
- **Current status:** Open, not draft; review required, with comment-only feedback rather than approval. Flake self-check fails; mergeability is unknown.
- **Next:** Make the requested test-layout correction and seek re-review.

### [#9018 — Gateway payout connectivity errors](https://github.com/fedimint/fedimint/pull/9018)

- **What was done this week:** Updated the branch and received a new [changes-requested review](https://github.com/fedimint/fedimint/pull/9018#pullrequestreview-5361098167) covering reliability, test determinism, and acceptance requirements.
- **Current status:** Open, not draft; changes requested. Flake self-check fails; mergeability is unknown.
- **Next:** Address review findings and arrange appropriate maintainer disposition of confidential acceptance concerns before re-review.

### [#9034 — Esplora update and package-submission RPC](https://github.com/fedimint/fedimint/pull/9034)

- **What was done this week:** [Closed on October 2](https://github.com/fedimint/fedimint/pull/9034#issuecomment-5952839430) because the work was not needed at present.
- **Current status:** Closed without merging.
- **Next:** None currently planned; any renewed proposal needs a fresh compatibility review.

### [#9154 — Poll preimage decryption status](https://github.com/fedimint/fedimint/pull/9154)

- **What was done this week:** Updated the incoming-payment change and received a [review requesting bounded retries, regression coverage, and explicit acceptance of the polling design](https://github.com/fedimint/fedimint/pull/9154#pullrequestreview-5360645999).
- **Current status:** Open, not draft; changes requested. The current head also has a failing Flake self-check.
- **Next:** Address the review's reliability and test requirements and document the accepted waiting strategy before re-review.

### [#9156 — Propagate buffered Bitcoin encoding errors](https://github.com/fedimint/fedimint/pull/9156)

- **What was done this week:** Marked ready, received [independent review](https://github.com/fedimint/fedimint/pull/9156#issuecomment-5878142651), and merged September 29. The fix improves writer-error reporting without changing successful serialization bytes.
- **Current status:** Merged.
- **Next:** None — merged.

### [#9180 — Update strum_macros to 0.28.0](https://github.com/fedimint/fedimint/pull/9180)

- **What was done this week:** Rebased the dependency update and received a [review with no actionable findings](https://github.com/fedimint/fedimint/pull/9180#issuecomment-5882026376); that review disclosed verification and CI limitations.
- **Current status:** Merged October 5, after the reporting window.
- **Next:** None — merged.

### [#9181 — Update group to 0.14.0](https://github.com/fedimint/fedimint/pull/9181)

- **What was done this week:** Rebased and received a [blocking compatibility review](https://github.com/fedimint/fedimint/pull/9181#pullrequestreview-5346701303), then closed October 2 without merging.
- **Current status:** Closed; the proposed update was incompatible with the existing BLS dependency's trait version.
- **Next:** Suggested: retain the compatible dependency version unless a coordinated migration is proposed and validated.

### [#9182 — Validate Lightning address characters](https://github.com/fedimint/fedimint/pull/9182)

- **What was done this week:** The author [reported an unrelated crates.io index lookup failure in Audit and an inability to rerun it from the fork](https://github.com/fedimint/fedimint/pull/9182#issuecomment-5857653125).
- **Current status:** Open, not draft; approved, but Audit still reports failure.
- **Next:** Suggested: have a maintainer investigate or rerun Audit before deciding whether to merge.

### [#9190 — Backport reconnect-progress preservation to v0.12](https://github.com/fedimint/fedimint/pull/9190)

- **What was done this week:** Merged the release-branch backport September 29.
- **Current status:** Merged into `releases/v0.12`.
- **Next:** None — merged.

### [#9191 — Finalize gateway peg-outs before sweeping change](https://github.com/fedimint/fedimint/pull/9191)

- **What was done this week:** Received [review of the gateway-liquidity test ordering fix](https://github.com/fedimint/fedimint/pull/9191#issuecomment-5943304975) and merged October 2. Review distinguished this fix from other historical failures in #7476.
- **Current status:** Merged; review noted a nonblocking regression-test improvement.
- **Next:** Suggested follow-up: add the deterministic delayed-broadcast regression recommended in review.

### [#9198 — Coordinate P2P receive-half retirement](https://github.com/fedimint/fedimint/pull/9198)

- **What was done this week:** Discussed whether the added receive-retirement logic is worthwhile. After a [recommendation to defer](https://github.com/fedimint/fedimint/pull/9198#issuecomment-5874511037), the author [argued that DKG supplies the concrete motivation](https://github.com/fedimint/fedimint/pull/9198#issuecomment-5895079857).
- **Current status:** Open, not draft; approved, but the latest discussion still asks for a design decision rather than establishing merge readiness.
- **Next:** Maintainers to decide whether the DKG rationale justifies the added logic; the author offered to close the PR if not.

### [#9202 — Improve deposit-monitor retry handling](https://github.com/fedimint/fedimint/pull/9202)

- **What was done this week:** Improved diagnostics and scope documentation. Following a [request to test the actual monitor](https://github.com/fedimint/fedimint/pull/9202#pullrequestreview-5341996807), the author [reported replacing the earlier test with a monitor-level regression and comparative runs](https://github.com/fedimint/fedimint/pull/9202#issuecomment-5895014466).
- **Current status:** Open, not draft; the recorded changes-requested review predates the latest test revision. Current checks show no failures.
- **Next:** Suggested: re-review the revised monitor regression and confirm that it satisfies the outstanding request.

### [#9203 — Bound hybrid Bitcoin-backend startup probes](https://github.com/fedimint/fedimint/pull/9203)

- **What was done this week:** Revised the startup timeout handling and tests. [Re-review accepted the timeout fix but requested a maintainer policy decision](https://github.com/fedimint/fedimint/pull/9203#pullrequestreview-5356195384); subsequent discussion [linked the alternative #9262](https://github.com/fedimint/fedimint/pull/9203#issuecomment-5896851871) and [reported strengthened test synchronization](https://github.com/fedimint/fedimint/pull/9203#issuecomment-5897130676).
- **Current status:** Open, not draft; changes requested. The availability-versus-backend-identity-validation policy remains unresolved in this PR's discussion.
- **Next:** Maintainers to choose and document the intended policy and clarify whether this PR or #9262 should proceed.

### [#9204 — Shorten the walletv2 first-address transaction](https://github.com/fedimint/fedimint/pull/9204)

- **What was done this week:** Received [review with a nonblocking test-synchronization nit](https://github.com/fedimint/fedimint/pull/9204#issuecomment-5916651874). A requested rebase was delivered as [replacement #9265](https://github.com/fedimint/fedimint/pull/9204#issuecomment-5917130482), because #9215 had already supplied the equivalent production fix. This PR closed October 1.
- **Current status:** Closed without merging; the remaining fixture fix and regression landed through #9265.
- **Next:** None — superseded by the merged repair and test work.

### [#9207 — Remove anyhow from client-linked crates](https://github.com/fedimint/fedimint/pull/9207)

- **What was done this week:** Deleted the merged PR's head branch September 29; no new implementation or review activity was observed in the window.
- **Current status:** Merged September 26, before the reporting window.
- **Next:** None — merged.

### [#9209 — Update backport-action to 4.6.1](https://github.com/fedimint/fedimint/pull/9209)

- **What was done this week:** [Marked superseded by #9277](https://github.com/fedimint/fedimint/pull/9209#issuecomment-5965986685) and closed October 3.
- **Current status:** Closed without merging; replacement #9277 merged after the window on October 5.
- **Next:** None — superseded by the merged replacement.

### [#9210 — Update action-gh-release to 3.0.3](https://github.com/fedimint/fedimint/pull/9210)

- **What was done this week:** Rebased to cover all six release-publication steps, received [independent re-review with no findings](https://github.com/fedimint/fedimint/pull/9210#issuecomment-5901083962), and merged October 2.
- **Current status:** Merged. The retained checks include a failed Flake self-check; approval alone is not represented as a full check pass.
- **Next:** None — merged.

### [#9211 — Update bitcoin-units to 0.5.0](https://github.com/fedimint/fedimint/pull/9211)

- **What was done this week:** A maintainer [requested a compatible replacement if feasible](https://github.com/fedimint/fedimint/pull/9211#issuecomment-5942840535). The [October 2 follow-up](https://github.com/fedimint/fedimint/pull/9211#issuecomment-5943049552) reported unsuccessful compatibility experiments and no replacement PR.
- **Current status:** Open, not draft; changes requested and multiple checks failing. A [post-window October 5 clarification](https://github.com/fedimint/fedimint/pull/9211#issuecomment-5987758096) confirms that no replacement was delivered.
- **Next:** Suggested: establish an API-preserving dependency-alignment approach and complete its review/checks before submitting a replacement; no validated fix is currently identified.

### [#9213 — Smoke-test Linux release bundles before publication](https://github.com/fedimint/fedimint/pull/9213)

- **What was done this week:** A [review comment requested testing away from the Nix builder](https://github.com/fedimint/fedimint/pull/9213#discussion_r4124759115); the [response delivered follow-up #9219](https://github.com/fedimint/fedimint/pull/9213#issuecomment-5874865275).
- **Current status:** Merged September 26, before this window; the clean-runner follow-up #9219 has also merged.
- **Next:** None — the requested follow-up was delivered through #9219.

### [#9215 — Fix walletv2 first-start transaction lifetime](https://github.com/fedimint/fedimint/pull/9215)

- **What was done this week:** Reviewed and merged September 28, supplying the production transaction-lifetime fix also proposed in #9204. A [later comment offered to correct a cross-reference](https://github.com/fedimint/fedimint/pull/9215#issuecomment-5880315338).
- **Current status:** Merged; the separate regression and fixture work also landed in #9265.
- **Next:** Suggested: verify the promised cross-reference correction; no implementation follow-up remains identified here.

### [#9216 — Make interrupted wallet recovery restartable](https://github.com/fedimint/fedimint/pull/9216)

- **What was done this week:** Opened the recovery-resumption fix, requested review, and updated the PR head September 29.
- **Current status:** Open, not draft; review required. Retained checks show no failures, but no substantive review discussion was available.
- **Next:** Suggested: review the recovery change and regression coverage before a merge decision.

### [#9217 — Correct the documented wallet fee-rate multiplier default](https://github.com/fedimint/fedimint/pull/9217)

- **What was done this week:** Opened the documentation correction, received [review confirming the default is 2.0](https://github.com/fedimint/fedimint/pull/9217#issuecomment-5874819781), and merged October 2.
- **Current status:** Merged; this was a documentation-only change.
- **Next:** None — merged.

### [#9218 — Core amount validation](https://github.com/fedimint/fedimint/pull/9218)

- **What was done this week:** Opened the amount-handling change with tests. [Review requested a clear validation contract and maintainer agreement on the public behavior](https://github.com/fedimint/fedimint/pull/9218#pullrequestreview-5346156348).
- **Current status:** Open, not draft; changes requested, with Lint and aggregate PR status failing.
- **Next:** Resolve the validation-contract review and obtain re-review after the behavior and tests are agreed.

### [#9219 — Smoke-test Linux bundles on a clean Ubuntu runner](https://github.com/fedimint/fedimint/pull/9219)

- **What was done this week:** Opened the clean-runner follow-up to #9213, received [approval](https://github.com/fedimint/fedimint/pull/9219#pullrequestreview-5342247505), and merged September 29.
- **Current status:** Merged; Linux bundle publication is gated on the corresponding clean-runner smoke job.
- **Next:** None — merged.

### [#9220 — Remove UniFFI bindings](https://github.com/fedimint/fedimint/pull/9220)

- **What was done this week:** Opened the binding-removal PR, clarified the [ownership/lifetime migration guidance](https://github.com/fedimint/fedimint/pull/9220#issuecomment-5875587764), received [review covering the intentional API removal and compatibility checks](https://github.com/fedimint/fedimint/pull/9220#pullrequestreview-5343654067), and merged September 29.
- **Current status:** Merged; the intentional public feature/API removal targets 0.13, with bindings now owned by fedimint-sdk.
- **Next:** None — merged; downstream users should follow the documented migration guidance.

### [#9221 — Reject inline Rust module bodies in lint](https://github.com/fedimint/fedimint/pull/9221)

- **What was done this week:** Opened and [reviewed the lint rule with an initial migration dependency hold](https://github.com/fedimint/fedimint/pull/9221#issuecomment-5876103919), rebased after the module migrations, and merged October 1.
- **Current status:** Merged. The current description records completion of #9222–#9258 and a zero-offense scan; retained checks still include a failed Flake self-check.
- **Next:** None — merged.

### [#9222 — refactor(devimint): extract version constants tests module](https://github.com/fedimint/fedimint/pull/9222)

- **What was done this week:** Extracted the version-constant tests into a standalone module; review confirmed unchanged assertions and test-only scope.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9223 — refactor(cli): move database tests to standalone module](https://github.com/fedimint/fedimint/pull/9223)

- **What was done this week:** Moved the CLI database test into a standalone module with explicit imports; reviewed and merged.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9224 — refactor(client-module): move oplog tests to standalone module](https://github.com/fedimint/fedimint/pull/9224)

- **What was done this week:** Extracted the four operation-log stream tests, preserving their assertions and private test-only scope.
- **Current status:** Merged on September 28.
- **Next:** None — merged.

### [#9225 — refactor(connectors): extract Iroh tests into standalone module](https://github.com/fedimint/fedimint/pull/9225)

- **What was done this week:** Moved the Iroh connector tests into `iroh/tests.rs`; review confirmed equivalent test bodies and imports.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9226 — refactor(cursed-redb): extract database tests into standalone module](https://github.com/fedimint/fedimint/pull/9226)

- **What was done this week:** Extracted the database tests while preserving their non-Wasm test gate and assertions.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9227 — refactor(derive-secret): extract tests into standalone module](https://github.com/fedimint/fedimint/pull/9227)

- **What was done this week:** Moved the derive-secret tests into `src/tests.rs`, retaining their imports, assertions, and test-only boundary.
- **Current status:** Merged on September 28.
- **Next:** None — merged.

### [#9228 — refactor(gateway-common): extract tests into standalone module](https://github.com/fedimint/fedimint/pull/9228)

- **What was done this week:** Extracted the four node-address tests with explicit parent imports and unchanged assertions.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9229 — refactor(gw-client): extract payment tests into standalone module](https://github.com/fedimint/fedimint/pull/9229)

- **What was done this week:** Moved the payment-validation tests into `pay/tests.rs`, preserving fixtures, assertions, and parent-module access.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9230 — refactor(hkdf): extract public hashes module into standalone file](https://github.com/fedimint/fedimint/pull/9230)

- **What was done this week:** Extracted the public hash reexports into a standalone file, keeping the existing public paths and aliases.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9231 — refactor(lightning): move unit tests into a standalone module](https://github.com/fedimint/fedimint/pull/9231)

- **What was done this week:** Extracted the Lightning crate-root unit tests into `src/tests.rs`; reviewed and merged.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9232 — refactor(ln-server): extract unit tests into standalone module](https://github.com/fedimint/fedimint/pull/9232)

- **What was done this week:** Moved the Lightning server unit tests into a standalone module without changing production code or test behavior.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9233 — refactor(ln-tests): extract migration tests into standalone module](https://github.com/fedimint/fedimint/pull/9233)

- **What was done this week:** Extracted the five Lightning migration tests into a nested module, preserving their existing integration-test target.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9234 — refactor(lnv2-common): move gateway API tests into standalone module](https://github.com/fedimint/fedimint/pull/9234)

- **What was done this week:** Moved gateway API fee tests into `gateway_api/tests.rs` with unchanged test scope and behavior.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9235 — refactor(lnv2-tests): extract database migration tests into a standalone module](https://github.com/fedimint/fedimint/pull/9235)

- **What was done this week:** Extracted the four database migration tests into `tests/db/mod.rs`, preserving names and avoiding an extra Cargo test target.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9236 — refactor(meta-client): extract consensus value tests into standalone module](https://github.com/fedimint/fedimint/pull/9236)

- **What was done this week:** Extracted the two consensus-value formatting tests into a standalone module, retaining their assertions and parent access.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9237 — refactor(meta-common): move tests into a standalone module](https://github.com/fedimint/fedimint/pull/9237)

- **What was done this week:** Moved the five meta-common tests into `src/tests.rs` without changing production code or test scope.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9238 — test(mint): extract migration tests into standalone module](https://github.com/fedimint/fedimint/pull/9238)

- **What was done this week:** Extracted mint migration tests into a nested module, retaining the existing test target, names, and snapshot identifiers.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9239 — refactor(mintv2-tests): extract database migration tests into standalone module](https://github.com/fedimint/fedimint/pull/9239)

- **What was done this week:** Extracted the four mintv2 database migration tests into `tests/db/mod.rs`, preserving fixtures and test discovery.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9240 — refactor(server-ui): move setup tests into standalone module](https://github.com/fedimint/fedimint/pull/9240)

- **What was done this week:** Extracted the four server UI setup tests with explicit imports and unchanged private test-only scope.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9241 — refactor(testing): extract Lightning fake tests into standalone module](https://github.com/fedimint/fedimint/pull/9241)

- **What was done this week:** Moved the Lightning fake's outbound-payment regression test into a standalone module, retaining its behavior.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9242 — refactor(testing-core): extract migration tests into standalone module](https://github.com/fedimint/fedimint/pull/9242)

- **What was done this week:** Extracted client database migration snapshot tests while preserving their module path, fixtures, and assertions.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9243 — refactor(ui-common): extract authentication tests into standalone module](https://github.com/fedimint/fedimint/pull/9243)

- **What was done this week:** Moved the UI authentication test into `src/tests.rs`, retaining the original test-only module boundary.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9244 — refactor(wallet-client): extract unit tests into standalone module](https://github.com/fedimint/fedimint/pull/9244)

- **What was done this week:** Extracted both wallet-client tests with explicit imports, preserving the test-only, non-Wasm gate.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9245 — refactor(wallet-common): extract txoproof tests into standalone module](https://github.com/fedimint/fedimint/pull/9245)

- **What was done this week:** Moved the transaction-output proof test into a standalone module with unchanged imports and assertions.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9246 — refactor(wallet-server): extract inline tests into standalone module](https://github.com/fedimint/fedimint/pull/9246)

- **What was done this week:** Extracted all six wallet-server tests into `src/tests.rs`, preserving their test-only scope and behavior.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9247 — refactor(wallet-tests): extract migration tests into standalone module](https://github.com/fedimint/fedimint/pull/9247)

- **What was done this week:** Extracted wallet migration tests while preserving their integration-test target. A merge-queue macOS artifact-archiving failure was tracked separately in [#9259](https://github.com/fedimint/fedimint/issues/9259).
- **Current status:** Merged on September 30; the separate CI issue remains open.
- **Next:** None for this PR — merged; CI follow-up is tracked in #9259.

### [#9248 — refactor(walletv2-tests): extract database tests into standalone module](https://github.com/fedimint/fedimint/pull/9248)

- **What was done this week:** Extracted the four walletv2 migration tests into `tests/db/mod.rs`, preserving test names, fixtures, and discovery.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9249 — refactor(fedimintd): extract inline test module](https://github.com/fedimint/fedimint/pull/9249)

- **What was done this week:** Extracted the four daemon library tests with corrected explicit imports; review confirmed unchanged assertions.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9250 — refactor(docs): extract inline documentation modules](https://github.com/fedimint/fedimint/pull/9250)

- **What was done this week:** Moved both public architecture documentation modules into separate files, preserving their public paths and included Markdown guides.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9251 — refactor(fountain): extract inline test modules](https://github.com/fedimint/fedimint/pull/9251)

- **What was done this week:** Extracted both fountain test modules with explicit imports, preserving all six tests and conditional compilation.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9252 — refactor(gateway-server): extract inline test modules](https://github.com/fedimint/fedimint/pull/9252)

- **What was done this week:** Extracted Iroh routing and rate-limiter tests into standalone files with unchanged test-only gating and behavior.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9253 — refactor(mint-client): extract inline test modules](https://github.com/fedimint/fedimint/pull/9253)

- **What was done this week:** Extracted mint-client library and CLI tests, preserving their assertions, test gates, and CLI feature boundary.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9254 — refactor(wasm-tests): extract inline faucet and browser test modules](https://github.com/fedimint/fedimint/pull/9254)

- **What was done this week:** Extracted the faucet helper and browser tests; [review](https://github.com/fedimint/fedimint/pull/9254#issuecomment-5879067316) confirmed preserved browser-test configuration and noted browser tests were not run locally.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9255 — refactor(ln-client): extract inline modules into standalone files](https://github.com/fedimint/fedimint/pull/9255)

- **What was done this week:** Extracted compatibility enums and recurring-payment tests, preserving public paths, encodings, and test behavior.
- **Current status:** Merged on September 29.
- **Next:** None — merged.

### [#9256 — refactor(ln-common): move inline modules into standalone files](https://github.com/fedimint/fedimint/pull/9256)

- **What was done this week:** Extracted five Lightning common modules and fixed a documentation-placement nit. A fresh [re-review](https://github.com/fedimint/fedimint/pull/9256#issuecomment-5915506236) confirmed the current diff remained mechanical and approved it.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9257 — refactor(server): extract inline test modules](https://github.com/fedimint/fedimint/pull/9257)

- **What was done this week:** Extracted ten server test modules and adjusted the relocated fixture path. [Reassessment](https://github.com/fedimint/fedimint/pull/9257#issuecomment-5901138331) cleared an earlier review concern and approved the test-only change.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9258 — refactor(core): extract inline modules into standalone files](https://github.com/fedimint/fedimint/pull/9258)

- **What was done this week:** Extracted 17 core modules. [Re-review](https://github.com/fedimint/fedimint/pull/9258#issuecomment-5904619676) confirmed preserved public paths and behavior after rebasing, clearing the earlier review concern.
- **Current status:** Merged on September 30.
- **Next:** None — merged.

### [#9260 — Remove stale audit exceptions](https://github.com/fedimint/fedimint/pull/9260)

- **What was done this week:** Removed two obsolete advisory ignores, received approval, and merged on September 29 ([review discussion](https://github.com/fedimint/fedimint/pull/9260#issuecomment-5889436812)).
- **Current status:** Merged.
- **Next:** None — merged.

### [#9261 — Gate gateway admin wrappers on the CLI feature](https://github.com/fedimint/fedimint/pull/9261)

- **What was done this week:** Revised the warning-cleanup approach to retain private wrappers behind the CLI feature gate; the revised head was reviewed and merged on September 29 ([re-review](https://github.com/fedimint/fedimint/pull/9261#issuecomment-5890082954)).
- **Current status:** Merged.
- **Next:** None — merged.

### [#9262 — Simplify hybrid Bitcoin RPC startup](https://github.com/fedimint/fedimint/pull/9262)

- **What was done this week:** Proposed a startup refactor and updated operator documentation following review. Re-review found the documentation blocker resolved but deliberately withheld formal approval ([re-review](https://github.com/fedimint/fedimint/pull/9262#pullrequestreview-5356990073)).
- **Current status:** Open, not draft; GitHub still reports changes requested from the earlier review, although the later substantive verdict found no remaining findings. Recorded checks include a failure.
- **Next:** Suggested — obtain human compatibility/rollout approval and address or recheck the remaining CI failure; do not treat the comment-only verdict as approval.

### [#9265 — Preserve walletv2 regression tests from #9204](https://github.com/fedimint/fedimint/pull/9265)

- **What was done this week:** Ported the RocksDB fixture-lifetime and first-address-search regression coverage. Discussion distinguished a merge-queue channel-setup timeout from the new regression; the PR merged on October 1 ([CI investigation](https://github.com/fedimint/fedimint/pull/9265#issuecomment-5919578958)).
- **Current status:** Merged; the observed channel-setup stall was not explained by that investigation.
- **Next:** None for this PR — merged. Any further channel-setup investigation is separate from the landed tests.

### [#9266 — Improve walletv2 error handling](https://github.com/fedimint/fedimint/pull/9266)

- **What was done this week:** Opened the error-handling change and received requests for compilation, compatibility, rollout, and test work. The author subsequently reported revisions and requested another review ([author update](https://github.com/fedimint/fedimint/pull/9266#issuecomment-5940257233)).
- **Current status:** Open, not draft; changes requested. The blocking review covers the earlier head, and no review of the revised current head is recorded. No status checks are exposed in the retained current-status response.
- **Next:** Re-review the revised head, verify the reported repairs and focused tests, and settle the explicitly requested compatibility/activation approach.

### [#9267 — Warn on formatted string appends in loops](https://github.com/fedimint/fedimint/pull/9267)

- **What was done this week:** Added an advisory ast-grep rule and fixtures; independent review passed without actionable findings ([review](https://github.com/fedimint/fedimint/pull/9267#issuecomment-5925052347)).
- **Current status:** Open, not draft; approved, but recorded checks include a failure and a cancellation.
- **Next:** Suggested — resolve or recheck unsuccessful checks before normal maintainer merge consideration.

### [#9268 — Prefer less-than comparisons for simple values](https://github.com/fedimint/fedimint/pull/9268)

- **What was done this week:** Added an advisory comparison rule and normalized 36 comparisons across 24 Rust files. Review passed with an optional fixture-coverage suggestion ([review](https://github.com/fedimint/fedimint/pull/9268#issuecomment-5925878669)).
- **Current status:** Open, not draft; approved. A recorded check failed; the fixture suggestion is nonblocking.
- **Next:** Suggested — resolve or recheck CI before merge consideration; extra integer-literal fixtures are optional.

### [#9269 — Make discarded Results explicit](https://github.com/fedimint/fedimint/pull/9269)

- **What was done this week:** Added an advisory lint and replaced twelve implicit Result discards with explicit discards. Review found no behavior change but remained comment-only because consensus-critical paths require human approval ([review follow-up](https://github.com/fedimint/fedimint/pull/9269#issuecomment-5936467767)).
- **Current status:** Open, not draft; review required. Recorded checks include a failure and a cancellation; the test-attribute fixture suggestion is nonblocking.
- **Next:** Obtain human review/approval of the consensus-critical paths and resolve or recheck unsuccessful checks.

### [#9270 — Move the elapsed-time lint to ast-grep](https://github.com/fedimint/fedimint/pull/9270)

- **What was done this week:** Migrated one Semgrep rule while preserving its severity and exclusions; independent review passed, and the PR merged on October 2 ([review](https://github.com/fedimint/fedimint/pull/9270#issuecomment-5936454447)).
- **Current status:** Merged; other Semgrep rules remain outside this change.
- **Next:** None — merged.

### [#9271 — Add shared protected CLI input helpers](https://github.com/fedimint/fedimint/pull/9271)

- **What was done this week:** Opened the shared bounded file/stdin input-helper PR supporting the CLI input work tracked in #8913; requested review.
- **Current status:** Open, not draft; review required. Recorded checks include flake self-check and automated-review failures; no substantive GitHub review is recorded.
- **Next:** Obtain review and merge this shared prerequisite before #9272–#9275, as requested in #8913; recheck CI against the merged nixpkgs refresh in #9276.

### [#9272 — Add protected daemon and recovery inputs](https://github.com/fedimint/fedimint/pull/9272)

- **What was done this week:** Opened the daemon/recovery input changes and tests. A reported flake self-check failure led to the separate nixpkgs-refresh PR #9276, rather than changes to this PR ([follow-up](https://github.com/fedimint/fedimint/pull/9272#issuecomment-5961530823)).
- **Current status:** Open, not draft; review required. Its recorded head still has flake self-check and automated-review failures despite #9276 having merged.
- **Next:** Follow the requested #9271-first merge order, obtain review, and refresh/recheck this PR's CI with the merged dependency fix.

### [#9273 — Add protected gateway CLI inputs](https://github.com/fedimint/fedimint/pull/9273)

- **What was done this week:** Opened gateway CLI and daemon alternatives for sensitive inputs as part of #8913; requested review.
- **Current status:** Open, not draft; review required. Recorded checks include Linux build, flake self-check, automated-review, and aggregate status failures; no substantive GitHub review is recorded.
- **Next:** Follow the requested #9271-first merge order and obtain review. Suggested: investigate the Linux build failure separately from rechecking the flake freshness fix in #9276.

### [#9274 — Add protected inputs to load-test and database tools](https://github.com/fedimint/fedimint/pull/9274)

- **What was done this week:** Opened protected file/stdin input support for the load-test and database tools as part of #8913; requested review.
- **Current status:** Open, not draft; review required. Recorded checks show a flake self-check failure and a cancelled automated review.
- **Next:** Follow the requested #9271-first merge order and obtain review. Suggested: refresh/recheck CI with the merged nixpkgs fix in #9276.

### [#9275 — Add protected client and mint CLI inputs](https://github.com/fedimint/fedimint/pull/9275)

- **What was done this week:** Opened protected file/stdin alternatives for client and mint CLI inputs, using the shared helper in #9271; requested review.
- **Current status:** Open, not draft; review required. Recorded checks include flake self-check and automated-review failures; no substantive GitHub review is recorded.
- **Next:** Follow the requested #9271-first merge order and review the CLI integration. Suggested: refresh/recheck CI with #9276.

### [#9276 — Refresh nixpkgs for the flake self-check](https://github.com/fedimint/fedimint/pull/9276)

- **What was done this week:** Refreshed the root nixpkgs lock input in response to #9272's freshness-check failure, received approval, and merged on October 2.
- **Current status:** Merged.
- **Next:** None for this PR — merged; consuming PRs still need current-head CI verification.

### [#9277 — Update backport-action to 4.7.0](https://github.com/fedimint/fedimint/pull/9277)

- **What was done this week:** Dependabot opened the backport-action update from 4.6.0 to 4.7.0 and requested review.
- **Current status:** Approved and merged on October 5, after the activity window.
- **Next:** None — merged.

### [#9278 — Update three patch dependencies](https://github.com/fedimint/fedimint/pull/9278)

- **What was done this week:** Dependabot opened the grouped patch update for thiserror, tokio-rustls, and tokio-test and requested review.
- **Current status:** Reviewed, approved, and merged on October 5, after the activity window.
- **Next:** None — merged.

### [#9279 — Update serde_with to 3.24.0](https://github.com/fedimint/fedimint/pull/9279)

- **What was done this week:** Dependabot opened the serde_with update from 3.23.0 to 3.24.0 and requested review.
- **Current status:** Approved and merged on October 5, after the activity window.
- **Next:** None — merged.

## Issues

### [#7476 — Flaky gateway liquidity test](https://github.com/fedimint/fedimint/issues/7476)

- **What was done this week:** Further CI recurrences prompted investigation; a [review of the existing repair](https://github.com/fedimint/fedimint/issues/7476#issuecomment-5943077727) identified #9191 as addressing the recent final-sweep failure, not every historical symptom.
- **Current status:** Open; #9191 merged on October 2, but distinct older failures are not established as fixed.
- **Next:** Confirm the affected configurations on the merged repair; retain separate tracking for other failure modes.

### [#8821 — Structured public Rust API errors](https://github.com/fedimint/fedimint/issues/8821)

- **What was done this week:** [Closed on September 29](https://github.com/fedimint/fedimint/issues/8821#issuecomment-5896585690) after the client-side work was judged complete.
- **Current status:** Closed; server-side work was explicitly deferred rather than declared complete.
- **Next:** Create separate, nonurgent server-side tracking as requested in the closing discussion.

### [#8888 — Core amount validation](https://github.com/fedimint/fedimint/issues/8888)

- **What was done this week:** A contributor [offered an implementation approach](https://github.com/fedimint/fedimint/issues/8888#issuecomment-5869473003); related PR #9218 was opened and reviewed.
- **Current status:** Open; #9218 still needs work.
- **Next:** Coordinate the proposed implementation and address the PR's review before seeking closure.

### [#8906 — Payment-fee arithmetic validation](https://github.com/fedimint/fedimint/issues/8906)

- **What was done this week:** A [closing comment](https://github.com/fedimint/fedimint/issues/8906#issuecomment-5895062625) reported that the fix had landed upstream.
- **Current status:** Closed as fixed.
- **Next:** None — resolved.

### [#8968 — Retry failed client-module recovery](https://github.com/fedimint/fedimint/issues/8968)

- **What was done this week:** A contributor [proposed in-process retry](https://github.com/fedimint/fedimint/issues/8968#issuecomment-5868590881) and asked whether it is desired given the existing reopen-to-retry behavior.
- **Current status:** Open; that design question has no later answer in the collected discussion.
- **Next:** Maintainers to clarify whether in-process retry is wanted before implementation proceeds.

### [#8972 — Wallet fee-rate default documentation](https://github.com/fedimint/fedimint/issues/8972)

- **What was done this week:** A contributor took up the documentation correction; linked PR #9217 merged and the issue closed.
- **Current status:** Closed; the documented default now matches the implementation.
- **Next:** None — resolved.

### [#8995 — Flaky mint repair-wallet test](https://github.com/fedimint/fedimint/issues/8995)

- **What was done this week:** Repeated CI failures added evidence for the existing test instability, including a [September 28 report](https://github.com/fedimint/fedimint/issues/8995#issuecomment-5877541997).
- **Current status:** Open. After the window, the October 5 investigation delivered a test-only repair in #9284; that later work is not counted as in-window progress.
- **Next:** Suggested: review #9284 and confirm the affected CI scenarios before closing this issue.

### [#9063 — Walletv2 deposit auto-claim test timeout](https://github.com/fedimint/fedimint/issues/9063)

- **What was done this week:** A [September 28 recurrence](https://github.com/fedimint/fedimint/issues/9063#issuecomment-5880303230) reinforced the existing intermittent timeout diagnosis rather than identifying a regression in the queued refactor.
- **Current status:** Open; no focused fix was established in the latest discussion.
- **Next:** Stress-run the failing walletv2 test with additional receive/claim progress logging, as proposed in the report.

### [#9074 — LNv2/Iroh CLI integration timeout](https://github.com/fedimint/fedimint/issues/9074)

- **What was done this week:** A [September 29 report](https://github.com/fedimint/fedimint/issues/9074#issuecomment-5894986969) recorded another occurrence and distinguished it from the small CLI-feature change being queued.
- **Current status:** Open; intermittent connectivity and client-initialization failures remain under investigation.
- **Next:** Repeat the LNv2/Iroh CLI test under CI-like load and inspect the intermittent endpoint failure, as requested in the report.

### [#9106 — Walletv2 pending-transaction limit handling](https://github.com/fedimint/fedimint/issues/9106)

- **What was done this week:** A contributor [offered to implement the fix](https://github.com/fedimint/fedimint/issues/9106#issuecomment-5920202178); related PR #9266 was opened.
- **Current status:** Open; the PR remains in progress.
- **Next:** Coordinate implementation ownership and complete the PR's outstanding validation and review.

### [#9205 — Walletv2 first-start reliability](https://github.com/fedimint/fedimint/issues/9205)

- **What was done this week:** A [historical investigation](https://github.com/fedimint/fedimint/issues/9205#issuecomment-5874812428) distinguished a longstanding issue and configuration changes from any proven recent regression.
- **Current status:** Open; repair PR #9215 and additional regression coverage in #9265 both merged.
- **Next:** Suggested: confirm issue closure against the landed repair and coverage.

### [#9259 — CI: macOS workspaceBuild runs out of disk while archiving target.tar.zst](https://github.com/fedimint/fedimint/issues/9259)

- **What was done this week:** Reported a macOS merge-queue failure after compilation completed: archiving the reusable Cargo target exhausted disk space ([run](https://github.com/fedimint/fedimint/actions/runs/36552361809)).
- **Current status:** Open; no discussion or resolution recorded. The report proposes more available disk or avoiding an unnecessary full target archive on macOS.
- **Next:** Decide which macOS CI storage/artifact approach to take, preserving the artifact reuse needed by Linux jobs; no owner is recorded.

### [#9263 — Investigate interrupted upgrade and merge-queue jobs](https://github.com/fedimint/fedimint/issues/9263)

- **What was done this week:** Reported upgrade-job interruptions on master and the merge queue, then added another interrupted Linux build as related evidence ([in-window follow-up](https://github.com/fedimint/fedimint/issues/9263#issuecomment-5901390782)).
- **Current status:** Open. An October 5 investigation confirmed interruptions but could not identify their initiator or establish a repository fix; it distinguished correlated runner-name groups from proof of a shared host/root cause ([latest investigation](https://github.com/fedimint/fedimint/issues/9263#issuecomment-5998569890)).
- **Next:** Runner operator to correlate sanitized runner/controller and service events with the reported interruption windows, verify host mapping, and identify the initiating event.

### [#9264 — Investigate merge-queue checkout interruption](https://github.com/fedimint/fedimint/issues/9264)

- **What was done this week:** Reported a merge-queue WASM job stopping during checkout, before compilation started.
- **Current status:** Open. October 5 follow-up confirmed the checkout interruption, but neither its cause nor a shared cause with #9263 is established ([latest investigation](https://github.com/fedimint/fedimint/issues/9264#issuecomment-5998571984)).
- **Next:** Runner operator to inspect sanitized worker/service events around September 29, 23:47:02–08 UTC and correlate with #9263; no code or action-version fix is justified yet.
