# VELOOP Rewards Analytics — D20 Implementation Backlog (Prioritized Backlog)

> **Document ID:** D20 (including Supporting Artifact `SU1 — Backlog Dependencies`)  
> **Deliverable Status:** **Complete** (Audited; individual backlog items `BL-001`–`BL-020` remain `Proposed`, `Blocked`, `To Be Verified`, or `Not Yet Implemented`)  
> **Evidence Baseline:** D02–D19 verified deliverables & `docs/requirements_and_deliverable_register.md`  
> **Data Integrity Notice (`RUL-017`):** All sample/test references in upstream deliverables (`D09`, `D10`, `D11`, `D14`, `D15`, `D18`) use **`SIMULATED DATA - SYNTHETIC`**. No actual VELOOP production telemetry, internal schemas, budgets, deadlines, or implementation commitments are claimed or invented in this backlog.

---

## 1. Purpose & Prioritization Methodology

This deliverable consolidates all evidence-backed gaps (`D03` `GAP-001`–`GAP-012`), data quality findings and rules (`D13` `DQF-001`–`DQF-017`, `RUL-001`–`RUL-017`), readiness deficits (`D18`: `4.31 / 5.0` Design Readiness vs. `0.44 / 5.0` Production Readiness; `2/30` simulated KPIs vs. `28/30` `To Be Verified` / `Blocked`), privacy & governance controls (`D17`), and unresolved assumptions/open questions (`D19`: `59` consolidated items) into an actionable, dependency-ordered implementation backlog (`BL-001`–`BL-020`).

### Prioritization Criteria
Items are prioritized using five evidence-based criteria rather than arbitrary timelines:
1. **Dependency Unblocking (`Phase 0`):** Eliminating unknown engineering/product baselines (`ASM-008`, `ASM-003`, `D15-OQ-1`–`3`, `OQ-SG1-4`–`5`) that block all downstream design-to-production translation.
2. **Financial Safety & Ledger Integrity:** Preventing silent balance drift, un-reconciled virtual currency conversions (`VEs`, `XP`, `Gems`, `Tokens`, `Spins`, `Badges`), and unaudited reward reversals or withdrawal transitions (`RUL-012`–`RUL-015`).
3. **Data Integrity & Auditability:** Preserving immutable Raw/Bronze audit history (`SQ1-10`), non-blocking schema validation (`SQ1-07`/`08` DLQ), out-of-order hold queuing (`SQ1-09`), downstream deduplication (`SQ1-11`), and referral anti-fraud/cycle prevention (`RUL-016`).
4. **Governance & Privacy Protection:** Enforcing `D17` 4-tier classification, `SR1` least-privilege RBAC, PII masking (`D14 §19.2`), credential/secret exclusion, and `RUL-017` synthetic-data isolation.
5. **Analytics & Decision Value:** Enabling all `30` `D11` KPIs with strict **Currency/Unit Isolation**, `SO1`–`SO7` BI dashboards (`D14`), and `SS1` change management (`GAP-011`).

---

## 2. Immediate Prerequisites vs. Later Enhancements

To avoid building dashboards on unverified telemetry or mixing financial ledger logic with analytics pipelines, the backlog strictly separates **Immediate Prerequisites** from **Later Enhancements**:

| Category | Backlog Items | Scope & Rationale |
| :--- | :--- | :--- |
| **Immediate Prerequisites (`Phase 0` & `Phase 1`)** | `BL-001` – `BL-007` | Engineering stack audit (`ASM-008`), schema/ID freeze (`D15-OQ-1..3`), Product rule resolution (`GAP-005`, `GAP-006`, `GAP-009`), authoritative double-entry Wallet Ledger (`D06 §4.4`), decoupled reward/reversal events (`SE2`), withdrawal state machine (`SF1`), and `SP1` critical-priority events. Nothing in `D14` or `D11` can run reliably in production until these are verified and implemented. |
| **Core Pipeline & Quality (`Phase 2` & `Phase 3`)** | `BL-008` – `BL-014` | Ingestion Collection Gate, DLQ (`RUL-003`), Hold Queue (`SE2 §5.1`), Raw/Bronze (`SQ1-10`), downstream telemetry dedup (`SQ1-11`), referral integrity (`SG1`, `RUL-016`), 12-entity Silver transforms (`D10`, `RUL-006..011`), Gold 30-KPI marts with Currency/Unit Isolation (`D11`), isolated `Analytics-Only Replay` (`SQ1-12`), and `SO1`–`SO7` BI dashboards (`D14`). |
| **Governance & Verification (`Phase 4` Core)** | `BL-015` – `BL-018` | `D17` 4-tier classification & `SR1` RBAC, PII masking & `RUL-017` synthetic tagging, `SS1` Change Log & versioning (`GAP-011`), and full staging `D15` QA suite (`QA-01..10`, `SP1-QA-01..07`) prior to production cutover. |
| **Later Enhancements (`Phase 4` Deferred)** | `BL-019` – `BL-020` | Secondary `D08` gamification events (streaks, spins, badges), session/acquisition dimensions (`GAP-007`, `GAP-010`), and long-term retention/disposal/compliance ratification (`D17-OQ-3`). Explicitly deferred so they do not delay financial ledger safety or core KPI delivery. |

---

## 3. Prioritized Backlog Summary (`BL-001`–`BL-020`)

The authoritative 11-column structured backlog is stored in [`D20_Prioritized_Backlog.csv`](file:///C:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/20_implementation_backlog/D20_Prioritized_Backlog.csv). Below is the phase-ordered summary:

| ID | Priority | Phase | Action / Requirement | Linked IDs | Dependencies | Role (Evidence-Supported) | Current Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BL-001` | **Critical** | Phase 0 | Engineering instrumentation & backend stack inventory | `ASM-008`, `ASM-001`, `D18`, `D19`, `GAP-001..012` | None | Engineering | `To Be Verified` |
| `BL-002` | **Critical** | Phase 0 | Freeze core identity, event & schema contracts (`user_id`, `event_id`, `D15-OQ-1..3`, `OQ-SG1-4..5`) | `GAP-001`, `GAP-004`, `GAP-007`, `GAP-010`, `D15-OQ-1..3`, `OQ-SG1-4..5` | `BL-001` | Engineering; Data Analyst | `Blocked` |
| `BL-003` | **Critical** | Phase 0 | Resolve product business rules, payout contradictions & boilerplate exclusions | `GAP-005`, `GAP-006`, `GAP-009`, `GAP-012`, `ASM-003..005`, `ASM-007`, `OQ-1..10`, `OQ-R1..R5`, `OQ-E1..E6` | None | Product / Operations | `To Be Verified` |
| `BL-004` | **Critical** | Phase 1 | Implement authoritative double-entry Wallet Ledger (`D06 §4.4`) & isolated `SQ1-06` Operational Replay | `GAP-003`, `DQF-014`, `RUL-014`, `SQ1-05`, `SQ1-06`, `KPI-WAL-01..05` | `BL-001`, `BL-002`, `BL-003` | Engineering | `Not Yet Implemented` |
| `BL-005` | **Critical** | Phase 1 | Implement decoupled reward lifecycle (`SE2`) & reversal events (`RUL-012`, `RUL-013`) | `GAP-002`, `GAP-004`, `DQF-012`, `DQF-013`, `RUL-012`, `RUL-013`, `SE2` | `BL-002`, `BL-004` | Engineering | `Not Yet Implemented` |
| `BL-006` | **Critical** | Phase 1 | Implement Withdrawal State Machine (`SF1`) with mandatory reason codes & timestamps | `GAP-005`, `GAP-009`, `DQF-015`, `RUL-015`, `SF1`, `KPI-WDR-01..06` | `BL-003`, `BL-004` | Engineering; Product / Operations | `Not Yet Implemented` |
| `BL-007` | **Critical** | Phase 1 | Instrument `D08` / `SP1` critical-priority core telemetry events (`#1,#2,#6,#8-#15,#23,#25-#29,#32-#37`) | `GAP-001`, `D08`, `SP1`, `D15`, `D18`, `SQ1-01..04` | `BL-002`, `BL-005`, `BL-006` | Engineering | `Not Yet Implemented` |
| `BL-008` | **High** | Phase 2 | Deploy Ingestion Collection & Schema Gate (`SQ1-07`), parallel DLQ (`SQ1-08`) & Hold Queue (`SQ1-09`) | `DQF-003`, `RUL-003`, `SQ1-07..09`, `SE2`, `D16` | `BL-002`, `BL-007` | Engineering | `Not Yet Implemented` |
| `BL-009` | **High** | Phase 2 | Deploy immutable Raw/Bronze store (`SQ1-10`) & downstream `event_id` dedup (`SQ1-11`, `RUL-004`) | `DQF-004`, `RUL-004`, `SQ1-10`, `SQ1-11`, `D16` | `BL-008` | Engineering | `Not Yet Implemented` |
| `BL-010` | **High** | Phase 2 | Enforce `SG1` referral attribution, `RUL-016` self-referral/cycle blocks & `RUL-001`/`005` uniqueness | `GAP-006`, `DQF-001`, `DQF-005`, `DQF-016`, `RUL-001`, `RUL-005`, `RUL-016`, `SG1` | `BL-003`, `BL-007`, `BL-009` | Engineering | `Not Yet Implemented` |
| `BL-011` | **High** | Phase 2 | Standardize third-party ad/offerwall attribution (`provider_id`, `failure_type`) per `D05 C4` | `GAP-008`, `D15-OQ-1`, `D05`, `D08`, `D15`, `KPI-ERN-04` | `BL-002`, `BL-005`, `BL-008` | Engineering; Product / Operations | `Proposed` |
| `BL-012` | **High** | Phase 3 | Build `D10` 12-entity Silver/Staging transforms (`U1-U14`) & `RUL-006`–`RUL-011` checks | `DQF-006..011`, `RUL-006..011`, `U1..U14`, `D10`, `D13`, `D14` | `BL-004`, `BL-009`, `BL-010` | Data Analyst; Engineering | `Not Yet Implemented` |
| `BL-013` | **High** | Phase 3 | Implement Gold KPI marts (30 `D11` KPIs) with Currency/Unit Isolation & `SQ1-12` Analytics Replay | `D11`, `SQ1-12`, `SQ1-13`, `D16`, `D18` | `BL-012` | Data Analyst; Engineering | `Not Yet Implemented` |
| `BL-014` | **Medium** | Phase 3 | Deploy `SO1`–`SO7` BI dashboards at `D14 §17` cadences & `RUL-002` pipeline health alerts | `SO1..SO7`, `RUL-002`, `DQF-002`, `SQ1-14`, `SQ1-15`, `D14` | `BL-013` | Data Analyst | `Not Yet Implemented` |
| `BL-015` | **High** | Phase 4 | Ratify & enforce `D17` 4-tier classification, `SR1` RBAC (`D14 §19.1`) & credential/secret exclusion | `D17`, `SR1`, `D14 §19.1`, `D17-OQ-1..3`, `ASM-006` | `BL-001` | Engineering; Product / Operations | `Proposed` |
| `BL-016` | **High** | Phase 4 | Implement PII masking/aggregation (`D17 §7`), Intern restriction & `RUL-017` synthetic tagging | `DQF-017`, `RUL-017`, `D14 §19.2`, `D17 §7`, `D17-OQ-1..2` | `BL-012`, `BL-015` | Engineering; Data Analyst | `Proposed` |
| `BL-017` | **Medium** | Phase 4 | Establish `SS1` Analytics Change Log, event/KPI versioning (`GAP-011`) & stakeholder training | `GAP-011`, `SS1`, `D17 §12`, `D18`, `SRC-006`, `ASM-007` | `BL-013`, `BL-015` | Data Analyst; Product / Operations | `Proposed` |
| `BL-018` | **Medium** | Phase 4 | Execute end-to-end staging `D15` QA suite (`QA-01..10`, `SP1-QA-01..07`) prior to cutover | `D15`, `SP1`, `QA-01..10`, `SP1-QA-01..07`, `RUL-002`, `RUL-010` | `BL-008`, `BL-009`, `BL-012`, `BL-013`, `BL-016` | Engineering; Data Analyst | `Not Yet Implemented` |
| `BL-019` | **Low** | Phase 4 | Instrument secondary `D08` gamification, session (`GAP-007`) & acquisition (`GAP-010`) telemetry | `GAP-007`, `GAP-010`, `D15-OQ-3`, `D08`, `D04`, `D11`, `ASM-002` | `BL-002`, `BL-007`, `BL-018` | Engineering; Data Analyst | `Proposed` |
| `BL-020` | **Low** | Phase 4 | Ratify retention windows, disposal SLAs, incident response & compliance (`D17-OQ-3`) | `D17 §8-§11`, `D17-OQ-3`, `D19` | `BL-015` | Product / Operations; Engineering | `To Be Verified` |

---

## 4. Supporting Artifact `SU1` — Backlog Dependencies & Critical Path

```mermaid
flowchart LR
    subgraph P0["Phase 0: Prerequisites"]
        BL001["BL-001: Stack Audit (ASM-008)"]
        BL003["BL-003: Product Rules & Gaps"]
        BL002["BL-002: Schema & ID Freeze"]
        BL001 --> BL002
    end

    subgraph P1["Phase 1: Financial & Core Events"]
        BL004["BL-004: Wallet Ledger (D06)"]
        BL005["BL-005: Reward/Reversal (SE2)"]
        BL006["BL-006: Withdrawal SM (SF1)"]
        BL007["BL-007: Critical SP1 Events"]
        BL002 --> BL004
        BL003 --> BL004
        BL001 --> BL004
        BL002 --> BL005
        BL004 --> BL005
        BL003 --> BL006
        BL004 --> BL006
        BL002 --> BL007
        BL005 --> BL007
        BL006 --> BL007
    end

    subgraph P2["Phase 2: Ingestion & Integrity"]
        BL008["BL-008: Gate / DLQ / Hold"]
        BL009["BL-009: Bronze & Dedup"]
        BL010["BL-010: Referral SG1 & RUL-016"]
        BL011["BL-011: 3rd-Party Attribution"]
        BL007 --> BL008
        BL008 --> BL009
        BL009 --> BL010
        BL003 --> BL010
        BL008 --> BL011
        BL005 --> BL011
    end

    subgraph P3["Phase 3: Silver / Gold / BI"]
        BL012["BL-012: Silver 12 Entities (D10)"]
        BL013["BL-013: Gold 30 KPIs & Replay"]
        BL014["BL-014: SO1-SO7 Dashboards"]
        BL004 --> BL012
        BL009 --> BL012
        BL010 --> BL012
        BL012 --> BL013
        BL013 --> BL014
    end

    subgraph P4["Phase 4: Governance, QA & Enhancements"]
        BL015["BL-015: D17 Classification & RBAC"]
        BL016["BL-016: PII Masking & RUL-017"]
        BL017["BL-017: SS1 Change Log & Training"]
        BL018["BL-018: Staging D15 QA Cutover"]
        BL019["BL-019: Secondary Events"]
        BL020["BL-020: Retention & Compliance"]
        BL001 --> BL015
        BL015 --> BL016
        BL012 --> BL016
        BL015 --> BL017
        BL013 --> BL017
        BL015 --> BL020
        BL013 --> BL018
        BL016 --> BL018
        BL018 --> BL019
    end
```

### Critical Path Analysis
- **Primary Critical Path:** `BL-001` → `BL-002` → `BL-004` → `BL-005` → `BL-007` → `BL-008` → `BL-009` → `BL-012` → `BL-013` → `BL-018`.
- **Parallelizable Tracks:**
  - `BL-003` (Product/Ops rules) can execute concurrently with `BL-001` (Engineering stack audit).
  - `BL-015` (Governance/RBAC ratification) can begin immediately after `BL-001` in parallel with Phase 1–3 buildout, unblocking `BL-016`, `BL-017`, and `BL-020`.
  - `BL-011` (3rd-party ad/offerwall standardization) runs in parallel with `BL-009`/`BL-010` once `BL-008` is deployed.

---

## 5. Key Risks & Verification Requirements

1. **Unverified Production Baseline (`ASM-008`):** Until `BL-001` is completed, all implementation effort estimates and backend integration assumptions remain `To Be Verified`.
2. **Cross-Currency Aggregation Corruption (`D16`):** Any Silver or Gold query that sums `VEs`, `XP`, `Gems`, `Tokens`, `Spins`, `Badges`, or fiat without explicit `currency`/`unit` grouping invalidates `D11` and `D14` reporting (`BL-004`, `BL-013`).
3. **Replay Boundary Contamination (`D16`):** Operational ledger replay (`SQ1-06`) must remain strictly isolated from analytics replay (`SQ1-12`) to prevent duplicate financial mutations or broken audit trails (`BL-004`, `BL-013`).
4. **Silent Synthetic-to-Production Leakage (`RUL-017`):** All test/staging outputs and simulated dashboards must retain explicit `SIMULATED DATA - SYNTHETIC` watermarks until `BL-018` staging QA cutover passes (`BL-016`, `BL-018`).
5. **Unversioned Product Rule Changes (`GAP-011`, `SRC-006`):** Because VELOOP reserves the right to change reward/exchange/withdrawal mechanics at any time, deploying dashboards without `SS1` versioning (`BL-017`) risks silent historical trend breaks.
