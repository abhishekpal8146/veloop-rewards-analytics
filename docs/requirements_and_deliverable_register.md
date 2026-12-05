# Requirements and Deliverable Register

## Document control

- Project: VELOOP Rewards — Data Analyst Internship, Task 01
- Register version: Final Consolidated Register (2026-12-05)
- Created: 2026-11-10
- Last Updated: 2026-12-05
- Status: Finalized — Deliverables D01–D21 Complete in canonical folders (D02–D15 approved; D16 Complete / Closed; D01 and D17–D21 Complete; external evaluation and company-side verification remain separate)
- Source: Assignment brief supplied by the user on 2026-11-10

## Evidence policy

| Label | Meaning |
|---|---|
| Verified | Supported by an identified official, internal, or supplied source |
| Supplied data | Derived only from the fictional/simulated assignment dataset |
| Proposed | Recommended but not confirmed as existing in VELOOP |
| Assumption | Unknown recorded in the Assumption & Verification Register |
| Illustrative | Format example only; not a VELOOP result |

Simulated data must never be described as actual VELOOP users, earnings, withdrawals, revenue, retention, conversion rates, performance, or company statistics.

## Schedule note

The brief header states 22–24 days, while its explicit working schedule runs through Day 25. The approved plan retains 25 days as the working schedule and records this inconsistency without silently resolving it.

## Required final deliverables

| ID | Deliverable | Required format | Primary dependency | Scheduled window | Status |
|---|---|---|---|---|---|
| 01 | Executive Summary | 2–4 page document | Evidence, findings, risks, and priorities from 02–20 | Days 24–25 | Complete (2026-12-05) — Standalone 3-page PDF, MD, and manifest in `submission\01_executive_summary\` |
| 02 | Product Data Audit | Detailed report | Product review and Work Package A | Days 3–4 | Complete (2026-11-10) |
| 03 | Data Coverage Matrix | Spreadsheet | 02 plus at least 10 analytics gaps | Days 3–4 | Complete (2026-11-10) — 12 gaps in `analytics_gaps.csv` |
| 04 | User Analytics Specification | Document (`submission\04_user_analytics_specification\user_analytics_specification.md.txt`) | Product review and Work Package B | Days 5–6 | Complete (2026-11-13) |
| 05 | Earning & Reward Analytics Specification | Document (`submission\05_earning_reward_analytics\earning_reward_analytics_specification.md`) | Product review and Work Package C | Days 7–8 | Complete (2026-11-16) |
| 06 | Wallet & Withdrawal Analytics Specification | Document (`submission\06_wallet_withdrawal_analytics\wallet_withdrawal_analytics_specification.md`) | Product review and Work Package D | Days 9–10 | Complete (2026-11-16) |
| 07 | Referral & Engagement Analytics | Document | Product review and Work Package E | Day 11 | Complete (`submission\07_referral_engagement_analytics\`) |
| 08 | Event Tracking Plan | Spreadsheet | 04–07, naming standard, 25+ meaningful events | Days 12–14 | Complete (`submission\08_event_tracking_plan\`, 44 Proposed events) |
| 09 | Data Dictionary | Spreadsheet | 08, 75+ meaningful fields | Days 15–16 | Complete (`submission\09_data_dictionary\`, 166 field rows) |
| 10 | Logical Data Model | ER diagram and explanation | 09 and relationships | Days 17–18 | Complete / Internally Approved (`submission\10_logical_data_model\`, 12 entities + ER diagrams) |
| 11 | KPI Catalogue | Spreadsheet | 08–10; 30+ reproducible KPI definitions | Day 19 | Complete / Internally Approved (`submission\11_kpi_catalogue\`, 30 KPIs; 28/30 To Be Verified / Blocked) |
| 12 | Simulated Data Profiling | Reports and registers (`submission\12_simulated_data_profiling\`) | Supplied fictional dataset | Day 20 | Complete / Internally Approved (2026-11-30) — Six D12 artifacts generated and independently verified (6/6 SHA-256 hashes verified); correct profiled dataset total: 103,651 data rows; all source workbooks and D01–D11 protected files remained unchanged |
| 13 | Data Quality Audit | Report and registers (`submission\13_data_quality_audit\`) | Supplied Messy Data sheet and 12 | Day 21 | Complete / Internally Approved (2026-11-30) — D13 passed independent verification (11/11 PASS), all five artifacts verified, and the deliverable is formally closed. |
| 14 | Dashboard Blueprint | Wireframes and specifications (`submission\14_dashboard_blueprint\`) | 11–13 | Day 22 | Complete / Internally Approved (2026-11-30) — D14 passed independent audit (9/9 PASS); three artifacts verified (Specification, Widget Matrix, Manifest); formally approved and closed. |
| 15 | Developer Analytics Handoff | Engineering specification | 08 and event payload requirements | Day 23 | Complete / Internally Approved (`submission\15_developer_handoff\`, 23 critical payloads + 17 QA checks; closed 2026-12-01) |
| 16 | Data Pipeline Proposal | Architecture diagram and documentation | 10, 13, controls, governance | Day 24 | Complete / Closed (`submission\16_data_pipeline_proposal\`, 18 SQ1 components + PNG architecture) |
| 17 | Privacy & Governance Proposal | Document | Source register and access requirements | Day 24 | Complete (`submission\17_privacy_governance\`; proposed controls remain Proposed / To Be Verified) |
| 18 | Analytics Readiness Assessment | Scorecard and evidence | 12, 13, gap assessment, KPI feasibility | Day 24 | Complete (`submission\18_analytics_readiness\`; Design 4.31/5.0 vs Prod 0.44/5.0) |
| 19 | Assumption & Verification Register | Spreadsheet | Ongoing assumption capture | Days 1–25 | Complete (`submission\19_assumption_register\`; 59 preserved records remain To Be Verified / Blocked) |
| 20 | Implementation Backlog | Prioritized backlog | 17–19 and evidence-based gaps | Day 25 | Complete (`submission\20_implementation_backlog\`; BL-001–BL-020 remain Proposed / Blocked / To Be Verified / Not Yet Implemented) |
| 21 | Final Consolidated Report | Professional document | 01–20 with cross-references | Day 25 | Complete (`submission\21_final_report\`; external internship evaluation separate) |

## Supporting artifacts

| ID | Supporting artifact | Enables |
|---|---|---|
| SA | Source & Verification Register | 02, 17, 18, 19, 21 |
| SB1 | Product Area Mapping | 02 |
| SB2 | User Action Inventory | 02, 08 |
| SB3 | System Outcome Inventory | 02, 08 |
| SC1 | Analytics Gap List | 03, 18, 20 |
| SD1 | Identity Requirements (`submission\04_user_analytics_specification\user_analytics_specification.md.txt` §2) | 04, 09, 10 | Complete (2026-11-13) |
| SE1 | Failed-Activity Classification (`submission\05_earning_reward_analytics\se1_failed_activity_classification.md`) | 05, 08 | Complete (2026-11-16) |
| SE2 | Reward-Event Requirements (`submission\05_earning_reward_analytics\se2_reward_event_requirements.md`) | 05, 08 | Complete (2026-11-16) |
| SF1 | Withdrawal Lifecycle (`submission\06_wallet_withdrawal_analytics\sf1_withdrawal_lifecycle.md`) | 06, 08 | Complete (2026-11-16) |
| SG1 | Referral Lifecycle | 07, 08 |
| SH1 | Event Naming Standard | 08 |
| SI1 | Primary-Key Register | 10 |
| SJ1 | Foreign-Key Register | 10 |
| SK1 | Relationship Documentation | 10 |
| SL1 | Dataset Profile Results | 12 |
| SL2 | Relationship Test Results | 12 |
| SL3 | KPI Feasibility Tests | 11, 12, 18, 20 |
| SM1 | Data Quality Findings | 13 |
| SN1 | Data Quality Rule Placement | 13, 18 |
| SO1 | Dashboard 1: Executive Overview | 14 |
| SO2 | Dashboard 2: User Analytics | 14 |
| SO3 | Dashboard 3: Engagement | 14 |
| SO4 | Dashboard 4: Rewards | 14 |
| SO5 | Dashboard 5: Wallet | 14 |
| SO6 | Dashboard 6: Withdrawals | 14 |
| SO7 | Dashboard 7: Referrals | 14 |
| SP1 | Critical-Event Payload Specifications | 15 |
| SQ1 | Pipeline Component Register | 16 |
| SR1 | Access Matrix | 17 |
| SS1 | Metric/Event Change Log (`submission\17_privacy_governance\ss1_metric_event_change_log.csv` — Proposed Governance Template) | 17, 21 |
| ST1 | Evidence-Based Scorecard | 18 |
| SU1 | Backlog Dependencies | 20 |

## Dataset-dependent versus startable work

### Dataset-dependent

- Simulated dataset profiling and relationship tests for 12.
- Messy Data detection and issue counts for 13.
- KPI feasibility testing for parts of 11, 12, 18, and 20.
- Evidence-based scoring in 18.
- Data-specific findings in 21.

### Startable before dataset delivery

- Source and product-evidence review.
- Work Packages A–I and deliverables 02–11.
- Event naming and engineering specifications.
- Pipeline, governance, dashboards, assumption capture, and change controls for 14–19.
- Structure and prioritization framework for 20.

### Proposed-specification work

Product features, events, fields, entities, KPIs, controls, dashboards, pipelines, and priorities are marked Proposed until verified. No proposal is presented as an existing VELOOP implementation.

## Integrity constraints

1. Do not fabricate production data or company statistics.
2. Do not represent simulated findings as actual VELOOP performance.
3. Do not invent confidential security mechanisms or credentials.
4. Do not claim proposed events or fields already exist.
5. Do not hide uncertainty or convert assumptions into facts.
6. Do not add unnecessary personal-data fields.
7. Keep generated simulated data explicitly labelled and method-documented.
8. Keep supplied raw data unchanged.

## Current project status (as of Final Consolidation, 2026-12-05)

- **Deliverables D01–D21:** Completed and published in their canonical folders (`submission/01_executive_summary/` through `submission/21_final_report/`).
- **Approval & Verification Distinctions:**
  - `D01`–`D09`: Complete (internally completed deliverables; historical authoring revision logs remain preserved in changelogs).
  - `D10`–`D15`: Complete / Internally Approved (recorded in bundles/manifests and `registers/progress_tracker.csv`).
  - `D16`: Complete / Closed.
  - `D17`–`D21`: Complete (Audited; individual governance controls and `SS1` template remain `Proposed` / `To Be Verified`, `59` `D19` assumptions remain `To Be Verified` / `Blocked`, `D20` backlog items `BL-001`–`BL-020` remain `Proposed` / `Blocked` / `To Be Verified` / `Not Yet Implemented`, and VELOOP company approval / external internship evaluation are separate from deliverable completion).
- **Production Boundary:** Documentation and specification completion (`D18` Design Readiness `4.31 / 5.0`) does **NOT** mean production implementation, deployment, or validation (`D18` Production Implementation Readiness `0.44 / 5.0`). `59` assumption and open-question items in `D19` remain `To Be Verified` / `Blocked`, and `D20` (`BL-001`–`BL-020`) remains `Proposed` / `Blocked` / `To Be Verified` / `Not Yet Implemented`.
