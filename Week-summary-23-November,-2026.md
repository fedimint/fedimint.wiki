# Week summary: 23 November, 2026

- **Repository:** [fedimint/fedimint](https://github.com/fedimint/fedimint)
- **Activity window (UTC):** `2026-11-15T22:00:28Z <= activity < 2026-11-23T14:00:28Z` (half-open).
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-11-23T14:07:55Z.
- **Current status checked (UTC):** 2026-11-23T14:02:35Z through 2026-11-23T14:05:12Z (after the activity window).

## Coverage

Two all-state searches selected recently updated items (`updated:>=2026-11-15T22:00:28Z`), newest first and without an upper cutoff. Each search was capped at 150 items. The report is bounded and does not capture all activity.

- **Pull requests:** 77 discovered, 77 inspected, 77 with observed in-window activity (29 done, 25 updated, 4 abandoned, 19 unimportant), 0 with no observed qualifying activity, 0 uninspected, 0 failed. Search cap not hit.
- **Issues:** 16 discovered, 16 inspected, 16 with observed in-window activity (3 done, 11 updated, 1 abandoned, 1 unimportant), 0 with no observed qualifying activity, 0 uninspected, 0 failed. Search cap not hit.
- **Sources and budget:** Complete timestamped timelines and current item details for inspected candidates. 206 estimated requests charged, 0 retries, and no collection failures or collection-budget stop.
- **Scope limits:** Search indexing delays, deleted or inaccessible events, reference-only activity on older non-updated items, and unavailable edit or push history can cause omissions. Item update times alone and commit author/committer timestamps were not treated as evidence of in-window code changes. No CI checks were collected; this report does not assess merge readiness.
- **References:** 37 additional item numbers in this repository appeared as timeline references, not activity entries.
- **Credits:** Reviewer handles reflect submitted review history visible at the status check. Recorded approvals exclude dismissed approvals and do not imply approval of the current head or readiness to merge.

## Overview

### Main progress

- Client transactions now commit operation starts and their events together ([#9542](https://github.com/fedimint/fedimint/pull/9542)). New integration coverage follows non-primary accounts across Lightning v2 payments, Wallet v2 deposits and withdrawals, and seed recovery ([#9541](https://github.com/fedimint/fedimint/pull/9541)).
- Guardians gained a local relay-only Iroh option ([#9534](https://github.com/fedimint/fedimint/pull/9534)). A CI lint guards against reintroducing browser-incompatible invoice expiry checks ([#9533](https://github.com/fedimint/fedimint/pull/9533)).
- The build dropped `cargo-udeps` and unused nightly-only derive diagnostics ([#9538](https://github.com/fedimint/fedimint/pull/9538)). Failed merge-queue gates now send a Discord alert ([#9559](https://github.com/fedimint/fedimint/pull/9559)).

### Main blockers / next actions

- Review the open mint rebalancing fee fix ([#9567](https://github.com/fedimint/fedimint/pull/9567)) and address the separate client-restart issue affecting seed recovery ([#9554](https://github.com/fedimint/fedimint/issues/9554)).
- The AlephBFT backup-write batching work still needs a maintainer to open or link the upstream change ([#9540](https://github.com/fedimint/fedimint/pull/9540)). Review is requested on the LDK payment-event change, particularly how to handle timeouts without misreporting an in-flight payment ([#9569](https://github.com/fedimint/fedimint/pull/9569)).

## Pull requests

### done

#### [#8442 — fix: atomic event logging in finalize\_and\_submit\_transaction](https://github.com/fedimint/fedimint/pull/8442)

- **Author:** `@elsiribot`.
- **What was done this week:** The atomic event-logging draft was closed in favor of a shared helper that commits transaction submission and start-event logging together.
- **Current status:** Closed without merging; replacement #9542 merged on November 18.
- **Next:** None — merged via #9542.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8442); [2](https://github.com/fedimint/fedimint/pull/8442#issuecomment-6963014533); [3](https://github.com/fedimint/fedimint/pull/9542).

#### [#9021 — chore(deps): bump agrc/create-reminder-action from 1.1.25 to 1.1.27](https://github.com/fedimint/fedimint/pull/9021)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@dpc`, `@elsirion`, `@fedimint-bot`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Refreshed and approved the `agrc/create-reminder-action` bump to 1.1.27, which includes an updated HTTP dependency and a fix for a deprecated action input.
- **Current status:** Merged on November 18.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9021); [2](https://github.com/fedimint/fedimint/pull/9021#pullrequestreview-5942724797); [3](https://github.com/fedimint/fedimint/pull/9021#pullrequestreview-5949548290).

#### [#9022 — chore(deps): bump agrc/reminder-action from 1.0.21 to 1.0.22](https://github.com/fedimint/fedimint/pull/9022)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@elsirion`.
- **Approved by (recorded approvals):** `@elsirion`.
- **What was done this week:** Review documented HTTP-library hardening in `agrc/reminder-action` 1.0.22; the bump was later superseded by the 1.0.23 update.
- **Current status:** Closed without merging; the replacement #9561 merged on November 22.
- **Next:** None — merged via #9561.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9022); [2](https://github.com/fedimint/fedimint/pull/9022#pullrequestreview-5942724521); [3](https://github.com/fedimint/fedimint/pull/9022#issuecomment-7057990007); [4](https://github.com/fedimint/fedimint/pull/9561).

#### [#9290 — ci: rebase deterministic repository guardrails](https://github.com/fedimint/fedimint/pull/9290)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Simplified repository lint guardrails to use standard YAML, Actions and Compose checks instead of a custom validator; also extended an existing Clippy rule across the workspace.
- **Current status:** Reviewed and merged on November 20.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9290); [2](https://github.com/fedimint/fedimint/pull/9290#issuecomment-7027541432); [3](https://github.com/fedimint/fedimint/pull/9290#pullrequestreview-5986322855).

#### [#9354 — feat(ui): show compact guardian availability observations](https://github.com/fedimint/fedimint/pull/9354)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** A maintainer requested screenshots in future admin UI reviews; the response confirmed previews would be kept current and synthetic data labeled.
- **Current status:** The guardian-availability panel had already merged on November 12; no new panel change was reported this week.
- **Next:** Include current screenshots and label data limitations in future admin UI reviews.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9354); [2](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6923703721); [3](https://github.com/fedimint/fedimint/pull/9354#issuecomment-6923844171).

#### [#9365 — fix(gwv2-client): commit incoming starts with their funding operations](https://github.com/fedimint/fedimint/pull/9365)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@elsirion`, `@m1sterc001guy`.
- **Approved by (recorded approvals):** `@elsirion`.
- **What was done this week:** Reviewed and merged a Gateway v2 fix that saves incoming funding and its payment-start event in a single database transaction.
- **Current status:** Merged November 17. The corresponding shared helper later landed in #9542 during the window.
- **Next:** None — merged; the shared refactor landed separately.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9365); [2](https://github.com/fedimint/fedimint/pull/9365#pullrequestreview-5945174583); [3](https://github.com/fedimint/fedimint/pull/9542).

#### [#9369 — fix(gateway): reject overflowing channel amounts](https://github.com/fedimint/fedimint/pull/9369)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@elsirion`, `@m1sterc001guy`.
- **Approved by (recorded approvals):** `@elsirion`, `@m1sterc001guy`.
- **What was done this week:** Reviewed and merged a Gateway fix that rejects channel-opening amounts the selected Lightning backend cannot represent.
- **Current status:** Merged November 17.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9369); [2](https://github.com/fedimint/fedimint/pull/9369#pullrequestreview-5944973184).

#### [#9424 — fix(lnv2): check invoice expiry with the wasm clock](https://github.com/fedimint/fedimint/pull/9424)

- **Author:** `@otech47`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`, `@MrImmortal09`.
- **Approved by (recorded approvals):** `@MrImmortal09`.
- **What was done this week:** Opened a follow-up CI lint to prevent use of the system-clock invoice-expiry helper and replaced remaining gateway uses.
- **Current status:** The browser-compatible LNv2 fix merged November 10, before the window; the CI guard in #9533 merged November 18.
- **Next:** None — fix and guard merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9424); [2](https://github.com/fedimint/fedimint/pull/9424#issuecomment-6924313272); [3](https://github.com/fedimint/fedimint/pull/9533).

#### [#9499 — fix(consensus): store each AlephBFT backup unit once](https://github.com/fedimint/fedimint/pull/9499)

- **Author:** `@maan2003`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`.
- **What was done this week:** Prepared backports of the AlephBFT backup deduplication fix for v0.13 and v0.12.
- **Current status:** The original fix merged November 10, before the window. The v0.12 backport #9536 merged November 17; the v0.13 backport #9535 remains open.
- **Next:** Follow the v0.13 backport to completion.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9499); [2](https://github.com/fedimint/fedimint/pull/9499#issuecomment-6931692856); [3](https://github.com/fedimint/fedimint/pull/9535); [4](https://github.com/fedimint/fedimint/pull/9536).

#### [#9509 — fix: install crypto provider before bitcoind instantiation](https://github.com/fedimint/fedimint/pull/9509)

- **Author:** `@m1sterc001guy`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`, `@fedimint-tau`.
- **What was done this week:** The discussion explained why v0.13 exposed the Bitcoin-backend startup panic and led to a backport that initializes the TLS provider earlier.
- **Current status:** The original fix merged November 12, before the window. The v0.13 backport #9545 merged November 18.
- **Next:** None — fix and backport merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9509); [2](https://github.com/fedimint/fedimint/pull/9509#issuecomment-6924366699); [3](https://github.com/fedimint/fedimint/pull/9509#issuecomment-6972243823); [4](https://github.com/fedimint/fedimint/pull/9545).

#### [#9518 — feat(connectors): let clients turn off direct iroh connections](https://github.com/fedimint/fedimint/pull/9518)

- **Author:** `@maan2003`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@fedimint-tau`.
- **What was done this week:** Discussion requested a guardian-side relay-only option to complement the client option, and the follow-up shipped in #9534.
- **Current status:** The client change merged on November 15 before the window opened; the guardian follow-up merged on November 17 within it.
- **Next:** None — both changes merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9518); [2](https://github.com/fedimint/fedimint/pull/9518#issuecomment-6924277874); [3](https://github.com/fedimint/fedimint/pull/9518#issuecomment-6925423525); [4](https://github.com/fedimint/fedimint/pull/9534).

#### [#9533 — chore(ci): forbid invoice expiry checks using the system clock](https://github.com/fedimint/fedimint/pull/9533)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`, `@elsirion`.
- **Approved by (recorded approvals):** `@dpc`, `@elsirion`.
- **What was done this week:** Added Clippy checks to block system-clock invoice expiry calls in client and server crates, preventing regression of a browser panic.
- **Current status:** Merged. The separate lint follow-up also merged in #9544.
- **Next:** None — the requested follow-up landed separately.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9533); [2](https://github.com/fedimint/fedimint/pull/9533#pullrequestreview-5942751702); [3](https://github.com/fedimint/fedimint/pull/9533#issuecomment-6970674642); [4](https://github.com/fedimint/fedimint/pull/9544).

#### [#9534 — feat(server): expose relay-only Iroh guardian option](https://github.com/fedimint/fedimint/pull/9534)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Added a local opt-in setting that lets guardians use Iroh relays without direct peer connections; the existing default was preserved.
- **Current status:** Merged; no federation-wide configuration change was required.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9534); [2](https://github.com/fedimint/fedimint/pull/9518); [3](https://github.com/fedimint/fedimint/pull/9534#pullrequestreview-5947322022).

#### [#9536 — \[Backport releases/v0.12\] fix(consensus): deduplicate Aleph backups](https://github.com/fedimint/fedimint/pull/9536)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Backported AlephBFT backup deduplication to v0.12 so guardian restarts do not accumulate duplicate backup units.
- **Current status:** Merged to the v0.12 release branch.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9536); [2](https://github.com/fedimint/fedimint/pull/9499); [3](https://github.com/fedimint/fedimint/pull/9536#pullrequestreview-5929611780).

#### [#9538 — chore(build): remove cargo-udeps and unstable derive diagnostics](https://github.com/fedimint/fedimint/pull/9538)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Removed `cargo-udeps` and nightly-only derive diagnostics, and moved existing per-package all-features checks to stable without reducing coverage.
- **Current status:** Merged; unrelated nightly formatting and docs tooling was left alone.
- **Next:** None for this PR — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9538); [2](https://github.com/fedimint/fedimint/issues/9537); [3](https://github.com/fedimint/fedimint/pull/9538#pullrequestreview-5944169079).

#### [#9541 — test: cover non-primary accounts across lnv2, walletv2 and recovery](https://github.com/fedimint/fedimint/pull/9541)

- **Author:** `@joschisan`.
- **Reviewers:** `@fedimint-tau`.
- **Approved by (recorded approvals):** `@fedimint-tau`.
- **What was done this week:** Added Mint V2 integration coverage for secondary accounts across Lightning, on-chain transactions, and seed recovery, plus an `--account` flag on `fedimint-cli info`. Review led to isolating the unpaid test invoice and gating tests that require the newer CLI.
- **Current status:** Merged after follow-up review.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9541); [2](https://github.com/fedimint/fedimint/pull/9541#pullrequestreview-5939753702); [3](https://github.com/fedimint/fedimint/pull/9541#pullrequestreview-5943149808).

#### [#9542 — fix(client): commit transaction starts and events together](https://github.com/fedimint/fedimint/pull/9542)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Made client transaction starts and their start events commit atomically, so a stopped client cannot leave a live operation without its start event.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9542); [2](https://github.com/fedimint/fedimint/pull/9542#pullrequestreview-5950697781).

#### [#9543 — chore(cargo): drop debuginfo from dev and ci builds](https://github.com/fedimint/fedimint/pull/9543)

- **Author:** `@maan2003`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Removed debug line tables from development and CI builds to shrink build artifacts. Backtrace frames lose file and line information; release settings are unchanged.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9543); [2](https://github.com/fedimint/fedimint/pull/9543#pullrequestreview-5951026612).

#### [#9544 — chore(clippy): synchronize method bans](https://github.com/fedimint/fedimint/pull/9544)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Extended Clippy’s WASM guard to cover another system-clock-dependent invoice expiry method and carried the existing watch-channel method ban into the server configuration.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9544); [2](https://github.com/fedimint/fedimint/pull/9544#pullrequestreview-5952416718).

#### [#9545 — \[Backport releases/v0.13\] fix: install crypto provider before Bitcoin backend](https://github.com/fedimint/fedimint/pull/9545)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Backported rustls crypto-provider initialization to v0.13 so it runs before the hybrid Bitcoin backend can contact Esplora over HTTPS.
- **Current status:** Merged into `releases/v0.13`.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9545); [2](https://github.com/fedimint/fedimint/pull/9545#pullrequestreview-5952471624).

#### [#9547 — fix(nixos): allow unset fedimintd overrides](https://github.com/fedimint/fedimint/pull/9547)

- **Author:** `@dpc`.
- **Reviewers:** `@fedimint-tau`.
- **Approved by (recorded approvals):** `@fedimint-tau`.
- **What was done this week:** Fixed NixOS module evaluation with unset nginx TLS overrides and a custom Bitcoin environment. The change preserves nginx’s ACME defaults and allows the custom systemd setting to take effect.
- **Current status:** Merged on mainline and backported to v0.12 and v0.13.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9547); [2](https://github.com/fedimint/fedimint/pull/9547#pullrequestreview-5967539326); [3](https://github.com/fedimint/fedimint/pull/9547#issuecomment-6999700215); [4](https://github.com/fedimint/fedimint/pull/9548); [5](https://github.com/fedimint/fedimint/pull/9549).

#### [#9548 — \[Backport releases/v0.12\] fix(nixos): allow unset fedimintd overrides](https://github.com/fedimint/fedimint/pull/9548)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Backported the `fedimintd` NixOS fix for unset nginx TLS and Bitcoin overrides, with regression tests.
- **Current status:** Merged into `releases/v0.12`.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9548); [2](https://github.com/fedimint/fedimint/pull/9548#pullrequestreview-5969453605); [3](https://github.com/fedimint/fedimint/pull/9547).

#### [#9549 — \[Backport releases/v0.13\] fix(nixos): allow unset fedimintd overrides](https://github.com/fedimint/fedimint/pull/9549)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Backported the `fedimintd` NixOS fix for unset nginx TLS and Bitcoin overrides, with regression tests.
- **Current status:** Merged into `releases/v0.13`.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9549); [2](https://github.com/fedimint/fedimint/pull/9549#pullrequestreview-5969451683); [3](https://github.com/fedimint/fedimint/pull/9547).

#### [#9551 — test(lnv2): extract WalletV2 account checks](https://github.com/fedimint/fedimint/pull/9551)

- **Author:** `@dpc`.
- **Reviewers:** `@fedimint-tau`.
- **Approved by (recorded approvals):** `@fedimint-tau`.
- **What was done this week:** Extracted the Wallet V2 portion of the account integration test into a helper to meet the existing CI complexity ceiling without changing the test’s assertions or order.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9551); [2](https://github.com/fedimint/fedimint/pull/9551#pullrequestreview-5985721843).

#### [#9552 — fix: prevent duplicate Rust formatting in treefmt](https://github.com/fedimint/fedimint/pull/9552)

- **Author:** `@dpc`.
- **Reviewers:** `@fedimint-tau`.
- **Approved by (recorded approvals):** `@fedimint-tau`.
- **What was done this week:** Fixed treefmt’s Rust integration so each selected file is formatted once instead of also being formatted through its parent module.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9552); [2](https://github.com/fedimint/fedimint/pull/9552#pullrequestreview-5986017362).

#### [#9553 — fix(ci): run cargo-crap in GitHub lint](https://github.com/fedimint/fedimint/pull/9553)

- **Author:** `@dpc`.
- **Reviewers:** `@fedimint-tau`.
- **Approved by (recorded approvals):** `@fedimint-tau`.
- **What was done this week:** Added the existing SelfCI `cargo-crap` complexity gate to GitHub’s required lint job for PRs and merge queues.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9553); [2](https://github.com/fedimint/fedimint/pull/9553#pullrequestreview-5986377675).

#### [#9555 — fix: max mint fees instead of hardcoded checks](https://github.com/fedimint/fedimint/pull/9555)

- **Author:** `@m1sterc001guy`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Replaced exact Mint V1 and V2 fee checks with upper bounds. Review led to retaining a 100-msat base-fee ceiling, alongside a 1,000-ppm relative-fee ceiling, and splitting off an existing rebalance bug.
- **Current status:** Merged on mainline. A v0.13 backport was requested and labeled; the retained evidence does not show it landing.
- **Next:** Confirm or complete the v0.13 backport. The separate client fix is proposed in #9567.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9555); [2](https://github.com/fedimint/fedimint/pull/9555#issuecomment-7046933496); [3](https://github.com/fedimint/fedimint/pull/9555#pullrequestreview-5997715128); [4](https://github.com/fedimint/fedimint/pull/9567).

#### [#9559 — ci: notify Discord when the merge queue gate fails](https://github.com/fedimint/fedimint/pull/9559)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Added Discord alerts for failed `Status (MQ)` checks, with a link to the failed check and the run-attempt number. Advisory-only failures do not trigger the alert.
- **Current status:** Merged. The PR did not verify Discord delivery.
- **Next:** Suggested: verify delivery after a qualifying failure.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9559); [2](https://github.com/fedimint/fedimint/pull/9559#pullrequestreview-6000190643).

#### [#9561 — chore(deps): bump agrc/reminder-action from 1.0.21 to 1.0.23](https://github.com/fedimint/fedimint/pull/9561)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Updated the reminder action to 1.0.23. The bundled HTTP client update includes security fixes; reminder behavior, schedule, and permissions are unchanged.
- **Current status:** Merged.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9561); [2](https://github.com/fedimint/fedimint/pull/9561#pullrequestreview-6003208492).

### updated

#### [#8213 — chore(server): finish the p2p session sync migration](https://github.com/fedimint/fedimint/pull/8213)

- **Author:** `@joschisan`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** The server P2P session-sync migration moved out of draft. Source review found that P2P-only catch-up may not recover every valid session outcome.
- **Current status:** Open. The recovery concern is unresolved in the retained discussion; the source review did not run tests.
- **Next:** Retain the API fallback or add bounded P2P recovery, and test offline guardian catch-up.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8213); [2](https://github.com/fedimint/fedimint/pull/8213#pullrequestreview-5921106296).

#### [#8561 — Opt-in Taproot and ROAST Wallets](https://github.com/fedimint/fedimint/pull/8561)

- **Author:** `@m1sterc001guy`.
- **Reviewers:** `@fedimint-bot`, `@fedimint-tau`, `@m1sterc001guy`.
- **What was done this week:** Design feedback proposed simplifying opt-in Taproot/ROAST wallets by tracking signing sessions in consensus, reducing local nonce state, and narrowing the wallet descriptor set.
- **Current status:** Open; the proposed simplifications are review feedback, not landed changes.
- **Next:** Decide which signing and descriptor simplifications to adopt.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8561); [2](https://github.com/fedimint/fedimint/pull/8561#issuecomment-6955868784).

#### [#8869 — chore(deps): bump actions/checkout from 7.0.0 to 7.0.1](https://github.com/fedimint/fedimint/pull/8869)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`, `@fedimint-tau`.
- **What was done this week:** Review recorded approval of the `actions/checkout` 7.0.1 bump after checking the upstream security fixes.
- **Current status:** Open; the recorded approval is not a merge-readiness claim.
- **Next:** Suggested: check merge requirements before landing the bump.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8869); [2](https://github.com/fedimint/fedimint/pull/8869#pullrequestreview-5942724181).

#### [#9013 — fix(gateway): confirm contract before starting LNv1 pay state machine](https://github.com/fedimint/fedimint/pull/9013)

- **Author:** `@vsoons`.
- **What was done this week:** A source recheck found that the draft’s LNv1 contract check is still relevant and that the proposed regression coverage has not been superseded.
- **Current status:** Open draft; the recheck did not build or test it.
- **Next:** Refresh the draft against the current gateway API and payment intake flow, then revalidate.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9013); [2](https://github.com/fedimint/fedimint/pull/9013#issuecomment-6924807379).

#### [#9202 — fix(wallet-client): retry a deposit the Bitcoin backend cannot prove](https://github.com/fedimint/fedimint/pull/9202)

- **Author:** `@Atishyy27`.
- **Reviewers:** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Discussion clarified how the wallet deposit monitor would retry mismatched backend proofs without crashing or prematurely marking a deposit complete. A review recorded approval.
- **Current status:** Open; this addresses the monitor portion of #8976, not the separate deposit state-machine path.
- **Next:** Suggested: resolve the outstanding merge requirements. A timeout for the regression test’s final wait was noted as nonblocking.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9202); [2](https://github.com/fedimint/fedimint/pull/9202#issuecomment-6924806909); [3](https://github.com/fedimint/fedimint/pull/9202#pullrequestreview-5952255549).

#### [#9289 — fix(iroh): use Fedimint relays for Iroh 1.x endpoints](https://github.com/fedimint/fedimint/pull/9289)

- **Author:** `@fedimint-tau`.
- **What was done this week:** The Fedimint-operated Iroh 1.x relay defaults were rebased and moved out of draft; lint, WASM and the relay-selection tests passed.
- **Current status:** Open; live relay connectivity was not tested.
- **Next:** Review the default and override behavior. Suggested: verify live relay connectivity.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9289); [2](https://github.com/fedimint/fedimint/pull/9289#issuecomment-7026759872).

#### [#9291 — feat(gateway): rebase Lightning route failure diagnostics](https://github.com/fedimint/fedimint/pull/9291)

- **Author:** `@fedimint-tau`.
- **What was done this week:** A local rebase of the Lightning route diagnostics was held back after independent review found a privacy concern in client-facing debug output. Discussion identified overlap with older diagnostics PRs.
- **Current status:** Open draft; the local rebase was not pushed.
- **Next:** Decide whether to redact client-facing diagnostics while retaining operator detail, then add regression coverage before publishing the rebase.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9291); [2](https://github.com/fedimint/fedimint/pull/9291#issuecomment-7027697481).

#### [#9305 — Feature:Encode module instance in Mint v2 ecash](https://github.com/fedimint/fedimint/pull/9305)

- **Author:** `@nzubepolycap-hub`.
- **What was done this week:** Discussion separated this proposal’s explicit Mint v2 module-instance ID from the existing amount-unit tags in #9102.
- **Current status:** Open; the discussion identified overlap but did not establish that the same change had already landed.
- **Next:** Decide whether to add the explicit module-instance ID.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9305); [2](https://github.com/fedimint/fedimint/pull/9305#issuecomment-6924840801).

#### [#9435 — fix(recurringd): reject LNURL invoice amounts outside the advertised range](https://github.com/fedimint/fedimint/pull/9435)

- **Author:** `@amartya1523`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** A static review found no blockers in recurringd’s check that invoice requests match the range it advertises.
- **Current status:** Open. Existing unit tests cover range boundaries; the review noted they do not verify that the HTTP callback invokes the check.
- **Next:** Reviewer suggestion: add an HTTP-level test for the LNURL error response.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9435); [2](https://github.com/fedimint/fedimint/pull/9435#pullrequestreview-5952664613).

#### [#9436 — fix(mintv2-client): reject e-cash notes of denominations the federation does not issue](https://github.com/fedimint/fedimint/pull/9436)

- **Author:** `@amartya1523`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **What was done this week:** Expanded Mint v2 receive validation to check note signatures as well as denominations before creating a reissue, with focused regression coverage.
- **Current status:** Open; focused Mint v2 tests passed according to the update, but it did not report a completed workspace test run.
- **Next:** Suggested: verify the latest revision and complete the broader checks.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9436); [2](https://github.com/fedimint/fedimint/pull/9436#issuecomment-6926498045).

#### [#9459 — \[Backport releases/v0.12\] fix(mint-client): extend the slice recovery gap window from the newest used index](https://github.com/fedimint/fedimint/pull/9459)

- **Author:** `@amartya1523`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@fedimint-tau`.
- **What was done this week:** The v0.12 backport of a slice-recovery fix received an approval and auto-merge was enabled.
- **Current status:** Open with auto-merge enabled; it has not landed on v0.12.
- **Next:** Await the backport’s merge outcome.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9459); [2](https://github.com/fedimint/fedimint/pull/9459#pullrequestreview-5913755135).

#### [#9475 — chore(core): replace vendored format\_hex with hex-conservative](https://github.com/fedimint/fedimint/pull/9475)

- **Author:** `@Christopherdominic`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **What was done this week:** Review confirmed the move to `hex-conservative` preserves formatting precision in Mint and derive-secret. Fork workflow runs were approved to start.
- **Current status:** Open with auto-merge enabled; workflow approval is not a passing CI result.
- **Next:** Await CI and the merge outcome.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9475); [2](https://github.com/fedimint/fedimint/pull/9475#pullrequestreview-5913506348); [3](https://github.com/fedimint/fedimint/pull/9475#issuecomment-6903232123).

#### [#9488 — feat(lnv2,walletv2): count each guardian's settled volume](https://github.com/fedimint/fedimint/pull/9488)

- **Author:** `@maan2003`.
- **Reviewers:** `@elsiribot`, `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsiribot`.
- **What was done this week:** Clarified that guardian volume totals use reproducible block windows, fixed a Wallet v2 test race, and updated volume tests for the account-aware client API.
- **Current status:** Open. The author reports focused tests passed on the rebased revision; the earlier approval was recorded on a different revision.
- **Next:** Suggested: verify CI and review the current revision.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9488); [2](https://github.com/fedimint/fedimint/pull/9488#issuecomment-6984974195); [3](https://github.com/fedimint/fedimint/pull/9488#issuecomment-6985315423); [4](https://github.com/fedimint/fedimint/pull/9488#issuecomment-6986755839).

#### [#9519 — fix(ci): use job token for Codex reviews](https://github.com/fedimint/fedimint/pull/9519)

- **Author:** `@fedimint-tau`.
- **What was done this week:** Discussion deferred a decision on using the GitHub Actions job token to fix Codex review authentication.
- **Current status:** Open; maintainers want input from `elsirion` before choosing a path.
- **Next:** Get `elsirion`’s decision on how to proceed.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9519); [2](https://github.com/fedimint/fedimint/pull/9519#issuecomment-7087310189).

#### [#9523 — fix(ln-client): keep asking the gateway for the preimage after a restart](https://github.com/fedimint/fedimint/pull/9523)

- **Author:** `@LakshyaBagani`.
- **Reviewers:** `@Christopherdominic`.
- **What was done this week:** Review of LNv1 preimage polling after restart found overly frequent retries for unreachable gateways. The author switched to networking backoff and added regression coverage.
- **Current status:** Open; the author requested another look at the retry changes.
- **Next:** Review the updated retry and error-handling tests.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9523); [2](https://github.com/fedimint/fedimint/pull/9523#pullrequestreview-5917720189); [3](https://github.com/fedimint/fedimint/pull/9523#issuecomment-7039241145); [4](https://github.com/fedimint/fedimint/pull/9523#issuecomment-7039329966).

#### [#9532 — CI: guardian\_metadata\_test flakes with LNv2 over iroh during shutdown](https://github.com/fedimint/fedimint/pull/9532)

- **Author:** `@afurious`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** Opened a gateway and Iroh shutdown fix for the LNv2 guardian-metadata test flake. Review identified problems with runtime ownership, shutdown sequencing, and test setup.
- **Current status:** Open; the captured head is the revision reviewed with blockers.
- **Next:** Make the daemon own a bounded shutdown join, allow Iroh endpoints to finish closing, and fix the gateway accessor and runtime test setup before rerunning the flaky test.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9532); [2](https://github.com/fedimint/fedimint/pull/9532#pullrequestreview-5952747751); [3](https://github.com/fedimint/fedimint/issues/9282).

#### [#9535 — \[Backport releases/v0.13\] fix(consensus): deduplicate Aleph backups](https://github.com/fedimint/fedimint/pull/9535)

- **Author:** `@fedimint-tau`.
- **Reviewers:** `@dpc`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Opened and reviewed the v0.13 backport of AlephBFT backup deduplication to curb restart memory growth during stalled consensus.
- **Current status:** Open with a recorded approval; current merge readiness was not established.
- **Next:** Suggested: confirm release-branch checks and merge the backport when ready.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9535); [2](https://github.com/fedimint/fedimint/pull/9499); [3](https://github.com/fedimint/fedimint/pull/9535#pullrequestreview-5929269656).

#### [#9539 — perf(rocksdb): recycle WAL files and flush less often](https://github.com/fedimint/fedimint/pull/9539)

- **Author:** `@maan2003`.
- **What was done this week:** Opened a draft to reduce guardian disk writes by recycling RocksDB write-ahead logs, enlarging the write buffer, and flushing before checkpoints. The author reported 74% fewer idle device writes in their test.
- **Current status:** Open draft. The crash-recovery check did not simulate power loss, and the proposal changes how recovery handles log corruption.
- **Next:** Suggested: review recovery behavior and validate the disk-write trade-off before taking the draft forward.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9539).

#### [#9540 — perf(consensus): store a round's AlephBFT units in one backup write](https://github.com/fedimint/fedimint/pull/9540)

- **Author:** `@maan2003`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **What was done this week:** Proposed batching a round’s AlephBFT backup writes into a single commit. Discussion separated the expected reduction in syncs from the reduction in bytes written, and an earlier revision received source review.
- **Current status:** Open. The PR depends on an AlephBFT branch rather than a released crate; the discussion did not identify an upstream batching PR.
- **Next:** A Fedimint AlephBFT maintainer should open the upstream PR against the intended release branch and link it here.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9540); [2](https://github.com/fedimint/fedimint/pull/9540#issuecomment-6946929330); [3](https://github.com/fedimint/fedimint/pull/9540#pullrequestreview-5937790450); [4](https://github.com/fedimint/fedimint/pull/9540#issuecomment-7000362307).

#### [#9550 — chore(deps): bump iroh-next to 1.4.2](https://github.com/fedimint/fedimint/pull/9550)

- **Author:** `@maan2003`.
- **Reviewers:** `@dpc`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`.
- **What was done this week:** Proposed updating the Iroh libraries linked into Fedimint to 1.4.2 for relay security and robustness fixes. The update does not cover separately operated relays or the legacy Iroh dependency.
- **Current status:** Open after recorded approvals and merge-queue removals; the retained timeline does not establish why the last attempt ended.
- **Next:** Suggested: check the latest merge-queue result before retrying.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9550); [2](https://github.com/fedimint/fedimint/pull/9550#pullrequestreview-5969901606).

#### [#9557 — fix(devimint): wait for the gateway Lightning public key](https://github.com/fedimint/fedimint/pull/9557)

- **Author:** `@fedimint-tau`.
- **What was done this week:** Proposed making Devimint wait for the gateway’s Lightning public key during startup instead of failing immediately when Lightning is not yet connected. The retry is bounded and still rejects malformed results.
- **Current status:** Open; no submitted review is visible in the retained timeline.
- **Next:** Suggested: review the retry and rerun the affected integration test.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9557).

#### [#9558 — fix(deps): update audited transitive dependencies](https://github.com/fedimint/fedimint/pull/9558)

- **Author:** `@fedimint-tau`.
- **What was done this week:** Proposed targeted lockfile updates for four transitive dependencies to clear one vulnerability report and three unsoundness warnings without changing audit policy.
- **Current status:** Open. The PR notes that other findings will still fail the Daily audit.
- **Next:** Review the lockfile update and address remaining findings through separate dependency migrations.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9558).

#### [#9564 — chore(deps): bump tower-http from 0.6.8 to 0.7.1](https://github.com/fedimint/fedimint/pull/9564)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** Proposed updating direct `tower-http` users to 0.7.1. Source review found that the current wildcard CORS rules no longer emit CORS-specific `Vary` headers, while their allow rules stay the same.
- **Current status:** Open. The source review did not build or run the services.
- **Next:** Suggested: verify the header behavior on the affected services.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9564); [2](https://github.com/fedimint/fedimint/pull/9564#pullrequestreview-6003367252).

#### [#9567 — fix(mintv2-client): count input fee of notes pulled in by rebalance](https://github.com/fedimint/fedimint/pull/9567)

- **Author:** `@Jean-Regis-M`.
- **What was done this week:** Proposed fixing a Mint V2 transaction-building panic by charging the input fee for notes used during change rebalancing.
- **Current status:** Open. An automated review summary reported no code findings; the retained timeline shows no submitted maintainer review.
- **Next:** Suggested: review the fee-accounting change and its regression coverage.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9567); [2](https://github.com/fedimint/fedimint/pull/9567#issuecomment-7067581008); [3](https://github.com/fedimint/fedimint/issues/9556).

#### [#9569 — fix(lightning): wait for the payment event in LDK pay\_offer](https://github.com/fedimint/fedimint/pull/9569)

- **Author:** `@LakshyaBagani`.
- **What was done this week:** Proposed replacing LDK’s BOLT12 payment polling with a terminal-event wait and making concurrent payments for the same offer wait on an async lock rather than panic.
- **Current status:** Open; the author requested review. The proposal deliberately leaves wall-clock timeouts out of both payment paths.
- **Next:** Review the event and locking change, and discuss whether a timeout is safe for a payment that may still settle.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9569); [2](https://github.com/fedimint/fedimint/pull/9569#issuecomment-7082372046); [3](https://github.com/fedimint/fedimint/issues/8971).

### abandoned

#### [#8765 — feat(lnv2): cache gateways for synchronous selection](https://github.com/fedimint/fedimint/pull/8765)

- **Author:** `@joschisan`.
- **What was done this week:** The draft to cache LNv2 gateways for synchronous selection was closed.
- **Current status:** Closed without merging; the author said they were not pursuing it in its current form.
- **Next:** Revisit in a fresh PR if synchronous gateway selection becomes a priority.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8765); [2](https://github.com/fedimint/fedimint/pull/8765#issuecomment-6917187002).

#### [#8768 — perf(lnv2): long-poll outgoing contract expiration and send optimistically](https://github.com/fedimint/fedimint/pull/8768)

- **Author:** `@joschisan`.
- **What was done this week:** The draft to reduce LNv2 payment latency with optimistic sending and long-polling was closed after drifting from `master`.
- **Current status:** Closed without merging.
- **Next:** Revisit in a fresh PR if outgoing-contract expiration latency becomes a problem.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8768); [2](https://github.com/fedimint/fedimint/pull/8768#issuecomment-6917131734).

#### [#8899 — fix(iroh): point iroh 1.0 endpoints at Fedimint relays](https://github.com/fedimint/fedimint/pull/8899)

- **Author:** `@elsiribot`.
- **What was done this week:** The original draft to use Fedimint relays for Iroh 1.x closed with a link to replacement #9289.
- **Current status:** Closed without merging; #9289 is open, so the relay change has not landed through that replacement.
- **Next:** Continue review in #9289.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8899); [2](https://github.com/fedimint/fedimint/pull/8899#issuecomment-7026430339); [3](https://github.com/fedimint/fedimint/pull/9289).

#### [#9292 — ci: add read-only weekly dev-call agenda drafts](https://github.com/fedimint/fedimint/pull/9292)

- **Author:** `@fedimint-tau`.
- **What was done this week:** The read-only dev-call agenda draft was closed after discussion of what the weekly summaries already cover.
- **Current status:** Closed without merging; the summaries cover the retrospective, not the proposed forward-looking agenda artifact.
- **Next:** No current request for the separate workflow was identified.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9292); [2](https://github.com/fedimint/fedimint/pull/9292#issuecomment-7026691036); [3](https://github.com/fedimint/fedimint/pull/9292#issuecomment-7026811098).

### unimportant

#### [#8982 — fix(lnurl): verify invoice amount matches requested amount](https://github.com/fedimint/fedimint/pull/8982)

- **Author:** `@joschisan`.
- **Reviewers:** `@m1sterc001guy`.
- **Approved by (recorded approvals):** `@m1sterc001guy`.
- **What was done this week:** Deleted the branch for the previously merged LNURL invoice-amount check.
- **Current status:** Already merged on August 10; no new implementation work was observed.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/8982).

#### [#9018 — gateway: classify federation connectivity payout failures](https://github.com/fedimint/fedimint/pull/9018)

- **Author:** `@dpc`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** The discussion arranged a review reminder for the gateway payout-error classification change.
- **Current status:** Open; no new technical feedback or code progress was observed.
- **Next:** Review the proposed error classification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9018); [2](https://github.com/fedimint/fedimint/pull/9018#issuecomment-6964712172); [3](https://github.com/fedimint/fedimint/pull/9018#issuecomment-6964812452).

#### [#9043 — feat(server): only create aleph bft units when there is work to do](https://github.com/fedimint/fedimint/pull/9043)

- **Author:** `@joschisan`.
- **Reviewers:** `@fedimint-bot`, `@fedimint-tau`.
- **What was done this week:** The discussion arranged follow-up reminders for the proposal to produce AlephBFT units only when there is work.
- **Current status:** Open; the PR discussion recorded no new technical finding.
- **Next:** Unknown — needs maintainer clarification.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9043); [2](https://github.com/fedimint/fedimint/pull/9043#issuecomment-6929154909); [3](https://github.com/fedimint/fedimint/pull/9043#issuecomment-6929269356).

#### [#9084 — feat(ci): publish fedimintd:latest on stable releases](https://github.com/fedimint/fedimint/pull/9084)

- **Author:** `@joschisan`.
- **Reviewers:** `@fedimint-bot`.
- **Approved by (recorded approvals):** `@fedimint-bot`.
- **What was done this week:** Deleted the branch for the previously merged stable-release `fedimintd:latest` publishing change.
- **Current status:** Already merged on August 29; no new implementation work was observed.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9084).

#### [#9086 — fix(server): report bitcoind status without a feerate while syncing](https://github.com/fedimint/fedimint/pull/9086)

- **Author:** `@joschisan`.
- **Reviewers:** `@elsirion`, `@fedimint-bot`.
- **Approved by (recorded approvals):** `@elsirion`.
- **What was done this week:** Deleted the branch for the previously merged change to report a syncing Bitcoin backend as reachable even without a fee estimate.
- **Current status:** Already merged on September 7; no new implementation work was observed.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9086).

#### [#9295 — chore(deps): bump iroh-next to 1.3.0](https://github.com/fedimint/fedimint/pull/9295)

- **Author:** `@joschisan`.
- **Reviewers:** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@fedimint-bot`.
- **What was done this week:** Deleted the branch for the previously merged Iroh 1.3.0 upgrade.
- **Current status:** Already merged on October 7; no new implementation work was observed.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9295).

#### [#9314 — perf(server): wake transaction submissions from watch channels](https://github.com/fedimint/fedimint/pull/9314)

- **Author:** `@joschisan`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`.
- **What was done this week:** The already-merged PR’s branch was deleted; no new work was observed.
- **Current status:** Merged before the reporting window.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9314).

#### [#9315 — perf(eventlog): seek the ordering scan past already-ordered events](https://github.com/fedimint/fedimint/pull/9315)

- **Author:** `@joschisan`.
- **Reviewers:** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **What was done this week:** The already-merged PR’s branch was deleted; no new work was observed.
- **Current status:** Merged before the reporting window.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9315).

#### [#9330 — chore(deps): bump actions/upload-artifact from 7.0.1 to 7.0.2](https://github.com/fedimint/fedimint/pull/9330)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@elsirion`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`, `@fedimint-bot`, `@fedimint-tau`.
- **What was done this week:** A routine `actions/upload-artifact` patch bump was reviewed; it includes improved retry handling when GitHub rate-limits artifact requests.
- **Current status:** Open; an approval was recorded.
- **Next:** No specific follow-up was recorded.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9330); [2](https://github.com/fedimint/fedimint/pull/9330#pullrequestreview-5942723593).

#### [#9331 — chore(deps): bump actions/download-artifact from 8.0.1 to 8.0.2](https://github.com/fedimint/fedimint/pull/9331)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@dpc`, `@elsirion`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@elsirion`, `@fedimint-tau`.
- **What was done this week:** Reviewed and merged a routine `actions/download-artifact` patch bump with retry-handling and filename-parsing improvements.
- **Current status:** Merged November 18.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9331); [2](https://github.com/fedimint/fedimint/pull/9331#pullrequestreview-5942723852).

#### [#9342 — perf(rocksdb): size the block cache to hold index blocks](https://github.com/fedimint/fedimint/pull/9342)

- **Author:** `@joschisan`.
- **Reviewers:** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@dpc`, `@fedimint-bot`, `@fedimint-tau`.
- **What was done this week:** The already-merged PR’s branch was deleted; no new work was observed.
- **Current status:** Merged before the reporting window.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9342).

#### [#9368 — docs(walletv2): explain why the pending-stack assert is unreachable](https://github.com/fedimint/fedimint/pull/9368)

- **Author:** `@joschisan`.
- **Reviewers:** `@elsirion`, `@fedimint-tau`.
- **Approved by (recorded approvals):** `@elsirion`, `@fedimint-tau`.
- **What was done this week:** The already-merged PR’s branch was deleted; no new work was observed.
- **Current status:** Merged before the reporting window.
- **Next:** None — merged.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9368).

#### [#9391 — feat: ROAST with BIP445](https://github.com/fedimint/fedimint/pull/9391)

- **Author:** `@m1sterc001guy`.
- **What was done this week:** The draft branch for ROAST signing with BIP445 was force-pushed; the timeline does not establish what changed.
- **Current status:** Open draft.
- **Next:** Unknown — no specific next step was recorded.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9391); [2](https://api.github.com/repos/fedimint/fedimint/issues/events/36298006989).

#### [#9483 — fix(client): heal a cached api version set that lacks supported modules](https://github.com/fedimint/fedimint/pull/9483)

- **Author:** `@Atishyy27`.
- **Reviewers:** `@fedimint-bot`.
- **Approved by (recorded approvals):** `@fedimint-bot`.
- **What was done this week:** A maintainer requested review of the API-version cache fix, with attention to unintended effects; no review result was observed this week.
- **Current status:** Open. The proposed fix restores supported modules missing from a client’s cached version set.
- **Next:** Review the cache repair for unintended behavior.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9483); [2](https://github.com/fedimint/fedimint/pull/9483#issuecomment-6904041503).

#### [#9560 — chore(deps): bump softprops/action-gh-release from 3.0.3 to 3.0.4](https://github.com/fedimint/fedimint/pull/9560)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** Opened and source-reviewed a routine release-action dependency bump from 3.0.3 to 3.0.4; the release workflow’s inputs, assets, and permissions stay the same.
- **Current status:** Open.
- **Next:** Suggested: finish the normal dependency review process.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9560); [2](https://github.com/fedimint/fedimint/pull/9560#pullrequestreview-6003214456).

#### [#9562 — chore(deps): bump korthout/backport-action from 4.7.0 to 5.0.0](https://github.com/fedimint/fedimint/pull/9562)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** Proposed updating the Backport Action from 4.7.0 to 5.0.0. Source review found no required workflow changes; no test backport was reported.
- **Current status:** Open.
- **Next:** Suggested: verify with a test backport if needed before merging.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9562); [2](https://github.com/fedimint/fedimint/pull/9562#pullrequestreview-6003335109).

#### [#9563 — chore(deps): bump rustls-webpki from 0.103.16 to 0.103.17 in the patch group](https://github.com/fedimint/fedimint/pull/9563)

- **Author:** `@dependabot[bot]`.
- **Reviewers:** `@fedimint-tau`.
- **What was done this week:** Proposed a `rustls-webpki` patch bump. The reviewer noted new parsing for signed certificate timestamps but no change to Fedimint’s peer certificate pinning.
- **Current status:** Open.
- **Next:** Suggested: finish the normal dependency review process.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9563); [2](https://github.com/fedimint/fedimint/pull/9563#pullrequestreview-6003368898).

#### [#9566 — chore(nix): flake.lock update](https://github.com/fedimint/fedimint/pull/9566)

- **Author:** `@github-actions[bot]`.
- **What was done this week:** Opened the automated weekly update of unpinned Nix flake inputs.
- **Current status:** Open.
- **Next:** Suggested: let the normal lockfile update checks run.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9566).

#### [#9568 — fix(deps): update url to 2.5.9](https://github.com/fedimint/fedimint/pull/9568)

- **Author:** `@fedimint-tau`.
- **What was done this week:** Proposed a lockfile-only update of `url` to 2.5.9 and three transitive dependencies, leaving manifest requirements and audit policy unchanged.
- **Current status:** Open.
- **Next:** Suggested: finish the normal dependency review process.
- **Evidence:** [1](https://github.com/fedimint/fedimint/pull/9568).

## Issues

### done

#### [#3099 — \`modules\_json\` returns wrong config type](https://github.com/fedimint/fedimint/issues/3099)

- **What was done this week:** Triage confirmed that the old RPC returning server consensus configuration had already been removed and its replacement returns the intended client configuration.
- **Current status:** Closed as resolved on November 21.
- **Next:** None — resolved.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/3099); [2](https://github.com/fedimint/fedimint/issues/3099#issuecomment-7066189004); [3](https://github.com/fedimint/fedimint/commit/65fb7d49c1b112bd3dd4f26eca3e9bf696a0480b).

#### [#9193 — New review bot](https://github.com/fedimint/fedimint/issues/9193)

- **What was done this week:** This previously closed thread was used to request Daily CI fixes. Separate PRs were opened for LND readiness and partial cargo-audit remediation.
- **Current status:** The original review-bot test was closed on September 24, before this window. The two new CI fixes remain open, and the audit PR does not resolve all findings.
- **Next:** Continue the CI work in #9557 and #9558, including the remaining compatible dependency upgrade.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9193); [2](https://github.com/fedimint/fedimint/issues/9193#issuecomment-5805794293); [3](https://github.com/fedimint/fedimint/issues/9193#issuecomment-7047817488); [4](https://github.com/fedimint/fedimint/issues/9193#issuecomment-7048085299); [5](https://github.com/fedimint/fedimint/issues/9193#issuecomment-7048278070); [6](https://github.com/fedimint/fedimint/pull/9557); [7](https://github.com/fedimint/fedimint/pull/9558).

#### [#9537 — Get rid of cargo-udeps and nightly toolchains.](https://github.com/fedimint/fedimint/issues/9537)

- **What was done this week:** The agreed removal-only change in #9538 dropped `cargo-udeps` and unstable derive diagnostics and moved the affected checks to the existing stable toolchain.
- **Current status:** The scoped change merged and the issue closed; unrelated nightly formatting and docs tooling was deliberately left alone.
- **Next:** None for the removal-only scope.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9537); [2](https://github.com/fedimint/fedimint/issues/9537#issuecomment-6940013970); [3](https://github.com/fedimint/fedimint/pull/9538).

### updated

#### [#3124 — Guardian "meta" for arbitrary key / value data per guardian](https://github.com/fedimint/fedimint/issues/3124)

- **What was done this week:** Triage found that the signed metadata API lets guardians update connectivity data independently but does not expose the requested profile fields.
- **Current status:** Open; guardian identity metadata is still missing.
- **Next:** Decide whether to extend signed metadata or provide a separate guardian profile.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/3124); [2](https://github.com/fedimint/fedimint/issues/3124#issuecomment-7066182900); [3](https://github.com/fedimint/fedimint/pull/8073).

#### [#3272 — Leave Federation](https://github.com/fedimint/fedimint/issues/3272)

- **What was done this week:** Triage found that the mint has a safe-leave check, but LNv2 does not support it and no client-wide flow was identified.
- **Current status:** Open; the gateway leave command covers a separate use case.
- **Next:** Fill in missing module safety checks and add a client flow that runs them before local data is deleted.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/3272); [2](https://github.com/fedimint/fedimint/issues/3272#issuecomment-7066183380).

#### [#3305 — Make notes per denomination targeted by client configurable](https://github.com/fedimint/fedimint/issues/3305)

- **What was done this week:** Triage narrowed the proposal to client-side denomination targets: Mint v1 and v2 use fixed targets, and the old v1 server cap no longer applies.
- **Current status:** Open; proposals to tune defaults or rebalance timing do not settle configurability.
- **Next:** Decide whether to expose the target as a setting and which mint versions should support it.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/3305); [2](https://github.com/fedimint/fedimint/issues/3305#issuecomment-7066183904).

#### [#9066 — client: expose shutdown() over uniffi so FFI apps can fully shut down before reopening the DB](https://github.com/fedimint/fedimint/issues/9066)

- **What was done this week:** A proposal outlined an awaitable UniFFI shutdown method and a regression test for reopening the same database without a lock race.
- **Current status:** Open; implementation was offered, but none is shown in the retained evidence.
- **Next:** Suggested: expose explicit async shutdown while keeping `Drop` nonblocking, and test that the database reopens after shutdown.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9066); [2](https://github.com/fedimint/fedimint/issues/9066#issuecomment-7017606278).

#### [#9129 — Optional pure-Rust allocator for the same fragmentation reason](https://github.com/fedimint/fedimint/issues/9129)

- **What was done this week:** Discussion proposed comparing a pure-Rust allocator against jemalloc under representative long-running RocksDB workloads.
- **Current status:** Open; no allocator change or benchmark results were reported.
- **Next:** Suggested: compare peak resident memory, fragmentation, and throughput before deciding whether to add the option.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9129); [2](https://github.com/fedimint/fedimint/issues/9129#issuecomment-7017606515).

#### [#9259 — CI: macOS workspaceBuild runs out of disk while archiving target.tar.zst](https://github.com/fedimint/fedimint/issues/9259)

- **What was done this week:** A follow-up proposed comparing arm64 and amd64 Nix image dependency paths for unnecessary build-toolchain references.
- **Current status:** The macOS target-archive disk failure remains open; the discussion did not establish that the image dependency issue caused it.
- **Next:** Suggested: check whether the closure findings apply to the failing macOS build before changing dependencies.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9259); [2](https://github.com/fedimint/fedimint/issues/9259#issuecomment-7017606290).

#### [#9282 — CI: guardian\_metadata\_test flakes with LNv2 over iroh during shutdown](https://github.com/fedimint/fedimint/issues/9282)

- **What was done this week:** Investigation traced the LNv2/Iroh CI flake to gateway runtime teardown and Iroh endpoints closing uncleanly. A fix was proposed in #9532.
- **Current status:** Open; the proposed fix is still under review.
- **Next:** Resolve the shutdown and test issues raised on #9532, then rerun `guardian_metadata_test` with LNv2 over Iroh.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9282); [2](https://github.com/fedimint/fedimint/issues/9282#issuecomment-6917100942); [3](https://github.com/fedimint/fedimint/pull/9532).

#### [#9299 — lnv2 client: no public way to pick a gateway that accepts receives](https://github.com/fedimint/fedimint/issues/9299)

- **What was done this week:** Discussion proposed exposing existing receive-capable gateway selection to LNv2 callers while preserving the selected gateway’s fee context.
- **Current status:** Open; no public API change is shown in the retained evidence.
- **Next:** Suggested: settle the API shape and test gateway ordering, receive support, and list failures.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9299); [2](https://github.com/fedimint/fedimint/issues/9299#issuecomment-7017606305).

#### [#9546 — Add file output for \`fedimint-cli dev decode notes\`](https://github.com/fedimint/fedimint/issues/9546)

- **What was done this week:** An issue proposed optional file output for decoded notes so sensitive JSON does not need to pass through stdout. Discussion identified permission, overwrite, and error-handling requirements.
- **Current status:** Open; implementation was offered, but none is shown in the retained evidence.
- **Next:** Suggested: define file permissions and overwrite behavior, then test file output, the existing stdout default, and write failures.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9546); [2](https://github.com/fedimint/fedimint/issues/9546#issuecomment-7016901006).

#### [#9554 — ClientHandle::restart derives the federation key twice, so notes issued after a restart are missed by seed recovery](https://github.com/fedimint/fedimint/issues/9554)

- **What was done this week:** A report found that restarting a client can derive the federation key twice, causing a later seed recovery to miss notes received after the restart.
- **Current status:** Open; the issue outlines a fix, but no linked patch was observed.
- **Next:** Suggested: preserve the original federation key across restart and add a restart-and-recovery regression test.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9554).

#### [#9556 — mintv2 client: rebalance ignores the input fee of notes it pulls in, can panic the funding assertion](https://github.com/fedimint/fedimint/issues/9556)

- **What was done this week:** A report identified missing input-fee accounting in Mint v2 rebalance; #9567 proposes a targeted fix.
- **Current status:** The issue and the targeted fix are open. The merged mint fee-bounds change in #9555 does not establish that rebalance was fixed.
- **Next:** Review and test the fee-accounting change in #9567.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9556); [2](https://github.com/fedimint/fedimint/pull/9555); [3](https://github.com/fedimint/fedimint/pull/9567).

### abandoned

#### [#3121 — Investigate running some tests on ios simulator / android emulator](https://github.com/fedimint/fedimint/issues/3121)

- **What was done this week:** Triage found that SDK CI tests federation joins on Android and builds an iOS simulator demo, but does not run it.
- **Current status:** The core issue was closed as longstanding on November 21. The iOS runtime gap was not shown to be resolved.
- **Next:** If pursued in the SDK, decide where to run a smoke test that launches the iOS demo and joins a test federation.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/3121); [2](https://github.com/fedimint/fedimint/issues/3121#issuecomment-7066182530); [3](https://github.com/fedimint/fedimint/issues/3121#issuecomment-7069552356).

### unimportant

#### [#9565 — 2 advisory ignore entries no longer match anything (\`quick-xml\` already patched in \`Cargo.lock\`)](https://github.com/fedimint/fedimint/issues/9565)

- **What was done this week:** Filed an audit-config cleanup: two ignore entries reportedly no longer apply because the locked `quick-xml` version is already patched.
- **Current status:** Open; no cleanup patch is shown in the retained evidence.
- **Next:** Suggested: confirm the lockfiles are outside the affected ranges and remove the stale ignores.
- **Evidence:** [1](https://github.com/fedimint/fedimint/issues/9565).
