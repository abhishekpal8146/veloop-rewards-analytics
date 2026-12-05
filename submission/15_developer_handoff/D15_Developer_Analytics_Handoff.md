# Deliverable 15 (D15) — Developer Analytics Handoff

## Document Control & Metadata

| Field | Value |
|---|---|
| **Deliverable ID** | D15 (Deliverable 15) |
| **Deliverable Title** | Developer Analytics Handoff |
| **Supporting Artifact** | `SP1` — Critical-Event Payload Specifications (`submission/15_developer_handoff/sp1_critical_event_payloads.md`) |
| **Scheduled Window** | Day 23 (`registers/progress_tracker.csv`) |
| **Date** | 2026-12-01 |
| **Status** | **Complete / Internally Approved & Closed (2026-12-01)** (historical authoring status: Draft — Awaiting Independent Review; `Proposed` engineering specification; `ASM-008` applies) |
| **Primary Dependencies** | D08 (Event Tracking Plan + SH1), D09 (Data Dictionary), D10 (Logical Data Model), D11 (KPI Catalogue), D13 (Data Quality Audit), D14 (Dashboard Blueprint) |
| **Upstream Domain Specs** | D04 (User Analytics + SD1), D05 (Earning & Rewards + SE1, SE2), D06 (Wallet & Withdrawals + SF1), D07 (Referrals & Engagement + SG1) |

---

## Evidence & Terminology Legend

Every statement in this handoff uses the project's five-tier evidence classification:

| Label | Meaning | Application in D15 |
|---|---|---|
| **Verified** | Directly supported by available project evidence (e.g., public website sources `SRC-001`–`SRC-010` or locked project specifications). | Feature existence in public app build, register constraints, approved upstream definitions. |
| **Supplied Data** | Observed only in the two fictional simulated assignment workbooks (`VELoop_Rewards_Data_01.xlsx`, `VELOOP_Simulated_User_Behavior_1000.xlsx`). | Never treated as live VELOOP production telemetry or actual company metrics. |
| **Proposed** | Recommended future engineering implementation or specification. | **All 44 D08 events, all SP1 JSON payloads, validation rules, deduplication logic, and acceptance tests.** |
| **Assumption** | Temporary assumption requiring confirmation (recorded in `registers/assumption_and_verification_register.csv`). | E.g., `ASM-008` (no internal engineering documentation is available). |
| **To Be Verified** | Requires explicit confirmation from VELOOP Product, Payments, or Engineering teams before production build. | Unresolved ID formats (`OQ-SG1-5`), SLA timeouts (`OQ-E1`), payout methods (`ASM-003`), debit timing (`D06 OQ-10`). |

> **Critical Epistemic Boundary (`ASM-008`):** No internal VELOOP engineering documentation, SDK inventory, backend codebase, or server logs were available during this project. Consequently, **zero events, schemas, or validation hooks in this document are claimed to exist in VELOOP production today**. This specification defines *what engineering should build and test*, not *what is currently deployed*.

---

## 1. Document Purpose and Scope

### 1.1 Purpose
Deliverable 15 (`D15`) translates VELOOP's approved analytics specifications (`D04`–`D14`) into a practical, implementation-oriented engineering handoff. Its goal is to give a future backend, mobile/web, and data engineering team a single blueprint covering:
- **What** events and properties to emit (referencing `D08` and `SP1`),
- **How** to name, structure, validate, deduplicate, and order events,
- **Which** state-machine and financial ledger invariants must be enforced server-side, and
- **How** to verify instrumentation through **testable engineering acceptance criteria**.

### 1.2 Scope & Boundaries
- **In Scope (`Proposed`):** Conceptual event tracking flow, naming standard (`SH1`), common event envelope, schema and data-quality validation rules (`D13`), idempotency and deduplication rules (`SE2`, `SG1`, `D13`), timestamp/timezone rules, user/session identity rules (`D04`), state-machine guards (`SE2`, `SF1`, `SG1`), monitoring/DLQ handling, and testable QA acceptance tests.
- **In Companion Artifact (`SP1`):** Exact JSON payload contracts, field types, nullability, validation rules, invalid payload examples, and event-level QA test cases in [`sp1_critical_event_payloads.md`](sp1_critical_event_payloads.md).
- **Out of Scope:** Pipeline infrastructure provisioning and ETL orchestration architecture (scheduled for **D16 — Data Pipeline Proposal**), privacy/access governance policy (**D17**), and organizational readiness scoring (**D18**). D15 does **not** select specific vendor SDKs, cloud providers, or database engines—any technology names cited from `D13` (e.g., Kafka, Redis, dbt) represent conceptual/illustrative pattern examples only, **To Be Verified** against VELOOP's actual stack.

---

## 2. Relationship with D08, D09, D10, D11, D13 and D14

| Upstream Deliverable | What D15 Consumes | How Engineering Uses It |
|---|---|---|
| **D08 — Event Tracking Plan** (`event_tracking_plan.xlsx`, `sh1_event_naming_standard.md`) | All **44 Proposed events**, Common Event Envelope (Sheet 4), `SH1` naming standard (Sheet 3), Naming Reconciliation conflicts (Sheet 5), Delivery Rules (Sheet 7), and Open Questions (Sheet 8). | Authoritative event list and property requirements; prevents renaming or inventing unapproved events. |
| **D09 — Data Dictionary** (`data_dictionary.xlsx`) | Canonical field names, data types, allowed values, validation rules, and Sensitivity labels (`Public`, `Internal`, `Restricted`) across 13 entities. | Ensures payload property names/types match downstream warehouse columns and enforces PII minimization on `Restricted` fields. |
| **D10 — Logical Data Model** (`logical_data_model.md`) | Entity PKs, FKs, relationship cardinalities (`users` $\rightarrow$ `sessions` `1:N` with $N \ge 0$), append-only `wallet_ledger`, and 14 unresolved issues (`U1`–`U14`). | Ensures emitted IDs (`user_id`, `session_id`, `transaction_id`, `referral_id`) support downstream relational joins without orphan records. |
| **D11 — KPI Catalogue** (`D11_KPI_Catalogue_v1.0_APPROVED.xlsx`) | 30 approved KPIs (`KPI-E01`–`E08`, `KPI-1`–`10`, `E2-1`–`7`, `D11-N01`–`N05`) and their required fields. | Explains the *analytical reason* behind each required field (e.g., `task_started_at`, `task_completed_at`, `reward_credited` latency). |
| **D13 — Data Quality Audit** (`D13_Data_Quality_Audit_Report.md`, `D13_Data_Quality_Rule_Placement_Matrix.csv`) | 17 data quality rules (`RUL-001`–`RUL-017`) and 5 enforcement tiers, explicitly routing `RUL-001` (`§3.1`), `RUL-003` (`§3.2`), `RUL-005` (`§3.4`), and `RUL-002` (`§4.1`) to D15. | Defines exact validation logic, HTTP/stream rejection actions, DLQ routing, and P0/P1/P2 alert thresholds. |
| **D14 — Dashboard Blueprint** (`D14_Dashboard_Blueprint_Specification.md`) | 7 dashboards (`SO1`–`SO7`), join contracts (§15), widget guardrails (§16), and blocked `PROPOSED_PRODUCTION` surfaces (`SO5` Wallet, `SO6` Withdrawals, `SO7` Referrals). | Identifies which missing production event streams (`GAP-002`–`GAP-006`) must be instrumented by engineering to unblock `SO5`–`SO7`. |

---

## 3. Event Tracking Architecture — Conceptual / Proposed Only

> **Status:** `Proposed` (Conceptual architecture only; VELOOP's actual production stack is `To Be Verified` per `ASM-008`).

To satisfy `D05`–`D14` requirements—especially **decoupling user activity from financial reward crediting (`GAP-002`)** and **enforcing data quality at ingress (`D13`)**—tracking is divided into five conceptual enforcement tiers (`D13 §7.1`):

```text
[Tier 1: Client SDK / App]        --> Form completeness, SE1 failure enum, client timestamps
        |
        v
[Tier 2: API Gateway / Services]  --> Auth & user_id uniqueness (RUL-001), referral_code uniqueness (RUL-005),
        |                             state-machine guards (SE2, SF1, SG1), HTTP 409/400 rejection
        v
[Tier 3: Event Bus & Schema Reg.] --> ISO-8601 UTC validation (RUL-003), 24h event_id dedup (RUL-004),
        |                             malformed payload -> Dead-Letter Queue (DLQ) + P1 alert
        v
[Tier 4: Staging ETL / Models]    --> Replay dedup, legitimate NULL checks (RUL-008, RUL-010, RUL-011),
        |                             orphan FK quarantine
        v
[Tier 5: BI / Reporting Marts]    --> RUL-017 data classification tagging (SO1-SO7 dashboards)
```

### 3.1 Key Architectural Principles (`Proposed`)
1. **Server-Side Authority for Financial & Lifecycle Events:** Client apps may emit discovery/interaction events (`task_viewed`, `task_opened`, `task_started`, and `task_failed` with `failure_category = "user_abandoned"` per `D08 #11` and `SE1 §2`), **but financial, validation, and attribution events** (`task_validated`, `reward_credited`, `reward_pending`, `reward_reversed`, `withdrawal_*`, `wallet_transaction_*`, `referral_converted`) **must be emitted server-side** after backend verification (`D05 §3.4`, `SE2 §2`, `SF1 §3`, `SG1 §3.2`).
2. **Activity $\neq$ Reward Decoupling (`GAP-002` / `RUL-012`):** `task_completed` records only a user-claimed completion. It must never directly credit a wallet. An asynchronous validation step (`task_validated` or `task_failed`) must precede `reward_credited` (`SE2 §2`).
3. **Append-Only Financial Ledger (`D06 §4.4` / `RUL-013`, `RUL-014`):** Wallet credits, debits, reversals, and corrections are immutable append-only records linked via `reversal_ref_id`, never in-place `UPDATE` or `DELETE` mutations.

---

## 4. Event Naming Conventions

Per **`SH1 — Event Naming Standard`** (`submission/08_event_tracking_plan/sh1_event_naming_standard.md`, `Proposed`):

1. **Format:** `object_action` in **`snake_case`**, **past tense** (e.g., `user_registered`, `task_started`, `reward_credited`, `withdrawal_requested`, `referral_converted`).
2. **State-Machine States as Actions:** Duration/review states use the state name in past/state form (`withdrawal_under_review`, `reward_pending`).
3. **No Domain Prefixes or Noise:** Do not prepend `veloop_` or append `_event` or version suffixes (`_v1`). Domain context belongs in event properties (`feature`, `task_category`), not the event name (`SH1 §3.5`, `§6.2`).
4. **No Silent Renaming of Unresolved Conflicts (`D08 Sheet 5`):** Several upstream naming conflicts remain **`To Be Verified`** and must be confirmed with Product/Analytics before production freeze:
   - **Referral vocabulary (`OQ-SG1-4`):** `SG1` uses `user_registered` / `user_activated` (referral context) + `referral_created` / `referral_converted` / `referral_invalidated`; the project brief lists `referral_registered` / `referral_activated`; `DCM-024` lists `referral_accepted`.
   - **Withdrawal review state (`D06 OQ-3/OQ-5`):** `SF1` uses `withdrawal_under_review`; the brief lists `withdrawal_processing`.
   - **Ad validation failure (`D08-OQ-4`):** `ad_validation_failed` as a standalone event vs. a `task_failed` slice with `failure_category = "validation_failed"`.

---

## 5. Event Lifecycle and Tracking Flow

D08 organizes **44 Proposed events** across five core product lifecycles:

1. **Identity, Session & Onboarding (7 events):** `user_registered`, `user_logged_in`, `user_logged_out`, `session_started`, `session_ended`, `onboarding_started`, `onboarding_completed`.
   - *Guardrail:* `onboarding_completed` must **never** be equated to referral activation or conversion (`D07 §6.3`).
2. **Task & Earning Funnel (`D05`, `SE1`, `SE2` — 11 events):** `task_viewed` $\rightarrow$ `task_opened` $\rightarrow$ `task_started` $\rightarrow$ `task_completed` $\rightarrow$ (`task_validated` | `task_failed` | `ad_validation_failed`) $\rightarrow$ (`reward_credited` | `reward_pending` $\rightarrow$ `reward_credited` | `reward_reversed` | `reward_corrected`).
3. **Gamification & Engagement (`D02`, `D07` — 11 events):** `daily_reward_claimed`, `streak_updated`, `mission_started`, `mission_completed`, `badge_earned`, `spin_started`, `spin_completed`, `xp_earned`, `level_up`, `code_redeemed`, `code_denied`.
4. **Wallet, Exchange & Withdrawal (`D06`, `SF1` — 10 events):** `exchange_requested`, `exchange_completed`, `wallet_transaction_created`, `wallet_transaction_completed`, `wallet_transaction_reversed`, `withdrawal_requested`, `withdrawal_under_review`, `withdrawal_completed`, `withdrawal_rejected`, `withdrawal_reversed`.
5. **Referral Attribution (`D07`, `SG1` — 5 events):** `referral_created` $\rightarrow$ `user_registered` *(referral context)* $\rightarrow$ `user_activated` *(referral context)* $\rightarrow$ `referral_converted` | `referral_invalidated`.

*(Complete property-level JSON contracts for critical events across all five lifecycles are specified in [`sp1_critical_event_payloads.md`](sp1_critical_event_payloads.md).)*

---

## 6. Event Validation Requirements

### 6.1 Deduplication & Account Uniqueness (`[D13 Traceability: §3.1]` — `RUL-001`, `RUL-004`)
- **`user_id` Uniqueness (`RUL-001` / `DQF-001`):** `user_id` must be strictly unique across active accounts. The API Gateway / Auth Service must enforce a primary key check and **Block & Reject (`HTTP 409 Conflict`)** on duplicate registration attempts, firing a **P1 alert** immediately if a collision is detected (Tolerance: `0` duplicates).
- **`event_id` Sliding-Window Deduplication (`RUL-004` / `DQF-004`):** `event_id` must be globally unique per event record. Retransmitted events within a **24-hour sliding window** at ingestion must be deduplicated idempotently (acknowledge receipt to caller/webhook, drop duplicate from analytical and ledger queues, log telemetry duplicate count; Alert **P2** if duplicate rate $> 1\%$).

### 6.2 Timestamp Format Validation & DLQ (`[D13 Traceability: §3.2]` — `RUL-003`)
- **`registration_datetime` & `event_datetime` Validity (`RUL-003` / `DQF-003`):** All timestamps must conform to **ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ` or `YYYY-MM-DDTHH:MM:SS.sssZ`)**. Calendar months must be `01`–`12` and days valid for the month/year. Non-date literals (e.g., `'N/A'`, `'INVALID_TIMESTAMP'`, `'2026-02-30'`, `'2026-13-01'`, `'9999-99-99'` observed in `Users_Messy_Audit`) must be **quarantined to a Dead-Letter Queue (DLQ)** at ingestion schema validation. Alert **P1** if DLQ depth exceeds `10 records/hr`.

### 6.3 Referral Code Uniqueness & Cycle Prevention (`[D13 Traceability: §3.4]` — `RUL-005`, `RUL-016`)
- **`referral_code` Uniqueness (`RUL-005` / `DQF-005`):** Generated `referral_code` values must be unique system-wide, backed by a unique database index and pre-generation check. On collision, the Referral Service must regenerate with a new hash; alert **P1** if generation retry count $> 3$.
- **Self-Referral & Cycle Block (`RUL-016` / `DQF-016`):** Directional attribution (`referring_user_id` $\rightarrow$ `referred_user_id`) must reject self-referrals (`referring_user_id != referred_user_id`) and multi-node cyclical graphs at the API Gateway / Referral Fraud Prevention Service, alerting **P1** on suspected collusion rings.

### 6.4 Registration Profile Completeness (`[D13 Traceability: §4.1]` — `RUL-002`)
- **Mandatory Profile Attributes (`RUL-002` / `DQF-002`):** `acquisition_source`, `primary_device`, and `city` must not be `NULL` at registration completion (`D09`/`D13`). Raw pre-completion client telemetry may omit `acquisition_channel` (listed as Optional in `D08 #1` under `GAP-010`), while the completed profile's `acquisition_source` must satisfy `RUL-002`: Client SDK should prompt/block missing input, and API Gateway applies a safe fallback (`'Unknown'`) when unrecoverable, alerting **P2** if daily cohort missingness exceeds `1%` (Target: $< 0.5\%$). Production reconciliation of `acquisition_channel` (`D08`) vs. `acquisition_source` (`D09`/`D13`) remains **`To Be Verified`**.
- **Privacy Note (`D09` Sensitivity):** `city`, `age`, `gender`, `email`, and `full_name` are classified as `Restricted` in `D09`. Do **not** attach PII (`email`, `full_name`, phone) to analytical event payloads (`D07 §9.2`, Register Constraint 6).

---

## 7. Required Field and Schema Validation (Common Event Envelope)

Every event emitted across the platform must conform to the **Common Event Envelope** (`D08` Sheet 4, `Proposed`):

| Field | Data Type | Requirement | Validation Rule | Evidence / Open Question |
|---|---|---|---|---|
| `event_id` | `String` | **Required** (all events) | Non-empty, globally unique per event record (`D04 §2.2`). | Semantics `Verified` (D04); production format `To Be Verified` (`OQ-SG1-5`: UUID vs. prefixed string). |
| `event_name` | `String` | **Required** (all events) | Must match `SH1` (`snake_case`, past tense) and be registered in `D08`. | `Proposed` (`OQ-SG1-4` conflicts preserved). |
| `event_datetime` | `Datetime` | **Required** (all events) | Non-empty, valid ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ` / `.sssZ`). | `Proposed` (`OQ-E5` timezone rules). |
| `user_id` | `String` | **Required** (ordinary events; see `referral_invalidated` exception) | Stable, persistent, non-empty canonical ID; **never** an email or phone (`D04 §2.1`). For `referral_invalidated` (`D08 #29`, `SG1 §4.5`), the required non-null identity field is `referring_user_id`, while `referred_user_id` remains nullable before `S2` (do not require a separate `user_id` property on `referral_invalidated`). | Identity rule `Verified` (D04); `D08 #29`; `SG1 §4.5`; simulated `USR_*`; prod format `To Be Verified` (`ASM-008`). |
| `session_id` | `String` | **Conditional** (session-scoped events) | Unique per session; never interchangeable with `event_id` (`D04 §2.3`, `§3.3`). | `Supplied Data` (`SESS0000001`); prod format `To Be Verified` (`GAP-007`, `OQ-SG1-5`). |
| `transaction_id` | `String` | **Conditional** (wallet/ledger events) | Unique per ledger movement (`D04 §2.4`, `D06 §4.4`). | Absent from simulated workbooks (`GAP-003`); `To Be Verified`. |
| `referral_id` | `String` | **Conditional** (all 5 `SG1` referral events) | Unique per referral instance; server-generated at `S1` (`SG1 §3.2`). | Absent from simulated workbooks (`SIM-4`); `To Be Verified` (`OQ-SG1-1`). |
| `idempotency_key` | `String` | **Conditional** (reward & referral events; `To Be Verified` for `reward_corrected`) | SHA-256 digest per `SE2 §5.1` / `SG1 §4.6` formulas. For `reward_corrected` (`D08 #15`), whether `idempotency_key` is required and its key composition (given `provider_id` is absent) remain **`To Be Verified`**. | `Proposed` (`OQ-SG1-1`, `OQ-SE2-4`, `D08 #15`). |

---

## 8. Deduplication and Idempotency Recommendations (`Proposed`)

1. **General Event Deduplication (`RUL-004`):** Deduplicate by `event_id` over a 24-hour sliding window at ingestion.
2. **Reward Webhook & Ledger Idempotency (`SE2 §5.1`, `D08 Sheet 7`):**
   - **Documented Source Formula:** `idempotency_key = SHA256(user_id || activity_id || reward_event_type || provider_id)` (`SE2 §5.1`).
   - **Source Availability Caveat (`To Be Verified`):** Per `D08 #12–#15` and `SE2 §3.1–§3.4`, `provider_id` is **Required** for `reward_pending`, **Optional** for `reward_credited` and `reward_reversed` (e.g., first-party tasks), and **not defined** in `D08 #15` for `reward_corrected`. The canonical null-handling sentinel for `provider_id` (when absent) and the exact key composition for `reward_corrected` remain **`To Be Verified`** with Engineering.
   - **Behavior:** Store in an ingest cache (illustrative TTL: 7 days per `SE2 §5.1`; exact cache store `To Be Verified`). Duplicate partner webhooks must receive **`HTTP 200 OK`** acknowledgment (to prevent infinite partner retries) while being **discarded from ledger/analytical queues**.
3. **Referral Lifecycle Idempotency (`SG1 §4.6`, `D08 Sheet 7`):**
   - **Timestamp-Free Keys:** Compute deterministic SHA-256 keys without sub-day timestamps so network retries hash identically (`E-1` includes calendar date only for same-day re-share deduplication; `E-2` resolves `referring_user_id` via `referral_id` lookup). Finalize alongside `OQ-SG1-1`.

---

## 9. Timestamp, Timezone and Event-Ordering Rules

1. **UTC Storage Standard (`D08 Sheet 4`, `SE1 §5`):** Emit and store all `event_datetime`, `task_started_at`, `task_completed_at`, `requested_timestamp`, and `transition_timestamp` values in **ISO-8601 UTC** (`Z` suffix). Never store raw Excel serial numbers (observed in `01_Users_1000.registration_datetime`, `D07 SIM-8`) in production streams.
2. **Server vs. Client Clocks:** Record server receipt timestamp alongside client `event_datetime` where latency or offline skew may occur (`OQ-E6`). Do not compute reward credit latency (`KPI-E04`) solely from untrusted client clocks.
3. **State-Dependent Timestamp Nullability (`RUL-008` / `DQF-008`):**
   - `task_completed_at` **must be `NOT NULL`** if and only if `task_status == 'Completed'`.
   - Incomplete tasks (`Abandoned`, `Failed`, `Pending`) **must preserve `task_completed_at = NULL`**. Never impute missing completion timestamps.
4. **Out-of-Order Event Buffering (`SE2 §5.1` Rule 3, `D08 Sheet 7`):** If `reward_reversed` arrives before `reward_credited` (e.g., race condition in async partner callbacks), buffer it in a **Dead-Letter / Hold Queue** until the parent credit posts or escalates—never drop it silently or create a negative orphan reversal.
5. **Unresolved Timezone & Late-Arrival Rules (`To Be Verified`):**
   - `OQ-E5`: Whether daily bonus / streak resets use UTC calendar days or user local timezone.
   - `OQ-E1` / `OQ-SE1-1`: Maximum partner postback SLA timeout before classifying a pending task as `tracking_failed`.

---

## 10. User / Session Identification Considerations

1. **Canonical `user_id` (`D04 §2.1`, `§2.5`):** Must be an immutable, non-PII, system-generated string (`USR_*` in simulated data; production format `To Be Verified`). Never use email addresses or phone numbers as primary keys (`D04 §2.5` rule 7). Role-scoped fields (`referring_user_id`, `referred_user_id`) must reference the exact same `user_id` domain (`SG1 §3.2`).
2. **Session Identity & Zero-Session Users (`D04 §2.3`, `D14 §15.1`):**
   - `session_id` groups events within one active session and is never interchangeable with `event_id` (`D04 §3.3`).
   - **Critical Relational Rule (`RUL-011` / `D14 §15.1`):** Registered users may have `0` sessions (16 users in supplied data), and registration-triggered milestones may have `session_id IS NULL` (40 rows in `06_Milestones`). Downstream services and tests must allow `session_id IS NULL` for system/registration milestones while blocking **non-null** orphan `session_id` values that do not exist in `sessions`.
3. **Master Identity Parity (`RUL-007` / `DQF-007`):** Registration metadata (`acquisition_source`, `referral_source_detail`, `primary_device`) must flow from a single master identity store (`users`) so behavioral marts never drift from demographic tables.

---

## 11. Data-Quality Checks and Rejection Handling (`D13` Matrix)

| Rule ID | Target Entity & Field(s) | Placement Tier (`Proposed`) | Enforcement Action | Alert Threshold & SLA |
|---|---|---|---|---|
| `RUL-001` | `users.user_id` | API Gateway | Block & Reject (`HTTP 409 Conflict`) | `0` duplicates; **P1** immediately on collision. |
| `RUL-002` | `users` (`acquisition_source`, `primary_device`, `city`) | Client SDK / API Gateway | Block/prompt at Client; fallback `'Unknown'` at Gateway | `< 0.5%` missing; **P2** if $> 1\%$ daily cohort. |
| `RUL-003` | `users.registration_datetime` (and all event timestamps) | Ingestion ETL / Schema Reg. | Quarantine malformed dates to **DLQ** | `0` tolerance; **P1** if DLQ $> 10$ records/hr. |
| `RUL-004` | `events.event_id` | Ingestion ETL | Idempotent 24h sliding-window dedup (ack & drop) | `< 0.1%` retry dups; **P2** if $> 1\%$. |
| `RUL-005` | `users.referral_code` | API Gateway / Referral Svc | Pre-gen unique index check; regenerate on collision | `0` active collisions; **P1** if retries $> 3$. |
| `RUL-008` | `task_activity` (`task_completed_at`, `task_status`) | Staging Data Mart | Flag & quarantine status-timestamp mismatch | `0` tolerance; **P2** if mismatch $> 0$. |
| `RUL-009` | `task_activity` (`failure_reason`, `task_status`) | Client SDK / API Gateway | Enforce `SE1` 5-category enum; fallback `'system_error'` | `100%` `SE1` adherence; **P2** on unknown error. |
| `RUL-010` | `users` (`referral_source_detail`, `acquisition_source`) | Staging Data Mart | Preserve raw `NULL`; map `NULL` $\rightarrow$ `'Direct/Non-Referral'` only for secondary detail; retain `acquisition_source` (`D14 §16.3`). | `100%` valid conditional mapping. |
| `RUL-011` | `milestones.session_id` | Staging Data Mart | Pass through `NULL`; quarantine non-null orphan FK | `0` non-null orphan FKs; **P1** on orphan. |
| `RUL-012` | `reward_transactions` (`reward_status`, `task_id`) | Ingestion ETL / Event Bus | Enforce async `SE2` evaluation after task completion | `100%` decoupling (`GAP-002`). |
| `RUL-013` | `reward_transactions` (`transaction_id`, `amount`, `unit`) | Ingestion ETL / Ledger Svc | Reject credit lacking positive `amount`, `unit`, or `reference_id` | `0` tolerance; **P0** for unbacked credits. |
| `RUL-014` | `wallet_transactions` (`transaction_id`, `user_id`, `amount`) | Ingestion ETL / Ledger Svc | Strict double-entry balance; block unauthorized negative balance | `0` tolerance; **P0** immediately. |
| `RUL-015` | `withdrawal_requests` (`withdrawal_id`, `status`) | API Gateway / Withdrawal Svc | Enforce `SF1` state transition matrix; block illegal transitions | `0` tolerance; **P0** on illegal transition. |
| `RUL-016` | `referral_attribution` (`referring_user_id`, `referred_user_id`) | API Gateway / Fraud Svc | Block self-referral loops & cyclical graphs | `0` loops; **P1** on collusion ring. |

### 11.1 Staging & BI Rules Outside the 14-Rule Operational Matrix (`D13`)
Three `D13` rules (`RUL-006`, `RUL-007`, `RUL-017`) are intentionally excluded from the 14-rule ingestion/API matrix above because they govern downstream staging transformations and BI presentation rather than event-tracking ingress (`Proposed` — none are claimed implemented):
- **`RUL-006` (`DQF-006` — Trailing Empty Columns):** Drops unlabelled structural trailing columns (`col_AB...`) during Ingestion ETL staging; routed to **D16 Data Pipeline (§5.3)**.
- **`RUL-007` (`DQF-007` — Master Identity Parity):** Verifies `users` acquisition metadata matches downstream behavioral marts (`dbt` parity test); routed to **D10 (§4.1)** and **D16 (§6.2)**.
- **`RUL-017` (`DQF-017` — Synthetic Data Watermark):** Mandates `SIMULATED DATA - SYNTHETIC` classification tagging across all dashboards and analytical reports built from simulated data; routed to **D14 Dashboard Blueprint** and **D17 Privacy Governance (§2.1)**.

---

## 12. Error Logging and Monitoring Recommendations (`Proposed`)

1. **Structured Failure Logging (`SE1 §2`, `§5`):** Every failed, abandoned, or validation-failed task must emit `task_failed` with `failure_category` constrained to the **5 mandatory `SE1` categories**: `task_failed`, `tracking_failed`, `validation_failed`, `user_abandoned`, `system_error`. Include `failure_reason_code`, `failure_stage`, `elapsed_seconds`, and `provider_id` (where applicable).
2. **No PII or Secrets in Error Logs (`SE1 §5`, Register Constraint 6):** `error_details` and DLQ diagnostic logs must scrub emails, tokens, passwords, IP addresses (unless hashed/governed per D17), and payment credentials.
3. **Operational Alerting Tiers (`D13` SLAs):**
   - **P0 (Critical / Financial Integrity):** Unbacked currency credit (`RUL-013`), unbalanced ledger / unauthorized negative balance (`RUL-014`), illegal withdrawal state transition (`RUL-015`).
   - **P1 (High / Data Loss & Fraud):** Duplicate `user_id` (`RUL-001`), DLQ depth $> 10$/hr (`RUL-003`), referral code retry $> 3$ (`RUL-005`), non-null orphan `session_id` (`RUL-011`), referral collusion cycle (`RUL-016`).
   - **P2 (Medium / Quality Drift):** Registration field missingness $> 1\%$ (`RUL-002`), event duplicate rate $> 1\%$ (`RUL-004`), task status-timestamp mismatch (`RUL-008`), unknown failure string (`RUL-009`).

---

## 13. State-Machine and Event-Transition Rules

All state machines below are **`Proposed`** designs owned by `SE2`, `SF1`, and `SG1`:

### 13.1 Reward Lifecycle (`SE2 §4.2`)
- **Valid Transitions:** `NONE` $\rightarrow$ `PENDING` | `CREDITED`; `PENDING` $\rightarrow$ `CREDITED` | `REJECTED`; `CREDITED` $\rightarrow$ `REVERSED` | `CORRECTED`.
- **Prohibited Transitions (Must Block):**
  - `NONE` $\rightarrow$ `REVERSED` (cannot reverse a never-credited reward)
  - `PENDING` $\rightarrow$ `REVERSED` (must transition to `REJECTED` instead)
  - `REVERSED` $\rightarrow$ `CREDITED` (no state resurrection; use `reward_corrected` or a new activity/ledger row)
- **Open Question:** `OQ-SE2-2` (handling reversals after user has already withdrawn funds).

### 13.2 Withdrawal Lifecycle (`SF1 §2–§3`, `RUL-015`)
- **States:** `withdrawal_requested` $\rightarrow$ `withdrawal_under_review` (or stays pending/delayed) $\rightarrow$ terminal {`withdrawal_completed`, `withdrawal_rejected`, `withdrawal_reversed`}.
- **Rules:** Exactly one `withdrawal_requested` per `withdrawal_id`; at most one terminal transition; emit one transition record (`withdrawal_id`, `status_from`, `status_to`, `transition_timestamp`, plus `reason_category` for rejected/reversed).
- **Open Questions:** `OQ-5` (whether `withdrawal_completed` $\rightarrow$ `withdrawal_reversed` is permitted), `OQ-6` (rejection reason taxonomy), `OQ-10` (immediate vs. reserved balance debit).

### 13.3 Referral Lifecycle (`SG1 §5–§6`)
- **Valid Funnel:** `referral_created` (`S1`) $\rightarrow$ `user_registered` (`S2`, referral context) $\rightarrow$ `user_activated` (`S3`, referral context) $\rightarrow$ `referral_converted` (`S4`). Any non-terminal state may transition to `referral_invalidated` (`E-5`).
- **Prohibited Transitions (Must Block):**
  - `referral_created` $\rightarrow$ `user_activated` (cannot skip `S2` registration)
  - `user_registered` $\rightarrow$ `referral_converted` (cannot skip `S3` activation; Guardrail `G3`)
  - `referral_invalidated` / `expired` $\rightarrow$ any funnel state (terminal states cannot resurrect)
- **Open Question:** `OQ-SG1-3` (whether `referral_converted` $\rightarrow$ `referral_invalidated` is permitted for post-conversion fraud clawback).

---

## 14. Developer Implementation Checklist (`Proposed`)

1. [ ] **Resolve Pre-Build Open Questions:** Obtain Engineering/Product sign-off on `OQ-SG1-5` (`event_id`/`session_id` format), `OQ-SG1-4` (referral naming), `D06 OQ-5/OQ-10` (withdrawal debit & reversal), and `OQ-E1` (postback timeout).
2. [ ] **Implement Common Event Envelope:** Enforce all 4 required + 4 conditional envelope fields (`§7`) in shared tracking middleware (applying the `referral_invalidated` identity exception where `referring_user_id` is required/non-null and `referred_user_id` is nullable pre-`S2`).
3. [ ] **Instrument Priority P0/P1 Events First:** Implement `SP1` critical events (Identity, Task/Failure, Reward Ledger, Withdrawal Lifecycle, Referral Attribution) before secondary gamification events.
4. [ ] **Deploy Tiered Validation & DLQ (`D13`):** Implement `RUL-001`, `RUL-003`, `RUL-004`, `RUL-005`, `RUL-009`, `RUL-013`–`RUL-016` at their assigned tiers (`§11`).
5. [ ] **Verify Decoupled Reward & Ledger Flow:** Ensure `task_completed` never writes directly to `wallet_ledger`; enforce `idempotency_key` and `reversal_ref_id` append-only writes.
6. [ ] **Scrub PII:** Verify `error_details` and analytics payloads exclude `D09 Restricted` PII (`email`, `full_name`, raw credentials).
7. [ ] **Execute Acceptance Test Suite:** Run all QA test cases defined in `§15` and `SP1` in staging before production release.

---

## 15. QA and Acceptance Criteria (Testable Engineering Checks)

Per `progress_tracker.csv` Day 23 (*"Engineering acceptance tests must be testable"*), every criterion below defines an explicit **Given / When / Then** verification:

| Test ID | Rule / Spec Ref | Given (Precondition) | When (Action / Input) | Then (Expected Testable Outcome) |
|---|---|---|---|---|
| **QA-01** | `RUL-001` (`§3.1`) | Active user `USR_001` exists. | Registration API receives duplicate `user_id = "USR_001"`. | API returns **`HTTP 409 Conflict`**; duplicate row rejected; **P1 alert** fired. |
| **QA-02a** | `RUL-003` (`§3.2`) | Schema Registry active on ingress. | Single event arrives with `event_datetime = "2026-02-30T10:00:00Z"` or `"INVALID_TIMESTAMP"`. | Event is **rejected from main stream** and **routed to DLQ** with schema error metadata; **0 rows** enter clean stream. |
| **QA-02b** | `RUL-003` (`§3.2`) | Schema Registry & DLQ monitor active. | 11 malformed-timestamp events arrive within a 1-hour window (`> 10 records/hr`). | All 11 events are routed to DLQ **and** threshold monitor fires **P1 alert** (`Proposed` SLA). |
| **QA-03** | `RUL-004` / `SE2 §5.1` | `reward_credited` for `ACT_100` already processed. | Partner sends identical webhook retry within 24h (`same idempotency_key` / `event_id`). | Endpoint returns **`HTTP 200 OK`**; **0 new rows** written to `wallet_ledger` or `reward_events`; retry logged. |
| **QA-04** | `SE2 §5.1` Rule 3 | `reward_credited` for `ACT_200` has **not** arrived. | `reward_reversed` for `ACT_200` arrives first. | Event is **buffered in DLQ/Hold Queue**; **0 negative orphan rows** in `wallet_ledger`. |
| **QA-05** | `GAP-002` / `RUL-012` | User starts `TSK_01`. | Client emits `task_completed` only (no `task_validated`). | `task_completed` is logged; **0 balance change** occurs in `wallet_ledger`. |
| **QA-06** | `RUL-015` / `SF1` | Withdrawal `WDR_01` is in `withdrawal_requested`. | Service attempts direct transition to `withdrawal_completed` (skipping `withdrawal_under_review`). | Transition **blocked**; **P0 alert** fired; state remains `withdrawal_requested`. |
| **QA-07** | `RUL-016` / `SG1` | User `USR_A` owns `referral_code`. | `USR_A` attempts registration/attribution using own `referral_code` (`referring_user_id == referred_user_id`). | Referral attribution **blocked**; flagged as fraud attempt; **0 `referral_converted` credits** issued. |
| **QA-08a** | `RUL-009` / `SE1` (Tier 1) | Client SDK schema validator active. | Client attempts to emit `task_failed` with `failure_category = "unknown_bug"`. | **Tier 1 Client SDK rejects** payload against the 5-value `SE1` enum; event is not emitted. |
| **QA-08b** | `RUL-009` / `SE1` (Tier 2) | API Gateway fallback handler active (bypassed/legacy client). | API Gateway receives `task_failed` with `failure_category = "unknown_bug"`. | **Tier 2 API Gateway** maps value to `'system_error'` per `RUL-009` **and** fires **P2 alert**. |
| **QA-09** | `RUL-011` / `D14` | User `USR_Z` has `0` sessions. | Registration milestone arrives with `session_id = null`; second milestone arrives with `session_id = "SESS_FAKE"`. | `session_id = null` **passes through**; `session_id = "SESS_FAKE"` **quarantined as orphan FK** + **P1 alert**. |
| **QA-10** | PII Rule (`SE1 §5`) | Any event payload or error log. | Automated schema/regex scan inspects emitted JSON in staging. | **0 occurrences** of `email`, `full_name`, `password`, or auth tokens in `error_details` or event properties. |

*(Additional payload-specific QA tests are detailed in [`sp1_critical_event_payloads.md`](sp1_critical_event_payloads.md).)*

---

## 16. Dependencies, Assumptions and Unresolved Questions

| ID | Category | Unresolved Item / Dependency | Owner | Impact on Engineering |
|---|---|---|---|---|
| `ASM-008` | Assumption | No internal engineering docs available; current instrumentation unknown. | Engineering | Must inventory existing hooks before building `D15`/`SP1` schemas. |
| `OQ-SG1-5` | Open Question | Production formats for `event_id` and `session_id` unresolved across `D04`/`SE1`/`SE2`/`SG1`. | Analytics / Engineering | Must pick one canonical ID format (e.g., UUIDv4) before schema freeze. |
| `OQ-SG1-4` | Open Question | Referral event naming (`SG1` `user_registered` vs. brief `referral_registered` vs. `DCM-024` `referral_accepted`). | Analytics / Product | Must freeze final event names in `D08` Sheet 5. |
| `D06 OQ-3/5/10` | Open Question | Withdrawal transition log vs. request table (`OQ-3`), post-completion reversal (`OQ-5`), debit timing (`OQ-10`). | Product / Payments | Governs `withdrawal_*` table DDL and balance reservation logic. |
| `D06 OQ-6/7` | Open Question | Withdrawal rejection reason-code taxonomy (`OQ-6`) & reversal naming alignment (`OQ-7`). | Product / Analytics | Required for `withdrawal_rejected.reason_category` enum. |
| `OQ-E1` / `OQ-SE1-1` | Open Question | Max partner postback SLA timeout before `tracking_failed`. | Product / Engineering | Sets timeout threshold for async pending rewards. |
| `OQ-E4` / `OQ-E5` | Open Question | Multi-currency mission rewards (`OQ-E4`); UTC vs. local timezone for streaks (`OQ-E5`). | Product | Affects `reward_credited` payload cardinality & streak reset jobs. |
| `OQ-E6` | Open Question | Offline task caching with delayed sync. | Engineering | Determines replay-attack and timestamp-skew tolerances. |
| `OQ-SG1-1/2/3` | Open Question | `referral_id` generation (`OQ-SG1-1`), expiry window (`OQ-SG1-2`), post-conversion invalidation (`OQ-SG1-3`). | Product / Engineering | Governs referral service DDL and state machine. |
| `ASM-003` / `ASM-007` | Assumption | Supported payout methods differ across `SRC-001`/`003`/`009`; `10 INR` minimum is current-model only. | Product / Payments | Freezes `payout_method` enum and withdrawal threshold config. |

---

## 17. Handoff Notes and Limitations

1. **Simulated Data Warning (`RUL-017`):** All empirical counts cited in upstream deliverables (e.g., 1,000 users, 35,704 feature events, 9,846 tasks, 57.15% completion rate) come strictly from **fictional simulated workbooks** (`Supplied Data`), not actual VELOOP production traffic.
2. **Unsupplied Production Domains (`GAP-002`–`GAP-006`):** Wallet ledger, withdrawal lifecycle, and directional referral attribution have **zero** rows in the supplied workbooks. Engineering build-out of `D15`/`SP1` is a prerequisite to unblocking `D14` Dashboards `SO5`, `SO6`, and `SO7`.
3. **Approval Status:** This document is a **`Proposed`** engineering handoff specification awaiting manual review and Engineering/Product resolution of the open questions in `§16`.
