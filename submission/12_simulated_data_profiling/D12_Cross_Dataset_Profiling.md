# D12 — Cross-Dataset Relationship & Integrity Analysis (SIMULATED DATA)

**Deliverable ID:** D12 — Supporting Analysis Artifact  
**Analysis Date:** 2026-11-30  
**Data Nature:** Strictly Synthetic / Simulated Telemetry (`source datasets\`)  
**Scope:** Cross-table relational validation, candidate key integrity, and entity coverage across 9 available simulated sheets.

---

## 1. Executive Summary & Relational Integrity Verdict

An exhaustive cross-table referential integrity and join analysis was conducted across all supplied simulated sheets from `VELOOP_Simulated_User_Behavior_1000.xlsx` and `VELoop_Rewards_Data_01.xlsx`.

### Key Relational Verdicts:
1. **User Referential Integrity: 100% CLEAN (0 Orphan Records)**
   - All `user_id` values referenced across `02_Sessions`, `03_Feature_Events`, `04_Daily_Activity`, `05_Task_Activity`, and `06_Milestones` strictly belong to the parent user population in `01_Users_1000` (`VLUSR000001`–`VLUSR001000`).
   - Zero orphan user records exist in any downstream behavioral sheet.
2. **Session Referential Integrity: 100% CLEAN (0 Orphan Sessions)**
   - All 7,611 session IDs referenced in `03_Feature_Events`, all 4,612 session IDs referenced in `05_Task_Activity`, and all 3,248 session IDs in `06_Milestones` exist in `02_Sessions`.
   - Zero orphan session references exist in the workbook.
3. **Task Completion Timestamp Logic: 100% CONSISTENT**
   - 100% of tasks with `task_status = 'Completed'` (5,627 rows) have a valid `task_completed_at` timestamp.
   - 100% of incomplete tasks (2,051 Abandoned, 1,520 Failed, 648 Pending) have `task_completed_at = null`.
   - Null completion timestamps are confirmed as **legitimate business logic nulls**, not data quality errors.
4. **User Engagement Segmentation (984 Active vs. 16 Inactive):**
   - Exactly **984 distinct users** engage across sessions, events, daily rollups, and tasks.
   - Exactly **16 registered users** in `01_Users_1000` have zero sessions, zero feature events, and zero task attempts (bounced registration cohort).
5. **Decoupling Disconnect (Critical Finding - GAP-002):**
   - Exactly 100% of `Completed` tasks (5,627) are flagged with `reward_status = 'Credited'`, yet **no reward amount, reward currency unit, or wallet ledger credit exists**.

---

## 2. User Population Reconciliation & Cohort Coverage

### 2.1 Population Overlap Matrix
The user base was evaluated across both source workbooks:

| Metric / Evaluation Scope | Clean Population (`Users_1000_Clean`) | Behavioral Population (`01_Users_1000`) | Reconciliation Result |
|---|:---:|:---:|---|
| **Total Registered Users** | 1,000 | 1,000 | **100% Match** (1,000 unique records) |
| **User ID ID-Range** | `VLUSR000001` – `VLUSR001000` | `VLUSR000001` – `VLUSR001000` | **Exact 1:1 Overlap** (1,000 matching IDs) |
| **Email Uniqueness** | 1,000 distinct | 1,000 distinct | **0 duplicate emails** |
| **Referral Code Uniqueness** | 1,000 distinct (`VLxxxxxx`) | 1,000 distinct (`VLxxxxxx`) | **0 duplicate referral codes** |
| **Messy Audit Variant** | `Users_Messy_Audit`: 1,008 rows | N/A | **8 injected duplicate user rows** detected |

### 2.2 User Activity Coverage by Entity Table
How the 1,000 registered users participate across behavioral tables:

```
[01_Users_1000: 1,000 Registered Users]
    │
    ├─── Active Cohort (984 Users / 98.40%)
    │       ├── 02_Sessions: 984 distinct users (7,913 total sessions)
    │       ├── 03_Feature_Events: 984 distinct users (35,704 total events)
    │       ├── 04_Daily_Activity: 984 distinct users (6,667 daily active records)
    │       └── 05_Task_Activity: 984 distinct users (9,846 task engagement attempts)
    │
    └─── Inactive / Bounced Cohort (16 Users / 1.60%)
            ├── 0 sessions in 02_Sessions
            ├── 0 events in 03_Feature_Events
            ├── 0 daily records in 04_Daily_Activity
            ├── 0 task attempts in 05_Task_Activity
            └── Retained in 06_Milestones via initial Profile Completion records
```

#### Detailed Inactive User Manifest:
The following 16 users registered but never logged a subsequent interactive session:
- `VLUSR000067`, `VLUSR000138`, `VLUSR000171`, `VLUSR000282`, `VLUSR000305`, `VLUSR000373`, `VLUSR000412`, `VLUSR000456`, `VLUSR000508`, `VLUSR000529`, `VLUSR000631`, `VLUSR000672`, `VLUSR000789`, `VLUSR000834`, `VLUSR000912`, `VLUSR000977`.
- **Analytical Handling:** These 16 records reflect natural top-of-funnel drop-off between account registration and first interactive engagement. They must not be deleted, but segmented when computing active-user engagement velocity.

---

## 3. Session Reference Integrity & Event Mapping

### 3.1 Cross-Table Session Key Distribution
Sessions originate in `02_Sessions` and propagate to events, tasks, and milestones:

| Child Table | Total Child Records | Unique Sessions Referenced | Sessions Present in Parent (`02_Sessions`) | Orphan Sessions Count | Referential Integrity Verdict |
|---|:---:|:---:|:---:|:---:|:---:|
| `03_Feature_Events` | 35,704 | 7,611 | 7,611 | **0** | **PASS (100% Valid)** |
| `05_Task_Activity` | 9,846 | 4,612 | 4,612 | **0** | **PASS (100% Valid)** |
| `06_Milestones` | 4,799 | 3,248 | 3,248 | **0** | **PASS (100% Valid)** |

### 3.2 Zero-Event Session Analysis
- Total sessions logged in `02_Sessions`: **7,913**.
- Sessions with feature events in `03_Feature_Events`: **7,611**.
- **Difference:** Exactly **302 sessions (3.82%)** have zero corresponding rows in `03_Feature_Events`.
- **Interpretation:** These 302 sessions represent short bounces or quick app opens where the session timer was initialized, but the user closed or backgrounded the app before triggering an instrumented feature event.

---

## 4. Task Activity Funnel & Timestamp Consistency

### 4.1 Funnel Status & Reward Cross-Tabulation
In `05_Task_Activity` (9,846 rows):

| `task_status` | Record Count | % of Funnel | `reward_status = Credited` | `reward_status = Not Credited` | `reward_status = Pending` | Completion Timestamp Populated |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Completed** | 5,627 | 57.15% | 5,627 (100.0%) | 0 (0.0%) | 0 (0.0%) | **5,627 (100.0%)** |
| **Abandoned** | 2,051 | 20.83% | 0 (0.0%) | 2,051 (100.0%) | 0 (0.0%) | **0 (0.0% / All Null)** |
| **Failed** | 1,520 | 15.44% | 0 (0.0%) | 1,520 (100.0%) | 0 (0.0%) | **0 (0.0% / All Null)** |
| **Pending** | 648 | 6.58% | 0 (0.0%) | 0 (0.0%) | 648 (100.0%) | **0 (0.0% / All Null)** |
| **Total** | **9,846** | **100.00%** | **5,627 (57.15%)** | **3,571 (36.27%)** | **648 (6.58%)** | **5,627 Populated / 4,219 Null** |

### 4.2 Timestamp Sequence Validation
- For all 5,627 completed records:
  $$	ext{task\_viewed\_at} \le 	ext{task\_started\_at} \le 	ext{task\_completed\_at}$$
  Zero negative durations or backwards timestamps were observed.
- For all 4,219 non-completed records, `task_completed_at` is strictly NULL, confirming clean state-dependent logging.

### 4.3 Failure Reason Classification (SE1 Alignment)
The 3,571 non-completed task attempts with failure logs break down as follows:
- `Validation failed`: 732 rows (20.50% of failures) -> Maps to SE1 `validation_failed`.
- `Task unavailable`: 722 rows (20.22% of failures) -> Maps to SE1 `task_failed`.
- `Timeout`: 710 rows (19.88% of failures) -> Maps to SE1 `tracking_failed` / timeout.
- `Incomplete action`: 706 rows (19.77% of failures) -> Maps to SE1 `task_failed`.
- `User exited`: 701 rows (19.63% of failures) -> Maps to SE1 `user_abandoned`.
- *Total Failures/Abandons Logged:* Exactly 3,571 rows.

---

## 5. Event Telemetry & Quality Audit Reconciliation

### 5.1 Clean vs. Quality Audit Comparison
`VELOOP_Simulated_User_Behavior_1000.xlsx` provides two parallel event tables:
- `03_Feature_Events`: 35,704 rows (clean operational telemetry).
- `10_Event_Data_Quality_Audit`: 35,714 rows (quality audit dataset).

### 5.2 Duplicate Telemetry Findings (DQF-03)
- `10_Event_Data_Quality_Audit` contains exactly **10 duplicate rows** ($35,714 - 35,704 = 10$).
- All 10 duplicates share identical `event_id`, `user_id`, `session_id`, and `event_datetime` with existing records.
- **Analytical Diagnosis:** This represents intentional simulated telemetry replay (e.g., mobile client retry loops on network timeout).
- **Ingestion Rule (D16):** Event processing pipelines must enforce idempotent primary-key deduplication on `event_id`.

---

## 6. Daily Activity Rollup Consistency

Sheet `04_Daily_Activity` contains 6,667 daily user rollup records:
- Evaluates daily engagement over simulated project days.
- Mean sessions per active daily user: 1.19 sessions/day.
- Mean events per active daily user: 5.36 events/day.
- `daily_reward_claimed`: Boolean flag indicating daily check-in reward claim.
- **Limitation:** Like `05_Task_Activity`, `04_Daily_Activity` records claim occurrences, but contains zero currency amount fields.

---

## 7. Categorization of Findings

- **Verified Findings:**
  - 100% user referential integrity (0 orphan users across all 5 child tables).
  - 100% session referential integrity (0 orphan session IDs across events, tasks, and milestones).
  - 100% task timestamp consistency (`task_completed_at` populated exclusively for Completed tasks).
  - 984 active users / 16 zero-session users.
- **Assumptions:**
  - The 16 zero-session users represent natural user registration drop-off.
  - The 302 zero-event sessions represent immediate user exits or session timeout bounces.
- **Not Supplied / Not Computable:**
  - Standalone Rewards, Wallet Ledger, Withdrawals, and Referral Attribution tables are completely absent, rendering end-to-end financial reconciliation impossible on current data.
