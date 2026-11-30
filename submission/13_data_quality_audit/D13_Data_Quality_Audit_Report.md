# Deliverable 13: Data Quality Audit Report (D13)

**Project Title:** VELOOP Rewards Data Analyst Internship — Task 01  
**Deliverable ID:** D13 — Data Quality Audit  
**Author:** Abhishek Pal (Data Analyst Intern)  
**Report Date:** 2026-11-30  
**Audit Standard:** Comprehensive Multi-Dimensional Quality Audit & Forensics  
**Data Classification:** **STRICTLY SIMULATED DATA** (Synthetic telemetry; never live VELOOP production logs)  
**Governing Inputs:** [`D12_Data_Quality_Findings.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Data_Quality_Findings.csv), [`D12_Dataset_Profile_Summary.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Dataset_Profile_Summary.csv), [`D12_Cross_Dataset_Profiling.md`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Cross_Dataset_Profiling.md), [`D12_Simulated_Data_Profiling_Report.md`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/12_simulated_data_profiling/D12_Simulated_Data_Profiling_Report.md)  
**Companion Artifacts:** [`D13_Data_Quality_Findings_Register.csv` (SM1)](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Data_Quality_Findings_Register.csv), [`D13_Data_Quality_Rule_Placement_Matrix.csv` (SN1)](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Data_Quality_Rule_Placement_Matrix.csv), [`D13_Messy_Data_Reconciliation_Matrix.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Messy_Data_Reconciliation_Matrix.csv)  

---

## 1. Executive Summary & Quality Scorecard

This document represents the formal **Data Quality Audit (Deliverable 13)** for the VELOOP Rewards analytical ecosystem. Building directly upon the empirical baselines established in Deliverable 12 (D12 — Simulated Data Profiling), this audit provides a rigorous, forensic examination across **103,651 simulated records** spanning 9 datasets in two source workbooks (`VELoop_Rewards_Data_01.xlsx` and `VELOOP_Simulated_User_Behavior_1000.xlsx`).

### 1.1 Executive Audit Verdict
The simulated VELOOP ecosystem demonstrates **exceptional relational integrity** (100% valid referential integrity with zero orphan records across core operational tables). However, the audit reveals three distinct classes of data quality phenomena that must be strictly separated:
1. **Injected Synthetic Audit Defects:** Deliberately introduced synthetic flaws in dedicated audit sheets (`Users_Messy_Audit` containing 8 duplicate rows, 8 missing profile attributes, and 4 timestamp corruptions; `10_Event_Data_Quality_Audit` containing 10 duplicate event replays).
2. **Synthetic Generator Anomalies:** Flaws arising from unconstrained pseudorandom generation, notably a **referral code birthday collision** where two referral codes are erroneously shared by four distinct users.
3. **Legitimate State-Dependent Business Logic NULLs:** Significant volumes of non-populated cells (such as 4,219 uncompleted task timestamps, 6,275 non-applicable task failure reasons, and 846 non-referral acquisitions) that represent valid domain states rather than data errors.
4. **Architectural Schema Gaps:** The complete absence of dedicated ledgers for **Rewards (MDG-01 / DQF-013)**, **Wallet Balances (MDG-02 / DQF-014)**, **Withdrawals (MDG-03 / DQF-015)**, and **Directional Referrals (MDG-04 / DQF-016)**, which represent the primary analytical roadblock to production KPI reporting.

### 1.2 Enterprise Data Quality Scorecard

| Quality Dimension | Evaluated Scope | Compliance Rating | Key Finding / Observation | Finding ID |
|---|---|:---:|---|:---:|
| **Referential Integrity** | All child foreign keys across users & sessions | **100.0% (EXCELLENT)** | Zero orphan records. 7,913 sessions, 35,704 events, 6,667 daily rollups, and 9,846 tasks map cleanly to parent entities. | DQF-011 |
| **Completeness (Business Logic)** | Task timestamps, failure reasons, referrals | **100.0% (LOGICAL)** | 100% adherence to state dependency. Completed tasks have timestamps; failed tasks have reasons; nulls are legitimate. | DQF-008, DQF-009, DQF-010 |
| **Completeness (Profile Data)** | Clean demographic baseline (`Users_1000_Clean`) | **93.0% (GOOD)** | Clean users have zero profile nulls; sparse referral details account for remaining null cells. | DQF-002, DQF-010 |
| **Uniqueness (Clean Baseline)** | Clean user & event tables (`01_Users_1000`, `03_Feature_Events`) | **99.6% (GOOD)** | Primary keys unique; isolated synthetic collision on referral codes (`VL644238`, `VL901676`). | DQF-005 |
| **Uniqueness (Audit Variants)** | Messy audit sheets (`Users_Messy_Audit`, sheet `10`) | **DEFECTIVE (BY DESIGN)** | Isolated 8 duplicate user rows (Rows 1001–1008) and 10 duplicate event replays (Rows 35705–35714). | DQF-001, DQF-004 |
| **Validity & Format** | Data types, timestamp formatting, calendar domains | **99.6% (GOOD)** | Valid across clean sheets; 4 injected date corruption flaws isolated in `Users_Messy_Audit` (impossible month 14, string 'N/A'). | DQF-003, DQF-006 |
| **Cross-Workbook Consistency** | Demographics vs Behavioral workbooks | **70.6% (MODERATE DRIFT)** | 29.4% relative drift in referral user count (154 in `01_Users_1000` vs 119 in `Users_1000_Clean`). | DQF-007, DQF-012 |
| **Accuracy & Ground Truth** | Repository-wide synthetic data | **LIMITED (SYNTHETIC)** | Fictional telemetry without server logs; uniform distribution lacking real-world diurnal/network entropy. | DQF-017 |
| **Schema Completeness** | Core financial & ledger domains | **CRITICAL GAP** | 4 missing tables (Rewards, Wallet, Withdrawals, Referrals); 10,600 target records unsupplied. | DQF-013 to DQF-016 |

---

## 2. Injected Audit Defects: Forensic Messy Data Reconciliation

To support **Deliverable 13 (Audit Messy Data)**, a cell-by-cell forensic comparison was executed between [`Users_Messy_Audit`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/source%20datasets/VELoop_Rewards_Data_01.xlsx) (1,008 rows) and [`Users_1000_Clean`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/source%20datasets/VELoop_Rewards_Data_01.xlsx) (1,000 rows).

All 20 identified discrepancies are cataloged in [`D13_Messy_Data_Reconciliation_Matrix.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Messy_Data_Reconciliation_Matrix.csv).

### 2.1 The 8 Injected Duplicate User Records (DQF-001)
The messy sheet contains exactly 1,008 rows, representing 1,000 distinct users plus 8 appended records at the bottom of the table (Excel rows 1001 to 1008):

| Messy Excel Row | User ID | Replicated Original Row | Clean Field Parity | Audit Finding Classification | Recommended Ingestion Handling |
|:---:|:---:|:---:|:---:|---|---|
| **Row 1001** | `VLUSR000779` | Row 779 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1002** | `VLUSR000335` | Row 335 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1003** | `VLUSR000272` | Row 272 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1004** | `VLUSR000803` | Row 803 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1005** | `VLUSR000217` | Row 217 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1006** | `VLUSR000409` | Row 409 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1007** | `VLUSR000813` | Row 813 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |
| **Row 1008** | `VLUSR000095` | Row 95 | 100% Identical | Injected Duplicate Record (DQF-001) | Deduplicate on `user_id`; preserve earliest occurrence. |

*Forensic Finding:* All 8 records are exact bit-for-bit row duplicates. In production, such errors simulate race conditions during account creation or HTTP POST retries without an idempotent idempotency key.

### 2.2 The 8 Injected Missing Profile Attributes (DQF-002: Rows 2–9)
In the first eight user records of `Users_Messy_Audit`, exactly one cell per row was replaced with a `NULL` value across eight distinct demographic attributes:

| Messy Row | User ID | Affected Column | Value in Clean Sheet | Injected Messy Value | Analytical & Pipeline Impact | Finding ID |
|:---:|:---:|---|---|:---:|---|:---:|
| **Row 2** | `VLUSR000001` | `city` | `Bhubaneswar` | `NULL` | Impairs geographic segmentation; default to 'Unknown'. | DQF-002 |
| **Row 3** | `VLUSR000002` | `acquisition_source` | `Direct` | `NULL` | Breaks attribution modeling; default to 'Unassigned'. | DQF-002 |
| **Row 4** | `VLUSR000003` | `primary_device` | `Android` | `NULL` | Harms device experience telemetry; impute from user-agent. | DQF-002 |
| **Row 5** | `VLUSR000004` | `onboarding_status` | `Completed` | `NULL` | Distorts activation funnel; derive from milestone achievements. | DQF-002 |
| **Row 6** | `VLUSR000005` | `last_login_datetime` | `2026-09-17 14:00:00` | `NULL` | Conceals user recency; impute from max session timestamp. | DQF-002 |
| **Row 7** | `VLUSR000006` | `email_verification_status`| `Pending` | `NULL` | Security compliance risk; default account to 'Unverified'. | DQF-002 |
| **Row 8** | `VLUSR000007` | `age` | `38` | `NULL` | Distorts demographic age curves; impute cohort median (34). | DQF-002 |
| **Row 9** | `VLUSR000008` | `gender` | `Female` | `NULL` | Privacy dimension; retain as 'Not Disclosed'. | DQF-002 |

### 2.3 The 4 Injected Datetime Corruption Flaws (DQF-003: Rows 22–25)
In rows 22 through 25 of `Users_Messy_Audit`, severe data type and semantic calendar corruptions were injected into `registration_datetime`:
1. **Row 22 (`VLUSR000021`): Temporal Drift (-91.6 days).** Clean: `2026-08-28 01:53:00` (serial `46252.08`) $\rightarrow$ Messy: `2026-05-28 10:35:00` (serial `46160.44`). Distorts cohort retention tracking.
2. **Row 23 (`VLUSR000022`): Temporal Drift (+18.1 days).** Clean: `2026-06-10 05:51:00` (serial `46173.24`) $\rightarrow$ Messy: `2026-06-28 09:20:00` (serial `46191.39`). Forward shift causes user activity to precede registration.
3. **Row 24 (`VLUSR000023`): String Literal Injection in Datetime Field.** Clean: `2026-07-09 09:52:00` (serial `46202.41`) $\rightarrow$ Messy: `'N/A'`. Causes fatal parse exceptions in strongly typed database loaders.
4. **Row 25 (`VLUSR000024`): Impossible Calendar Date (Semantic Error).** Clean: `2026-05-26 18:16:00` (serial `46158.76`) $\rightarrow$ Messy: `'2026-14-02 12:00'` (Invalid Month 14). Violates calendar rules.

### 2.4 Duplicate Telemetry Replays in Sheet `10_Event_Data_Quality_Audit` (DQF-004)
In `VELOOP_Simulated_User_Behavior_1000.xlsx`, sheet `10_Event_Data_Quality_Audit` contains **35,714 rows** (compared to 35,704 in clean sheet `03_Feature_Events`).
- Exactly **10 duplicate telemetry events** were identified at the end of the sheet (Rows 35705 to 35714).
- Replicated Event IDs: `EVT00006040`, `EVT00006379`, `EVT00011275`, `EVT00014772`, `EVT00017051`, `EVT00021600`, `EVT00025552`, `EVT00028196`, `EVT00030205`, `EVT00034075`.
- *Root Cause:* Mobile SDK network retry loops where identical event IDs are retransmitted upon transient network drops without an idempotency check.

---

## 3. Investigation of Referral Code Birthday Collisions (DQF-005)

In [`01_Users_1000`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/source%20datasets/VELOOP_Simulated_User_Behavior_1000.xlsx), field-level profiling surfaced that `referral_code` contains **998 distinct values across 1,000 rows**.

A forensic investigation was conducted to determine whether this represents duplicate user accounts or a synthetic generation flaw:

```
Referral Code Collision Analysis:
[Code: VL644238]
  ├── User 1: VLUSR000031 | neha.mishra31@outlook.com    | macOS   | Kochi
  └── User 2: VLUSR000209 | tanya.pandey209@outlook.com   | Android | Thiruvananthapuram

[Code: VL901676]
  ├── User 1: VLUSR000067 | ananya.mishra67@outlook.com  | iOS     | Mysuru
  └── User 2: VLUSR000501 | tanya.patel501@gmail.com     | Android | Bengaluru
```

### 3.1 Audit Verdict: Synthetic Collision, NOT Duplicate Users
1. **Completely Distinct Demographics:** All 4 users have different user IDs, different email addresses, different primary devices, different operating systems, and different residential cities.
2. **Root Cause (Birthday Problem in PRNG):** The synthetic generator utilized a 6-digit numeric pattern (`VL` + 6 digits, yielding 1,000,000 combinations). When generating 1,000 records without enforcing a `UNIQUE` constraint or collision rejection loop, the probability of at least one collision is $P(\text{collision}) \approx 39.3\%$. The presence of 2 collisions is mathematically normal for an unconstrained PRNG.
3. **Severe Production Risk (DQF-005):** In a production rewards application, this defect is **High Severity (P1)**. If user `VLUSR000031` invites a friend using `VL644238`, the referral service would encounter a non-deterministic lookup, potentially crediting bonus points and financial payout rights to user `VLUSR000209`.
4. **Remediation Rule (RUL-005):** Application services must enforce a database-level `UNIQUE` constraint on referral codes and implement an atomic pre-generation validation loop with cryptographic UUIDs.

---

## 4. Legitimate Business Logic NULLs: Why NULL != Error

A core objective of this audit is to rigorously distinguish legitimate domain-driven NULLs from defective missing data. Naïve data cleaning pipelines frequently attempt to impute or drop NULL cells, which corrupts valid analytical models.

### 4.1 Task Completion Timestamps (`05_Task_Activity.task_completed_at` — DQF-008)
- **Observed NULLs:** **4,219 rows (42.85%)** of 9,846 total task records.
- **Audit Cross-Check:**
  - Tasks with `task_status = 'Completed'`: Exactly **5,627 rows** $\rightarrow$ **100.0% populated** (5,627 timestamps, 0 nulls).
  - Tasks with `task_status = 'Abandoned'`: Exactly **2,051 rows** $\rightarrow$ **100.0% NULL** (0 timestamps).
  - Tasks with `task_status = 'Failed'`: Exactly **1,520 rows** $\rightarrow$ **100.0% NULL** (0 timestamps).
  - Tasks with `task_status = 'Pending'`: Exactly **648 rows** $\rightarrow$ **100.0% NULL** (0 timestamps).
- **Audit Verdict (DQF-008):** **100% LEGITIMATE BUSINESS LOGIC NULL**. An incomplete, failed, or pending task by definition has not completed. Imputing a timestamp would falsely indicate task success and distort SLA velocity metrics.

### 4.2 Task Failure Reasons (`05_Task_Activity.failure_reason` — DQF-009)
- **Observed NULLs:** **6,275 rows (63.73%)** of 9,846 total task records.
- **Audit Cross-Check:**
  - Tasks with `task_status = 'Completed'`: Exactly 5,627 rows $\rightarrow$ **100.0% NULL** (0 failure reasons).
  - Tasks with `task_status = 'Pending'`: Exactly 648 rows $\rightarrow$ **100.0% NULL** (0 failure reasons).
  - Tasks with `task_status IN ('Abandoned', 'Failed')`: Exactly **3,571 rows** $\rightarrow$ **100.0% POPULATED** across 5 valid reason categories (`Validation failed`: 732, `Task unavailable`: 722, `Timeout`: 710, `Incomplete action`: 706, `User exited`: 701).
- **Audit Verdict (DQF-009):** **100% LEGITIMATE CONDITIONAL NULL**. Successful and pending tasks cannot have a failure reason.

### 4.3 Sparse Referral Detail Dimension (`referral_source_detail` — DQF-010)
- **Observed NULLs:** **846 rows (84.60%)** in `01_Users_1000` (and 881 rows in `Users_1000_Clean`).
- **Audit Cross-Check:** Only users acquired via referral programs have referral source metadata (154 users in behavioral workbook; 119 in clean workbook, all with value `'Friend/Family'`). The remaining users were acquired via Organic Search, Direct Traffic, Paid Social, etc.
- **Audit Verdict (DQF-010):** **100% LEGITIMATE SPARSE DIMENSION NULL**.

### 4.4 Nullable Milestone Foreign Key (`06_Milestones.session_id` — DQF-011)
- **Observed NULLs:** **40 rows (0.83%)** of 4,799 milestone records.
- **Audit Cross-Check:** These 40 rows belong exclusively to the **16 registered users** who never logged an active session in `02_Sessions`. These milestones represent account initialization achievements triggered by registration auth events (`source_event = 'registration'`).
- **Audit Verdict (DQF-011):** **100% LEGITIMATE RELATIONAL NULL**. In relational modeling, a nullable foreign key containing NULL does not violate referential integrity.

---

## 5. Cross-Workbook Discrepancies & Consistency Analysis

A comparative analysis of the two source workbooks surfaced significant data consistency disconnects:

### 5.1 Referral Population Divergence (DQF-007)
- In [`01_Users_1000`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/source%20datasets/VELOOP_Simulated_User_Behavior_1000.xlsx): Exactly **154 users** have `referral_source_detail = 'Friend/Family'` (15.4%).
- In [`Users_1000_Clean`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/source%20datasets/VELoop_Rewards_Data_01.xlsx): Exactly **119 users** have `referral_source_detail = 'Friend/Family'` (11.9%).
- **Variance:** 35 users (a 29.4% relative discrepancy between workbooks).
- **Analytical Impact (DQF-007):** If analysts join behavioral telemetry from workbook 2 with demographic attributes from workbook 1, cohort sizing for referral channel conversion will fail reconciliation checks. A centralized dbt staging model must establish `Users_1000_Clean` as the Single Source of Truth (SSOT).

### 5.2 Trailing Structural Column Artifact (Column AB — DQF-006)
- Both `Users_1000_Clean` and `Users_Messy_Audit` contain a 28th column (`Column AB`) with an empty header string and 1,000 completely blank cells.
- **Root Cause (DQF-006):** Spreadsheet grid export boundary artifact where formatting was applied to column 28 during Excel generation.
- **Remediation (RUL-006):** Ingestion pipelines must drop untyped trailing blank columns automatically.

---

## 6. Structural Schema & Field Availability Gaps

The primary architectural deficiency in the supplied data is the complete absence of four core operational dataset groups:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   UNSUPPLIED DATASET ARCHITECTURE GAPS                 │
├─────────────────────────┬──────────────┬───────────────┬───────────────┤
│ Target Dataset Group    │ Expected Vol │ Actual Status │ Primary Risk  │
├─────────────────────────┼──────────────┼───────────────┼───────────────┤
│ Rewards Ledger          │ 5,000 rows   │ NOT SUPPLIED  │ GAP-002/DQF-13│
│ Wallet Ledger           │ 3,500 rows   │ NOT SUPPLIED  │ GAP-003/DQF-14│
│ Withdrawals & Payouts   │ 1,200 rows   │ NOT SUPPLIED  │ GAP-005/DQF-15│
│ Referral Graph          │   900 rows   │ NOT SUPPLIED  │ GAP-006/DQF-16│
└─────────────────────────┴──────────────┴───────────────┴───────────────┘
```

### 6.1 Semantic Decoupling Risk (GAP-002 / DQF-012)
In `05_Task_Activity`, 100% of Completed tasks (5,627 rows) have `reward_status = 'Credited'`.
- *Critical Finding:* This hardcoded 1:1 mapping conceals postback drops, third-party validation latency, fraud review rejections, and partner chargebacks.
- *Architecture Requirement:* Enforce the decoupling principle defined in Deliverable 05 (§C3) and Deliverable SE2: $\text{Task Completed} \neq \text{Reward Credited}$.

### 6.2 Rewards Ledger Absence (MDG-01 / DQF-013)
The complete omission of a dedicated Rewards Ledger (target 5,000 records) prevents computing virtual currency inflation, reward credit latency (KPI-E04), and reversal rates (KPI-E07).

### 6.3 Solvency & Balance Lineage Absence (GAP-003 / GAP-004 / MDG-02 / DQF-014)
Users have static `xp_balance` fields in demographic tables, but zero ledger records exist to verify mathematical lineage. Without a double-entry ledger (MDG-02 / DQF-014), wallet solvency cannot be mathematically proven.

### 6.4 Withdrawal Lifecycle Absence (GAP-005 / MDG-03 / DQF-015)
Zero withdrawal requests or status transition records exist, blocking evaluation of cash-out velocity, gateway failure rates, and all 10 D06 withdrawal KPIs.

### 6.5 Directional Referral Graph Absence (GAP-006 / MDG-04 / DQF-016)
Workbooks contain isolated referral codes but zero directional links connecting referred users to referring users, preventing viral K-factor modeling and fraud ring detection.

---

## 7. Data Quality Rule Placement Architecture (Artifact SN1)

To ensure operational readiness, all 17 findings are mapped to a multi-tiered validation architecture in [`D13_Data_Quality_Rule_Placement_Matrix.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Data_Quality_Rule_Placement_Matrix.csv):

```
                                  DATA INGESTION & PIPELINE TIERS
 ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
 │   CLIENT SDK    │ ====> │   API GATEWAY   │ ====> │ INGESTION / DLQ │ ====> │ WAREHOUSE / DBT │
 └─────────────────┘       └─────────────────┘       └─────────────────┘       └─────────────────┘
   • RUL-002: Profile        • RUL-001: Unique User    • RUL-003: ISO Date       • RUL-007: SSOT Sync
   • RUL-009: Error Enum     • RUL-005: Unique Code    • RUL-004: Deduplication  • RUL-008: Status Logic
                             • RUL-015: State Machine  • RUL-006: Schema Trim    • RUL-011: FK Integrity
```

### 7.1 Tier Enforcement Policies
1. **Tier 1 — Client SDK & Mobile Ingress:** Validate mandatory form fields, enforce taxonomy enums (SE1 failure categories), and generate client-side idempotency keys.
2. **Tier 2 — API Gateway & Auth Service:** Block duplicate registrations (HTTP 409), enforce referral code uniqueness, and reject invalid state transitions.
3. **Tier 3 — Ingestion Stream & Dead-Letter Queue (DLQ):** Schema registry enforcement for ISO-8601 timestamps; quarantine malformed date strings (like `'N/A'` or `'2026-14-02'`) to DLQ for engineer alert.
4. **Tier 4 — Staging ETL & dbt Transformation:** Deduplicate streaming replays, auto-trim trailing empty Excel columns, enforce referential integrity tests, and validate state-dependent null logic.
5. **Tier 5 — BI Presentation & Reporting Marts:** Mandatory metadata tagging (`SIMULATED DATA`), and safe default mappings for sparse dimensions (`'Direct / Non-Referral'`).

---

## 8. Accuracy Limitations & Lack of Ground Truth (DQF-017)

In compliance with project integrity constraints, the following fundamental limitations must govern all downstream analytics:
1. **Synthetic Telemetry Uniformity (DQF-017):** The 35,704 feature events exhibit an unnaturally uniform temporal spread across days and hours. Real-world patterns (night-time diurnal lulls, network drop surges, traffic peaks during promotions) are absent.
2. **Zero Production Server Logs:** No server-side Apache/Nginx access logs, database WAL logs, or payment gateway webhooks exist. All findings represent synthetic artifacts.
3. **Absence of Real Latency:** Processing latency between task start and completion is synthetically randomized and does not reflect actual server execution or third-party SDK load times.
4. **Governance Mandate:** All dashboards (D14), pipeline blueprints (D16), and readiness scorecards (D18) must label findings as derived from simulated models.

---

## 9. Prioritized Remediation Roadmap (Proposed Backlog)

All remediations are strictly **Proposed** engineering specifications; none have been executed on locked project assets:

| Priority | Finding Ref | Target Domain | Proposed Engineering Action | Downstream Deliverable |
|:---:|:---:|---|---|---|
| **P0 (Critical)** | DQF-012, DQF-014 | Wallet & Rewards | Implement double-entry ledger architecture; decouple task completion from reward crediting via SE2 event bus. | D06 (§4.4), D10 (§7), D16 (§4.4) |
| **P0 (Critical)** | DQF-015 | Withdrawals | Enforce SF1 withdrawal lifecycle state machine; implement gateway reconciliation logs. | D06 (§6), SF1, D16 (§4.5) |
| **P1 (High)** | DQF-001, DQF-004 | Ingestion | Deploy Redis/Kafka sliding-window deduplication on `user_id` and `event_id`. | D15 (§3.1), D16 (§4.2) |
| **P1 (High)** | DQF-003 | Schema Registry | Implement strict ISO-8601 validation at Kafka ingress; quarantine non-date literals to DLQ. | D15 (§3.2), D16 (§5.1) |
| **P1 (High)** | DQF-005 | Referral Service | Enforce unique database constraint on `referral_code`; implement collision rejection loop. | D07 (§4.2), D15 (§3.4) |
| **P2 (Medium)** | DQF-002, DQF-010 | User Dimension | Configure dbt staging models with safe default fallbacks ('Unknown', 'Direct'). | D10 (§4.1), D16 (§6.2) |
| **P2 (Medium)** | DQF-007 | Cross-Workbook | Designate `Users_1000_Clean` as SSOT; deprecate isolated demographic tables. | D10 (§4.1), D18 Readiness |
| **P3 (Low)** | DQF-006 | Staging ETL | Deploy automated trailing empty column trimmer in ingestion scripts. | D16 (§5.3) |
| **P4 (Info)** | DQF-008, DQF-009, DQF-011 | Analytical Models | Document state-dependent conditional null validation rules in dbt test suite. | D05 (§3.2), D10 (§4.5) |
| **P4 (Info)** | DQF-013, DQF-016, DQF-017 | Architecture & Governance | Establish synthetic data disclaimers and define mock fixtures for missing tables. | D14 Blueprint, D18 Readiness |

---

## 10. Audit Sign-Off & Governance Statement

1. **Evidence Grounding:** All metrics, row counts, and defect classifications were computed directly from source datasets and verified against Deliverable 12 baselines.
2. **Protection Boundary Verification:** Zero modifications were made to locked deliverables D01–D11, Deliverable 12, source datasets, or project registers.
3. **Artifact Integrity:** All companion matrices ([`D13_Data_Quality_Findings_Register.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Data_Quality_Findings_Register.csv), [`D13_Data_Quality_Rule_Placement_Matrix.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Data_Quality_Rule_Placement_Matrix.csv), and [`D13_Messy_Data_Reconciliation_Matrix.csv`](file:///c:/Users/Abhishek%20pal/OneDrive/Documents/VEloop%20Internship/submission/13_data_quality_audit/D13_Messy_Data_Reconciliation_Matrix.csv)) are synchronized with this master report.
