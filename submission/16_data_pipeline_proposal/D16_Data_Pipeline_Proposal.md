# Deliverable 16 (D16) — Data Pipeline Proposal

## 1. Document Control, Executive Summary & Objectives

### 1.1 Document Control

| Field | Value |
|---|---|
| **Deliverable ID** | D16 (Deliverable 16) |
| **Deliverable Title** | Data Pipeline Proposal |
| **Supporting Artifact** | `SQ1` — Pipeline Component Register *(scheduled separately)* |
| **Scheduled Window** | Day 24 (`registers/progress_tracker.csv`) |
| **Date** | 2026-12-01 |
| **Status** | **Complete / Closed** (historical authoring status: Draft — Awaiting Independent Review; **All pipeline designs are `Proposed`; `ASM-008` applies**) |
| **Primary Dependencies** | `D10` (Logical Data Model), `D13` (Data Quality Audit), `D14` (Dashboard Blueprint), `D15` + `SP1` (Developer Analytics Handoff) |
| **Upstream Domain Specs** | `D04`–`D09`, `D11` (KPI Catalogue), `D12` (Simulated Data Profiling) |

### 1.2 Executive Summary & Objectives
Deliverable 16 (`D16`) defines the **vendor-agnostic, conceptual data pipeline architecture (`Proposed`)** required to transport VELOOP Rewards telemetry and operational state snapshots from source producers through immutable raw landing, cleansed `D10` dimensional modeling, and `D13` quality gates into `D14`'s seven analytical dashboards (`SO1`–`SO7`).

Core objectives:
1. **Preserve Authoritative Boundaries:** Keep registration uniqueness, financial ledger double-entry atomicity, withdrawal adjudication, and referral fraud blocking inside **authoritative operational backend services**—never inside the analytics pipeline or BI dashboards.
2. **Guarantee Auditability & Zero Silent Event Loss:** Land every received event envelope (including duplicate, malformed, and out-of-order receipts where technically feasible) in an **immutable Raw/Bronze layer**, while routing invalid schemas to a Dead-Letter Queue (DLQ) and early reversals to an Out-of-Order Hold Queue.
3. **Enforce `D13` Data Quality (`RUL-001`–`RUL-017`):** Map every quality rule to its exact operational or analytical enforcement layer.
4. **Align Processing Cost with Analytical Need:** Use batch and micro-batch processing (`D14 §17`) by default, reserving real-time streaming strictly for the `SO5` analytical wallet ledger mirror.

---

## 2. Scope, Epistemic Policy & Architecture Principles

### 2.1 Evidence & Terminology Legend

| Label | Meaning | Application in D16 |
|---|---|---|
| **Confirmed** | Explicitly verified in locked upstream project deliverables (`D02`–`D15`) or control registers. | Upstream `D10` entities, `D11` 30 KPIs, `D13` 17 rules, `D14 §17` cadences, `D15`/`SP1` contracts. |
| **Supplied Data** | Observed only in the two fictional assignment workbooks (`SIMULATED DATA - SYNTHETIC`). | Offline baseline only; never ingested into production marts or presented as live VELOOP metrics. |
| **Proposed** | Recommended future engineering/data architecture design. | **All pipeline layers, storage tiers, transformations, refresh schedules, monitoring, and ownership.** |
| **Assumption** | Temporary assumption requiring confirmation (`ASM-008`). | No internal VELOOP engineering, database, or cloud infrastructure documentation is available. |
| **To Be Verified** | Requires confirmation from VELOOP Engineering, Product, or Finance before build. | Actual cloud/broker/warehouse stack, retention windows, exact HTTP codes, and unresolved `OQ-*` items. |

### 2.2 Core Architecture Principles (`Proposed`)
1. **Operational Authority Separation:** Wallet double-entry enforcement, double-spend prevention, and withdrawal state transitions belong exclusively to authoritative backend services. The analytics pipeline performs **monitoring, reconciliation, anomaly detection, and reporting**.
2. **Immutable Raw Preservation:** Raw/Bronze never mutates or overwrites source `NULL`s (`RUL-008`, `RUL-010`, `RUL-011`) and retains duplicate receipts with receipt metadata where feasible.
3. **Telemetry Dedup $\neq$ Financial Idempotency:** `RUL-004` (`24-hour` `event_id` deduplication) protects analytical tables from duplicate telemetry; `SE2 §5.1` (`idempotency_key`) protects the operational ledger from double-crediting.
4. **Vendor-Agnostic Pragmatism:** No specific cloud vendor, message broker, warehouse, or cost/SLA figure is invented (`ASM-008`).

---

## 3. End-to-End Pipeline Architecture & Flow (`Proposed`)

```mermaid
flowchart LR
    subgraph OPS["Authoritative Operational Systems (Engineering Owned)"]
        AUTH["Auth & Identity DB (RUL-001)"]
        TASK["Task & Offerwall Engine (D05)"]
        LED["Financial Ledger Service (RUL-013, RUL-014, SE2 Idempotency)"]
        WDR["Withdrawal Service (RUL-015, SF1 Adjudication)"]
        REF["Referral & Fraud Service (RUL-005, RUL-016, SG1)"]
        SDK["Client SDK & 3rd-Party Partner Webhooks"]
        OP_REPLAY["Operational Ledger Replay (Authorized Engineering Only, SE2 Idempotency)"]
    end

    subgraph ING["Collection & Quarantine (Engineering + Data)"]
        GATE["Event Collection & Schema Gate (D15 Envelope, RUL-003)"]
        DLQ["Dead-Letter Queue (Malformed / RUL-003)"]
        HOLD["Out-of-Order Hold Queue (SE2 5.1 Rule 3)"]
    end

    subgraph ANA["Analytics Data Pipeline (Data / Analytics Owned)"]
        RAW["Immutable Raw / Bronze (All Receipts Incl. Malformed/Out-of-Order Where Feasible, Dup Metadata, Raw NULLs)"]
        DEDUP["Downstream Telemetry Dedup (RUL-004 24h Window)"]
        STG["Staging / Silver Layer (D10 Entities + D13 Quality Rules RUL-001–016)"]
        GOLD["Curated / Gold Layer (D11 30 KPIs, SO1-SO7 Marts, Currency/Unit Isolation)"]
        REC["Monitoring, Reconciliation & P0/P1/P2 Alerting"]
    end

    subgraph BI["BI & Governance (Data + Product/Ops Review Only)"]
        DASH["SO1-SO7 Dashboards (RBAC, PII Masking, RUL-017 Tag)"]
    end

    AUTH & TASK & LED & WDR & REF & SDK -- "Emits D08/SP1 Events" --> GATE
    OP_REPLAY -. "Separate Authorized Financial Replay" .-> LED
    GATE -- "All Receipts (Audit Preservation)" --> RAW
    GATE -- "Invalid Schema/Date (Parallel Route)" --> DLQ
    GATE -- "Early reward_reversed (Parallel Route)" --> HOLD
    RAW -- "Valid Receipts" --> DEDUP
    DEDUP --> STG
    DLQ & HOLD -. "Analytics-Only Replay (Never Operational Financial Replay)" .-> DEDUP
    STG --> GOLD
    STG --> REC
    GOLD --> DASH
    REC -- "Alerts & Evidence (No BI Adjudication)" --> OPS
```

---

## 4. Source Systems, Event Producers, Collection & Authoritative Boundaries

### 4.1 Source Systems & Supplied Synthetic Baseline
1. **Authoritative Operational Sources (`To Be Verified` per `ASM-008`):**
   - Identity & Profile Store (`users`), Task/Offerwall Engine (`task_activity`), Financial Wallet Ledger (`wallet_ledger`), Withdrawal State Store (`withdrawals`), Referral Attribution Store (`referrals`), and third-party Ad/Offerwall postback webhooks (`D05 C4`).
2. **Supplied Synthetic Workbooks (`Supplied Data`, Offline Baseline Only — `SIMULATED DATA - SYNTHETIC`):**
   - **Behavioral Workbook (`VELOOP_Simulated_User_Behavior_1000.xlsx`):** Contains **`103,651` profiled records across 9 sheets** (`D12`).
   - **User Workbook (`VELoop_Rewards_Data_01.xlsx`):** Contains `Users_1000_Clean` and `Users_Messy_Audit` (with injected duplicates, malformed dates, and trailing columns), described independently and **never combined** with the `103,651` behavioral count or ingested into live analytical marts (`RUL-017`).

### 4.2 Event Producers, Collection & Identity Uniqueness (`RUL-001` Boundary)
- **Event Producers (`D08`, `D15`, `SP1` — `Proposed`):**
  - **Client SDK (App/Web):** Emits discovery, session, and interaction events (`task_viewed`, `task_opened`, `task_started`, `task_completed`, `task_failed` including `failure_category = "user_abandoned"`).
  - **Authoritative Backend Services:** Emit `user_registered`, `task_validated`, `reward_*` (`SE2`), `withdrawal_*` (`SF1`), `wallet_transaction_*` (`D06`), and `referral_*` (`SG1`).
- **Collection Gate:** Validates the `D15 §7` Common Event Envelope (`event_id`, `event_name` per `SH1`, `event_datetime` ISO-8601 UTC, and `user_id` or `referring_user_id` on `referral_invalidated`).
- **`RUL-001` (`DQF-001`) Boundary:** `user_id` uniqueness is enforced at the **authoritative registration/database layer** (exact HTTP status code `To Be Verified`). The analytics pipeline performs **downstream uniqueness checks and P1 alerting** in Staging/Silver without claiming operational registration authority.

### 4.3 Downstream Telemetry Deduplication (`RUL-004` vs. Financial Idempotency)
- **Telemetry Deduplication (`RUL-004`):** Runs **downstream of Raw/Bronze** (`Raw` $\rightarrow$ `Staging/Silver`) using a `24-hour sliding window` on `event_id` to prevent duplicate analytical rows (`P2` alert if duplicate rate $> 1\%$). Persistence and retention mechanics remain **`To Be Verified`**.
- **Financial Idempotency (`SE2 §5.1`):** Enforced in the authoritative Ledger/Webhook service via `idempotency_key`. A 24-hour `event_id` telemetry window is **never** a universal financial idempotency guarantee.

### 4.4 Reward Credit Ingestion & Validation (`RUL-013`, `SE2`, `GAP-002`)
- Authoritative Ledger Service enforces `RUL-013` before crediting: every `reward_credited` (`D08 #12`) must carry `transaction_id`, `amount > 0`, defined `reward_unit`, and non-null `reference_id`, strictly decoupled from `task_completed` (`GAP-002`).
- Analytics ingestion reconciles `reward_credited` events against `wallet_ledger` (`reward_credit`) records and fires **P0** alerts on any unbacked credit anomaly.

### 4.5 Wallet Ledger Solvency & Double-Entry Reconciliation (`RUL-014`, `D06 §4.4`)
- Authoritative Financial Ledger Service enforces double-entry debit/credit balance, transaction atomicity, and negative-balance prohibition (`RUL-014`).
- Analytics pipeline mirrors `wallet_ledger` into the `SO5` analytical mart for **solvency monitoring and reconciliation**, firing **P0** alerts on any detected imbalance.

---

## 5. Storage, Immutable Raw/Bronze, Quarantine & Staging/Silver

### 5.1 Storage Tiers, Immutable Raw/Bronze & Schema Gate (`RUL-003`, DLQ, Hold Queue)
- **Conceptual Storage (`Proposed`, Vendor-Agnostic per `ASM-008`):**
  1. **Append-Only Object/Blob Store:** Hosts Raw/Bronze and DLQ archives.
  2. **Analytical Warehouse:** Hosts Staging/Silver (`D10`) and Curated/Gold (`D14` marts).
  3. **Low-Latency Key-Value Cache:** Supports sliding-window deduplication and idempotency lookups (exact store & TTL `To Be Verified`).
- **Immutable Raw/Bronze Preservation:** Lands **every received event envelope and original payload**, including duplicate receipts (tagging duplicate status and receipt metadata) and malformed/out-of-order receipts where technically feasible, while preserving all original `NULL` values.
- **Parallel Quarantine Routing (`RUL-003`, `SE2 §5.1`):**
  - **Dead-Letter Queue (DLQ):** Routes events failing ISO-8601 UTC or calendar month/day validation (`RUL-003`; **P1** alert if $> 10$ records/hr).
  - **Out-of-Order Hold Queue:** Buffers `reward_reversed` arriving before `reward_credited` (`SE2 §5.1` Rule 3) until the parent credit resolves.

### 5.2 Staging/Silver Transformations & `D10` Entity Alignment
Staging/Silver transforms deduplicated Raw events into the canonical **`D10` Logical Data Model entities**:
- `users` (`28` fields), `sessions` (`11` fields), `tasks` *(Proposed logical entity, `D10 §4.3`)*, `task_activity` (`9` fields), `reward_events` (`18` fields), `wallet_ledger` (`9` canonical `D09` fields), `withdrawals` (`11` fields), `withdrawal_transitions`, `referrals` (`20` fields), `events` + payload families (`8 + 32` fields), `milestones` (`4` fields), and `exchange_events` (`4` fields).
- Enforces `D14 §15.1` relational `LEFT OUTER JOIN` contracts so the `16` zero-session users and `40` `session_id IS NULL` registration milestones are never dropped.

### 5.3 Structural & Conditional Quality Gates (`RUL-006`, `RUL-008`, `RUL-010`, `RUL-011`)
- **`RUL-006` (Trailing Empty Columns):** Automated trimmer drops unlabelled structural trailing columns (`col_AB...` where header is `NULL` and non-null count $= 0$) during staging ingestion.
- **`RUL-008` (Task Timestamp Consistency):** Preserves `task_completed_at IS NULL` for `Abandoned`, `Failed`, and `Pending` tasks; flags/quarantines mismatches (`> 0` $\rightarrow$ **P2** alert).
- **`RUL-010` (Acquisition Channel Sparsity):** Preserves raw `NULL` values in Bronze; derives a separate analytical classification attribute (`'Direct/Non-Referral'` for `NULL` secondary `referral_source_detail`) in Silver/Gold while retaining each user's original `acquisition_source` (`D14 §16.3`). Per `D14 §16.3`, preserve `Organic Search`, `Direct`, `Social Media`, `WhatsApp`, `Telegram`, and `Other` as distinct acquisition channels (never collapse them into one `'Direct/Non-Referral'` category), and map unknown/unmapped sources to `'Unknown / Unattributed'`.
- **`RUL-011` (Milestone Session Nullability):** Passes through `milestones.session_id IS NULL`; quarantines non-null orphan foreign keys (**P1** alert).

---

## 6. Curated/Gold Layer, `D14` `SO1`–`SO7` Marts & Refresh Strategy

### 6.1 Analytical Data Layer (`D11` 30 KPIs, Currency/Unit Isolation)
Curated/Gold materializes `D11`'s **30 approved KPIs** (`KPI-E01`–`E08`, `KPI-1`–`10`, `E2-1`–`7`, `D11-N01`–`N05`) at `D14 §17` grains, enforcing **strict Currency/Unit Isolation** (`OQ-8`: never sum virtual credits and fiat currencies without an approved conversion specification).

### 6.2 Master Identity Parity (`RUL-007`) & BI Integration (`D14` `SO1`–`SO7`, `RUL-017`)
- **`RUL-007` (Master Identity Parity):** Staging/Gold tests verify zero drift between `users` acquisition metadata and downstream behavioral rollups.
- **BI Integration (`SO1`–`SO7`):** Serves the 7 `D14` dashboards (`80` catalogued widgets) with RBAC (`D14 §19.1`), PII masking (`D14 §19.2`), and mandatory `RUL-017` `SIMULATED DATA - SYNTHETIC` classification tagging whenever synthetic data is displayed.

### 6.3 Proposed Refresh & Processing Strategy (`D14 §17`)
All cadences below are **`Proposed`** analytical mart schedules—**not** operational SLAs, throughput guarantees, or cost commitments:

| Dashboard | Mart / Pipeline | Mode (`Proposed`) | Refresh Cadence (`D14 §17`) | Operational Boundary |
|---|---|---|---|---|
| **SO5** | Wallet (Double-Entry Ledger Mart) | **Real-Time Streaming** | Real-Time | Analytical solvency mirror; operational double-spend prevention remains in Ledger Service. |
| **SO6** | Withdrawals (Payout Queue Mart) | **Micro-Batch** | 5-Minute Micro-Batch | Analytical mart refresh only—**never** a 5-minute payout-processing SLA. |
| **SO4** | Rewards (Task Telemetry Stream) | **Micro-Batch** | 15-Minute Micro-Batch | Tracks partner SDK drop-offs (`KPI-E06`) and credit latency (`KPI-E04`). |
| **SO1, SO3, SO7** | Executive, Engagement, Referrals | **Hourly Micro-Batch** | Hourly Micro-Batch | Supports DAU/feature adoption, executive health, and referral funnel monitoring. |
| **SO2** | User Analytics (Dimensional Mart) | **Daily Batch** | Daily Batch (`02:00 UTC`) | Cost-efficient refresh for demographics, acquisition channels, and weekly cohorts. |

---

## 7. `D13` Rule Enforcement Matrix (`RUL-001`–`RUL-017`)

| Rule ID | Finding | Enforcement Layer (Operational vs. Analytics) | Validation / Action | Failure Handling | Alert (`D13`) | Owner (`Proposed`) |
|---|---|---|---|---|---|---|
| `RUL-001` | `DQF-001` | **Authoritative:** Registration/DB; **Analytics:** Silver | Unique `user_id` check (HTTP code `To Be Verified`). | Operational reject; Analytics flag collision. | **P1** ($>0$ dup) | **Engineering**; **Data** |
| `RUL-002` | `DQF-002` | **Operational:** Client/GW; **Analytics:** Silver | `acquisition_source`, `primary_device`, `city` `NOT NULL` at reg completion. | Client prompt; GW `'Unknown'`; Bronze keeps `NULL`. | Target `<0.5%`; **P2** ($>1\%$) | **Engineering**; **Data** |
| `RUL-003` | `DQF-003` | **Analytics:** Schema Gate (`§5.1`) | ISO-8601 UTC & valid month/day. | Quarantine to **DLQ**. | **P1** ($>10$/hr) | **Engineering** / **Data** |
| `RUL-004` | `DQF-004` | **Analytics:** Raw $\rightarrow$ Silver (`§4.3`) | `event_id` 24h sliding-window telemetry dedup. | Keep receipt in Bronze; drop dup in Silver. | Target `<0.1%`; **P2** ($>1\%$) | **Engineering** / **Data** |
| `RUL-005` | `DQF-005` | **Authoritative:** Referral DB; **Analytics:** Silver | Unique `referral_code` index + pre-gen check. | Regenerate hash on collision. | **P1** ($>3$ retries) | **Engineering** |
| `RUL-006` | `DQF-006` | **Analytics:** Staging ETL (`§5.3`) | Drop unlabelled trailing empty columns (`col_AB...`). | Auto-trim & drop column. | Informational | **Data / Analytics** |
| `RUL-007` | `DQF-007` | **Analytics:** Silver Mart (`§6.2`) | `users` acquisition parity vs. behavioral marts. | Fail staging test; block stale promotion. | `0` drift | **Data / Analytics** |
| `RUL-008` | `DQF-008` | **Analytics:** Silver Mart | `task_completed_at` `NOT NULL` iff `Completed`. | Keep `NULL` in Bronze; quarantine mismatch. | **P2** ($>0$) | **Data / Analytics** |
| `RUL-009` | `DQF-009` | **Operational:** Client/GW; **Analytics:** Silver | `failure_reason` `NOT NULL` + `SE1` 5-category enum. | Enforce at Client; fallback `'system_error'`. | **P2** (unknown) | **Engineering**; **Data** |
| `RUL-010` | `DQF-010` | **Analytics:** Silver Mart | Preserve raw `NULL`; derive `'Direct/Non-Referral'` detail attribute; preserve distinct `acquisition_source` channels & map unknown to `'Unknown / Unattributed'` (`D14 §16.3`). | Separate analytical field; never collapse channels; retain `acquisition_source`. | `100%` valid | **Data / Analytics** |
| `RUL-011` | `DQF-011` | **Analytics:** Silver Mart | `milestones.session_id` `NULL` allowed; non-null FK valid. | Pass `NULL`; quarantine non-null orphan. | **P1** (orphan) | **Data / Analytics** |
| `RUL-012` | `DQF-012` | **Authoritative:** Event Bus/Ledger; **Analytics:** Reconcile | Async `SE2` evaluation after `task_completed` (`GAP-002`). | Monitor decoupling adherence. | `100%` decoupled | **Engineering**; **Data** |
| `RUL-013` | `DQF-013` | **Authoritative:** Ledger; **Analytics:** Reconcile (`§4.4`) | Credit needs `transaction_id`, `amount > 0`, `unit`, `reference_id`. | Operational reject; Analytics alert. | **P0** (unbacked) | **Engineering**; **Data** |
| `RUL-014` | `DQF-014` | **Authoritative:** Ledger; **Analytics:** Solvency (`§4.5`) | Double-entry balance; no unauthorized negative balance. | Block unbalanced tx; solvency audit. | **P0** (imbalance) | **Engineering**; **Data/Fin** |
| `RUL-015` | `DQF-015` | **Authoritative:** Withdrawal Svc; **Analytics:** Audit | Enforce `SF1` state machine transitions. | Operational block; Analytics anomaly flag. | **P0** (illegal tx) | **Engineering**; **Ops** |
| `RUL-016` | `DQF-016` | **Authoritative:** Fraud Svc; **Analytics:** Graph Monitor | Block self-referrals & multi-node cycles. | Operational block; viral ring monitor. | **P1** (ring/loop) | **Engineering**; **Data/Ops** |
| `RUL-017` | `DQF-017` | **Analytics:** BI Layer | Tag simulated models `SIMULATED DATA - SYNTHETIC`. | Mandatory watermark/metadata tag. | `100%` compliance | **Data / Analytics** |

---

## 8. Monitoring, Reconciliation, Alert Severity & Failure Recovery

- **Alerting & Reconciliation:** `P0`/`P1`/`P2` alerts per `D13` SLAs above; automated cross-domain reconciliation between `SE2` reward events, `wallet_ledger`, and `SF1` withdrawal transitions.
- **Quarantine:** Invalid payloads $\rightarrow$ **DLQ** (`RUL-003`); early `reward_reversed` $\rightarrow$ **Hold Queue** (`SE2 §5.1` Rule 3).
- **Strict Replay Boundary:**
  - **Analytics Replay:** Reprocesses DLQ or Raw/Bronze events into **Staging/Silver and Curated/Gold analytics** using `RUL-004` `event_id` deduplication. **Analytics replay NEVER resubmits, mutates, or re-executes financial transactions.**
  - **Operational Ledger Replay:** Must be a **separately authorized, controlled Engineering process** using the approved `SE2 §5.1` financial idempotency specification (`idempotency_key`).

---

## 9. Security, Privacy, Access Control & Governance

- **PII Minimization (`D09` Sensitivity & Register Constraint 6):** `Restricted` fields (`email`, `full_name`, `age`, `gender`, `city`, `consent_status`, `marketing_opt_in` per `D09` and `D15 §6.4`) are excluded from analytical event payloads (`D15`) and masked in BI (`D14 §19.2`: phone last-4 digits, masked UPI/bank IDs).
- **RBAC (`D14 §19.1`):** 4-tier access separating Executive, Product & Growth Ops, Finance & Compliance, and Support & Adjudication.
- **Synthetic Tagging (`RUL-017`):** Every model or dashboard surface displaying simulated baseline data must display `SIMULATED DATA - SYNTHETIC`.

---

## 10. Ownership & Operating Model (`Proposed`)

- **Engineering (Backend / Mobile / Platform):** Owns authoritative operational systems (Identity/Auth, Financial Ledger, Withdrawal Service, Referral/Fraud Service), Client SDKs, Event Collection, Schema Registry, DLQ/Hold Queue infrastructure, and any separately authorized operational ledger replay.
- **Data / Analytics Engineering:** Owns Raw/Bronze audit retention, downstream `RUL-004` deduplication, Staging/Silver (`D10`), `D13` analytical tests, Curated/Gold (`D11` 30 KPIs), reconciliation monitors, analytics replay, and `RUL-017` tagging.
- **Product / Operations / Finance:** Owns resolution of open business rules (`OQ-*`, `ASM-*`), schema change approvals (`SS1`), and reviewing analytical alerts/evidence. **Analytics dashboards do NOT adjudicate withdrawals or fraud**—withdrawal state decisions remain with the authorized **Withdrawal Service**, and referral fraud decisions remain with the authorized **Referral/Fraud process**.

---

## 11. Dependencies, Assumptions, Risks & Open Questions (`To Be Verified`)

- **Infrastructure (`ASM-008`):** Actual cloud provider, message broker, warehouse, orchestrator, cache store, and retention/persistence windows are unknown.
- **Schema & Naming (`D06`/`D08`/`D15`):** `OQ-SG1-5` (`event_id`/`session_id` formats), `OQ-SG1-4` (referral naming), `provider_id` null-sentinel & `reward_corrected` idempotency key (`D08 #15`), `ticket_reference` scope on automated corrections, `acquisition_channel` vs. `acquisition_source`, `currency` vs. `unit`, and `D08-OQ-4` (`ad_validation_failed`).
- **Business & Operational Rules:** `D06 OQ-3/5/6/7/10` (withdrawal storage, post-completion reversal, rejection taxonomy, debit timing), `OQ-R1`–`R4`, `OQ-E1`–`E6` (postback SLA, timezone, offline sync), `ASM-003` (payout methods), `ASM-007` (`10 INR` threshold), and exact HTTP status codes (`RUL-001`, `RUL-015`).

---

## 12. Implementation Phases & Acceptance Criteria (`Proposed`)

1. **Phase 1 — Resolve Pre-Build Open Questions:** Engineering/Product sign-off on `ASM-008` stack, `OQ-SG1-4/5`, `D06 OQ-3/5/6/10`, and `OQ-E1`.
2. **Phase 2 — Collection, Raw/Bronze & Quarantine:** Deploy Schema Gate (`RUL-003`), immutable Raw landing, DLQ, Hold Queue, and downstream `RUL-004` dedup.
3. **Phase 3 — Staging/Silver (`D10`) & `D13` Tests:** Materialize `D10` entities with `RUL-006`/`007`/`008`/`010`/`011` tests and `D14 §15.1` `LEFT JOIN`s.
4. **Phase 4 — Curated/Gold (`D14` `SO1`–`SO7`) & Reconciliation:** Deploy `D11` 30 KPIs at `D14 §17` cadences, `P0`/`P1`/`P2` reconciliation alerts, RBAC, and `RUL-017` tagging.

**Acceptance Criteria:**
- [ ] Raw/Bronze retains all received envelopes (including duplicates/raw `NULL`s) with `0` silent drops.
- [ ] `RUL-001`–`RUL-017` execute at their assigned operational or analytical layers.
- [ ] Analytics replay reprocesses Silver/Gold cleanly without triggering any operational ledger mutation.
- [ ] `SO1`–`SO7` refresh at `D14 §17` cadences with Currency/Unit Isolation enforced and `Restricted` PII masked.

---

## 13. Traceability to Approved Project Artifacts (`D02`–`D15`)

| Artifact | Contribution to D16 |
|---|---|
| `D04`–`D07` (`SD1`, `SE1`, `SE2`, `SF1`, `SG1`) | Domain lifecycles, `GAP-002` decoupling, `SE2 §5.1` & `SG1 §4.6` idempotency, `SF1` state machine. |
| `D08` + `SH1` | 44 Proposed events, Common Event Envelope, `SH1` naming standard, Sheet 7 delivery rules. |
| `D09` | 13 canonical entities, field types, and `Restricted` PII sensitivity classifications. |
| `D10` | Logical entity-relationship model, PK/FK keys, and append-only `wallet_ledger`. |
| `D11` | 30 approved KPI formulas and grain dependencies. |
| `D12` | `103,651` profiled behavioral records across 9 sheets + separate `Users_1000_Clean`/`Users_Messy_Audit` findings. |
| `D13` | `RUL-001`–`RUL-017`, `P0`/`P1`/`P2` alert SLAs, and explicit `§4.2`–`§4.5`, `§5.1`, `§5.3`, `§6.2` routings. |
| `D14` | `§15` join contracts, `§16` guardrails, `§17` refresh cadences (`SO1`–`SO7`), `§19` RBAC & PII masking. |
| `D15` + `SP1` | 23 critical event payload schemas, Common Envelope exception (`referral_invalidated`), and testable QA criteria. |
