# Deliverable 17 (D17) — Privacy & Governance Proposal

## 1. Document Control, Purpose & Governance Principles

### 1.1 Document Control

| Field | Value |
|---|---|
| **Deliverable ID** | D17 (Deliverable 17) |
| **Deliverable Title** | Privacy & Governance Proposal |
| **Supporting Artifact** | `SR1` — Access Matrix (integrated in `§5` below); `SS1` — Metric/Event Change Log ([`ss1_metric_event_change_log.csv`](ss1_metric_event_change_log.csv), referenced in `§12`) |
| **Scheduled Window** | Day 24 (`registers/progress_tracker.csv`) |
| **Date** | 2026-12-05 |
| **Deliverable Status** | **Complete** (Audited; all proposed governance controls remain `Proposed` / `To Be Verified` and `ASM-008` applies) |
| **Primary Dependencies** | `D09` (Data Dictionary Sensitivity), `D13` (`RUL-002`, `RUL-017`), `D14` (`§19` RBAC & PII Masking), `D15` + `SP1` (Payload PII Rules), `D16` (Data Pipeline Proposal) |

### 1.2 Purpose
Deliverable 17 (`D17`) establishes a practical, least-privilege **Privacy & Governance Proposal (`Proposed`)** for the VELOOP Rewards analytics ecosystem. It defines how data is classified, who can access each pipeline layer (`D16`) and dashboard (`D14` `SO1`–`SO7`), how personal and sensitive fields (`D09`) are minimized or masked, how **Intern** analytical access is safely constrained, and how access requests, retention, and privacy incidents are governed.

> **Epistemic & Compliance Boundary (`ASM-008`):** No internal VELOOP security policy, legal/regulatory compliance attestation (e.g., DPDP Act, GDPR, PCI-DSS, SOC 2), identity provider, or production access list was available during this project (`ASM-004`, `ASM-008`). Consequently, **this document does NOT claim that any VELOOP security policy or compliance certification currently exists**. All controls, retention periods, and workflows below are **`Proposed`** and **`To Be Verified`** by VELOOP Security, Legal, and Engineering.

---

## 2. Core Governance Principles & `RUL-017` Mandate

### 2.1 Synthetic Data Classification & Governance Mandate (`[D13 Traceability: §2.1]` — `RUL-017`)
- **Mandatory Synthetic Tagging (`RUL-017`):** Every analytical model, report, wireframe, or sandbox dataset derived from the supplied assignment workbooks (`VELOOP_Simulated_User_Behavior_1000.xlsx` with `103,651` profiled records across 9 sheets; `VELoop_Rewards_Data_01.xlsx` with `Users_1000_Clean` and `Users_Messy_Audit`) must carry the explicit classification tag **`SIMULATED DATA - SYNTHETIC`**.
- **Prohibition:** Simulated baseline data must never be mixed into production analytical marts or represented as actual VELOOP user counts, earnings, withdrawals, revenue, or retention metrics (`D13 §8`, `D14 §3`).

### 2.2 Foundational Privacy & Access Principles (`Proposed`)
1. **Least Privilege:** Every role receives the minimum data scope and layer access required for its job function (`D14 §19.1`).
2. **Data Minimization (Register Constraint 6):** Do not collect, emit, or replicate unnecessary personal data in analytical event payloads (`D15 §6.4`, `SE1 §5`).
3. **Operational vs. Analytical Separation (`D16`):** Analytics roles and BI dashboards (`SO1`–`SO7`) are strictly **read-only / review-only**—they never hold write access to operational databases, financial ledgers, withdrawal adjudication, or fraud-blocking services.
4. **Zero Secrets in Telemetry:** Passwords, auth tokens, API keys, and raw payment credentials must never enter event streams, DLQ archives, or `error_details` logs.

---

## 3. Data Classification Framework (`Proposed`)

### 3.1 Four-Tier Classification Model
Extending `D09`'s three-tier sensitivity proposal (`Public`: `1` field; `Internal`: `158` fields; `Restricted`: `7` fields) into a four-tier enterprise governance model (`Proposed` — no official VELOOP classification scheme is published per `D09` Read Me):

| Tier | Definition (`Proposed`) | VELOOP Examples | Handling & Access Rule (`Proposed`) |
|---|---|---|---|
| **Public** | Information explicitly published on official public VELOOP pages (`SRC-001`–`SRC-010`). | Public feature names, published Help Center FAQs (excluding unverified `ASM-004` items), documented `10 INR` minimum (`ASM-007`). | Unrestricted read; no PII or internal metrics. |
| **Internal** | Operational/analytical schemas, aggregated KPIs, and non-PII surrogate keys (`D09 Internal`). | `user_id` (canonical surrogate), `session_id`, `task_id`, `task_status`, aggregated `D11` KPIs, `D14` dashboard trends. | Authenticated internal roles only per RBAC (`§5`). |
| **Confidential** | Financial ledger totals, partner commercial/mediation rates, withdrawal queue volumes, fraud rules, and DLQ diagnostic metadata. | `wallet_ledger` balances, `provider_id` payout/chargeback rates (`KPI-E06`), `withdrawal_rejected` reasons, DLQ payloads. | Restricted to authorized Engineering, Finance/Ops, and scoped Data Analysts; **blocked from Content & Intern** (`D14 §19.1`). |
| **Restricted** | Personal data, consent flags, and payment/contact identifiers (`D09 Restricted` + `D14 §19.2`). | `email`, `full_name`, `age`, `gender`, `city`, `consent_status`, `marketing_opt_in`, phone numbers, raw UPI/bank account IDs, auth secrets. | Excluded from analytical events (`D15`); masked/aggregated in Silver/Gold (`§6`); **zero raw access for Intern & Content**. |

### 3.2 Registration Profile Completeness & PII Boundary (`[D13 Traceability: §3.2]` — `RUL-002`)
- Per `D13` `RUL-002`, `acquisition_source`, `primary_device`, and `city` are required at registration completion (`'Unknown'` fallback at Gateway).
- **Governance Rule (`D09` + `RUL-002`):** Because `city` is classified **`Restricted`** in `D09`, operational profile collection must be governed by consent (`consent_status`), while downstream analytical marts (`D14` `SO2`) should aggregate `city` to **region/state** or coarse geo-buckets (`D09` Read Me) rather than exposing fine-grained user location alongside behavioral telemetry.

---

## 4. Sensitive Information Prohibited from Unnecessary Exposure

The following data categories **must never** be emitted into `D08`/`SP1` analytical event streams, stored in `Raw/Bronze` analytics logs, written to `error_details` (`SE1 §5`), or exposed in BI dashboards:
1. **Authentication & Security Secrets:** Passwords, password hashes, OTP codes, session cookies, JWT/OAuth bearer tokens, and encryption keys.
2. **API & Partner Credentials:** Third-party ad/offerwall webhook signing secrets, SDK API keys, and database connection strings.
3. **Raw Payment & Banking Credentials:** Full bank account numbers, full UPI VPAs (`user***@okaxis` masking required in `SO6` per `D14 §19.2`), card/wallet tokens, and KYC document scans.
4. **Raw Direct Identifiers in Event Payloads:** `email`, `full_name`, and raw phone numbers (`D04 §2.5` Rule 7, `D15 §6.4`).

---

## 5. Role-Based Access Control (RBAC) Matrix (`SR1` — `Proposed`)

Aligned with `D14 §19.1` (4-tier BI RBAC) and `D16 §10` (Operational vs. Analytics Ownership):

| Role | Operational DBs (`SQ1-01`) | Raw / Bronze & DLQ (`SQ1-08/10`) | Staging / Silver (`SQ1-13`) | Curated / Gold (`SQ1-15`) | BI Dashboards (`SO1`–`SO7`) | `Restricted` PII Access |
|---|---|---|---|---|---|---|
| **Engineering** | Read/Write *(service-scoped, authorized only)* | Read/Write *(schema/DLQ triage & `OP_REPLAY`)* | Read *(debugging only)* | Read *(monitoring)* | `SO1`–`SO7` *(non-PII telemetry)* | Break-glass / masked by default (`To Be Verified`) |
| **Data Analyst** | **None** *(no prod DB write)* | Read *(anonymized/masked; no secrets)* | Read/Write *(ETL/DQ models)* | Read/Write *(KPI marts)* | `SO1`–`SO7` *(masked PII)* | **Masked / Aggregated only** (`§7`) |
| **Product / Operations** | **None** *(uses authorized Ops UI for `SF1`/`SG1`, not BI)* | **None** | **None** | Read *(approved marts)* | `SO1`–`SO4`, `SO7` (Product/Growth Ops); `SO1`, `SO5`, `SO6` (Finance); `SO6`–`SO7` (Support/Ops) per `D14 §19.1` | Masked (`******4821`, `user***@okaxis`) |
| **Content Team** | **None** | **None** | **None** | Read *(non-financial engagement only)* | `SO3` (Engagement) & `SO1` summary *(optional)* | **None** (Zero PII & zero financial/ledger data) |
| **Intern** | **None** | **None** *(no prod Raw/DLQ)* | **None** *(prod Silver)* | Read *(sanitized/aggregated Gold or synthetic only)* | **Sanitized / Synthetic** (`SIMULATED DATA - SYNTHETIC`) | **None** (Zero raw PII, zero secrets, zero prod user IDs) |

---

## 6. Approved / Sanitized Analytical Data Access for the Intern (`Proposed`)

1. **Primary Workspace Scope:** The Intern works exclusively on **`SIMULATED DATA - SYNTHETIC`** baselines (`VELOOP_Simulated_User_Behavior_1000.xlsx`, `VELoop_Rewards_Data_01.xlsx`) and **`Proposed` architectural/schema specifications** (`D02`–`D16`).
2. **If Future Production Analytical Access Is Granted (`To Be Verified`):**
   - **Prohibited:** Zero access to `Operational DBs`, `Raw/Bronze` unmasked payloads, `DLQ` error logs, `Restricted` PII (`email`, `full_name`, phone, UPI/bank IDs), or `Confidential` financial/partner rate tables.
   - **Permitted (`Sanitized`):** Pre-aggregated `Curated/Gold` summary views (e.g., daily task completion counts, anonymized cohort retention percentages) or pseudonymized/salted-hash sandbox extracts with `k`-anonymity/minimum-cell thresholds (`To Be Verified`).

---

## 7. PII Minimization, Masking & Aggregation Recommendations (`Proposed`)

| Field / Attribute | `D09` Sensitivity | `Proposed` Minimization / Masking / Aggregation Rule | Source Reference |
|---|---|---|---|
| `email`, `full_name` | `Restricted` | Exclude from all `D08`/`SP1` event payloads; never expose in BI or Silver analytical views. | `D09`; `D15 §6.4` |
| `age` | `Restricted` | Bucket into **age brackets** (e.g., `18–24`, `25–34`, `35–44`, `45+`) in Staging/Silver (`D09` Read Me); drop exact DOB/age from Gold. | `D09` Read Me |
| `city` | `Restricted` | Aggregate to **region/state** in `SO2` User Analytics (`D09` Read Me); avoid combining exact city with granular timestamps. | `D09` Read Me; `D13 RUL-002` |
| `gender`, `consent_status`, `marketing_opt_in` | `Restricted` | Retain `consent_status` for compliance filtering; aggregate `gender` only at cohort level with minimum group-size suppression (`To Be Verified`). | `D09` |
| Phone Number (`Users_1000_Clean`) | `Restricted` | Mask to **last 4 digits only** (`******4821`) whenever displayed in operational/support views (`D14 §19.2`). | `D14 §19.2` |
| Banking / UPI IDs (`SO6`) | `Restricted` / `Confidential` | Mask (`user***@okaxis` or `A/C ******3819`) in `SO6` Withdrawals; full IDs visible only in authorized Finance/Payout service (`D14 §19.2`). | `D14 §19.2` |

---

## 8. Dashboard & Analytical-Layer Access Controls (`D14 §19` & `D16`)

1. **Layer-Level Isolation (`D16`):**
   - **Raw/Bronze & DLQ:** Restricted to Platform Engineering and authorized Data Engineers for schema triage and `Analytics-Only Replay` (`SQ1-12`).
   - **Staging/Silver:** Restricted to Data/Analytics Engineering (`SQ1-13`, `SQ1-14`) for `D10` modeling and `D13` tests.
   - **Curated/Gold & BI (`SO1`–`SO7`):** Governed by `D14 §19.1` 4-tier RBAC:
     - *Tier 1 (Executive):* Read-only `SO1`–`SO7` summaries.
     - *Tier 2 (Product & Growth Ops):* `SO1`–`SO4`, `SO7`; restricted from unmasked payout details on `SO6`.
     - *Tier 3 (Finance & Compliance):* `SO1`, `SO5`, `SO6` (audit access to ledger/payout logs).
     - *Tier 4 (Support & Adjudication):* Operational queue visibility on `SO6` and `SO7`; restricted from macro financial liability totals.
2. **No BI Adjudication (`D16 §10`):** Dashboards (`SO6`, `SO7`) are **read-only monitoring surfaces** and never execute withdrawal approvals/rejections or referral fraud blocks.

---

## 9. Ownership & Responsibilities (`Proposed`)

| Role / Team | Governance & Privacy Responsibilities (`Proposed`) |
|---|---|
| **Engineering (Platform / Backend)** | Enforce secret scrubbing (`SE1 §5`), operational DB access controls, service-to-service auth, PII exclusion at SDK/Gateway, and authorized `OP_REPLAY`. |
| **Data / Analytics Engineering** | Enforce Raw/Bronze immutability, Silver masking/aggregation (`age` brackets, `region`), Gold RBAC views, `RUL-017` tagging, and PII lint checks. |
| **Product / Operations / Finance** | Approve business access requests, own `SS1` Metric/Event Change Log approvals, and resolve `D09` classification & `ASM-*` / `OQ-*` governance questions. |
| **Content Team** | Consume only non-PII, non-financial engagement insights (`SO3`); never access user-level or financial records. |
| **Intern** | Adhere strictly to `SIMULATED DATA - SYNTHETIC` boundaries, never attempt to access production PII/secrets, and document all assumptions (`ASM-*`). |

---

## 10. Access Request, Approval, Review & Revocation Process (`Proposed` / `To Be Verified`)

1. **Request:** User/manager submits a documented access request specifying role, target layer/dashboard (`SO1`–`SO7`), business justification, and duration (time-bound for Intern/contractors).
2. **Approval:** Requires dual sign-off from the **Data Owner** (Product/Finance for `Confidential`/`Restricted`) and **Engineering/Security Lead** (`To Be Verified`).
3. **Periodic Access Review:** Quarterly review of all `Confidential`/`Restricted` and `Tier 1–4` BI permissions (`Proposed` cadence — `To Be Verified`).
4. **Revocation:** Immediate revocation upon role change, internship/contract end, or security incident (`Proposed` — exact SLA `To Be Verified`).

---

## 11. Data Retention & Secure Disposal Recommendations (`Proposed` / `To Be Verified`)

> **Policy Gap Notice:** VELOOP has not published internal data retention or legal disposal schedules (`ASM-008`). All retention windows below are **`Proposed` / `To Be Verified`** placeholders—no statutory compliance claim is made.

| Data Layer / Asset | `Proposed` Retention Principle | Secure Disposal / Purge Action (`To Be Verified`) |
|---|---|---|
| **Raw / Bronze Event Logs** | Retain for auditability & `Analytics-Only Replay` (window `To Be Verified`). | Automated lifecycle purge or cryptographic erasure upon expiry; scrub `Restricted` fields if policy mandates. |
| **Dead-Letter Queue (DLQ)** | Short/medium triage window (`To Be Verified`)—only long enough for schema fix & replay. | Purge after verified replay or triage closure; never leave unmonitored PII in DLQ. |
| **Idempotency / Dedup Caches** | `RUL-004`: `24h` telemetry dedup; `SE2 §5.1` illustrative `7 days` (final TTL `To Be Verified`). | Automatic TTL expiration. |
| **Financial Ledger (`wallet_ledger`)** | Long-term financial/audit retention per statutory accounting rules (`To Be Verified`). | Append-only (`D06 §4.4`); anonymize/unlink user PII upon account deletion if legally required (`To Be Verified`). |
| **Application & Error Logs** | Short operational window (`To Be Verified`); zero PII/secrets (`SE1 §5`). | Automated log rotation & deletion. |

---

## 12. Incident Reporting & Governance Monitoring (`Proposed`)

1. **PII / Secret Leak Detection:** Automated staging schema/regex checks (`D15 §15` `QA-10`) scan event payloads, `error_details`, and DLQ records for accidental emails, phone numbers, or auth tokens. Any leak triggers an immediate **P0/P1** Engineering alert and pipeline quarantine (`To Be Verified`).
2. **Unauthorized Access / Policy Breach:** Suspected unauthorized access to `Confidential`/`Restricted` data or `SIMULATED DATA` misrepresentation must be escalated immediately to Engineering, Security, and Product Leads (`To Be Verified`).
3. **Schema & Metric Change Governance (`SS1`):** Any new `Restricted` field, enum change, or KPI modification must be logged in the `SS1` Metric/Event Change Log ([`ss1_metric_event_change_log.csv`](ss1_metric_event_change_log.csv), `docs/requirements_and_deliverable_register.md`) before production rollout.

---

## 13. Open Questions & Verification Requirements (`To Be Verified`)

| ID | Governance / Privacy Open Question | Owner |
|---|---|---|
| `ASM-008` | What IAM, secret management, encryption-at-rest/in-transit, and logging tools exist in VELOOP production? | Engineering / Security |
| `ASM-004` | Are the Help Center FAQ claims (PCI-DSS Level 1, SOC 2) genuine VELOOP certifications or template boilerplate? | Product / Security / Legal |
| `D09` Caveat | Does VELOOP have an official corporate data-classification policy replacing `D09`'s `Proposed` sensitivity labels? | Security / Legal |
| `D17-OQ-1` | What exact legal/regulatory frameworks (e.g., DPDP Act, GDPR) and retention periods govern VELOOP user and financial data? | Legal / Compliance |
| `D17-OQ-2` | What is the exact minimum group-size (`k`-anonymity) threshold for demographic cohort reporting (`age` brackets, `gender`, `region`)? | Data / Privacy |
| `D17-OQ-3` | How should user account-deletion requests reconcile with the append-only `wallet_ledger` (`D06 §4.4`)? | Legal / Engineering |
