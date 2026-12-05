# VELOOP Rewards — Product Analytics, Data Readiness & Data Management Blueprint

Documentation-and-specification repository for the VELOOP Rewards Data Analyst internship (Task 01).
The deliverables are reports, spreadsheets, and engineering-handoff documents — this repository does
not host or deploy a running application.

- **Repository:** [`abhishekpal8146/veloop-rewards-analytics`](https://github.com/abhishekpal8146/veloop-rewards-analytics)
- **Analyst:** Abhishek Pal
- **Working schedule:** The brief header references 22–24 days, while the detailed schedule extends through Day 25 (this discrepancy is retained transparently).

---

## 1. Business context

VELOOP Rewards is a promotional rewards and gamified engagement platform (explicitly *not* a bank,
investment service, gambling platform, betting service, or financial institution). Users earn virtual
credits — VEs, XP, Gems, Tokens, Spins, Badges — through activities such as watching advertisements,
completing tasks, playing the wheel, and referring friends, and can redeem eligible credits through
payout methods such as UPI, Amazon Pay, and Google Play.

The internship brief asks for a full analytics foundation for this platform: auditing the product,
defining what can be measured, specifying events, fields, and KPIs, profiling the supplied simulated
datasets, and handing off implementation-ready specifications to engineering — under strict evidence
and data-integrity rules.

## 2. Objectives and scope

The internship task requires **21 deliverables across a 25-day working schedule**, including:

- a product data audit and an analytics coverage/gap matrix;
- analytics specifications for user, earning & reward, wallet & withdrawal, and referral & engagement areas;
- an event tracking plan, a data dictionary, a logical data model, and a KPI catalogue;
- profiling and quality-auditing of a supplied simulated dataset;
- a dashboard blueprint, a developer handoff, and governance/readiness documents; and
- a final consolidated report.

All work to date is built from **public VELOOP website evidence** and **two supplied simulated
workbooks**; no production VELOOP data is available to the project.

## 3. Current status (verified)

| Work package | Deliverables | Status |
|---|---|---|
| Intake & evidence controls (Days 1–2) | Registers, classifications | ✅ Complete (2026-11-09/10) |
| Product audit (Days 3–4) | D02, D03 | ✅ Complete (2026-11-10/11) |
| User analytics (Days 5–6) | D04 (+ SD1) | ✅ Complete (2026-11-13) |
| Earning & reward analytics (Days 7–8) | D05 (+ SE1, SE2) | ✅ Complete (2026-11-16; `.md` header retains historical `DRAFT v0.1 — in review` label) |
| Wallet & withdrawal analytics (Days 9–10) | D06 (+ SF1) | ✅ Complete (2026-11-16; `.md` header retains historical `DRAFT v0.2 — in review` label) |
| Referral & engagement (Day 11) | D07 (+ SG1) | ✅ Complete (2026-11-17; `.md` header retains historical `Draft — awaiting review` label) |
| Event tracking / dictionary / model / KPIs (Days 12–19) | D08, D09, D10, D11 | ✅ Complete (`D08`–`D09` Complete; `D10`–`D11` internally approved in bundle/workbook) |
| Simulated data profiling & DQ audit (Days 20–21) | D12, D13 | ✅ Complete / Internally Approved (2026-11-30; verified manifests) |
| Dashboard blueprint (Day 22) | D14 | ✅ Complete / Internally Approved (2026-11-30 manifest; `.md` header retains `Final Execution Draft`) |
| Developer handoff (Day 23) | D15 (+ SP1) | ✅ Complete / Internally Approved (2026-12-01 manifest; `.md` header retains `Draft — Awaiting Independent Review`) |
| Governance & readiness (Day 24) | D16–D18 (+ SQ1, SR1, ST1) | ✅ Complete (D16 Complete / Closed; D17–D18 Complete) |
| Final consolidation (Day 25) | D01, D19–D21 (+ SS1, SU1) | ✅ Complete (D01, D19–D21 Complete) |

**Deliverable completion vs. review, company approval & operational status:**
- **Deliverable Completion:** **Complete** across all **21 deliverables (`D01`–`D21`)** in their canonical folders (`submission/01_executive_summary/` through `submission/21_final_report/`).
- **Internal Review vs. Historical Headers:** `D10`–`D15` carry internal review/approval records in their bundles/manifests and `D16` is `Complete / Closed`; individual Markdown headers in `D05`–`D07`, `D14`, and `D15` retain their historical authoring `Draft / In Review` labels.
- **Company / Stakeholder Approval:** **Not Confirmed / Pending** — no VELOOP company sign-off or production validation exists. External internship evaluation is separate from deliverable completion.
- **Individual Item Statuses (Preserved):** `D17` governance controls and `SS1` template remain `Proposed` / `To Be Verified`; `D19` retains all `59` assumptions/open questions as `To Be Verified` / `Blocked`; `D20` retains `BL-001`–`BL-020` as `Proposed`, `Blocked`, `To Be Verified`, or `Not Yet Implemented`.
- **D18 Verified Readiness Scores (`ST1`):**
  - **Design / Specification Readiness:** **4.31 / 5.0** (Design-Ready Blueprint)
  - **Production Implementation Readiness:** **0.44 / 5.0** (**NOT Production-Ready** — zero verified production emitters, pipelines, or ledgers; production readiness is not confirmed)

**Data note:** the two supplied workbooks are **SIMULATED DATA – SYNTHETIC**
("Actual VELOOP production data: NO"). They contain **no** wallet, withdrawal, payout, ledger, or
transaction records. Accordingly, **no withdrawal KPI defined in D06 is currently computable**, `28/30` KPIs in `D11` remain `To Be Verified` / `Blocked` (only `2/30` proxy KPIs are computable on simulated data), and no actual VELOOP performance, success-rate, revenue, or retention figure may be derived from them.

## 4. Completed deliverables & supporting documents

| ID | Title | Path |
|---|---|---|
| D01 | Executive Summary (3-page standalone synthesis) | [`D01_Executive_Summary.md`](submission/01_executive_summary/D01_Executive_Summary.md) · [`D01_Executive_Summary.pdf`](submission/01_executive_summary/D01_Executive_Summary.pdf) · [`D01_Source_Integrity_Manifest.txt`](submission/01_executive_summary/D01_Source_Integrity_Manifest.txt) |
| D02 | Product Data Audit | [`submission/02_product_data_audit/product_data_audit.md`](submission/02_product_data_audit/product_data_audit.md) |
| D03 | Data Coverage Matrix (12 analytics gaps) | [`submission/03_data_coverage_matrix/data_coverage_matrix.csv`](submission/03_data_coverage_matrix/data_coverage_matrix.csv) · [`analytics_gaps.csv`](submission/03_data_coverage_matrix/analytics_gaps.csv) |
| D04 | User Analytics Specification (+ SD1 Identity Requirements) | [`submission/04_user_analytics_specification/user_analytics_specification.md.txt`](submission/04_user_analytics_specification/user_analytics_specification.md.txt) |
| D05 | Earning & Reward Analytics Specification | [`submission/05_earning_reward_analytics/earning_reward_analytics_specification.md`](submission/05_earning_reward_analytics/earning_reward_analytics_specification.md) |
| SE1 | Failed-Activity Classification (supports D05) | [`submission/05_earning_reward_analytics/se1_failed_activity_classification.md`](submission/05_earning_reward_analytics/se1_failed_activity_classification.md) |
| SE2 | Reward-Event Requirements (supports D05) | [`submission/05_earning_reward_analytics/se2_reward_event_requirements.md`](submission/05_earning_reward_analytics/se2_reward_event_requirements.md) |
| D06 | Wallet & Withdrawal Analytics Specification | [`submission/06_wallet_withdrawal_analytics/wallet_withdrawal_analytics_specification.md`](submission/06_wallet_withdrawal_analytics/wallet_withdrawal_analytics_specification.md) |
| SF1 | Withdrawal Lifecycle (supports D06) | [`submission/06_wallet_withdrawal_analytics/sf1_withdrawal_lifecycle.md`](submission/06_wallet_withdrawal_analytics/sf1_withdrawal_lifecycle.md) |
| D07 | Referral & Engagement Analytics Specification | [`submission/07_referral_engagement_analytics/referral_engagement_analytics_specification.md`](submission/07_referral_engagement_analytics/referral_engagement_analytics_specification.md) |
| SG1 | Referral Lifecycle (supports D07) | [`submission/07_referral_engagement_analytics/sg1_referral_lifecycle.md`](submission/07_referral_engagement_analytics/sg1_referral_lifecycle.md) |
| D08 | Event Tracking Plan (44 events across 9 sheets) | [`submission/08_event_tracking_plan/event_tracking_plan.xlsx`](submission/08_event_tracking_plan/event_tracking_plan.xlsx) |
| SH1 | Event Naming Standard (supports D08) | [`submission/08_event_tracking_plan/sh1_event_naming_standard.md`](submission/08_event_tracking_plan/sh1_event_naming_standard.md) |
| D09 | Data Dictionary (166 field definitions across 13 entities: 76 Confirmed, 90 Proposed) | [`submission/09_data_dictionary/data_dictionary.xlsx`](submission/09_data_dictionary/data_dictionary.xlsx) |
| D10 | Logical Data Model Specification | [`submission/10_logical_data_model/logical_data_model.md`](submission/10_logical_data_model/logical_data_model.md) |
| — | ER Diagrams & Review Bundle (supports D10) | [`er_diagram.png`](submission/10_logical_data_model/er_diagram.png) · [`er_diagram.mmd`](submission/10_logical_data_model/er_diagram.mmd) · [`er_diagram_transactions.png`](submission/10_logical_data_model/er_diagram_transactions.png) · [`er_diagram_transactions.mmd`](submission/10_logical_data_model/er_diagram_transactions.mmd) · [`D10_review_bundle_v2.2_APPROVED.zip`](submission/10_logical_data_model/D10_review_bundle_v2.2_APPROVED.zip) |
| D11 | KPI Catalogue (30 reproducible metrics) | [`submission/11_kpi_catalogue/D11_KPI_Catalogue_v1.0_APPROVED.xlsx`](submission/11_kpi_catalogue/D11_KPI_Catalogue_v1.0_APPROVED.xlsx) |
| D12 | Simulated Data Profiling Report & Registers | [`submission/12_simulated_data_profiling/D12_Simulated_Data_Profiling_Report.md`](submission/12_simulated_data_profiling/D12_Simulated_Data_Profiling_Report.md) · [`D12_Cross_Dataset_Profiling.md`](submission/12_simulated_data_profiling/D12_Cross_Dataset_Profiling.md) · [`D12_Dataset_Profile_Summary.csv`](submission/12_simulated_data_profiling/D12_Dataset_Profile_Summary.csv) · [`D12_Data_Quality_Findings.csv`](submission/12_simulated_data_profiling/D12_Data_Quality_Findings.csv) · [`D12_Missing_Data_Gap_Register.csv`](submission/12_simulated_data_profiling/D12_Missing_Data_Gap_Register.csv) · [`D12_Source_Integrity_Manifest.txt`](submission/12_simulated_data_profiling/D12_Source_Integrity_Manifest.txt) |
| D13 | Data Quality Audit Report & Registers | [`submission/13_data_quality_audit/D13_Data_Quality_Audit_Report.md`](submission/13_data_quality_audit/D13_Data_Quality_Audit_Report.md) · [`D13_Data_Quality_Findings_Register.csv`](submission/13_data_quality_audit/D13_Data_Quality_Findings_Register.csv) · [`D13_Data_Quality_Rule_Placement_Matrix.csv`](submission/13_data_quality_audit/D13_Data_Quality_Rule_Placement_Matrix.csv) · [`D13_Messy_Data_Reconciliation_Matrix.csv`](submission/13_data_quality_audit/D13_Messy_Data_Reconciliation_Matrix.csv) · [`D13_Source_Integrity_Manifest.txt`](submission/13_data_quality_audit/D13_Source_Integrity_Manifest.txt) |
| D14 | Dashboard Blueprint Specification & Wireframes | [`submission/14_dashboard_blueprint/D14_Dashboard_Blueprint_Specification.md`](submission/14_dashboard_blueprint/D14_Dashboard_Blueprint_Specification.md) · [`D14_Dashboard_Inventory_and_Widget_Matrix.csv`](submission/14_dashboard_blueprint/D14_Dashboard_Inventory_and_Widget_Matrix.csv) · [`D14_Source_Integrity_Manifest.txt`](submission/14_dashboard_blueprint/D14_Source_Integrity_Manifest.txt) |
| D15 | Developer Analytics Handoff (+ SP1 Critical Payloads) | [`D15_Developer_Analytics_Handoff.md`](submission/15_developer_handoff/D15_Developer_Analytics_Handoff.md) · [`sp1_critical_event_payloads.md`](submission/15_developer_handoff/sp1_critical_event_payloads.md) · [`D15_Source_Integrity_Manifest.txt`](submission/15_developer_handoff/D15_Source_Integrity_Manifest.txt) |
| D16 | Data Pipeline Proposal (+ SQ1 Component Register & Architecture) | [`D16_Data_Pipeline_Proposal.md`](submission/16_data_pipeline_proposal/D16_Data_Pipeline_Proposal.md) · [`sq1_pipeline_component_register.csv`](submission/16_data_pipeline_proposal/sq1_pipeline_component_register.csv) · [`d16_pipeline_architecture.png`](submission/16_data_pipeline_proposal/d16_pipeline_architecture.png) · [`d16_pipeline_architecture.mmd`](submission/16_data_pipeline_proposal/d16_pipeline_architecture.mmd) · [`D16_Source_Integrity_Manifest.txt`](submission/16_data_pipeline_proposal/D16_Source_Integrity_Manifest.txt) |
| D17 | Privacy & Governance Proposal (`SR1` Access Matrix integrated in §5; `SS1` Change Log template) | [`D17_Privacy_Governance_Proposal.md`](submission/17_privacy_governance/D17_Privacy_Governance_Proposal.md) · [`ss1_metric_event_change_log.csv`](submission/17_privacy_governance/ss1_metric_event_change_log.csv) |
| D18 | Analytics Readiness Assessment (+ ST1 Evidence-Based Scorecard) | [`D18_Analytics_Readiness_Assessment.md`](submission/18_analytics_readiness/D18_Analytics_Readiness_Assessment.md) · [`st1_evidence_based_scorecard.csv`](submission/18_analytics_readiness/st1_evidence_based_scorecard.csv) · [`D18_Source_Integrity_Manifest.txt`](submission/18_analytics_readiness/D18_Source_Integrity_Manifest.txt) |
| D19 | Assumption & Verification Register (59 preserved records) | [`D19_Assumption_and_Verification_Register.csv`](submission/19_assumption_register/D19_Assumption_and_Verification_Register.csv) · [`D19_Assumption_Verification_Summary.md`](submission/19_assumption_register/D19_Assumption_Verification_Summary.md) · [`D19_Source_Integrity_Manifest.txt`](submission/19_assumption_register/D19_Source_Integrity_Manifest.txt) |
| D20 | Implementation Backlog (+ SU1 Backlog Dependencies) | [`D20_Implementation_Backlog.md`](submission/20_implementation_backlog/D20_Implementation_Backlog.md) · [`D20_Prioritized_Backlog.csv`](submission/20_implementation_backlog/D20_Prioritized_Backlog.csv) · [`D20_Source_Integrity_Manifest.txt`](submission/20_implementation_backlog/D20_Source_Integrity_Manifest.txt) |
| D21 | Final Consolidated Report (comprehensive synthesis) | [`D21_Final_Consolidated_Report.md`](submission/21_final_report/D21_Final_Consolidated_Report.md) · [`D21_Final_Consolidated_Report.pdf`](submission/21_final_report/D21_Final_Consolidated_Report.pdf) · [`D21_Source_Integrity_Manifest.txt`](submission/21_final_report/D21_Source_Integrity_Manifest.txt) |

Supporting project documents:

- Review-day submission summary: [`docs/review_day_submission_summary.md`](docs/review_day_submission_summary.md)
- Stage-1 scaffolding plan: [`docs/plans/2026-11-10-stage-1-scaffolding-plan.md`](docs/plans/2026-11-10-stage-1-scaffolding-plan.md)
- Source HTTP verification evidence: [`outputs/evidence/source_http_verification_2026-11-10.md`](outputs/evidence/source_http_verification_2026-11-10.md) and [`.csv`](outputs/evidence/source_http_verification_2026-11-11.csv)

## 5. Pending verification & implementation boundary

All `D01`–`D21` deliverables are completed as an **analytics and data-management blueprint**, while **production implementation and company-side verification remain pending**:

- **Design vs. Production Readiness (`D18`):** Design/Specification Readiness is **4.31 / 5.0**, whereas Production Implementation Readiness is **0.44 / 5.0**. Production deployment, company approval, and live telemetry validation are **not** claimed.
- **Unresolved Assumptions (`D19`):** `59` consolidated assumptions and open questions (`ASM-001`–`008`, `OQ-*`, `D15-OQ-1`–`3`, `D17-OQ-1`–`3`, etc.) remain `To Be Verified` or `Blocked`.
- **Implementation Backlog (`D20`):** `20` dependency-ordered backlog items (`BL-001`–`BL-020` across `Phase 0`–`Phase 4`) define the transition path from immediate prerequisites (`ASM-008` stack audit, schema freeze, Product rule confirmation) to staging QA and production rollout.

## 6. Repository structure

```
├── submission/          # the 21 required deliverables + supporting artifacts (D01–D21 folders)
├── docs/                # requirements & deliverable register, plans, review summary, index.html
├── registers/           # source, assumption & progress control registers
├── outputs/evidence/    # HTTP verification evidence for public sources
├── data/interim/        # evidence artifacts (index.js snapshot); backups are local-only
├── src/ · notebooks/    # reserved for future analysis code (not yet created)
├── tests/               # QA validation scripts
└── source datasets/     # ⛔ PRIVATE — gitignored, never published
```

## 7. Control documents

- Requirements & deliverable register: [`docs/requirements_and_deliverable_register.md`](docs/requirements_and_deliverable_register.md)
- Source & verification register: [`registers/source_and_verification_register.csv`](registers/source_and_verification_register.csv)
- Assumption & verification register: [`registers/assumption_and_verification_register.csv`](registers/assumption_and_verification_register.csv)
- Progress tracker: [`registers/progress_tracker.csv`](registers/progress_tracker.csv)

## 8. Evidence labels & data integrity

Every analytical statement in the deliverables uses one of these labels:

| Label | Meaning |
|---|---|
| **Verified** | Supported by an identified official public source (proves the product *describes* it, not that it is live for all users/regions) |
| **Supplied data** | Observed only in the simulated assignment workbooks — never actual VELOOP users or performance |
| **Proposed** | A design in a specification; not confirmed to exist in VELOOP today |
| **To Be Verified** | Open question requiring Product / Payments / Engineering confirmation |
| **Assumption** | Recorded in the Assumption & Verification Register (ASM-xxx) |
| **Illustrative** | Marketing/demo content included only to demonstrate format; excluded from analysis |

Integrity rules enforced across the project: simulated results are never presented as actual VELOOP
statistics; proposed events/fields are never described as existing; no currency conversion, target,
forecast, or success-rate is invented; open questions (OQ-1…OQ-10 in D06, OQ-E1…OQ-E6 in D05) are
tracked with owners until resolved.

## 9. Data privacy & handling

- The original internship datasets (`source datasets/*.xlsx`) are **private** and excluded from Git
  via `.gitignore`; they exist only in the local workspace and are never uploaded.
- Pre-correction snapshots under `data/interim/backups/` are local-only and likewise excluded.
- No credentials, tokens, or personal user data are stored in this repository.
- Published analysis uses only aggregated summaries of the simulated workbooks, always labelled as
  simulated.

## 10. Quality assurance & validation

Run from the repository root:

```powershell
# Markdown link validation (all relative links/anchors in D05/SE1/SE2/D06/SF1)
python tests/check_links.py

# Full D05/D06 QA suite (deliverable structure, KPI attributes, lifecycle tables)
powershell -NoProfile -ExecutionPolicy Bypass -File tests/verify_d05_d06.ps1
```

Latest verified results are recorded in this repository's QA history. **Known manual-review item:**
logical legality of SF1 lifecycle transitions at runtime (e.g. blocking illegal transitions such as
`withdrawal_rejected → withdrawal_completed`) cannot be validated from Markdown and is deferred to
Stage-3 engineering review.

## 11. Limitations & assumptions

- Public policy text may be stale or change without notice; thresholds and methods are cited as
  "documented current model values" only (ASM-002, ASM-007).
- Payout-method information is contradictory across public sources; the dimension is frozen
  **To Be Verified** until Product confirms (ASM-003 / GAP-009).
- No internal engineering documentation is available; every proposed event/field/state is labelled
  as such (ASM-008).
- The simulated workbooks include one anomalous `xp_balance` value (`-0.1`), logged for D13 rather
  than silently corrected.
- Deliverable dates and approval states reflect the progress tracker; completed deliverables (D02–D14) record verified completion and approval dates.

## 12. Navigation for reviewers

Reviewers can follow this chronological, dependency-driven reading sequence across all completed deliverables (`D01`–`D21`):

1. **Executive Overview:** Start with the standalone [D01 Executive Summary (MD)](submission/01_executive_summary/D01_Executive_Summary.md) / [PDF](submission/01_executive_summary/D01_Executive_Summary.pdf) or the comprehensive [D21 Final Consolidated Report (MD)](submission/21_final_report/D21_Final_Consolidated_Report.md) / [PDF](submission/21_final_report/D21_Final_Consolidated_Report.pdf).
2. **Context & Scaffolding:** Review the [review-day summary](docs/review_day_submission_summary.md) and [requirements register](docs/requirements_and_deliverable_register.md) for project scope and control baselines.
3. **Product Baseline & Gaps:** Read [D02 Product Data Audit](submission/02_product_data_audit/product_data_audit.md) → [D03 Data Coverage Matrix](submission/03_data_coverage_matrix/data_coverage_matrix.csv) (with [analytics_gaps.csv](submission/03_data_coverage_matrix/analytics_gaps.csv)) for mapped features and 12 prioritized analytics gaps.
4. **Core Analytics Specifications (Work Packages B–E):**
   - User Analytics: [D04 Specification](submission/04_user_analytics_specification/user_analytics_specification.md.txt) (identity requirements & B1–B2 specifications).
   - Earning & Rewards: [D05 Specification](submission/05_earning_reward_analytics/earning_reward_analytics_specification.md) with [SE1 Failure Classification](submission/05_earning_reward_analytics/se1_failed_activity_classification.md) and [SE2 Reward Events](submission/05_earning_reward_analytics/se2_reward_event_requirements.md).
   - Wallet & Withdrawals: [D06 Specification](submission/06_wallet_withdrawal_analytics/wallet_withdrawal_analytics_specification.md) with [SF1 Withdrawal Lifecycle](submission/06_wallet_withdrawal_analytics/sf1_withdrawal_lifecycle.md).
   - Referrals & Engagement: [D07 Specification](submission/07_referral_engagement_analytics/referral_engagement_analytics_specification.md) with [SG1 Referral Lifecycle](submission/07_referral_engagement_analytics/sg1_referral_lifecycle.md).
5. **Data Infrastructure & Data Models (Work Packages F–H):**
   - Event Tracking: [D08 Event Tracking Plan](submission/08_event_tracking_plan/event_tracking_plan.xlsx) (44 events) with [SH1 Event Naming Standard](submission/08_event_tracking_plan/sh1_event_naming_standard.md).
   - Data Dictionary: [D09 Data Dictionary](submission/09_data_dictionary/data_dictionary.xlsx) (166 field definitions across 13 entities).
   - Logical Data Model: [D10 Logical Data Model](submission/10_logical_data_model/logical_data_model.md) with [Full ER Diagram](submission/10_logical_data_model/er_diagram.png) and [Financial Sub-model](submission/10_logical_data_model/er_diagram_transactions.png).
6. **KPI Framework, Profiling & Visualization (`D11`–`D14`):**
   - KPI Catalogue: [D11 KPI Catalogue](submission/11_kpi_catalogue/D11_KPI_Catalogue_v1.0_APPROVED.xlsx) (30 reproducible metrics).
   - Simulated Data Profiling: [D12 Master Profiling Report](submission/12_simulated_data_profiling/D12_Simulated_Data_Profiling_Report.md), [Cross-Dataset Analysis](submission/12_simulated_data_profiling/D12_Cross_Dataset_Profiling.md), and [Dataset Profile Summary](submission/12_simulated_data_profiling/D12_Dataset_Profile_Summary.csv) (`103,651` behavioral rows, `SIMULATED DATA - SYNTHETIC`).
   - Data Quality Audit: [D13 Data Quality Audit Report](submission/13_data_quality_audit/D13_Data_Quality_Audit_Report.md), [Findings Register](submission/13_data_quality_audit/D13_Data_Quality_Findings_Register.csv), and [Normalized Rule Placement Matrix](submission/13_data_quality_audit/D13_Data_Quality_Rule_Placement_Matrix.csv).
   - Dashboard Blueprint: [D14 Master Specification & Technical Wireframes](submission/14_dashboard_blueprint/D14_Dashboard_Blueprint_Specification.md) (`SO1`–`SO7`) and [D14 Widget Matrix](submission/14_dashboard_blueprint/D14_Dashboard_Inventory_and_Widget_Matrix.csv) (`80` widgets).
7. **Engineering Handoff, Pipeline, Governance & Closeout (`D15`–`D20`):**
   - Developer Handoff: [D15 Developer Analytics Handoff](submission/15_developer_handoff/D15_Developer_Analytics_Handoff.md) and [SP1 Critical Payloads](submission/15_developer_handoff/sp1_critical_event_payloads.md).
   - Data Pipeline Proposal: [D16 Data Pipeline Proposal](submission/16_data_pipeline_proposal/D16_Data_Pipeline_Proposal.md), [SQ1 Register](submission/16_data_pipeline_proposal/sq1_pipeline_component_register.csv), and [Architecture Diagram](submission/16_data_pipeline_proposal/d16_pipeline_architecture.png).
   - Privacy & Governance: [D17 Privacy & Governance Proposal](submission/17_privacy_governance/D17_Privacy_Governance_Proposal.md).
   - Readiness, Assumptions & Backlog: [D18 Readiness Assessment](submission/18_analytics_readiness/D18_Analytics_Readiness_Assessment.md) ([ST1 Scorecard](submission/18_analytics_readiness/st1_evidence_based_scorecard.csv)), [D19 Assumption Register](submission/19_assumption_register/D19_Assumption_and_Verification_Register.csv), and [D20 Implementation Backlog](submission/20_implementation_backlog/D20_Implementation_Backlog.md) ([CSV](submission/20_implementation_backlog/D20_Prioritized_Backlog.csv)).
8. **Governance & Audit Trail:** Check live delivery status and independent audit sign-offs in [progress_tracker.csv](registers/progress_tracker.csv) and [requirements_and_deliverable_register.md](docs/requirements_and_deliverable_register.md).
