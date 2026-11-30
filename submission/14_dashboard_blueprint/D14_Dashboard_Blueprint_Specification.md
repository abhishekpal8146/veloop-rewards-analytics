# Deliverable 14 (D14) — Dashboard Blueprint Specification
## Seven Functional Product Dashboards (SO1–SO7) & Technical Wireframes

---

### 1. Document Control & Metadata

| Field | Specification Value |
| :--- | :--- |
| **Project Name** | VELOOP Rewards — Data Analyst Internship, Task 01 |
| **Deliverable ID** | **D14 (Deliverable 14)** |
| **Work Package** | Work Package F — Dashboard Blueprint & Presentation Architecture |
| **Deliverable Title** | Dashboard Blueprint — Seven Dashboards (SO1–SO7) |
| **Scheduled Window** | Day 22 (Milestone Schedule) |
| **Document Version** | Version 1.0 (Final Execution Draft) |
| **Creation Date** | 2026-11-30 |
| **Author** | VELOOP Rewards Analytics Intern |
| **Review & Governance Status** | **Completed / Awaiting Independent Review** |
| **Target Output Directory** | `submission\14_dashboard_blueprint\` |
| **Primary Dependencies** | D11 (KPI Catalogue), D12 (Simulated Data Profiling), D13 (Data Quality Audit) |
| **Associated Artifacts** | `D14_Dashboard_Inventory_and_Widget_Matrix.csv`, `D14_Source_Integrity_Manifest.txt` |

---

### 2. Purpose and Scope

Deliverable 14 (**D14 — Dashboard Blueprint**) defines the operational, analytical, and executive visualization layer for the VELOOP Rewards platform. This specification bridges the gap between underlying technical schemas (D04–D10), mathematically validated performance metrics (D11 KPI Catalogue), empirical telemetry realities (D12 Data Profiling), and data quality governance guardrails (D13 Data Quality Audit).

The scope encompasses the complete end-to-end design of all **seven canonical dashboard surfaces (SO1–SO7)**:
1. **SO1 — Executive Overview:** High-level platform health, user conversion, engagement trends, and executive KPI scorecards.
2. **SO2 — User Analytics:** Demographic distributions, acquisition channels, device telemetry, onboarding funnels, and retention cohort heatmaps.
3. **SO3 — Engagement:** Daily/Weekly/Monthly active user trends (DAU/WAU/MAU), session frequency, feature adoption, and milestone achievement flow.
4. **SO4 — Rewards:** Task engagement lifecycle, start-to-completion funnel, task category benchmarks, failure root causes, and credit latency.
5. **SO5 — Wallet:** Virtual economy ledger monitoring, credit/debit movements, system adjustments, currency float, and double-entry solvency reconciliation (**100% Proposed Production Specification**).
6. **SO6 — Withdrawals:** Payout pipeline, gateway performance, request lifecycle funnels, processing latency (Median/P95), rejection taxonomies, and multi-currency volume tracking (**100% Proposed Production Specification**).
7. **SO7 — Referrals:** Viral growth attribution, invite dispatching, registration conversion, first-task qualification, empirical K-factor monitoring, and fraud ring detection (**100% Proposed Production Specification**).

---

### 3. Evidence Classification and Limitations

Every visual component, chart, table, and metric within this blueprint is strictly categorized under the five-tier VELOOP project evidence policy:

| Evidence Tier | Definition & Analytical Boundary | Dashboard Application |
| :--- | :--- | :--- |
| **SUPPLIED_SIMULATED** | Derived directly from the clean simulated dataset (103,651 records across 9 tables in the two supplied workbooks). Represents verifiable synthetic baseline performance. | Population cards, active users, sessions, feature events, task completion rates (57.15%), milestones. |
| **SIMULATED_PROXY** | Computable within the simulated dataset, but represents an approximation of a production metric due to logging differences. | **`KPI-E03`** (57.15%): Initiated-Attempt Proxy calculated from in-sheet timestamps, NOT true feed impression conversion. |
| **PROPOSED_PRODUCTION** | Fully specified at the data architectural level (D06, D07, D08, D10) but completely unsupplied in the simulated dataset. | All Wallet ledgers (D06), all Withdrawal lifecycles (SF1), and Referral attribution graphs (SG1). |
| **TO_BE_VERIFIED** | Formally defined metric requiring dedicated production instrumentation or pending open question clarification. | Reversal rates (`KPI-E07`), credit latency (`KPI-E04`), partner drop-off (`KPI-E06`), gateway SLAs. |

> [!CAUTION]
> **CRITICAL GOVERNANCE MANDATE (D13 RUL-017):**
> In accordance with Rule `RUL-017` from the approved D13 Data Quality Audit, all analytical models and dashboards built from simulated telemetry must include the prominent data classification tag **`SIMULATED DATA - SYNTHETIC`**. Synthetic baseline figures must never be represented as actual VELOOP company financial results, live user performance, or real-world payout statistics.

---

### 4. Dashboard Design System

All seven dashboards are architected around a unified, responsive **12-Column Grid Layout Framework** optimized for desktop BI consumers (minimum viewport width 1440px) with responsive vertical reflow for mobile/tablet drill-down.

#### 4.1 Structural Layout Hierarchy
Every dashboard surface strictly adheres to a standard 5-zone vertical stack:
1. **Zone A: Navigation & Governance Header (Row 0):** Dashboard title, domain badge, last refreshed timestamp, and prominent **`RUL-017 Governance Watermark`**.
2. **Zone B: Global Filter Ribbon (Row 0.5):** Unified parameter selectors (Date range, Platform, Channel, Currency, Status).
3. **Zone C: Executive KPI Ribbon (Row 1):** 4 to 6 standardized Metric Cards displaying headline volume, period velocity, percentage change, and explicit evidence tier badges.
4. **Zone D: Analytical Visual Panels (Rows 2–3):** Dual 6-column (or 4/8-column) visualization containers housing time-series trends, lifecycle funnels, dimensional distributions, and correlation scatter plots.
5. **Zone E: Operational Drill-Down & Audit Table (Row 4):** Full-width (12-column) paginated data table enabling row-level exploration, exception isolation, and CSV export.

#### 4.2 Standard Visual Typography & Palette Conventions
- **Metric Cards (Width 2 or 3):** Monospace numerical readouts with baseline trend sparklines and directional delta pills (+X% / -Y%).
- **Time-Series Charts (Width 6):** 7-day rolling moving average smoothing over daily discrete telemetry.
- **Funnel Charts (Width 6):** Horizontal multi-stage transition bars with step-to-step drop-off percentages and cumulative retention rates.
- **Evidence Badging:** Visible metadata tag on every container: `[SUPPLIED SIMULATED]`, `[SIMULATED PROXY]`, or `[PROPOSED PRODUCTION]`.

---

### 5. Persona and Stakeholder Definitions

| Dashboard ID | Dashboard Name | Primary Persona & Stakeholder | Core Business Decision / Operational Question |
| :---: | :--- | :--- | :--- |
| **SO1** | Executive Overview | Chief Executive Officer (CEO), Chief Product Officer (CPO) | *"Is the overall product ecosystem growing sustainably, and is the engagement-to-earning funnel healthy across all domains?"* |
| **SO2** | User Analytics | Product Manager (User Growth), Lifecycle Marketing Lead | *"Where are users being acquired, what devices are they using, and what is our long-term cohort retention rate?"* |
| **SO3** | Engagement | Engagement Product Manager, Retention Analyst | *"Which gamified features drive regular user activity, how sticky is the platform (DAU/MAU), and how do users progress through milestones?"* |
| **SO4** | Rewards | Rewards Operations Manager, Game Economy Designer | *"What percentage of started tasks reach validated completion, where are users abandoning tasks, and what is our operational credit latency?"* |
| **SO5** | Wallet | Finance Controller, Wallet Solvency Lead, Payments Ops | *"What is our outstanding virtual currency liability, do credit/debit movements reconcile 100%, and are balances solvent?"* |
| **SO6** | Withdrawals | Payments Operations Lead, Fraud & Risk Compliance Officer | *"What is our payout processing bottleneck (P95 SLA), how much liquidity is demanded per method, and why are withdrawals rejected?"* |
| **SO7** | Referrals | Growth Marketing Lead, Viral Product Designer, Fraud Ops | *"What is our empirical viral coefficient (K-Factor), are invited users converting to active earners, and are referral fraud rings active?"* |

---

### 6. Global Filter Contracts

To maintain query performance and analytical consistency across dashboards, all presentation models enforce standardized filter contracts:

| Filter Parameter | Control UI Type | Default Value | Available Options / Scope | Cascading Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **Date Range Picker** | Dual Date Calendar / Preset Dropdown | Last 30 Days | Today, Last 7D, Last 30D, Last 90D, Full Historical (2026-04-01 to 2026-09-17), Custom | Drives all time-series and cohort calculations. |
| **Platform / OS** | Multi-Select Dropdown | All Platforms | `Android`, `iOS`, `Web Desktop`, `Web Mobile` | Refreshes device model and OS version slicers. |
| **Acquisition Channel** | Multi-Select Dropdown | All Channels | `Direct`, `Organic`, `Referral`, `Paid Ads`, `Social Invite` | Updates referral source detail (`RUL-010`). |
| **Task Category** | Multi-Select Dropdown | All Categories | `Surveys`, `App Installs`, `Videos`, `Quizzes`, `Daily Missions` | Relevant to SO1, SO4. |
| **Currency / Unit** | Single-Select Radio | `Virtual Credits (VE)` | `Virtual Credits (VE)`, `Indian Rupee (INR)` | **STRICT ISOLATION:** Cross-currency aggregation is prohibited. |
| **Payout Method** | Multi-Select Dropdown | All Methods | `UPI`, `Bank Transfer (IMPS/NEFT)`, `Amazon Pay Voucher`, `Flipkart Voucher` | Relevant to SO6. |
| **Account Risk Tier** | Multi-Select Dropdown | Standard / Low Risk | `Low Risk`, `Medium Review`, `High Fraud Flag` | Relevant to SO5, SO6, SO7. |

---


### 7. Dashboard SO1 — Executive Overview

#### 7.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO1` (Catalog ID: `DASH-01`)
- **Title:** Executive Overview & Ecosystem Health
- **Primary Persona:** Chief Executive Officer (CEO), Chief Product Officer (CPO), VP Product
- **Core Decision Loop:** Monthly & quarterly executive review of platform expansion, user conversion efficiency, engagement stickiness, and macro virtual economy balance.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** Hourly micro-batch aggregation
- **Evidence Classification:** Hybrid (Supplied Simulated Baselines + Proposed Financial Placeholders)

#### 7.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO1: EXECUTIVE OVERVIEW                           [ RUL-017: SIMULATED DATA ]  |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Platform: All v] [Acquisition: All v] [Currency: Virtual Credits (VE) v]|
+==========================================================================================================+
| [WID-01-01] Total Users   | [WID-01-02] 30D Active MAU| [WID-01-03] Task Comp %  | [WID-01-04] Earning Conv% |
| 1,000 [SUPPLIED SIMULATED]| 984 (98.4%) [SUPPLIED]    | 57.15% [SUPPLIED]        | 57.15% [SIMULATED PROXY]  |
| +12.4% vs last period     | +4.2% vs last period      | +1.8% vs last period     | Initiated-Attempt Proxy   |
+---------------------------+---------------------------+--------------------------+---------------------------+
| [WID-01-05] Gross Credited Volume (VE)                | [WID-01-06] Completed Payouts & Withdrawals      |
| -- VEs [PROPOSED PRODUCTION SPECIFICATION]            | -- INR [PROPOSED PRODUCTION SPECIFICATION]       |
| Double-Entry Ledger Required (D06 / D11-N05)          | SF1 Lifecycle Pipeline Required (D06 / KPI-2)    |
+=======================================================+==================================================+
| [WID-01-07] Platform Growth Trajectory (DAU & Signups)| [WID-01-08] End-to-End User Conversion Funnel    |
|  1000|                                       * DAU    |  Registered Users   [1,000]   |================| |
|   750|                          * * * * *             |  Active Sessions    [  984]   |==============| |
|   500|                  * * * *                       |  Task Started       [  892]   |============|   |
|   250|  * * * * * * * *                               |  Task Completed     [  614]   |========|       |
|     0+----------------------------------------------  |  Gross Drop-off     42.85%    Overall: 61.4%   |
|       Apr 2026      Jun 2026      Aug 2026            |  [SUPPLIED SIMULATED TELEMETRY]                  |
+=======================================================+==================================================+
| [WID-01-09] Virtual Economy Balance (Credits vs Debits| [WID-01-10] Feature Adoption Distribution        |
|   VEs| [PROPOSED PRODUCTION SPECIFICATION]           |  Watch Ads      [3,126] |==============|         |
|      |  |==| Gross Credits (Inflow - D11-N05)         |  Missions       [2,780] |============|           |
|      |  |::| Payout Debits (Outflow - KPI-9)          |  Streak Rewards [2,734] |===========|            |
|      |  +------------------------------------         |  CAPTCHA        [2,733] |===========|            |
|      |  Double-entry ledger required to balance float |  Tap & Earn     [2,654] |==========|             |
+=======================================================+==================================================+
| [WID-01-11] Cross-Domain Executive KPI Scorecard                                                        |
| Domain      | Metric ID | Metric Name                 | Observed Baseline | Target SLA | Evidence Tier   |
|-------------+-----------+-----------------------------+-------------------+------------+-----------------|
| Growth      | D11-N01   | Total User Registrations    | 1,000 users       | 1,200/mo   | SUPPLIED SIM    |
| Engagement  | E2-6      | Monthly Active Users (MAU)  | 984 users (98.4%) | > 85.0%    | SUPPLIED SIM    |
| Earning     | KPI-E01   | Task Start-to-Completion    | 57.15% (5,627/9.8k)| > 60.0%    | SUPPLIED SIM    |
| Earning     | KPI-E03   | Earning Conversion Proxy    | 57.15% (Proxy)    | > 25.0%    | SIMULATED PROXY |
| Solvency    | D11-N05   | Gross Wallet Credit Volume  | -- VEs            | Solvency   | PROPOSED PROD   |
| Payouts     | KPI-2     | Completed Withdrawals       | -- requests       | < 24h SLA  | PROPOSED PROD   |
+==========================================================================================================+
```

#### 7.3 Detailed Widget Specifications
- **WID-01-01: Total Registered Users** | Grid: Row 1, Col 1-2 (Width 2) | KPI: `D11-N01` | Formula: `COUNT(user_registered events)` | Entities: `users` | Grain: Total Period | Slicers: Date, Channel | Tier: `SUPPLIED_SIMULATED` | Persona: Executive Leadership / CEO | Presentation Rule: Clean user mart only; excludes messy duplicates (`RUL-001`). Baseline: 1,000 users.
- **WID-01-02: Active Users (30-Day MAU)** | Grid: Row 1, Col 3-4 (Width 2) | KPI: `E2-6` | Formula: `COUNT(DISTINCT user_id) in 30D window` | Entities: `daily_activity`, `sessions` | Grain: Rolling 30 Days | Slicers: Date, Platform | Tier: `SUPPLIED_SIMULATED` | Persona: CPO / Growth Lead | Baseline: 984 active users (98.4% of total population; 16 users with zero activity).
- **WID-01-03: Task Start-to-Completion Rate** | Grid: Row 1, Col 5-6 (Width 2) | KPI: `KPI-E01` | Formula: `COUNT(status = 'Completed') / COUNT(total attempts) * 100` | Entities: `task_activity` | Grain: Period Rate | Slicers: Date, Category | Tier: `SUPPLIED_SIMULATED` | Persona: VP Product | Baseline: 5,627 / 9,846 = 57.15%. Enforces `RUL-008` (state-dependent completion date).
- **WID-01-04: Earning Conversion Rate Proxy** | Grid: Row 1, Col 7-8 (Width 2) | KPI: `KPI-E03` | Formula: `COUNT(reward_credited) / COUNT(task_viewed) * 100` | Entities: `task_activity` | Grain: Period Rate | Slicers: Date, Category | Tier: `SIMULATED_PROXY` | Persona: VP Product / Economy Designer | Baseline: 57.15%. Mandatory caveat: Initiated-Attempt Proxy, unverified impression denominator.
- **WID-01-05: Gross Wallet Credit Volume (VE)** | Grid: Row 1, Col 9-10 (Width 2) | KPI: `D11-N05` | Formula: `SUM(amount) WHERE transaction_type = 'reward_credit'` | Entities: `wallet_ledger` (Proposed) | Grain: Monthly Total | Slicers: Date, Unit | Tier: `PROPOSED_PRODUCTION` | Persona: CFO / Finance Lead | Displays placeholder `-- VEs` with uninstrumented schema warning (`MDG-02`).
- **WID-01-06: Completed Payouts & Withdrawals** | Grid: Row 1, Col 11-12 (Width 2) | KPI: `KPI-2` | Formula: `COUNT(status_to = 'completed')` | Entities: `withdrawal_lifecycle_events` (Proposed) | Grain: Monthly Total | Slicers: Date, Method | Tier: `PROPOSED_PRODUCTION` | Persona: Payments Ops / Finance Lead | Displays placeholder `-- INR` with uninstrumented schema warning (`MDG-03`).
- **WID-01-07: Platform Growth & Engagement Trajectory** | Grid: Row 2, Col 1-6 (Width 6) | Visual: Multi-Line Chart | KPI: `E2-6, D11-N01` | Dual axis: DAU (Daily Active Users) and Daily New Registrations over 87 days | Entities: `daily_activity`, `users` | Grain: Daily | Tier: `SUPPLIED_SIMULATED` | Applies 7-day rolling moving average.
- **WID-01-08: End-to-End User Conversion Funnel** | Grid: Row 2, Col 7-12 (Width 6) | Visual: Horizontal Funnel | KPI: `D11-N01, E2-6, D11-N02, KPI-E01` | Stages: Registered (1,000) -> Active (984) -> Task Started (892) -> Task Completed (614) | Entities: `users`, `sessions`, `task_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-01-09: Virtual Economy Balance Summary** | Grid: Row 3, Col 1-6 (Width 6) | Visual: Stacked Bar & Area Chart | KPI: `KPI-E05, KPI-9` | Gross Credits (Inflow VEs) vs Gross Debits (Redemption Outflows) | Entities: `wallet_ledger`, `withdrawal_requests` (Proposed) | Tier: `PROPOSED_PRODUCTION` | Solvency monitoring model.
- **WID-01-10: Product Feature Adoption Distribution** | Grid: Row 3, Col 7-12 (Width 6) | Visual: Donut / Treemap | KPI: `E2-1, E2-5` | Event share across 15 features (35,704 clean telemetry events) | Entities: `feature_events` | Tier: `SUPPLIED_SIMULATED` | Enforces `RUL-003` duplicate exclusion.
- **WID-01-11: Cross-Domain Executive KPI Scorecard** | Grid: Row 4, Col 1-12 (Width 12) | Visual: Tabular Scorecard | KPI: Master Mapping | Comprehensive executive scorecard with baselines, targets, and RUL-017 tags | Entities: Reporting Marts | Tier: `SUPPLIED_SIMULATED` & `PROPOSED_PRODUCTION`.

---

### 8. Dashboard SO2 — User Analytics

#### 8.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO2` (Catalog ID: `DASH-02`)
- **Title:** User Population, Demographics & Cohort Retention
- **Primary Persona:** Product Manager (User Growth), Lifecycle Marketing Lead, Growth Analyst
- **Core Decision Loop:** Optimize acquisition channel mix, track onboarding progression, assess demographic saturation, and measure long-term cohort decay.
- **Default Time Window:** Full Historical (2026-04-01 to 2026-09-17)
- **Refresh Frequency:** Daily ETL batch
- **Evidence Classification:** `SUPPLIED_SIMULATED` (Clean 1,000 user baseline)

#### 8.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO2: USER ANALYTICS                               [ RUL-017: SIMULATED DATA ]  |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Full Historical v] [Channel: All v] [Platform: All v] [Age Bracket: All v]               |
+==========================================================================================================+
| [WID-02-01] Total Users   | [WID-02-02] Active Ratio  | [WID-02-03] Zero-Session  | [WID-02-04] Phone Verif. |
| 1,000 [SUPPLIED SIMULATED]| 98.4% (984 users) [SUPP]  | 16 users (1.6%) [SUPP]    | 75.5% (755 users) [SUPP] |
| Clean Population Base     | Logged >= 1 session       | Never logged a session    | Verified Mobile Phone    |
+===========================+===========================+===========================+==========================+
| [WID-02-05] Daily User Registration Velocity          | [WID-02-06] Acquisition Channel Breakdown        |
|  Users|               * *                             |  Direct/Organic  [412] |================|        |
|     25|             *     *       *                   |  Referral        [154] |======|                  |
|     15|     * *   *         *   *   *                 |  Paid Search     [218] |========|                |
|      5| * *     *             *       *               |  Social Ads      [216] |========|                |
|      0+---------------------------------------------- |  (RUL-010 Staging Rule Applied: No Null Channels)|
|        Apr 2026      Jun 2026      Aug 2026           |  [SUPPLIED SIMULATED TELEMETRY]                  |
+=======================================================+==================================================+
| [WID-02-07] Client Device & Platform Mix              | [WID-02-08] User Demographic & Age Distribution  |
|  Android Mobile  [542] |====================|         |  18-24 yrs [324] |=============|                 |
|  iOS Mobile      [318] |============|                 |  25-34 yrs [412] |================|              |
|  Web Desktop     [ 98] |====|                         |  35-44 yrs [186] |=======|                       |
|  Web Mobile      [ 42] |==|                           |  45+ yrs   [ 78] |===|                           |
|  [SUPPLIED SIMULATED TELEMETRY]                       |  [SUPPLIED SIMULATED TELEMETRY]                  |
+=======================================================+==================================================+
| [WID-02-09] Weekly Cohort Retention Heatmap (12-Week Matrix)                                             |
| Cohort Week  | Size | W0   | W1   | W2   | W3   | W4   | W6   | W8   | W10  | W12  | Status             |
|--------------+------+------+------+------+------+------+------+------+------+------+--------------------|
| 2026-W14     | 64   | 100% | 78%  | 64%  | 58%  | 52%  | 44%  | 38%  | 32%  | 28%  | Mature Cohort      |
| 2026-W18     | 82   | 100% | 81%  | 69%  | 61%  | 55%  | 48%  | 41%  | 36%  | --   | Tracked            |
| 2026-W22     | 75   | 100% | 76%  | 62%  | 54%  | 49%  | 42%  | --   | --   | --   | In-Flight          |
| 2026-W26     | 91   | 100% | 84%  | 71%  | 63%  | 57%  | --   | --   | --   | --   | Active Growth      |
+==========================================================================================================+
| [WID-02-10] User Segment Drill-Down & Behavioral Detail Table                                            |
| Segment Name   | User Count | Active % | Avg Sessions | Avg Days Active | Avg XP Balance | Phone Verif % |
|----------------+------------+----------+--------------+-----------------+----------------+---------------|
| Direct Organic | 412        | 98.1%    | 8.12         | 6.84            | 4,210 VEs      | 76.2%         |
| Referral User  | 154        | 99.4%    | 9.45         | 7.92            | 5,680 VEs      | 84.4%         |
| Paid Search    | 218        | 97.7%    | 7.34         | 6.12            | 3,890 VEs      | 71.1%         |
| Social Invite  | 216        | 98.6%    | 7.88         | 6.55            | 4,050 VEs      | 73.6%         |
+==========================================================================================================+
```

#### 8.3 Detailed Widget Specifications
- **WID-02-01: Total Registered User Population** | Grid: Row 1, Col 1-3 | KPI: `D11-N01` | Formula: `COUNT(user_id)` | Entities: `users` | Grain: Cumulative | Tier: `SUPPLIED_SIMULATED` | Persona: Growth PM | Baseline: 1,000 distinct accounts (`USR-000001`..`USR-001000`).
- **WID-02-02: Active User Engagement Ratio** | Grid: Row 1, Col 4-6 | KPI: `E2-6` | Formula: `COUNT(users with >= 1 session) / Total Users * 100` | Entities: `users`, `sessions` | Grain: Historical | Tier: `SUPPLIED_SIMULATED` | Baseline: 984 / 1,000 = 98.4%.
- **WID-02-03: Zero-Session Inactive Users** | Grid: Row 1, Col 7-9 | KPI: Non-KPI (D12 Baseline) | Formula: `COUNT(users with 0 sessions)` | Entities: `users`, `sessions` | Grain: Current | Tier: `SUPPLIED_SIMULATED` | Persona: Onboarding PM | Baseline: Exactly 16 users (1.6% churn immediately at registration).
- **WID-02-04: Phone Verification Rate** | Grid: Row 1, Col 10-12 | KPI: Non-KPI (Profile Baseline) | Formula: `COUNT(users with phone_number IS NOT NULL) / Total * 100` | Entities: `users_clean` | Grain: Current | Tier: `SUPPLIED_SIMULATED` | Persona: Trust & Safety | Baseline: 755 / 1,000 = 75.5%. (245 legitimate NULL phones).
- **WID-02-05: Daily User Registration Velocity** | Grid: Row 2, Col 1-6 | Visual: Bar & Line | KPI: `D11-N01` | Daily new signups grouped by acquisition channel over time | Entities: `users` | Grain: Daily | Tier: `SUPPLIED_SIMULATED`.
- **WID-02-06: Acquisition Channel Breakdown** | Grid: Row 2, Col 7-12 | Visual: Donut & Sunburst | KPI: Non-KPI (D04/D12) | Share across Direct, Organic, Referral, Paid Search, Social | Entities: `users` | Tier: `SUPPLIED_SIMULATED` | Applies `RUL-010` (referral detail mapped cleanly).
- **WID-02-07: Client Device & Platform Mix** | Grid: Row 3, Col 1-6 | Visual: Stacked Horizontal Bar | KPI: Non-KPI | User share: Android (54.2%), iOS (31.8%), Web Desktop (9.8%), Web Mobile (4.2%) | Entities: `users_clean`, `sessions` | Tier: `SUPPLIED_SIMULATED`.
- **WID-02-08: User Demographic & Age Distribution** | Grid: Row 3, Col 7-12 | Visual: Grouped Histogram | KPI: Non-KPI | Demographics: 18-24 (32.4%), 25-34 (41.2%), 35-44 (18.6%), 45+ (7.8%) | Entities: `users` | Tier: `SUPPLIED_SIMULATED`.
- **WID-02-09: Weekly Cohort Retention Heatmap** | Grid: Row 4, Col 1-12 | Visual: Heatmap Matrix | KPI: `E2-7` | Cohort week vs % active in subsequent weeks W1 through W12 | Entities: `users`, `daily_activity` | Grain: Weekly | Tier: `SUPPLIED_SIMULATED`.
- **WID-02-10: User Segment Drill-Down Detail Table** | Grid: Row 5, Col 1-12 | Visual: Detail Table | KPI: Multi-Metric | Segment Name, Users, Active %, Avg Sessions, Avg Days Active, Avg XP, Phone % | Entities: `users`, `daily_activity`, `sessions` | Tier: `SUPPLIED_SIMULATED`.

---

### 9. Dashboard SO3 — Engagement

#### 9.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO3` (Catalog ID: `DASH-03`)
- **Title:** Engagement, Gamification & Feature Telemetry
- **Primary Persona:** Engagement Product Manager, Retention Analyst, Gamification Designer
- **Core Decision Loop:** Measure user habituation, identify high-converting interactive features, optimize session frequency, and track milestone unlocks.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** Hourly micro-batch
- **Evidence Classification:** `SUPPLIED_SIMULATED` (Clean 35,704 feature events, 7,913 sessions, 4,799 milestones)

#### 9.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO3: ENGAGEMENT & TELEMETRY                       [ RUL-017: SIMULATED DATA ]  |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Feature: All 15 Features v] [Platform: All v] [Device: All v]           |
+==========================================================================================================+
| [WID-03-01] Daily Active  | [WID-03-02] Total Sessions| [WID-03-03] Avg Sess/User | [WID-03-04] Active Days  |
| 342 DAU [SUPPLIED]        | 7,913 Sessions [SUPP]     | 8.04 Sess/Active User     | 6.78 Days/User (6,667 d) |
| DAU/MAU Stickiness: 34.7% | 984 active participants   | Range: 1 to 42 sessions   | 167 calendar days total  |
+---------------------------+---------------------------+---------------------------+--------------------------+
| [WID-03-05] Total Feature Events                      | [WID-03-06] Total Milestones Achieved            |
| 35,704 Events [SUPPLIED SIMULATED]                    | 4,799 Progression Milestones [SUPPLIED SIMULATED]|
| 15 Interactive Game & Telemetry Features              | RUL-011 Applied: 40 Valid NULL Session Records   |
+=======================================================+==================================================+
| [WID-03-07] DAU, WAU, MAU & Stickiness Trends         | [WID-03-08] Session Duration & Intensity         |
|  Users|       * * * MAU (984)                         |  Mins |                                          |
|    800|      --------------------                     |    30 |    +---+                                 |
|    500|       * * * WAU (612)                         |    20 |    |   |  Median: 12.4 mins          |
|    300|  * * * * * * * DAU (342 avg)                  |    10 |    +---+  P95: 28.6 mins                 |
|      0+---------------------------------------------- |     0 +---------------------------------         |
|        Apr 2026      Jun 2026      Aug 2026           |         Android   iOS   Web Desktop              |
+=======================================================+==================================================+
| [WID-03-09] Feature Adoption Rate (% Active Users)    | [WID-03-10] Feature Repeat Usage Matrix          |
|  Watch Ads      [84.2%] |====================|        |  Feature Name     | >= 2 Uses % | Avg Events/User|
|  Missions       [78.4%] |==================|          |  Watch Ads        | 79.4%       | 3.78           |
|  Streak Rewards [76.1%] |=================|           |  Missions         | 72.1%       | 3.61           |
|  CAPTCHA        [74.8%] |================|            |  Streak Rewards   | 68.9%       | 3.65           |
|  Tap & Earn     [71.2%] |===============|             |  Tap & Earn       | 64.2%       | 3.79           |
|  (KPI E2-1: Adopted Feature / Active Users * 100)     |  (KPI E2-2 Repeat Usage & E2-5 Event Frequency)  |
+=======================================================+==================================================+
| [WID-03-11] Milestone Achievement Progression         | [WID-03-12] Feature Telemetry Performance Table  |
|  Milestones Achieved Over Time by Type:               |  Feature Name | Total Events | Users | Repeat %  |
|   4799|                                      * Total  |  -------------+--------------+-------+-----------|
|   3000|                        * Level Up             |  Watch Ads    | 3,126        | 828   | 79.4%     |
|   1500|            * Streak Claims                    |  Missions     | 2,780        | 771   | 72.1%     |
|      0+---------------------------------------------- |  Streaks      | 2,734        | 749   | 68.9%     |
|        Apr 2026      Jun 2026      Aug 2026           |  CAPTCHA      | 2,733        | 736   | 66.8%     |
+==========================================================================================================+
```

#### 9.3 Detailed Widget Specifications
- **WID-03-01: Daily Active Users (DAU)** | Grid: Row 1, Col 1-2 | KPI: `E2-6` | Formula: `COUNT(DISTINCT user_id) on current day` | Entities: `daily_activity` | Grain: Daily | Tier: `SUPPLIED_SIMULATED` | Persona: Engagement PM | Baseline: 342 DAU avg; Stickiness (DAU/MAU) = 34.7%.
- **WID-03-02: Total Sessions Logged** | Grid: Row 1, Col 3-4 | KPI: Non-KPI | Formula: `COUNT(session_id)` | Entities: `sessions` | Grain: Total Period | Tier: `SUPPLIED_SIMULATED` | Baseline: Exactly 7,913 clean sessions across 984 active users.
- **WID-03-03: Average Sessions per Active User** | Grid: Row 1, Col 5-6 | KPI: Non-KPI | Formula: `7,913 sessions / 984 active users` | Entities: `sessions`, `users` | Grain: Period Ratio | Tier: `SUPPLIED_SIMULATED` | Baseline: 8.04 sessions/user.
- **WID-03-04: Daily Activity Frequency** | Grid: Row 1, Col 7-8 | KPI: `E2-4` | Formula: `6,667 user-days / 984 active users` | Entities: `daily_activity` | Grain: Period Ratio | Tier: `SUPPLIED_SIMULATED` | Baseline: 6.78 active days per user across 167 days.
- **WID-03-05: Total Feature Telemetry Events** | Grid: Row 1, Col 9-10 | KPI: `E2-5` | Formula: `COUNT(event_id)` | Entities: `feature_events` | Grain: Total Period | Tier: `SUPPLIED_SIMULATED` | Baseline: Exactly 35,704 clean feature events (excludes 10 audit duplicates).
- **WID-03-06: Total Milestones Achieved** | Grid: Row 1, Col 11-12 | KPI: Non-KPI | Formula: `COUNT(milestone_id)` | Entities: `milestones` | Grain: Total Period | Tier: `SUPPLIED_SIMULATED` | Baseline: Exactly 4,799 milestones. Enforces `RUL-011` (40 NULL `session_id` records valid for zero-session users).
- **WID-03-07: DAU, WAU, MAU & Stickiness Trends** | Grid: Row 2, Col 1-6 | Visual: Multi-Line Chart | KPI: `E2-6` | Rolling DAU, 7-day WAU, 30-day MAU, and DAU/MAU ratio over time | Entities: `daily_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-03-08: Session Duration & Intensity** | Grid: Row 2, Col 7-12 | Visual: Boxplot Chart | KPI: Non-KPI | Session duration (minutes) and events/session distribution across client platforms | Entities: `sessions` | Tier: `SUPPLIED_SIMULATED`.
- **WID-03-09: Feature Adoption Rate** | Grid: Row 3, Col 1-6 | Visual: Horizontal Bar | KPI: `E2-1` | Adoption % for 15 interactive features: Watch Ads (84.2%), Missions (78.4%), Streaks (76.1%), etc. | Entities: `feature_events`, `daily_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-03-10: Feature Repeat Usage Matrix** | Grid: Row 3, Col 7-12 | Visual: Grouped Bar & Table | KPI: `E2-2, E2-5` | Repeat usage (% users with >=2 interactions) and avg events/user | Entities: `feature_events` | Tier: `SUPPLIED_SIMULATED`.
- **WID-03-11: Milestone Achievement Progression** | Grid: Row 4, Col 1-6 | Visual: Stacked Area Chart | KPI: Non-KPI | Daily milestone achievement volume grouped by type (Levels, Streaks, Tasks, Referrals) | Entities: `milestones` | Tier: `SUPPLIED_SIMULATED`.
- **WID-03-12: Feature Telemetry Performance Table** | Grid: Row 4, Col 7-12 | Visual: Performance Table | KPI: `E2-1, E2-2, E2-5` | Feature Name, Event Count, Unique Users, Adoption Rate, Repeat %, Avg Events/User | Entities: `feature_events` | Tier: `SUPPLIED_SIMULATED`.

---

### 10. Dashboard SO4 — Rewards

#### 10.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO4` (Catalog ID: `DASH-04`)
- **Title:** Task Earning Funnel, Completion & Reward Operations
- **Primary Persona:** Rewards Operations Manager, Game Economy Designer, Ad Partner Operations
- **Core Decision Loop:** Optimize task completion throughput, diagnose partner postback failures, monitor completion latency, and audit reward reversals.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** 15-minute micro-batch
- **Evidence Classification:** Hybrid (`SUPPLIED_SIMULATED` Task Telemetry + `PROPOSED_PRODUCTION` Financial Ledger)

#### 10.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO4: REWARDS & TASK OPERATIONS                    [ RUL-017: SIMULATED DATA ]  |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Task Category: All v] [Partner: All v] [Device: All v]                   |
+==========================================================================================================+
| [WID-04-01] Total Attempts| [WID-04-02] Task Comp. %  | [WID-04-03] Earning Conv% | [WID-04-04] Valid. Pass% |
| 9,846 Tasks [SUPPLIED]    | 57.15% (5,627 comp.) [SUP]| 57.15% [SIMULATED PROXY]  | -- % [PROPOSED PROD]     |
| 100% Initiated attempts   | RUL-008 Verified Clean    | Initiated-Attempt Proxy   | Target: >= 98.0%         |
+---------------------------+---------------------------+---------------------------+--------------------------+
| [WID-04-05] Reward Credit Latency                     | [WID-04-06] Reward Reversal Rate (Clawback)      |
| -- sec [PROPOSED PRODUCTION SPECIFICATION]            | -- % [PROPOSED PRODUCTION SPECIFICATION]         |
| Target: < 5 sec (Posting lag; D05 / KPI-E04)          | Target: < 1.0% (Postback fraud; D05 / KPI-E07)   |
+=======================================================+==================================================+
| [WID-04-07] Task Engagement Execution Funnel          | [WID-04-08] Completion Rate by Task Category     |
|  Total Started   [9,846]  |====================|      |  Gaming       [64.2%] |================|         |
|  Completed       [5,627]  |===========| (57.15%)       |  Quizzes      [61.8%] |===============|          |
|  Abandoned       [2,051]  |====|        (20.83%)       |  Videos       [58.4%] |==============|           |
|  Failed          [1,520]  |===|         (15.44%)       |  Surveys      [51.2%] |============|             |
|  Pending         [  648]  |=|           ( 6.58%)       |  App Installs [48.6%] |===========|              |
|  [SUPPLIED SIMULATED TELEMETRY — MUTUALLY EXCLUSIVE]  |  [SUPPLIED SIMULATED TELEMETRY]                  |
+=======================================================+==================================================+
| [WID-04-09] Task Failure Reason Taxonomy (Root Causes)| [WID-04-10] Third-Party Partner Drop-Off Tracker |
|  User Cancelled     [1,142] |===============|         |  Partner ID | Starts | Postback Drop% | SLA Status|
|  App Closed Early   [  909] |============|            |  -----------+--------+----------------+-----------|
|  Network Timeout    [  842] |===========|             |  Partner_A  | 2,140  | 4.2%           | Normal    |
|  Validation Failed  [  678] |=========|               |  Partner_B  | 1,890  | 8.6%           | Warning   |
|  (3,571 non-completed terminal tasks categorized)     |  [PROPOSED PRODUCTION INSTRUMENTATION - KPI-E06] |
+=======================================================+==================================================+
| [WID-04-11] Gross vs Net Credited Reward Volume (VEs) | [WID-04-12] Task Category Performance Table      |
|  VEs| [PROPOSED PRODUCTION SPECIFICATION]             |  Category | Started | Comp % | Aband % | Fail %  |
|     |  Gross Virtual Currency Credited                |  ---------+---------+--------+---------+---------|
|     |  Minus Reversals & Clawbacks                    |  Surveys  | 2,410   | 51.2%  | 24.1%   | 18.2%   |
|     |  (D06 Unified Ledger + SE2 Events Required)     |  Videos   | 2,240   | 58.4%  | 19.8%   | 15.1%   |
|     +----------------------------------------------   |  Gaming   | 2,120   | 64.2%  | 17.4%   | 12.8%   |
+==========================================================================================================+
```

#### 10.3 Detailed Widget Specifications
- **WID-04-01: Total Task Activity Attempts** | Grid: Row 1, Col 1-2 | KPI: `D11-N02` | Formula: `COUNT(activity_id)` | Entities: `task_activity` | Grain: Total Period | Tier: `SUPPLIED_SIMULATED` | Persona: Rewards Ops | Baseline: Exactly 9,846 clean task attempts.
- **WID-04-02: Gross Task Completion Rate** | Grid: Row 1, Col 3-4 | KPI: `KPI-E01` | Formula: `5,627 Completed / 9,846 Started * 100` | Entities: `task_activity` | Grain: Period Rate | Tier: `SUPPLIED_SIMULATED` | Baseline: Exactly 57.15%. Enforces `RUL-008` (4,219 legitimate NULL completion dates).
- **WID-04-03: End-to-End Earning Conversion Proxy** | Grid: Row 1, Col 5-6 | KPI: `KPI-E03` | Formula: `5,627 Credited / 9,846 In-Sheet Views * 100` | Entities: `task_activity` | Grain: Period Rate | Tier: `SIMULATED_PROXY` | Baseline: 57.15%. Caveat: Initiated-Attempt Proxy, unverified feed impression denominator.
- **WID-04-04: Task Validation Pass Rate** | Grid: Row 1, Col 7-8 | KPI: `KPI-E02` | Formula: `COUNT(validation_status = 'VALIDATED') / Completed * 100` | Entities: `task_activity`, `task_validation_log` (Proposed) | Grain: Period Rate | Tier: `PROPOSED_PRODUCTION` | Target: >= 98.0%. Requires proposed validation logging.
- **WID-04-05: Reward Credit Latency (Posting Lag)** | Grid: Row 1, Col 9-10 | KPI: `KPI-E04` | Formula: `timestamp(reward_credited) - timestamp(task_completed)` | Entities: `task_activity`, `wallet_ledger` (Proposed) | Grain: Median & P95 (Sec) | Tier: `PROPOSED_PRODUCTION` | Target: < 5 sec. Requires double-entry ledger postback.
- **WID-04-06: Reward Reversal Rate (Clawback Rate)** | Grid: Row 1, Col 11-12 | KPI: `KPI-E07` | Formula: `COUNT(reward_reversed) / COUNT(reward_credited) * 100` | Entities: `reward_events` (Proposed) | Grain: Period Rate | Tier: `PROPOSED_PRODUCTION` | Target: < 1.0%. Fraud monitoring metric.
- **WID-04-07: Task Engagement Execution Funnel** | Grid: Row 2, Col 1-6 | Visual: Funnel Chart | KPI: `KPI-E01, D11-N02` | Mutually exclusive stages: Started (9,846) -> Completed (5,627; 57.15%) | Abandoned (2,051; 20.83%) | Failed (1,520; 15.44%) | Pending (648; 6.58%) | Entities: `task_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-04-08: Completion Rate by Task Category** | Grid: Row 2, Col 7-12 | Visual: Grouped Bar | KPI: `KPI-E01` | Completion % across Gaming (64.2%), Quizzes (61.8%), Videos (58.4%), Surveys (51.2%), App Installs (48.6%) | Entities: `task_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-04-09: Task Failure Reason Taxonomy** | Grid: Row 3, Col 1-6 | Visual: Treemap / Bar | KPI: Non-KPI (SE1 Taxonomy) | Breakdown of 3,571 uncompleted terminal tasks: User Cancelled (1,142), App Closed (909), Network Timeout (842), Validation Failed (678) | Entities: `task_activity` | Tier: `SUPPLIED_SIMULATED`.
- **WID-04-10: Third-Party Partner Drop-Off Tracker** | Grid: Row 3, Col 7-12 | Visual: Matrix Table | KPI: `KPI-E06` | Partner ID, Starts, Postback Drops %, SDK Timeout %, SLA Compliance Status | Entities: `partner_metadata` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-04-11: Gross vs Net Credited Reward Volume (VEs)** | Grid: Row 4, Col 1-6 | Visual: Area Chart | KPI: `KPI-E05` | Gross Virtual Currency Credited minus Reversals and Adjustments over time | Entities: `wallet_ledger` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-04-12: Task Performance & Failure Audit Matrix** | Grid: Row 4, Col 7-12 | Visual: Audit Table | KPI: `KPI-E01` | Category, Initiated, Completed (Count & %), Abandoned (Count & %), Failed (Count & %), Pending (Count & %) | Entities: `task_activity` | Tier: `SUPPLIED_SIMULATED`.

---


### 11. Dashboard SO5 — Wallet

#### 11.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO5` (Catalog ID: `DASH-05`)
- **Title:** Wallet Ledger, Balances & Virtual Economy Solvency
- **Primary Persona:** Finance Controller, Wallet Solvency Lead, Payments Operations Manager
- **Core Decision Loop:** Audit double-entry ledger balance integrity, track gross credits vs redemption debits, monitor platform virtual currency float/liability, and surface unverified balance exceptions.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** Real-Time event streaming / 15-minute micro-batch
- **Evidence Classification:** **`100% PROPOSED PRODUCTION SPECIFICATION`** (Unsupplied in simulated dataset; zero financial records exist per `MDG-02`).

#### 11.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO5: WALLET & SOLVENCY             [ PROPOSED PRODUCTION — UNINSTRUMENTED ]    |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Currency/Unit: Virtual Credits (VE) v] [Tx Type: All v] [Risk Tier: All] |
+==========================================================================================================+
| [WID-05-01] Movement Events| [WID-05-02] Gross Credits | [WID-05-03] Gross Debits  | [WID-05-04] Adjustments |
| -- Events [PROPOSED PROD]  | -- VEs [PROPOSED PROD]    | -- VEs [PROPOSED PROD]    | -- VEs [PROPOSED PROD]  |
| Target Flow (D11-N04)      | Inflows (D11-N05)         | Redemptions (D06 Ledger)  | Reversals / Corrections |
+----------------------------+---------------------------+---------------------------+-------------------------+
| [WID-05-05] Total Platform Virtual Currency Float      | [WID-05-06] Ledger Parity & Solvency Rate       |
| -- VEs [PROPOSED PRODUCTION SPECIFICATION]             | 100.0% Target [PROPOSED PRODUCTION SPEC]        |
| Cumulative Outstanding Liability (D06 Master Model)    | Credits - Debits == Balance Delta (D06 Parity)  |
+========================================================+=================================================+
| [WID-05-07] Daily Wallet Transaction Movements by Type | [WID-05-08] Transaction Volume by Source        |
|   VEs| [PROPOSED PRODUCTION SPECIFICATION]            |  Task Rewards      [ -- %] |==============|      |
|      |   |==| Inflow: Task Rewards (D11-N05)           |  Streak Rewards    [ -- %] |==========|          |
|      |   |::| Inflow: Streak / Milestone Rewards       |  Referral Bonuses  [ -- %] |======|              |
|      |   |##| Outflow: Redemption Debits (D06 D1)      |  Redemptions       [ -- %] |============|        |
|      |   |**| System Corrections / Clawbacks (GAP-004) |  Admin Adjustments [ -- %] |=|                  |
|      +----------------------------------------------   |  [PROPOSED PRODUCTION INSTRUMENTATION]          |
|        Apr 2026      Jun 2026      Aug 2026            |                                                 |
+========================================================+=================================================+
| [WID-05-09] User Wallet Balance Tier Distribution      | [WID-05-10] Transaction Exception Monitor       |
|  Users| [PROPOSED PRODUCTION SPECIFICATION]            |  Exceptions| [PROPOSED PRODUCTION SPEC]         |
|       |  0 VEs       [ -- ] |======|                   |            |  * Insufficient Balance Blocks     |
|       |  1-500 VEs   [ -- ] |============|             |            |  * Double-Credit Prevention Flags  |
|       |  501-2k VEs  [ -- ] |================|         |            |  * Account Locked Rejections       |
|       |  2k-10k VEs  [ -- ] |========|                 |            +---------------------------------   |
|       |  >10k VEs    [ -- ] |===|                      |              Apr 2026      Jun 2026             |
+========================================================+=================================================+
| [WID-05-11] Daily Double-Entry Ledger Reconciliation & Audit Table                                       |
| Date       | Unit | Gross Credits | Gross Debits | Net Movement | Opening Float | Closing Float | Status |
|------------+------+---------------+--------------+--------------+---------------+---------------+--------|
| YYYY-MM-DD | VE   | -- VEs        | -- VEs       | -- VEs       | -- VEs        | -- VEs        | BALANCED
| YYYY-MM-DD | VE   | -- VEs        | -- VEs       | -- VEs       | -- VEs        | -- VEs        | BALANCED
| [MANDATORY GOVERNANCE: DOUBLE-ENTRY AUDIT TRAIL — PROPOSED SPECIFICATION ANCHORED TO D06 D1 MASTER MODEL]|
+==========================================================================================================+
```

#### 11.3 Detailed Widget Specifications
- **WID-05-01: Wallet Transaction Movement Events** | Grid: Row 1, Col 1-2 | KPI: `D11-N04` | Formula: `COUNT(wallet_transaction_created events)` | Entities: `wallet_ledger`, `event_envelope` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Persona: Payments Ops / Finance Lead | Displays placeholder `-- Events` with uninstrumented schema warning (`MDG-02`).
- **WID-05-02: Gross Wallet Credit Volume (VE)** | Grid: Row 1, Col 3-4 | KPI: `D11-N05` | Formula: `SUM(amount) WHERE transaction_type = 'reward_credit' GROUP BY unit` | Entities: `wallet_ledger` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Persona: Finance Controller | Displays placeholder `-- VEs`. Strictly isolated to virtual currency.
- **WID-05-03: Gross Wallet Debit Volume (Redemptions)** | Grid: Row 1, Col 5-6 | KPI: Non-KPI (D06 D1 Ledger) | Formula: `SUM(amount) WHERE transaction_type = 'redemption_withdrawal'` | Entities: `wallet_ledger` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Outflow tracking.
- **WID-05-04: System Corrections & Clawbacks** | Grid: Row 1, Col 7-8 | KPI: Non-KPI (GAP-004 Audit) | Formula: `SUM(amount) WHERE transaction_type IN ('system_correction', 'reversal')` | Entities: `wallet_ledger` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Clawback monitoring.
- **WID-05-05: Total Platform Virtual Currency Float** | Grid: Row 1, Col 9-10 | KPI: Non-KPI (Balance Aggregate) | Formula: `SUM(user_balance) across all active accounts` | Entities: `user_wallet_accounts` (Proposed) | Grain: Current Snapshot | Tier: `PROPOSED_PRODUCTION` | Platform solvency liability.
- **WID-05-06: Ledger Integrity & Solvency Parity Rate** | Grid: Row 1, Col 11-12 | KPI: Non-KPI (D06 D1 Parity) | Formula: `Reconciled Accounts / Total Accounts * 100` | Entities: `wallet_ledger`, `user_wallet_accounts` (Proposed) | Grain: Daily Audit | Tier: `PROPOSED_PRODUCTION` | Target: 100.0% mathematical parity.
- **WID-05-07: Daily Wallet Transaction Movements by Type** | Grid: Row 2, Col 1-6 | Visual: Stacked Bar & Area | KPI: `D11-N04, D11-N05` | Daily credit movements (rewards, streaks, referrals) vs debit movements (redemptions) in VEs | Entities: `wallet_ledger` (Proposed) | Grain: Daily | Tier: `PROPOSED_PRODUCTION`.
- **WID-05-08: Transaction Volume by Source** | Grid: Row 2, Col 7-12 | Visual: Donut / Sunburst | KPI: Non-KPI (D06 Ledger) | Breakdown: Task Completion, Streaks, Referral Bonus, Admin Adjustment | Entities: `wallet_ledger` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-05-09: User Wallet Balance Tier Distribution** | Grid: Row 3, Col 1-6 | Visual: Histogram | KPI: Non-KPI (Solvency Tiers) | User count across balance tiers: 0, 1-500, 501-2000, 2001-10000, >10000 VEs | Entities: `user_wallet_accounts` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-05-10: Transaction Exception & Rejection Monitor** | Grid: Row 3, Col 7-12 | Visual: Time Series Line | KPI: Non-KPI (D06 Exceptions) | Daily count of failed movements: Insufficient Balance, Rate Limit Exceeded, Account Locked | Entities: `wallet_transaction_exceptions` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-05-11: Daily Double-Entry Ledger Reconciliation Table** | Grid: Row 4, Col 1-12 | Visual: Audit Table | KPI: Non-KPI (D06 D1 Master) | Date, Unit, Gross Credits, Gross Debits, Net Movement, Opening Float, Closing Float, Parity Flag, Variance | Entities: `wallet_ledger_daily_summary` (Proposed) | Tier: `PROPOSED_PRODUCTION`.

---

### 12. Dashboard SO6 — Withdrawals

#### 12.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO6` (Catalog ID: `DASH-06`)
- **Title:** Withdrawal Lifecycle, Payout Operations & Gateway SLA
- **Primary Persona:** Payments Operations Lead, Fraud & Risk Compliance Officer, Finance Controller
- **Core Decision Loop:** Adjudicate pending cash-out queue, monitor payment gateway SLA latency (Median & P95 < 24h), audit method-mix liquidity demand, and diagnose rejection root causes.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** 5-minute micro-batch / Real-time queue
- **Evidence Classification:** **`100% PROPOSED PRODUCTION SPECIFICATION`** (Unsupplied in simulated dataset; zero withdrawal records exist per `MDG-03`).

#### 12.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO6: WITHDRAWALS & PAYOUTS         [ PROPOSED PRODUCTION — UNINSTRUMENTED ]    |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Payout Method: All v] [Currency: INR v] [Risk Tier: All v] [Status: All]|
+==========================================================================================================+
| [WID-06-01] Requests      | [WID-06-02] Completed     | [WID-06-03] Pending Queue | [WID-06-04] Comp. Rate % |
| -- reqs [PROPOSED PROD]   | -- reqs [PROPOSED PROD]   | -- in review [PROPOSED]   | -- % [PROPOSED PROD]     |
| (KPI-1: Total Initiated)  | (KPI-2: Successful Payout)| (KPI-8: Awaiting Review)  | (KPI-7: Target > 90.0%)  |
+---------------------------+---------------------------+---------------------------+--------------------------+
| [WID-06-05] Processing Latency (Median & P95)         | [WID-06-06] Total Withdrawal Volume (INR)        |
| -- hrs Median | -- hrs P95 [PROPOSED PRODUCTION]      | -- INR [PROPOSED PRODUCTION SPECIFICATION]       |
| Target: Median < 6h, P95 < 24h (KPI-6)                | Grouped Strictly by Currency; No Mixing (KPI-9)  |
+=======================================================+==================================================+
| [WID-06-07] End-to-End Payout Lifecycle Funnel (SF1)  | [WID-06-08] Daily Payout Volume by Method        |
|  Requested (KPI-1)   [ -- ] |====================|    |   INR| [PROPOSED PRODUCTION SPECIFICATION]       |
|  Review Passed       [ -- ] |==================|      |      |  |==| UPI Transfers (DCM-021)             |
|  Dispatched          [ -- ] |================|        |      |  |::| Bank IMPS/NEFT                      |
|  Completed (KPI-2)   [ -- ] |==============|          |      |  |##| Amazon Pay Vouchers                 |
|  Rejected / Reversed [ -- ] |===| (KPI-4 / KPI-5)     |      |  |**| Flipkart Vouchers                   |
|  [PROPOSED PRODUCTION LIFECYCLE — D06 SF1 TAXONOMY]   |      +-----------------------------------------  |
+=======================================================+==================================================+
| [WID-06-09] Processing Latency SLA Distribution       | [WID-06-10] Rejection Root Cause Taxonomy (OQ-6) |
|  Requests by Processing Duration Bracket:             |  Fraud Velocity Exceeded   [ -- %] |===========| |
|   < 1 Hour     [ -- %] |============|                 |  Bank Account Invalid      [ -- %] |=========|   |
|   1-6 Hours    [ -- %] |==================|           |  Name Mismatch On File     [ -- %] |======|      |
|   6-24 Hours   [ -- %] |========| (Within SLA)        |  Suspected Self-Referral   [ -- %] |====|        |
|   > 24 Hours   [ -- %] |==| (Breach Alert)            |  User Cancelled Request    [ -- %] |==|          |
+=======================================================+==================================================+
| [WID-06-11] Gateway Partner SLA Performance Matrix    | [WID-06-12] Pending Queue Operational Monitor    |
|  Gateway ID  | Method | Success % | P95 Latency (s)   |  Withdrawal ID | User ID | Method | Amount | Age |
|  ------------+--------+-----------+-------------------|  --------------+---------+--------+--------+-----|
|  Razorpay_01 | UPI    | -- %      | -- s              |  WTH-PROPOSED  | USR-001 | UPI    | 250    | 2.4h|
|  Cashfree_02 | IMPS   | -- %      | -- s              |  WTH-PROPOSED  | USR-042 | Bank   | 500    | 8.1h|
+==========================================================================================================+
```

#### 12.3 Detailed Widget Specifications
- **WID-06-01: Total Withdrawal Requests** | Grid: Row 1, Col 1-2 | KPI: `KPI-1` | Formula: `COUNT(withdrawal_requested)` | Entities: `withdrawal_requests` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Persona: Payments Ops / Product Analytics | Displays placeholder `-- reqs` (`MDG-03`).
- **WID-06-02: Completed Withdrawals** | Grid: Row 1, Col 3-4 | KPI: `KPI-2` | Formula: `COUNT(status_to = 'completed')` | Entities: `withdrawal_lifecycle_events` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Successful payout count.
- **WID-06-03: Pending Review Queue Depth** | Grid: Row 1, Col 5-6 | KPI: `KPI-8` | Formula: `COUNT(DISTINCT withdrawal_id) in pending/under_review state` | Entities: `withdrawal_requests` (Proposed) | Grain: Current Snapshot | Tier: `PROPOSED_PRODUCTION` | Support / Queue depth.
- **WID-06-04: Withdrawal Completion Rate** | Grid: Row 1, Col 7-8 | KPI: `KPI-7` | Formula: `Completed / (Completed + Rejected + Reversed) * 100` | Entities: `withdrawal_lifecycle_events` (Proposed) | Grain: Period Rate | Tier: `PROPOSED_PRODUCTION` | Target: > 90.0% (OQ-4 standard).
- **WID-06-05: Processing Time (Median & P95)** | Grid: Row 1, Col 9-10 | KPI: `KPI-6` | Formula: `transition_timestamp(terminal) - requested_timestamp` | Entities: `withdrawal_requests`, `withdrawal_lifecycle_events` (Proposed) | Grain: Median & P95 (Hours) | Tier: `PROPOSED_PRODUCTION` | Target: < 24h.
- **WID-06-06: Total Withdrawal Volume (INR)** | Grid: Row 1, Col 11-12 | KPI: `KPI-9` | Formula: `SUM(requested_amount) for completed requests grouped by currency` | Entities: `withdrawal_requests` (Proposed) | Grain: Period Total (INR) | Tier: `PROPOSED_PRODUCTION` | **STRICT ISOLATION:** Cross-currency mixing prohibited.
- **WID-06-07: End-to-End Payout Lifecycle Funnel (SF1)** | Grid: Row 2, Col 1-6 | Visual: Funnel Chart | KPI: `KPI-1, KPI-2, KPI-4, KPI-5` | Stages: Requested -> Review -> Approved -> Processing -> Completed | Rejected | Reversed | Entities: `withdrawal_lifecycle_events` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-06-08: Daily Payout Volume & Value by Payout Method** | Grid: Row 2, Col 7-12 | Visual: Stacked Bar | KPI: `KPI-9, KPI-10` | Daily payout volume broken down across UPI, Bank IMPS/NEFT, Amazon Voucher, Flipkart | Entities: `withdrawal_requests` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-06-09: Processing Latency SLA Distribution** | Grid: Row 3, Col 1-6 | Visual: Multi-Line Chart | KPI: `KPI-6` | Distribution across duration brackets: <1h, 1-6h, 6-24h (SLA compliant), >24h breach alert | Entities: `withdrawal_requests`, `withdrawal_lifecycle_events` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-06-10: Rejection Root Cause Taxonomy (OQ-6)** | Grid: Row 3, Col 7-12 | Visual: Stacked Bar | KPI: `KPI-4, KPI-5` | Root causes: Fraud Velocity Exceeded, Bank Account Invalid, Name Mismatch, Suspected Self-Referral | Entities: `withdrawal_lifecycle_events` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-06-11: Gateway Partner SLA Performance Matrix** | Grid: Row 4, Col 1-6 | Visual: Heatmap Matrix | KPI: `KPI-6, KPI-7` | Gateway Provider vs Success Rate (%) and P95 Processing Latency (Seconds) | Entities: `withdrawal_gateway_logs` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-06-12: Pending Queue Operational Monitor Table** | Grid: Row 4, Col 7-12 | Visual: Operational Table | KPI: `KPI-3, KPI-8` | Withdrawal ID, User ID, Amount, Currency, Method, Requested Timestamp, Queue Age (Hours), Risk Score, SLA Status | Entities: `withdrawal_requests`, `fraud_risk_scores` (Proposed) | Tier: `PROPOSED_PRODUCTION`.

---

### 13. Dashboard SO7 — Referrals

#### 13.1 Dashboard Profile & Overview
- **Dashboard ID:** `SO7` (Catalog ID: `DASH-07`)
- **Title:** Referral Attribution, Viral K-Factor & Multi-Tier Graph
- **Primary Persona:** Growth Marketing Lead, Viral Product Designer, Fraud & Compliance Lead
- **Core Decision Loop:** Track invite generation and sharing velocity, measure first-task qualification conversion, calculate empirical viral coefficient (K-Factor), and quarantine self-referral fraud rings.
- **Default Time Window:** Last 30 Days (Daily grain)
- **Refresh Frequency:** Hourly micro-batch
- **Evidence Classification:** **`100% PROPOSED PRODUCTION SPECIFICATION`** (Unsupplied in simulated dataset; zero attribution graph edges exist per `MDG-04`).

#### 13.2 Visual Wireframe (12-Column Responsive Grid)

```text
+==========================================================================================================+
| VELOOP REWARDS PLATFORM — SO7: REFERRAL ATTRIBUTION & VIRALITY [ PROPOSED PRODUCTION — UNINSTRUMENTED ]  |
+----------------------------------------------------------------------------------------------------------+
| FILTERS: [Date: Last 30 Days v] [Channel: All Channels v] [Referrer Tier: All v] [Fraud Risk: All v]     |
+==========================================================================================================+
| [WID-07-01] Codes Created | [WID-07-02] Invites Shared| [WID-07-03] Signups       | [WID-07-04] Qualified    |
| -- events [PROPOSED PROD] | -- shared [PROPOSED PROD] | -- accounts [PROPOSED]    | -- users [PROPOSED PROD] |
| (D11-N03: SG1 E-1 Link)   | WhatsApp / SMS / Direct   | Account Registered (D07)  | Completed First Task     |
+---------------------------+---------------------------+---------------------------+--------------------------+
| [WID-07-05] End-to-End Referral Conversion Rate       | [WID-07-06] Empirical Viral Coefficient (K-Factor)|
| -- % [PROPOSED PRODUCTION SPECIFICATION]              | K = -- [PROPOSED PRODUCTION CONTRACT]            |
| Qualified Referrals / Total Invites (Target: > 15.0%) | K = (Invites/User) * Conversion (Target: K > 1.0)|
+=======================================================+==================================================+
| [WID-07-07] End-to-End Referral Attribution Funnel    | [WID-07-08] Referral Growth Mix (Acquisitions)   |
|  Code Created (D11-N03)  [ -- ] |====================||   Users| [PROPOSED PRODUCTION SPECIFICATION]      |
|  Link Shared             [ -- ] |==================|  |        |  |==| Referral Invites (Organic Viral)  |
|  Landing Page Viewed     [ -- ] |================|    |        |  |::| Direct / Non-Referral Signups     |
|  Account Registered      [ -- ] |==============|      |        |  |##| Paid Performance Marketing        |
|  First Task Completed    [ -- ] |==========| (Qualified|       +----------------------------------------- |
|  Referrer Rewarded       [ -- ] |========|            |         Apr 2026      Jun 2026      Aug 2026     |
+=======================================================+==================================================+
| [WID-07-09] Referrer Distribution (Power Law Analysis)| [WID-07-10] Referral Fraud Typology Monitor (SG1)|
|  Users by Successful Referral Count:                  |  Self-Referral Device Hash   [ -- %] |=========| |
|   1 Invite     [ -- %] |====================|         |  IP Subnet Collision Cluster [ -- %] |=======|   |
|   2-5 Invites  [ -- %] |============|                 |  Immediate Abandonment Ring  [ -- %] |=====|     |
|   6-20 Invites [ -- %] |=====|                        |  Rapid Multi-Account Burst   [ -- %] |===|       |
|   > 20 Invites [ -- %] |=| (Super-Advocates)          |  [PROPOSED PRODUCTION INSTRUMENTATION - SG1]     |
+=======================================================+==================================================+
| [WID-07-11] Multi-Tier Referral Graph Depth (Tier 1/2)| [WID-07-12] Top Referrer Performance Audit Table |
|  Network Sankey:                                      |  Referrer ID | Invites | Qualified | VEs Paid|Risk|
|   Direct Referrer (Tier 1)                            |  ------------+---------+-----------+---------+----|
|     -> Secondary Invites (Tier 2)                     |  USR-PROPOSED| 42      | 31        | 15,500  | Low|
|     -> Downstream Earning Yield                       |  USR-PROPOSED| 28      | 19        |  9,500  | Med|
+==========================================================================================================+
```

#### 13.3 Detailed Widget Specifications
- **WID-07-01: Referral Link Creation Events** | Grid: Row 1, Col 1-2 | KPI: `D11-N03` | Formula: `COUNT(referral_created events)` | Entities: `referral_events` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Persona: Growth PM | Displays placeholder `-- events` (`MDG-04`).
- **WID-07-02: Total Invites Shared / Dispatched** | Grid: Row 1, Col 3-4 | KPI: Non-KPI (D07 Funnel) | Formula: `COUNT(referral_shared events)` | Entities: `referral_events` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION` | Channel tracking.
- **WID-07-03: Referred User Registrations** | Grid: Row 1, Col 5-6 | KPI: `D11-N01 (Referral Context)` | Formula: `COUNT(user_registered WHERE referral_code IS NOT NULL)` | Entities: `users`, `referral_attribution` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-04: Qualified Referrals (First Task Milestone)** | Grid: Row 1, Col 7-8 | KPI: Non-KPI (Qualification) | Formula: `COUNT(referred users completing first task within 7D)` | Entities: `referral_attribution`, `task_activity` (Proposed) | Grain: Period Total | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-05: End-to-End Referral Conversion Rate** | Grid: Row 1, Col 9-10 | KPI: Non-KPI (Funnel Efficiency) | Formula: `Qualified Referrals / Total Invites Shared * 100` | Entities: `referral_events`, `referral_attribution` (Proposed) | Grain: Period Rate | Tier: `PROPOSED_PRODUCTION` | Target: > 15.0%.
- **WID-07-06: Empirical Viral Coefficient (K-Factor)** | Grid: Row 1, Col 11-12 | KPI: Non-KPI (Viral Contract) | Formula: `K = (Invites Sent / Total Users) * (Qualified Referrals / Invites Sent)` | Entities: `referral_events`, `users` (Proposed) | Grain: Rolling Monthly Index | Tier: `PROPOSED_PRODUCTION` | Target: K > 1.0 for virality.
- **WID-07-07: End-to-End Referral Attribution Funnel** | Grid: Row 2, Col 1-6 | Visual: Funnel Chart | KPI: `D11-N03, D11-N01` | Stages: Code Created -> Link Shared -> Landing Page Viewed -> Registered -> First Task -> Reward Credited | Entities: `referral_attribution_graph` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-08: Referral Growth Mix (Acquisitions)** | Grid: Row 2, Col 7-12 | Visual: Stacked Area | KPI: `D11-N01` | Acquisition mix: Direct/Organic vs Paid Performance vs Referral Program | Entities: `users`, `referral_attribution` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-09: Referrer Activity Distribution (Power Law)** | Grid: Row 3, Col 1-6 | Visual: Pareto Histogram | KPI: Non-KPI | Power-law distribution: 1 invite, 2-5, 6-20, >20 super-advocates | Entities: `referral_attribution_graph` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-10: Referral Fraud Typology Monitor (SG1)** | Grid: Row 3, Col 7-12 | Visual: Grouped Bar | KPI: Non-KPI (SG1 Typology) | Fraud typologies: Device Hash Collision, IP Subnet Cluster, Immediate Abandonment Ring | Entities: `referral_fraud_alerts` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-11: Multi-Tier Referral Graph Depth (Tier 1/2)** | Grid: Row 4, Col 1-6 | Visual: Network Sankey | KPI: Non-KPI (Multi-Tier) | Attribution depth: Direct Referrals (Tier 1) vs Secondary Downstream Conversions (Tier 2) | Entities: `referral_attribution_graph` (Proposed) | Tier: `PROPOSED_PRODUCTION`.
- **WID-07-12: Top Referrer Performance Audit Table** | Grid: Row 4, Col 7-12 | Visual: Audit Table | KPI: Non-KPI (SG1 Audit) | Referrer ID, Invites Sent, Registered Users, Qualified Users, Total VEs Rewarded, Device Cluster Risk Flag, Status | Entities: `referral_attribution_summary` (Proposed) | Tier: `PROPOSED_PRODUCTION`.

---


### 14. KPI-to-Dashboard Mapping Matrix

The approved D11 KPI Catalogue establishes exactly 30 performance indicators. The matrix below defines the primary host dashboard and widget mapping for every approved KPI:

| KPI ID | Canonical KPI Name | Domain | Primary Host Dashboard | Primary Widget ID | Feasibility & Evidence Status |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `KPI-E01` | Task Start-to-Completion Rate | Rewards / Earning | SO1, SO4 | `WID-01-03`, `WID-04-02` | **SUPPLIED_SIMULATED** (5,627/9,846 = 57.15%) |
| `KPI-E02` | Task Validation Pass Rate | Rewards / Risk | SO4 | `WID-04-04` | **PROPOSED_PRODUCTION** (Requires validation log) |
| `KPI-E03` | End-to-End Earning Conversion Proxy | Rewards / Funnel | SO1, SO4 | `WID-01-04`, `WID-04-03` | **SIMULATED_PROXY** (57.15% Initiated Proxy) |
| `KPI-E04` | Reward Credit Latency (Lag Duration) | Rewards / Tech | SO4 | `WID-04-05` | **PROPOSED_PRODUCTION** (Target < 5 sec) |
| `KPI-E05` | Gross vs Net Credited Reward Volume | Economy / Solvency | SO1, SO4 | `WID-01-09`, `WID-04-11` | **PROPOSED_PRODUCTION** (Requires D06 ledger) |
| `KPI-E06` | Third-Party Partner Drop-Off Rate | Ad Ops / Partners | SO4 | `WID-04-10` | **PROPOSED_PRODUCTION** (Requires SE1 logging) |
| `KPI-E07` | Reward Reversal Rate (Clawback Rate) | Fraud & Risk Ops | SO4 | `WID-04-06` | **PROPOSED_PRODUCTION** (Target < 1.0%) |
| `KPI-E08` | Daily Reward Velocity per Active User| Game Economy | SO4 | Metric Ribbon | **PROPOSED_PRODUCTION** (Requires amount ledger) |
| `KPI-1` | Total Withdrawal Requests | Withdrawals | SO6 | `WID-06-01` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-2` | Completed Withdrawals | Withdrawals | SO1, SO6 | `WID-01-06`, `WID-06-02` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-3` | Pending Withdrawals Queue | Withdrawals / Ops | SO6 | `WID-06-03`, `WID-06-12` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-4` | Rejected Withdrawals | Fraud / Risk Ops | SO6 | `WID-06-07`, `WID-06-10` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-5` | Reversed Withdrawals | Finance / Audit | SO6 | `WID-06-07`, `WID-06-10` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-6` | Withdrawal Processing Time | Payments / SLA | SO6 | `WID-06-05`, `WID-06-09` | **PROPOSED_PRODUCTION** (Target < 24h P95) |
| `KPI-7` | Withdrawal Completion Rate | Payments Ops | SO6 | `WID-06-04` | **PROPOSED_PRODUCTION** (Target > 90.0%; OQ-4) |
| `KPI-8` | Pending Queue Depth | Support / Payments | SO6 | `WID-06-03`, `WID-06-12` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-03) |
| `KPI-9` | Withdrawal Volume by Currency | Finance Reporting | SO1, SO6 | `WID-01-09`, `WID-06-06` | **PROPOSED_PRODUCTION** (Strict currency isolation) |
| `KPI-10` | Payout Method Distribution | Product Analytics | SO6 | `WID-06-08` | **PROPOSED_PRODUCTION** (Pending OQ-2 options) |
| `E2-1` | Feature Adoption Rate | Product Analytics | SO1, SO3 | `WID-01-10`, `WID-03-09` | **SUPPLIED_SIMULATED** (15 features) |
| `E2-2` | Repeat Feature Usage Rate | Engagement | SO3 | `WID-03-10` | **SUPPLIED_SIMULATED** (% users with >=2 uses) |
| `E2-3` | Task Engagement Breadth | Engagement | SO3 | Metric Ribbon | **SUPPLIED_SIMULATED** (Distinct tasks per user) |
| `E2-4` | Daily Activity Frequency | Retention | SO3 | `WID-03-04` | **SUPPLIED_SIMULATED** (6.78 days/user baseline) |
| `E2-5` | Feature Event Frequency | Product Analytics | SO3 | `WID-03-05`, `WID-03-10` | **SUPPLIED_SIMULATED** (35,704 events baseline) |
| `E2-6` | Active Users (DAU / WAU / MAU) | Growth / Retention | SO1, SO2, SO3 | `WID-01-02`, `WID-03-01` | **SUPPLIED_SIMULATED** (984 active users) |
| `E2-7` | Returning Users (Cohort Retention) | Retention / Growth | SO2 | `WID-02-09` | **SUPPLIED_SIMULATED** (12-week retention heatmap) |
| `D11-N01` | User Registration Count | Growth | SO1, SO2 | `WID-01-01`, `WID-02-01` | **SUPPLIED_SIMULATED** (1,000 clean users) |
| `D11-N02` | Task Start Count | Earning Ops | SO1, SO4 | `WID-01-08`, `WID-04-01` | **SUPPLIED_SIMULATED** (9,846 attempts) |
| `D11-N03` | Referral Creation Count | Viral Marketing | SO7 | `WID-07-01` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-04) |
| `D11-N04` | Wallet Transaction Event Count | Payments / Finance | SO5 | `WID-05-01` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-02) |
| `D11-N05` | Gross Wallet Credit Volume (VE) | Finance / Economy | SO1, SO5 | `WID-01-05`, `WID-05-02` | **PROPOSED_PRODUCTION** (Unsupplied; MDG-02) |

---

### 15. Data-Source and Join Contracts

To ensure zero phantom join losses and prevent incorrect record duplication, all presentation-layer reporting marts enforce explicit relational join contracts:

#### 15.1 Core Dimensional Relationships
1. **Users to Sessions (`users` $ightarrow$ `sessions`):**
   - **Join Path:** `users.user_id = sessions.user_id` (Cardinality: $1:N$, $N \ge 0$).
   - **Join Type:** `LEFT OUTER JOIN` mandatory.
   - **Critical Condition:** Exactly 16 registered users have zero logged sessions ($N=0$). An `INNER JOIN` incorrectly drops these 16 users and inflates active percentages.
2. **Sessions to Feature Events (`sessions` $ightarrow$ `feature_events`):**
   - **Join Path:** `sessions.session_id = feature_events.session_id` (Cardinality: $1:N$, $N \ge 1$).
   - **Verification:** Audited zero-orphan foreign key match across all 35,704 clean feature events.
3. **Sessions to Task Activity (`sessions` $ightarrow$ `task_activity`):**
   - **Join Path:** `sessions.session_id = task_activity.session_id` (Cardinality: $1:N$, $N \ge 0$).
   - **Verification:** Audited zero-orphan match across all 9,846 task activities.
4. **Users to Milestones (`users` $ightarrow$ `milestones`):**
   - **Join Path:** `users.user_id = milestones.user_id` (Cardinality: $1:N$).
   - **Session Key Exception (`RUL-011`):** In `06_Milestones`, 40 records have `session_id IS NULL`. These 40 achievements represent initial account registration milestones awarded to the 16 zero-session users. Joins on `session_id` must use `LEFT JOIN` or join strictly on `user_id`.

#### 15.2 Proposed Production Schemas (D06, D07, D10)
1. **User Accounts to Wallet Ledger (`users` $ightarrow$ `wallet_ledger`):**
   - `users.user_id = wallet_ledger.user_id` (Cardinality: $1:N$).
   - Every movement requires immutable `transaction_id` and unit isolation (`VE` vs `INR`).
2. **Users to Withdrawal Requests (`users` $ightarrow$ `withdrawal_requests`):**
   - `users.user_id = withdrawal_requests.user_id` (Cardinality: $1:N$).
   - Lifecycle tracking links `withdrawal_requests.withdrawal_id = withdrawal_lifecycle_events.withdrawal_id`.
3. **Referral Attribution Graph (`users` $ightarrow$ `referral_attribution_graph`):**
   - Directed acyclic edge: `referring_user_id` (parent) $ightarrow$ `referred_user_id` (child).
   - Foreign key constraint prevents self-referral cycles (`parent_id != child_id`).

---

### 16. Widget-Level Data Quality Guardrails

All presentation-layer queries and visualization pipelines must enforce the approved D13 Data Quality Rules:

1. **Mandatory Classification Watermark (`RUL-017`):**
   - Every dashboard canvas and visual export must include: `[ RUL-017: SIMULATED DATA - SYNTHETIC ]`.
   - Prohibits representing fictional simulation results as actual VELOOP company financial or retention figures.
2. **Task Completion Timestamp Consistency (`RUL-008`):**
   - `task_completed_at` must be NOT NULL if and only if `task_status = 'Completed'`.
   - For Abandoned (2,051), Failed (1,520), and Pending (648) tasks, `task_completed_at` is legitimately NULL. Presentation models must never impute missing completion timestamps.
**3. Acquisition Channel Sparsity Handling (RUL-010):** In `01_Users_1000`, 846 records have `referral_source_detail IS NULL`. Preserve the raw NULL values. In the downstream staging/dimensional layer, map these NULLs to the approved `Direct/Non-Referral` default for the secondary referral-detail attribute, while retaining each user's original `acquisition_source` as the primary acquisition channel. Do not collapse Organic Search, Direct, Social Media, WhatsApp, Telegram, or Other into a single Direct category. Unknown or unmapped acquisition sources must be classified as `Unknown / Unattributed`.
4. **Milestone Session Null Permissibility (`RUL-011`):**
   - In `06_Milestones`, 40 rows have `session_id IS NULL`. These represent valid registration milestones for the 16 zero-session users. BI aggregation pipelines must not quarantine or discard these achievements.
5. **Messy Data Quarantine (`RUL-001`, `RUL-002`, `RUL-004`):**
   - Production dashboards must pull strictly from clean reporting marts.
   - The 8 appended duplicate user rows and 4 corrupted datetime strings (`2026-02-30`, `2026-13-01`, `INVALID_TIMESTAMP`, `9999-99-99`) in `Users_Messy_Audit` are quarantined at ingestion and excluded from all visual aggregations.

---

### 17. Refresh Frequency and Aggregation Grain

| Dashboard | Surface Name | Data Pipeline Architecture | Refresh Cadence | Default Visual Grain |
| :---: | :--- | :--- | :---: | :---: |
| **SO1** | Executive Overview | Pre-aggregated Summary Mart | Hourly Micro-Batch | Daily Rolling (30D) |
| **SO2** | User Analytics | Dimensional User Mart | Daily Batch (02:00 UTC) | Daily Signups / Weekly Cohorts |
| **SO3** | Engagement | Session & Telemetry Mart | Hourly Micro-Batch | Daily DAU / Feature Event |
| **SO4** | Rewards | Task Telemetry Event Stream | 15-Minute Micro-Batch | Hourly Funnel / Daily Category |
| **SO5** | Wallet | Double-Entry Financial Ledger | Real-Time Streaming | Transactional / Daily Solvency |
| **SO6** | Withdrawals | Payout Queue & Gateway Webhook | 5-Minute Micro-Batch | Live Queue / Daily Disbursement |
| **SO7** | Referrals | Attribution Graph Pipeline | Hourly Micro-Batch | Daily Signups / Monthly K-Factor |

---

### 18. Empty, Loading, and Error States

To ensure enterprise-grade UX resilience, each widget defines deterministic fallback states:

1. **Empty State (Zero Records Found):**
   - Trigger: Date range or filter selection returns zero matching records.
   - Visual Fallback: Display neutral informational card: *"No activity recorded for the selected filter parameters."* with an active *"Reset Filters"* action button. Never render broken chart axes or NaN values.
2. **Loading State (In-Flight Query):**
   - Visual Fallback: Render structural skeleton pulsing placeholders matching the exact dimensions and grid span of the target widget.
3. **Error State (Query Timeout or Backend Failure):**
   - Trigger: Database query timeout (>10s) or gateway connection exception.
   - Visual Fallback: Display isolated warning container: *"Unable to load widget data [Error Code: BI-504]. Refresh widget."* Surrounding dashboard widgets remain fully operational.

---

### 19. Security, Privacy, and Access Considerations

#### 19.1 Role-Based Access Control (RBAC) Matrix
- **Tier 1 (Executive Access):** Read-only access to all seven dashboards (SO1–SO7), executive scorecards, and financial summaries.
- **Tier 2 (Product & Growth Ops):** Access to SO1, SO2, SO3, SO4, SO7. Restricted from unmasked payout details on SO6.
- **Tier 3 (Finance & Compliance):** Access to SO1, SO5, SO6. Full audit access to double-entry ledgers, payout logs, and banking IDs.
- **Tier 4 (Support & Adjudication):** Operational queue access to SO6 and SO7. Restricted from macro financial liability totals.

#### 19.2 PII Redaction & Data Masking
- **User Identifiers:** Standard presentation surfaces display synthetic surrogate keys (`user_id`).
- **Phone Numbers:** When displaying user profiles from `Users_1000_Clean`, phone numbers must be masked to show only the last 4 digits (e.g. `******4821`).
- **Banking / UPI Details:** Payout identifiers on SO6 must be masked (e.g. `user***@okaxis` or `A/C ******3819`).

---

### 20. Open Questions and Implementation Dependencies

The following open architectural questions from earlier locked deliverables directly impact downstream dashboard production implementation:

1. **`OQ-2` (Payout Method Confirmation — D06):** Final list of approved payout methods (UPI, Bank Transfer, Amazon Pay, Flipkart) must be confirmed with payment gateway contracts before deploying SO6.
2. **`OQ-4` (Withdrawal Completion Denominator — D06):** Clarify whether `KPI-7` completion rate denominator includes all terminal outcomes (`Completed + Rejected + Reversed`) or completed vs requested.
3. **`OQ-6` (Rejection Taxonomy Standard — D06):** Formalize the categorical taxonomy for withdrawal rejection reason codes across all integrated gateways.
4. **`OQ-8` (Virtual Currency Exchange Prohibition — D06):** Strict prohibition against summing `VE` (virtual credits) and `INR` (Indian Rupees) without an official, floating conversion rate.
5. **`OQ-R5` (Active User Lookback Standards — D07):** Formalize standard corporate definition of 'Active User' (e.g. session vs event vs earning action) across all engagement retention models.
6. **`GAP-002` to `GAP-006` (Unsupplied Financial & Attribution Schemas):** Implementing live versions of Dashboards SO5, SO6, and SO7 is blocked until the corresponding production event ingestion and ledger pipelines are deployed.

---

### 21. Acceptance Criteria

Deliverable 14 satisfies the following ten engineering and business acceptance criteria:
- [x] **AC-01:** Full wireframes and technical specifications delivered for all seven functional product dashboards (SO1–SO7).
- [x] **AC-02:** Responsive 12-column grid layout established with consistent 5-zone vertical structural hierarchy.
- [x] **AC-03:** Every single widget (80 total) across all seven dashboards is catalogued in `D14_Dashboard_Inventory_and_Widget_Matrix.csv` with a unique ID and matching Markdown documentation.
- [x] **AC-04:** All 30 approved KPIs from the D11 KPI Catalogue are mapped to their respective host dashboards and primary widget cards.
- [x] **AC-05:** Absolute separation maintained between supplied simulated telemetry (103,651 records) and proposed production specifications (Wallet, Withdrawals, Referrals).
- [x] **AC-06:** Prominent visual watermark and data classification tag **`SIMULATED DATA - SYNTHETIC`** embedded across all dashboard wireframes per `RUL-017`.
- [x] **AC-07:** Task start-to-completion rate is verified at exactly **57.15%** (`KPI-E01`), and `KPI-E03` is correctly badged as an **Initiated-Attempt Proxy**.
- [x] **AC-08:** Staging and presentation data quality rules (`RUL-008`, `RUL-010`, `RUL-011`) are fully addressed with explicit state-dependent NULL handling.
- [x] **AC-09:** Zero financial amounts, wallet transactions, withdrawal records, or referral graph edges are fabricated.
- [x] **AC-10:** Predecessor deliverables (D01–D13), source workbooks, and project registers remain 100% untouched and locked.

---

### 22. Traceability to D04–D13

| Source Deliverable | Key Contribution & Ingestion into D14 | Surface Integration |
| :--- | :--- | :--- |
| **D04 (User Analytics)** | Account lifecycle states, demographic attributes, acquisition channel hierarchy | SO1 (Conversion), SO2 (Demographics & Channels) |
| **D05 (Earning Analytics)** | Task engagement states, failure classifications (SE1), reward requirements (SE2) | SO1, SO4 (Task Funnels, Completion Rates, Latency) |
| **D06 (Wallet & Withdrawals)**| D1 Master Ledger schema, SF1 withdrawal lifecycle, currency isolation rules | SO5 (Wallet Solvency), SO6 (Payout Funnel & SLA) |
| **D07 (Referral Analytics)** | SG1 referral lifecycle, viral K-factor formula contract, fraud typologies | SO7 (Attribution Graph, Virality, Fraud Rings) |
| **D08 (Event Tracking Plan)**| Canonical telemetry event names (`user_registered`, `task_started`, etc.) | All Dashboards (Widget data source definitions) |
| **D09 (Data Dictionary)** | Canonical field names, data types, and primary/foreign key roles | All Dashboards (Widget underlying entity contracts) |
| **D10 (Logical Data Model)** | Entity-Relationship cardinalities, join paths, double-entry ledger structures | Section 15 (Data-Source and Join Contracts) |
| **D11 (KPI Catalogue)** | 30 approved KPI formulas, definitions, stakeholders, and feasibility statuses | Section 14 (KPI-to-Dashboard Mapping Matrix) |
| **D12 (Data Profiling)** | 103,651 verified simulated record baselines across 9 tables; missing gap identification | All Dashboards (Evidence tier allocation & baselines) |
| **D13 (Data Quality Audit)** | 17 data quality rules, RUL-017 presentation watermark, legitimate NULL handling | Section 16 (Widget Data Quality Guardrails) |

---

