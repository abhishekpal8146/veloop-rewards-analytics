# D10 — Logical Data Model (Work Package H)

## 1. Purpose and scope

This deliverable designs the analytical logical data model for the VELOOP rewards platform, per Work Package H (assignment brief PDF pages 17–18): primary keys (H1), foreign keys and relationships (H2), relationship documentation including one-to-one, one-to-many, many-to-many, event and transaction relationships (H3), and a professional ER diagram (H4).

Deliverable register row 10 (`docs\requirements_and_deliverable_register.md`, line 40): *Logical Data Model — ER diagram and explanation — dependency 09 and relationships — Days 17–18*.

This document is an **analytics design artifact**. It is **not** proof of production implementation. Confirmed claims refer to the two supplied simulated workbooks only, which are explicitly fictional (SIMULATED — NOT ACTUAL VELOOP DATA). No production VELOOP architecture or metric is asserted anywhere in this document.

Files: `logical_data_model.md` (this document), `er_diagram.mmd` (main ER source), `er_diagram_transactions.mmd` (transaction/event detail source), `er_diagram.png` + `er_diagram_transactions.png` (high-resolution renders — see section 9).

## 2. Evidence policy and status legend

Vocabulary per the deliverable register evidence labels (lines 13–18) plus the D04–D09 status vocabulary:

| Label | Meaning |
|---|---|
| **Confirmed (simulated)** | Field/key exists in the supplied simulated workbooks with the cited dictionary rule (D04 §3). Proven only for the fictional dataset — never production. |
| **Verified** | Supported by an identified official, internal, or supplied source (e.g. currency roles per SRC-005). |
| **Proposed** | Recommended design not established by the evidence. All production PK/FK designs are Proposed unless a source proves otherwise. |
| **To Be Verified** | Unknown recorded for verification; gated by assumption ASM-008 (no internal engineering documentation available). |
| **Assumption** | Carried in `registers\assumption_and_verification_register.csv` (ASM-001…008). |
| **Illustrative** | Format example only; not a VELOOP result. |

Key gates: **ASM-008** (what internal engineering actually emits is unknown → all event/ledger production claims Proposed), **GAP-003** (no transaction identifier exists in any source), **ASM-006** (simulated workbooks supplied; fictional).

## 3. Entity inventory and D09 name mapping

D09 (`submission\09_data_dictionary\data_dictionary.xlsx`, sheet *Data Dictionary*, 166 fields) is the canonical field source. WP H entity labels map to D09 entities as follows — D09 names are preserved; D10 uses the brief's labels with the mapping stated:

| WP H entity | D09 entity (canonical, preserved) | Status of mapping |
|---|---|---|
| Users | `users` | Direct |
| Tasks | *(no standalone D09 entity)* | Introduced as a **Proposed logical entity** from D04 §3.8 (`task_id`, `task_category`) and D05 §4.1 (C1 fields); no D09 entity exists |
| Task Activity | `task_activity` | Direct |
| Rewards | `reward_events` | Direct (SE2 §3 payload fields) |
| Wallet Transactions | `wallet_ledger` | Direct — D09 entity defined from D06 §4.4 "Unified Wallet Transaction Ledger" (D1); 9 D09 canonical fields; `user_id` enters as a D06 logical-model FK extension (see section 4.6) |
| Withdrawals | `withdrawals` | Direct (SF1 §5) |
| Referrals | `referrals` | Direct (D07 §4 E1; SG1 §4) |
| Feature Events | `events` | Direct (D04 §3.6); payload families `engagement`, `task_events`, `exchange_events` documented as event-level field groups |
| Sessions *(justified addition)* | `sessions` | Direct (D04 §3.5) |
| Milestones *(justified addition)* | `milestones` | Direct (D04 §3.9) |
| Exchange Conversions *(justified addition)* | `exchange_events` | Direct (D06 §5; D08 catalogue) |
| Withdrawal Transitions *(justified addition)* | *(no D09 entity; fields `status_from`, `status_to`, `transition_timestamp`, `reason_category`, `verifier_type` are D09 `withdrawals` rows)* | Introduced as a **Proposed child entity** per SF1 §3 rule 1 / §5 (DCM-023) |
| Failure Events | *(analytical projection of task_activity/task_events per SE1 §5)* | Projection only — not a separate confirmed entity (D08-OQ-4 unresolved) |
| Missions, Badges, Levels, XP Activity, Spins, Codes | D09 `engagement` identifier fields (`mission_id`, `badge_id`, `spin_id`, `code_id`, `level_reached`, `xp_amount`, `xp_source`) | **Proposed identifier-level concepts only** — not full entities |
| Support Tickets, Content | D09 has `ticket_reference` (SE2 §3.4) only | **Excluded as entities** — insufficient source evidence |

## 4. Entity definitions and keys

Key notation: **PK** primary key, **CK** candidate key, **FK** foreign key. Illustrative formats are format observations from the simulated data, not production formats.

### 4.1 Users (D09 `users`) — 28 fields
- **PK:** `user_id` — **Confirmed (simulated)**: unique/non-null, observed format `VLUSR000001` (D04 §2.1, §3.3). Production format unverified.
- **Important fields:** `registration_datetime`, `acquisition_source`, `referral_code`, `account_status`, `onboarding_status`, `consent_status`.
- **Evidence:** D04 §2.1, §3.4 (Task 01/02 user sheets, dictionary rules).
- **Unresolved:** `email_verification_status` vs `verification_status` naming conflict (D04 §6 item 2); PII fields require Restricted handling (D09 Sensitivity).

### 4.2 Sessions (D09 `sessions`) — 11 fields
- **PK:** `session_id` — **Confirmed (simulated)**: unique/non-null, `SESS0000001` (D04 §2.3, §3.3, §3.5).
- **FK:** `user_id` → users.
- **Important fields:** `session_start`, `session_end`, `session_duration_seconds`, `entry_point`, `exit_feature`.
- **Evidence:** D04 §3.5 (02_Sessions, 7,913 rows).

### 4.3 Tasks (no D09 entity — Proposed logical entity)
- **PK:** `task_id` — **To Be Verified**: observed format `TASK0071` but "Not defined in data dictionary" (D04 §3.8); 80 distinct values observed (D05 §4.1 row 1). D05 §4.1 proposes `task_id_v2` versioning — a variant, not a new key.
- **Important fields (Proposed):** `task_type` (C1 field 2; D05 §4.1), `feature` (C1 field 3; absent in data), `validation thresholds` (OQ-SE1-3).
- **Evidence:** D04 §3.8; D05 §4.1 (C1). **No confirmed production task dictionary exists** (D04 §6 item 4).

### 4.4 Task Activity (D09 `task_activity`) — 9 fields
- **PK:** `activity_id` — **Confirmed (simulated)**: unique/non-null, `ACT0000001`; identifies a task attempt, **not** a transaction (D04 §3.8).
- **FKs:** `user_id` → users; `session_id` → sessions; `task_id` → tasks (**To Be Verified** — task dictionary absent).
- **Important fields:** `task_status`, `task_started_at`, `task_completed_at` (nullable), `failure_reason`, `reward_status`.
- **Evidence:** D04 §3.8 (05_Task_Activity, 9,846 rows); D05 §4.1.

### 4.5 Rewards (D09 `reward_events`) — 18 fields
- **PK:** **none confirmed.** CK: (`activity_id`, `reward_event_type`) — candidate grain only. SE2 §5.1's uniqueness guarantee is the **idempotency key = SHA256(user_id ‖ activity_id ‖ reward_event_type ‖ provider_id)** — a four-component **deduplication mechanism (Proposed)**, not a declared PK. No source declares a Rewards PK.
- **FKs:** `activity_id` → task_activity (SE2 §3.1); `ledger_transaction_id` → wallet_transactions (SE2 §3.1; unverified — GAP-003). `original_event_id` (SE2 §3.3) is **NOT classified as an enforceable self-FK**: it is a **Proposed soft reference** to the originating reward event's envelope `event_id`. Rationale: (a) the Rewards entity has **no confirmed primary key** — only the candidate grain (`activity_id`, `reward_event_type`) — so no declared key exists for a self-FK to target; (b) SE2 §3.3 shows the value (`evt_rc_901824a`, an Illustrative format) pointing at the original reward event's identifier, i.e. an envelope-level reference, not a declared rewards-table key constraint; (c) no source declares a referential-integrity constraint on it. Reversal lineage is therefore documented as a soft reference; ledger-side lineage is R8b/R9.
- **Important fields:** `reward_amount`, `reward_unit`, `reward_event_type` (4-value enum per SE2 §3), `reversal_ref_id`-linked ledger fields, `wallet_balance_after`.
- **Evidence:** SE2 §3 payloads, §4 state machine, §5.1; D05 §6 (decoupling principle).
- **Unresolved:** whether conversion rewards link automatically (part of OQ-R1); simulated data has no reward amounts/units at all (SE2 §6).

### 4.6 Wallet Transactions (D09 `wallet_ledger`) — 9 D09 canonical fields

**Field provenance (explicit):** D09 `wallet_ledger` carries exactly **9 canonical dictionary fields**: `transaction_id`, `timestamp`, `transaction_type`, `amount`, `unit`, `status`, `source`, `reference_id`, `reversal_ref_id`. D06 §4.4 describes a **10-field logical ledger** whose field 2 is `user_id`. In this model `user_id` appears as a **proposed FK extension to users (D06 logical-model field), not as one of the 9 D09 dictionary fields**; both ER diagrams annotate it accordingly.
- **PK:** `transaction_id` — **unresolved candidate identifier (To Be Verified)**: required by D06 §4.4 field 1 and D04 §2.4, but **absent from both workbooks (GAP-003, D04 §6 item 1)**. It is deliberately NOT drawn with a PK marker in the ER diagram; it is shown as a candidate key whose existence, format and enforceability are unverified. NOT shown as a confirmed key anywhere in this deliverable.
- **FKs:** `user_id` → users; `reference_id` → **polymorphic** (`activity_id` / `withdrawal_id` / `exchange_id` / `ticket_reference` — D06 §4.4 field 9); `reversal_ref_id` → wallet_transactions (self-FK, D06 §4.4 field 10, GAP-004 audit rule).
- **Important fields:** `transaction_type` (4 documented + 4 unsupported types, D06 §4.3), `amount` (unsigned; direction via type), `unit` (currency roles Verified per SRC-005; field Proposed), `status` (5-value Proposed enum).
- **Evidence:** D06 §4.4 (D1 master model, 10 fields + polymorphic mapping matrix).

### 4.7 Withdrawals (D09 `withdrawals`) — 11 fields
- **PK:** `withdrawal_id` — **Proposed/unverified**: no public identifier exists (SF1 §5, DCM-021).
- **FK:** `user_id` → users.
- **Important fields:** `payout_method` (dimension frozen To Be Verified — ASM-003/GAP-009 sources conflict), `requested_amount` (10 INR minimum documented, ASM-007), `eligibility_flags`.
- **Evidence:** SF1 §5; D06 §6.

### 4.8 Withdrawal Transitions (Proposed child entity; fields from D09 `withdrawals`)
- **CK:** (`withdrawal_id`, `transition_timestamp`) — candidate only; SF1 does not declare a PK.
- **FK:** `withdrawal_id` → withdrawals.
- **Fields:** `status_from`, `status_to`, `transition_timestamp`, `reason_category` (conditional), `verifier_type` (conditional).
- **Evidence:** SF1 §3 rule 1: "One transition record per status change (fields: withdrawal_id, status_from, status_to, transition_timestamp…) — per DCM-023"; rule 2: exactly one `withdrawal_requested` and at most one terminal transition; rule 3: a request may sit in pending without a terminal transition.
- **Status:** **Proposed** — zero instances in the simulated data (SF1 §5 note).
- **Unresolved:** state-name contradiction `withdrawal_processing` vs `withdrawal_under_review` (D06 §8).

### 4.9 Referrals (D09 `referrals`) — 20 fields
- **PK:** `referral_id` — **Proposed/unverified**: generation mechanism itself unresolved (**OQ-SG1-1**); absent from both workbooks at instance level (D07 §4 E1-1).
- **FKs:** `referring_user_id` → users; `referred_user_id` → users (nullable before S2; per SG1 §3.2 convention equals `user_id` in E-2/E-3/E-4 payloads).
- **Key constraint (Proposed):** each instance links exactly one `referring_user_id` and one `referred_user_id`; **self-referral excluded per guard G4** (D07 §4 E1 key-constraint statement).
- **Important fields:** `referral_status` (6-value Proposed enum per SG1 §5), `attribution_status` (OQ-R2), `activation_action` (OQ-R3 placeholder), `conversion_action` (OQ-R1 placeholder), `invalidity_reason_category` (OQ-R4 placeholder).
- **Evidence:** D07 §4 E1-1…E1-8; SG1 §3.2, §4.1–4.6, §5.

### 4.10 Feature Events (D09 `events` + payload families `engagement`, `task_events`, `exchange_events`) — 8 + 32 fields
- **PK:** `event_id` — **Confirmed (simulated)**: unique/non-null, `EVT00000001` (D04 §2.2, §3.3, §3.6). Production format unresolved (**OQ-SG1-5**).
- **FKs:** `user_id` → users; `session_id` → sessions (both Confirmed simulated).
- **Important fields:** `event_datetime`, `feature_name` (casing conflict, D04 §6 item 3), `event_name`, `event_status`.
- **Payload families (event-level, from D08 catalogue):** `engagement` (login/streak/mission/badge/spin/code — identifiers Proposed), `task_events` (SE1 §5 failure fields incl. `failure_category`), `exchange_events` (D06 §5).
- **Evidence:** D04 §3.6 (03_Feature_Events, 35,704 rows); D08 sheet *Event Catalogue* (44 events).

### 4.11 Milestones (D09 `milestones`) — 4 fields
- **PK:** **none established.** CK (natural grain): (`user_id`, `milestone_type`, `milestone_datetime`) — candidate only; no surrogate key exists in the data (D04 §3.9).
- **FKs:** `user_id` → users; `session_id` → sessions — both Confirmed simulated as join keys per D04 §3.9; note they are join keys carried on milestone rows, not part of the D09 four-field milestone field set (`milestone_type`, `milestone_datetime`, `milestone_value`, `source_event`).
- **Unresolved:** `milestone_type` full value set unenumerated (D04 §6 item 5); onboarding milestone coverage unverified (D04 §6 item 6).

### 4.12 Exchange Conversions (D09 `exchange_events`) — 4 fields
- **PK:** `exchange_id` — **Proposed/unverified**: no public identifier exists (D06 §5).
- **FKs:** `user_id` → users (via envelope).
- **Important fields:** `from_currency`, `to_currency` (roles Verified per SRC-005), `exchange_status`.
- **Evidence:** D06 §5; D08 catalogue exchange rows; D06 §4.4 mapping matrix (two-sided `exchange_conversion` entries).

## 5. Relationship register

| # | Parent | Child | Cardinality | Linkage | Evidence | Status |
|---|---|---|---|---|---|---|
| R1 | users | sessions | 1 — 0..N | `sessions.user_id` | D04 §3.5 (7,913 sessions ≤ 1,000 users) | Confirmed (simulated) |
| R2 | sessions | events | 1 — 1..N | `events.session_id` | D04 §3.3 (session/event distinction; 35,704 events in 7,913 sessions) | Confirmed (simulated) |
| R3 | users | events | 1 — 0..N | `events.user_id` | D04 §3.6 | Confirmed (simulated) |
| R4 | users | task_activity | 1 — 0..N | `task_activity.user_id` | D04 §3.8 | Confirmed (simulated) |
| R5 | sessions | task_activity | 1 — 0..N | `task_activity.session_id` | D04 §3.8 | Confirmed (simulated) |
| R6 | tasks | task_activity | 1 — 0..N | `task_activity.task_id` | D04 §3.8 (80 tasks observed) | **To Be Verified** — task dictionary absent |
| R7 | task_activity | rewards | 1 — 0..N | `rewards.activity_id` | D05 §6/SE2 §2 decoupling principle; SE2 §5.1 idempotency | **Proposed** — simulated data shows 1:1 completed↔credited (zero separation, SE2 §6); 1:N is design intent, not evidence |
| R8a | rewards | wallet_transactions (original credit row) | 1 — 1 | `rewards.ledger_transaction_id` → the single credit ledger row created by the reward event (SE2 §3.1–3.4: each reward event "creates a record" in the ledger) | SE2 §3.1–3.4; D06 §4.4 | **Proposed** — unverified (GAP-003): `ledger_transaction_id` exists in no workbook |
| R8b | rewards | wallet_transactions (reversal/correction rows) | 1 — 0..N (indirect) | **no direct rewards-side FK.** Appended reversal/correction ledger rows reference the original credit row via `wallet_transactions.reversal_ref_id` (append-only rule, D06 §4.4 field 10 + GAP-004; SE2 §3.3). Reachability from the reward is only via that self-join chain | SE2 §3.3; D06 §4.4 | **Proposed** — documented limitation: the rewards payload carries only `ledger_transaction_id`, so the set of reversal/correction rows for one reward cannot be enumerated from the rewards side; the 1..N linkage is enforced by ledger design, not by a rewards-side field |
| R9 | wallet_transactions | wallet_transactions | 0..1 — 0..N (self) | `reversal_ref_id` → `transaction_id` | D06 §4.4 field 10; SE2 §3.3 | **Proposed** — `transaction_id` unverified (GAP-003) |
| R10 | users | wallet_transactions | 1 — 0..N | `wallet_transactions.user_id` | D06 §4.4 field 2 | **Proposed** (production ledger); user_id semantics Confirmed (simulated) |
| R11 | users | withdrawals | 1 — 0..N | `withdrawals.user_id` | SF1 §5 | **Proposed** |
| R12 | withdrawals | withdrawal_transitions | 1 — 1..N | `withdrawal_transitions.withdrawal_id` | SF1 §3 rule 1–2, §5 (DCM-023) | **Proposed** |
| R13 | users | referrals (referrer side) | 1 — 0..N | `referrals.referring_user_id` | D07 §4 E1-2; SG1 §4.1 | **Proposed** |
| R14 | users | referrals (referred side) | **0..1 user per referral** (referred_user_id nullable before S2) and **0..N referral records per user** — drawn as `USERS \|o--o{ REFERRALS` in the main diagram | `referrals.referred_user_id` → `users.user_id`, nullable before S2; per SG1 §3.2 convention equals `user_id` in E-2/E-3/E-4 payloads | D07 §4 E1-3; SG1 §3.2, §4.2 | **Proposed**; no-self-referral guard G4 (referring_user_id ≠ referred_user_id) |
| R15 | users | milestones | 1 — 0..N | `milestones.user_id` | D04 §3.9 | Confirmed (simulated) |
| R16 | sessions | milestones | 1 — 0..N | `milestones.session_id` | D04 §3.9 | Confirmed (simulated) |
| R17 | users | exchange_events | 1 — 0..N | envelope `user_id` | D06 §5; D08 catalogue | **Proposed** |
| R18 | task_activity → wallet_transactions | (polymorphic) | 0..N — 0..N via bridge semantics | `wallet_transactions.reference_id` = `activity_id` / `withdrawal_id` / `exchange_id` / `ticket_reference` | D06 §4.4 field 9 + mapping matrix | **Proposed** — not an enforceable single FK (see section 8) |
| R19 | users | daily_activity (derived aggregate — NOT an ER entity or FK relationship) | not applicable — pre-aggregated projection at (user_id, activity_date) grain | join key `daily_activity.user_id` (Confirmed simulated); deliberately excluded from the ER diagram — representing it as a peer entity would falsely imply an independent business object, and no session-level FK exists in the data (the aggregate does not carry `session_id`; inventing one is prohibited) | D04 §3.7 | Confirmed (simulated) as a derived table; excluded from diagram |

## 6. Event relationship model

Every event (feature, task-stage, reward, referral, withdrawal, exchange) shares the **Common Event Envelope** (D08 sheet *Common Event Envelope*, 8 fields): `event_id`, `event_name`, `event_datetime`, `user_id` (required on every event); `session_id` (required for session-scoped events); `transaction_id` (wallet/ledger events only); `referral_id` (referral-context events only); `idempotency_key` (reward and referral events per SE2 §5.1 / SG1 §4.6).

- **Event grain:** one row per event occurrence; `event_id` unique (Confirmed simulated; production format OQ-SG1-5).
- **Journey reconstruction:** events group by `session_id` (R2); ordering within a session by `sequence_number` (D04 §3.6) and `event_datetime`.
- **Event families** (D08 sheet *Event Catalogue*, 44 events; SH1 `object_action` naming): lifecycle/user events (`login_timestamp`, `logout_timestamp` — applicability D08-OQ-1), task-stage events (`task_viewed` → `task_started` → `task_completed` → `task_validated`/`task_failed`, D05 §3), reward events (SE2 §3 four events), referral events (SG1 §4 five events), wallet/exchange/withdrawal events (D06/SF1), engagement events (streak/mission/badge/spin/code).
- **Failure events** are an analytical **projection** of task activity/task events per SE1 §5 (`failure_category`, `failure_stage`) — not a separate entity; unresolved whether `ad_validation_failed` is a separate emission or a `task_failed` slice (D08-OQ-4).
- **Milestones** reference `source_event` (event name, not FK — D04 §3.9; soft reference only).

## 7. Wallet and transaction relationship model

- **Unified ledger (D06 §4.4 D1):** all balance-altering movements post to one logical ledger (D06 §4.4: 10 logical fields including `user_id`; D09 `wallet_ledger` carries the 9 canonical dictionary fields — `user_id` enters the model as a proposed FK extension, not a D09 dictionary field). `transaction_type` classifies the flow; `amount` is unsigned with direction governed by type; `unit` carries the affected currency (roles Verified SRC-005).
- **Polymorphic mapping (D06 §4.4 matrix):** earning credit (`reward_credit`, reference `activity_id`), exchange (two-sided `exchange_conversion`, reference `exchange_id`), withdrawal debit (`redemption_withdrawal`, reference `withdrawal_id`), system correction (`system_correction`), withdrawal reversal (`reversal` with `reversal_ref_id`).
- **Why one logical reward can have multiple ledger rows:** the ledger is **append-only** — reversals and corrections never mutate or delete original rows (D06 §4.4 field 10 constraint; GAP-004; SE2 §3.3). A credited reward that is later reversed therefore has its original credit row **plus** appended reversal/correction rows referencing it via `reversal_ref_id`. Linkage is split accordingly: **R8a** (Proposed 1—1) binds the reward to its original credit row via `rewards.ledger_transaction_id`; **R8b** (Proposed 1—0..N, indirect) reaches the appended rows only through the wallet_transactions self-join. **Limitation:** the rewards payload has no field enumerating its reversal/correction rows, so R8b is a ledger-design linkage, not an enforceable rewards-side FK, and the whole relationship is unverified (GAP-003).
- **Unresolved debit timing (D06 OQ-10):** whether VEs are debited at `withdrawal_requested` or held pending until `withdrawal_completed` is not documented; the Wallet↔Withdrawal posting rule is To Be Verified.
- **`transaction_id` is unverified (GAP-003):** the entire ledger entity is a Proposed design; no simulated evidence exists.

## 8. Many-to-many and bridge-table explanation

- **Users ↔ Tasks** is N:M in business terms (a user attempts many tasks; a task is attempted by many users). The model represents it through the **bridge entity task_activity** (R4 + R6); no direct FK between users and tasks is invented.
- **Users ↔ Features** is N:M (a user uses many features; a feature is used by many users); represented through **events** (R3, `feature_name` as the feature discriminator — feature itself has no entity table).
- **Task Activity → Wallet Transactions** cannot be a normal FK: D06 §4.4 field 9 defines `reference_id` as a **polymorphic** pointer whose target depends on `transaction_type` (`activity_id` / `withdrawal_id` / `exchange_id` / `ticket_reference`). A single column cannot enforce referential integrity to multiple tables; the model documents target-per-type semantics instead (R18) and flags this as an unresolved enforceability constraint.
- **Withdrawals ↔ Wallet Transactions** likewise link via `reference_id` = `withdrawal_id` (polymorphic), not a direct FK.

## 9. ER diagram reference and legend

Files: `er_diagram.mmd` (main ER diagram — entity/key view), `er_diagram_transactions.mmd` (transaction and event relationship detail), `er_diagram.png` and `er_diagram_transactions.png` (high-resolution renders, scale factor 2.5).

Legend (as encoded in the Mermaid comments and in the entity field lists):
- PK = primary key; FK = foreign key; UK = unique key; UK used with a CANDIDATE comment = candidate key (unresolved).
- Status suffixes in the explanation: **(C-sim)** Confirmed in simulated data; **(P)** Proposed; **(TBV)** To Be Verified.
- Cardinality in Mermaid: `||--o{` one to zero-or-many; `||--|{` one to one-or-many; `|o--o{` zero-or-one (nullable child side) to zero-or-many.
- `daily_activity` is intentionally absent from the diagrams (derived aggregate, R19).
- `transaction_id` carries no PK marker — it is annotated as a candidate key (TBV, GAP-003).

The main diagram shows the entity/key skeleton (R1–R6, R10–R17); the detail diagram expands Rewards ↔ Wallet Transactions (R7, R8a, R8b, R9, R18) and the event-envelope linkage. Both diagrams agree exactly with sections 4–8.

## 10. Unresolved issues and assumptions

| # | Issue | Where carried |
|---|---|---|
| U1 | `transaction_id` absent from both workbooks — Wallet Transactions PK unverified | GAP-003; D04 §6 item 1; D06 §4.4 |
| U2 | `referral_id` generation mechanism unresolved | OQ-SG1-1 |
| U3 | Referral attribution/activation/conversion/invalidity enums are placeholders owned by OQ-R1/R2/R3/R4 | SG1 §4, §8 |
| U4 | Withdrawal debit timing (immediate vs reserved) unresolved → posting rule To Be Verified | D06 OQ-10 |
| U5 | `withdrawal_processing` vs `withdrawal_under_review` state-name contradiction | D06 §8 |
| U6 | Tasks entity has no confirmed dictionary; `task_id` To Be Verified; `task_id_v2` versioning proposal | D04 §6 item 4; D05 §4.1 |
| U7 | Simulated data shows zero Activity↔Reward decoupling (100% 1:1 completed↔credited) — R7's 1:N is design intent only | SE2 §6; D05 §6 |
| U8 | Polymorphic `reference_id` not enforceable as a single FK | D06 §4.4 field 9 |
| U9 | `ad_validation_failed` separate emission vs `task_failed` slice unresolved | D08-OQ-4; SE1 §5 |
| U10 | Milestones natural-grain CK only; value set unenumerated; onboarding coverage unverified | D04 §6 items 5–6 |
| U11 | Event ID production format unresolved | OQ-SG1-5 |
| U12 | `email_verification_status` vs `verification_status` naming conflict | D04 §6 item 2 |
| U13 | Payout-method dimension frozen To Be Verified (sources conflict); 10 INR minimum is documented-current-model only | ASM-003/GAP-009; ASM-007 |
| U14 | All production claims gated by ASM-008 (no internal engineering documentation) | assumption register |

## 11. Traceability to D04–D09 and Work Package H

| WP H requirement | Where fulfilled |
|---|---|
| H1 Primary keys | Section 4 (per-entity PK/CK with status) |
| H2 Foreign keys | Section 4 FKs + Section 5 register |
| H3 Relationship documentation (1:1, 1:N, N:M, event, transaction) | Section 5 (R1–R19), Section 6 (events), Section 7 (transactions), Section 8 (N:M bridges) |
| H4 ER diagram | `er_diagram.mmd` + `er_diagram_transactions.mmd` (+ section 9 legend); agree exactly with sections 4–8 |
| Dependency D09 | Section 3 mapping (canonical names preserved); all field names from D09 sheet *Data Dictionary* |
| Evidence labels | Section 2 legend (register lines 13–18) |
| Mandatory entities | All 8 included (sections 4.1–4.10); additions justified (4.2, 4.8, 4.11, 4.12) |
