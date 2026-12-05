# SH1 — Event Naming Standard (Supporting Artifact for D08)

**Artifact ID:** SH1
**Register entry:** supporting-artifacts register — "SH1 | Event Naming Standard | enables 08" (`docs\requirements_and_deliverable_register.md` L67)
**Parent deliverable:** D08 — Event Tracking Plan (`submission\08_event_tracking_plan\event_tracking_plan.xlsx`, Sheet 3 "Naming Standard (SH1)" — this document and that sheet agree exactly)
**Version / Status:** 1.0 — **Complete** *(historical authoring version: 0.1 Draft — awaiting review; all events remain `Proposed`)*
**Date:** 2026-11-25
**Analyst:** Abhishek Pal
**Requirement source:** Assignment brief §12 Work Package F (PDF lines 439–446): "The intern must propose a consistent naming convention. For example: `object_action` or `domain_object_action`. Then apply the same convention consistently. The analyst must explain why the selected convention should be used."
**Consumers:** D08 (event catalogue), D09 (Data Dictionary), D11 (KPI Catalogue), D15 (Developer Analytics Handoff)

---

## 1. Purpose and Scope

SH1 defines the single event-naming convention for the VELOOP analytics event catalogue, as required by Work Package F and by progress tracker Day 14 ("Apply and document event naming standard"; required outputs "08; SH1"). It applies to every event named in the D08 Event Catalogue and to events proposed by upstream specifications (D04, D05, D06, SE1, SE2, SF1, D07, SG1).

Scope boundary: SH1 standardizes **names only**. It does not confirm that any named event exists in production (ASM-008: no internal engineering documentation is available; all events remain Proposed). It does not rename events in protected upstream deliverables; existing conflicting names are preserved and reconciled in D08 Sheet 5 (Naming Reconciliation).

## 2. Selected Convention

**Selected: `object_action` — `snake_case`, past-tense action** (brief's first alternative, PDF L442).

**Justification (required by brief L446):**

1. **Zero-rename compatibility with existing specifications.** Every event name already defined by the project's upstream specifications already conforms to `object_action` in `snake_case` past tense: `user_registered` (D04/DCM-001), `task_viewed`/`task_started`/`task_completed` (D05 §3), `reward_credited`/`reward_pending`/`reward_reversed`/`reward_corrected` (SE2 §3), `withdrawal_requested`/`withdrawal_under_review`/`withdrawal_completed`/`withdrawal_rejected`/`withdrawal_reversed` (SF1 §2–3), `referral_created`/`referral_converted`/`referral_invalidated` (SG1 §3), `exchange_requested`/`exchange_completed` (D06 §5). Adopting `domain_object_action` (e.g. `earning_task_viewed`, `wallet_reward_credited`) would force renames of events defined in reviewed deliverables — a silent harmonization that the project's integrity rules prohibit without explicit, approved reconciliation.
2. **Already the project's documented convention.** D07 §8 (Naming conventions) and SG1 §1.3 already state: event names use the project's `snake_case` past-tense standard. SH1 formalizes what the specifications already practice rather than introducing a second standard.
3. **Domain context is not lost.** The domain/feature context that `domain_object_action` would encode in the name is already carried by structured catalogue fields (Feature, Lifecycle Stage, State/Guard Reference — D08 Sheet 2) and by D04 §2 identity/envelope fields. Encoding it in the name would duplicate that context and lengthen every event name.
4. **Brief compliance.** The brief explicitly offers `object_action` as an acceptable convention (L442). Selecting it satisfies the brief without upstream renaming.

**Rejected alternative — `domain_object_action` (brief L444):** defensible for greenfield catalogues, but here it would require renaming existing specification events (violating "do not silently rename existing events"), and its benefit (domain scoping in the name) is already provided by catalogue columns and the common event envelope.

## 3. Mandatory Syntax and Casing Rules

1. **Casing:** `snake_case` only — lowercase letters, digits, underscore separators; no spaces, hyphens, CamelCase, or PascalCase.
2. **Tense:** the action segment is **past tense** (`registered`, `credited`, `viewed`, `completed`), matching D07 §8 and SG1 §1.3.
3. **Structure:** `object_action` — one object segment, one action segment (`object_action`). Compound objects use snake_case internally (e.g. `daily_reward_claimed`).
4. **Verb choice:** only the project's established past-tense verbs; state-machine events use the state name as the action (`withdrawal_under_review`, `reward_pending`).
5. **No product prefixes/suffixes:** no `veloop_`, no `_event`, no version suffixes in the name.
6. **Uniqueness:** one name = one analytical event definition. Duplicate names require a documented contextual distinction (D08 Sheet 2) or a renamed proposal.
7. **Consistency application:** the convention applies to all **new** D08 names. Where an upstream conflict exists, the D08 catalogue uses the name of the owning specification and the conflict is recorded in Sheet 5 — never silently renamed.

## 4. Past-Tense Rationale

Past tense names the event as an **occurrence that has happened** (an immutable analytical fact), not a command or an intent: `task_completed` records that completion occurred; `reward_credited` records that a credit posted. This (a) matches event-sourcing/ledger semantics used by SE2 §4 and D06 §4.4 (append-only occurrence records), (b) aligns with the project's existing specifications (D07 §8, SG1 §1.3), and (c) keeps tense uniform even for states that are durations (`withdrawal_under_review` — entered-into-state occurrences).

## 5. Examples (Applicable Project Events)

| Convention-compliant name | Object | Action | Owning source |
|---|---|---|---|
| `user_registered` | user | registered | DCM-001; D02 §6; SG1 E-2 |
| `onboarding_completed` | onboarding | completed | Brief WP F L402 |
| `task_viewed` | task | viewed | D05 §3.1 |
| `task_failed` | task | failed | SE1 §2; D05 §3.4 |
| `reward_credited` | reward | credited | SE2 §3.1 |
| `reward_reversed` | reward | reversed | SE2 §3.3 |
| `daily_reward_claimed` | daily_reward | claimed | DCM-008; D02 §6 |
| `streak_updated` | streak | updated | DCM-009; D02 §6 |
| `mission_completed` | mission | completed | DCM-012; brief L417 |
| `badge_earned` | badge | earned | DCM-012; brief L418 |
| `spin_completed` | spin | completed | DCM-010; D02 §6 |
| `referral_created` | referral | created | SG1 E-1; D07 §3.1 S1 |
| `referral_converted` | referral | converted | SG1 E-4; D07 §3.1 S4 |
| `exchange_completed` | exchange | completed | D06 §5; DCM-020 |
| `withdrawal_requested` | withdrawal | requested | SF1 §3; DCM-021 |

## 6. Lifecycle Events and Domain Prefixes

1. **Lifecycle events** (multi-stage journeys) keep the same object across stages so the journey is filterable by name prefix: `withdrawal_*` (SF1), `reward_*` (SE2), `referral_*` / referral-context identity events (SG1), `task_*` (D05). Stage order is carried by the state machine and transition records (SF1 §3; SG1 §6.3), not by the name.
2. **Domain prefixes are NOT added to names** (see §2.3): the domain lives in the Feature and Lifecycle Stage columns of the D08 catalogue. Exception: compound objects where the domain is part of the object itself (`daily_reward_claimed` — "daily_reward" is the object).
3. **Referral-context identity events:** SG1 names the referred user's stages `user_registered` (E-2) and `user_activated` (E-3) — role-labelled identity events linked by `referral_id`, not `referral_*` names (SG1 §3.2). This is an upstream naming decision preserved here; the brief's `referral_registered`/`referral_activated` alternatives are recorded as a conflict in D08 Sheet 5 (OQ-SG1-4).

## 7. Naming Collision and Reconciliation Policy

1. **Never rename protected deliverables' events.** Where two specifications name the same concept differently, D08 Sheet 5 records both names, the owners, and the open question; the catalogue uses the owning specification's name until harmonization is approved.
2. **Collision register (cross-referenced to D08 Sheet 5):** referral vocabulary (brief `referral_registered`/`referral_activated` vs DCM-024 `referral_accepted` vs D07/SG1 `user_registered`/`user_activated`/`referral_converted` — OQ-SG1-4); wallet transaction naming (brief `wallet_transaction_created/completed/reversed` vs D06 §4.4 ledger `transaction_type` values — D06 OQ-10/OQ-3); withdrawal review state (brief `withdrawal_processing` vs SF1 `withdrawal_under_review` — D06 OQ-3/OQ-5); `task_validated` (D05 §3.4) absent from the brief's minimum list; event-ID format differences (D04 §2.2 `EVT_001`, SE1 §5 UUID, SE2 payloads, SG1 `EVT-RF-000001` — OQ-SG1-5); session-ID format differences (D04 §3.3 `SESS0000001` vs SE1/SE2 payload examples `SES_004128` — OQ-SG1-5).
3. **New-name proposals** must pass §3 rules and be checked against the collision register before entering the catalogue.

## 8. Evidence Classification and Approval Status

- The **convention itself** is a Proposed analytics standard (adopted by this artifact and D08; awaiting reviewer approval). It standardizes names of events that are themselves all **Proposed** — no event named here is confirmed to exist in production (ASM-008; register integrity constraint 4; tracker Day 13: "Proposed events must not be described as implemented").
- Public website evidence (SRC-001…SRC-010) anchors *features*, never *event instrumentation* (ASM-001; D07 §8 SG1-5). Simulated workbook data evidences *column shapes*, never production events (D04 §3.10; D07 §6).
- Status: **Complete** *(historical authoring status: DRAFT v0.1 — in review; mirrors SE1/SE2/SF1/SG1 completion, with all events remaining `Proposed`)*

## 9. Unresolved Naming Questions and Owners

| ID | Question (preserved wording source) | Owner | Status |
|---|---|---|---|
| OQ-SG1-4 | DCM-024 proposed event names (`referral_created` / `referral_registered` / `referral_accepted`) differ from D07/SG1 names; which standard applies for D08 registration? (SG1 §8.2) | Analytics/Product | To Be Verified |
| OQ-SG1-5 | Is there a D08 event-envelope standard (common fields) that SG1 payloads must conform to? (SG1 §8.2) | Analytics/Engineering | To Be Verified |
| OQ-7 (D06 §12.5) | Align D06 `withdrawal_reversed` with D05's `reward_reversed` / `reward_corrected` naming (D05 on hold) | D05/D06 authors | To Be Verified |
| Brief-vs-SG1 referral names (new, logged in D08 Sheet 5) | Brief WP F `referral_registered`/`referral_activated` vs SG1 `user_registered`/`user_activated` (referral-context) — which set does D08 catalogue? | Analytics/Product | To Be Verified (new item — raised by D08, not yet in any register) |
| Event-ID format (new, logged in D08 Sheet 5) | Which `event_id` format becomes the production standard (D04 §2.2 style, UUID per SE1 §5, or SG1 hyphenated)? | Analytics/Engineering | To Be Verified (via OQ-SG1-5) |

## 10. References

- Assignment brief §12 Work Package F, PDF lines 439–446 (naming standard requirement); L395–437 (minimum event names).
- D07 — `submission\07_referral_engagement_analytics\referral_engagement_analytics_specification.md` §8 (Naming conventions), §9.2.
- SG1 — `submission\07_referral_engagement_analytics\sg1_referral_lifecycle.md` §1.3, §3.2, §8.2 (OQ-SG1-4/5).
- DCM-024 — `submission\03_data_coverage_matrix\data_coverage_matrix.csv` (referral proposed events; harmonization pending, not superseded).
- D04 §2.1–2.5, D05 §3, SE1 §2/§5, SE2 §3–5, D06 §4.4/§5/§12.5, SF1 §2–4 — owning sources of existing event names.
- `docs\requirements_and_deliverable_register.md` L67 (SH1 register entry); `registers\progress_tracker.csv` Day 14.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-25 | Initial draft: selected `object_action` snake_case past-tense convention with rationale; syntax rules; lifecycle/prefix rules; collision and reconciliation policy preserving all upstream conflicts (OQ-SG1-4, OQ-SG1-5, D06 OQ-7); evidence classification; unresolved naming questions. Awaiting review. |
