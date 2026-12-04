# Whistle Quorum — Milestone Technical Comparison

This document provides an immutable, technical before/after comparison for the Whistle Quorum milestone submission.

## 1. Immutable Record

| Role | Commit | Date (local) | Subject |
|---|---|---:|---|
| **Baseline / last pre-milestone rewarded project state** | `b30da1a07ef688924327d7c65a1610322aaa513c` | 2026-10-31 09:25:04 +0700 | Redeploy Whistle Quorum with wallet from D:/Genlayer-project/wallet |
| Intermediate milestone commit (same submission chain, not separately rewarded) | `5b1aba193f7b641ef8fd9f7037990ea8f8a6b404` | 2026-11-17 11:38:14 +0700 | Milestone: case deep links, audit export, and participant dashboard |
| **Final milestone head** | `ee7817751f4154b3acb18e8f8949e7a50da2238e` | 2026-11-17 11:50:18 +0700 | Milestone: end-to-end appeal experience |

**Cumulative comparison (baseline → final milestone head):**  
https://github.com/dhozil/whistle-quorum/compare/b30da1a07ef688924327d7c65a1610322aaa513c...ee7817751f4154b3acb18e8f8949e7a50da2238e?diff=split&w

**Incremental comparison (appeal-only milestone commit):**  
https://github.com/dhozil/whistle-quorum/compare/5b1aba193f7b641ef8fd9f7037990ea8f8a6b404...ee7817751f4154b3acb18e8f8949e7a50da2238e?diff=split&w

## 2. Scope Statement

- **No smart contract changes.** `contracts/whistle_quorum.py` was not modified.
- **No redeploy.** The deployed contract remains `0x49573Abea978E05c9AA2133c27cf1FB456b80792` (GenLayer StudioNet).
- **No mock data introduced.** Frontend continues to read/write on-chain state through `genlayer-js`.
- **Milestone type:** meaningful frontend UX/transparency/participation improvements verifiable by diff and live behavior.

## 3. Diff Summary

```text
README.md                                 |   4 +-
frontend/src/App.tsx                      |  87 ++++++++++++--
frontend/src/components/AccountView.tsx   | 144 ++++++++++++++++++++++
frontend/src/components/DisputeDetail.tsx | 116 ++++++++++++++----
frontend/src/components/Forms.tsx         |  26 +++-
frontend/src/components/TopBar.tsx        |   3 +-
frontend/src/styles.css                   | 192 ++++++++++++++++++++++++++++++
7 files changed, 531 insertions(+), 41 deletions(-)
```

## 4. Before vs After (Technical)

### 4.1 Smart Contract / On-chain

| Area | Before (`b30da1a`) | After (`ee78177`) | Notes |
|---|---|---|---|
| Contract source | `contracts/whistle_quorum.py` as accepted baseline | **Unchanged** | No contract logic changes. |
| Deployment | StudioNet contract `0x49573Abea978E05c9AA2133c27cf1FB456b80792` | **Same contract address** | No redeploy/migration. |
| On-chain methods used by new UI | Existing reads/writes already present | Uses existing methods: `get_stats`, `list_disputes`, `list_matches`, `list_rulebooks`, `get_claimable`, `get_reputation`, `withdraw`, `appeal`, `review_appeal`, `finalize`, `settle` | New frontend features are backed by existing contract capabilities/data. |

### 4.2 App Routing / Deep Links

| Area | Before | After |
|---|---|---|
| URL handling | Hash tabs only (`#desk`, `#matches`, `#rulebooks`, `#guide`) via `tabFromHash` | Hash parser supports tab + case deep link: `#desk/case/<dispute_id>` (URL-encoded dispute ID). |
| Case selection | Local `selectedId` state; first dispute auto-selected; no shareable case URL | Selecting a dispute syncs URL to `#desk/case/...`; opening a deep link selects that case on desk. |
| Shareability | No direct case link action | “Copy link” button in dispute detail copies shareable case URL to clipboard. |

**Affected files:** `frontend/src/App.tsx`, `frontend/src/components/DisputeDetail.tsx`.

### 4.3 Audit / Transparency

| Area | Before | After |
|---|---|---|
| Case audit export | No export action | “Export report” button downloads JSON audit report. |
| Report content | N/A | Includes `exported_at`, `network`, `contract_address`, `dispute`, `match`, `rulebook` (on-chain data already loaded). |
| Evidence visibility | Evidence hashes/URLs visible in UI | Preserved; export makes the same on-chain case data portable for review/audit. |

**Affected files:** `frontend/src/components/DisputeDetail.tsx`.

### 4.4 Participant Dashboard

| Area | Before | After |
|---|---|---|
| Navigation | Tabs: Match desk, Fixtures, Rulebooks, How it works | Adds **My account** tab. |
| Account view | No dedicated participant dashboard; claimable shown in top bar | New `AccountView` shows connected wallet, on-chain reputation (`get_reputation`), claimable (`get_claimable`), withdraw action, and wallet-related case history. |
| Case history | User had to manually find cases in desk | Filters disputes where wallet is filer/respondent/appellant; provides “Open” shortcut to case detail. |

**Affected files:** `frontend/src/App.tsx`, `frontend/src/components/TopBar.tsx`, `frontend/src/components/AccountView.tsx`, `frontend/src/styles.css`.

### 4.5 End-to-End Appeal Experience

| Area | Before | After |
|---|---|---|
| Appeal window visibility | Basic next-move text; appeal deadline logic present | Dedicated appeal banner when `DECIDED`: open/closed status, deadline timestamp, approximate hours left, appeal bond. |
| Verdict comparison | Appeal result message shown, but no structured before/after comparison | Comparison block shows **First-instance decision** vs **Decision on appeal / Final**: outcome, action, confidence, evidence quality, appeal result, final action. |
| Appeal eligibility/action guidance | Appeal button shown for party when open; limited messaging | Clearer next-move guidance for FILED/DECIDED/APPEALED/FINAL/SETTLED; explicit message when connected user is not a party; actions disabled without wallet where appropriate. |
| Appeal form | Basic grounds + URLs form with generic note | Shows known evidence already on record, detects new-URL count, warns if entered URLs are not new before submit (contract still enforces final rule). |

**Affected files:** `frontend/src/components/DisputeDetail.tsx`, `frontend/src/components/Forms.tsx`, `frontend/src/styles.css`.

### 4.6 Docs

| Area | Before | After |
|---|---|---|
| README | Baseline project description; frontend run command used `web` | Updated frontend run command to `frontend` and added milestone capability note. |

**Affected files:** `README.md`.

## 5. Contract Methods / Data Used by New UI

| UI feature | Contract/data used | Purpose |
|---|---|---|
| Deep link case open | Existing `list_disputes` / desk state | Resolve and select specific on-chain dispute by `dispute_id`. |
| Audit export | Dispute/match/rulebook objects already read from contract | Package on-chain record into downloadable JSON. |
| My account reputation | `get_reputation(address)` | Display filed/wins/losses/appeals won/appeals lost. |
| My account claimable | `get_claimable(address)` | Display withdrawable balance. |
| Withdraw | `withdraw()` | Move credited balance to wallet. |
| Case history | `filed_by`, `respondent`, `appealed_by` in dispute records | Identify wallet-related cases. |
| Appeal flow | `appeal`, `review_appeal`, `finalize`, `settle`; dispute fields `status`, `appealed_at`, `appeal_result`, `final_outcome`, `final_action`, `reviewed_at` | Drive end-to-end appeal UX and finalization. |

## 6. Verification Checklist

1. **Diff verification:** open the cumulative compare link and confirm only the 7 files above changed.
2. **No contract diff:** confirm `contracts/whistle_quorum.py` is absent from compare.
3. **Deep link:** open app, select a case, copy link, open in new tab; it should land on the same case.
4. **Audit export:** click “Export report” on a case; JSON should contain contract address, dispute, match, rulebook.
5. **Account dashboard:** connect wallet, open “My account”; verify reputation/claimable/case history render from on-chain data; withdraw button disabled when claimable is zero.
6. **Appeal UX:** on a DECIDED case, confirm appeal window banner and eligibility guidance; on appealed/finalized cases, confirm first-instance vs final comparison is shown.
7. **Build:** `cd frontend && npm run build` passes.

## 7. Non-Changes / Constraints

- No changes to contract settlement/bond logic, consensus logic, or evidence validation rules.
- No new deployment address; same StudioNet contract is used.
- Appeal comparison uses existing on-chain fields; it does not invent off-chain verdict data. Where the contract stores first-instance verdict fields and final appeal fields, UI presents them as-is.
