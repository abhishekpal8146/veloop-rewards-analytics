# D07 — Referral & Engagement Analytics Specification

**Document ID:** D07
**Deliverable:** 07 — Referral & Engagement Analytics (Work Package E)
**Version / Status:** 1.0 — **Complete** *(historical authoring version: 0.3 Draft — awaiting review; OQ-R1–R5 remain `To Be Verified`)*
**Date:** 2026-11-23
**Analyst:** Abhishek Pal
**Requirement source:** Assignment brief §11 (Work Package E — Referral & Engagement Analytics), §28 (Simulated Data Working Pack), §30/§34 (integrity rules)
**Supporting artifact:** SG1 — Referral Lifecycle (`sg1_referral_lifecycle.md`, same folder — content specified in Section 8 of this document)
**Related deliverables:** D02 (GAP-006, DCM-024), D04 (identity/field requirements), D05 (task analytics), D06/SE2 (reward events, ledger), D08 (event tracking plan — downstream consumer), D12/D13 (simulated-data profiling — downstream)

---

## 1. Purpose and Scope

### 1.1 Purpose
This specification designs a complete referral measurement structure for VELOOP as required
by Work Package E. It defines:

1. a four-stage referral lifecycle with explicit non-conversion guards (Section 3);
2. the E1 referral data fields required to operate that lifecycle (Section 4);
3. the E2 engagement measurement definitions (Section 5).

### 1.2 Scope boundary
- This document is an **instrumentation specification**, not a performance report.
  **Production referral evidence was not supplied or verified for this assignment**
  (public documentation and supplied workbooks only); no production referral statistics
  exist in the evidence base and none are claimed here (brief §30: no fabricated
  company statistics).
- All workbook observations cited in Section 6 derive exclusively from the **simulated**
  workbooks supplied on 2026-11-13 and are labelled **SIMULATED**. Per the workbooks'
  own README sheets, findings must be phrased as "In the simulated dataset …" and must
  never be presented as actual VELOOP metrics (brief §34, rule 2).
- No referrer→referee mappings, per-referral identifiers, activation events, or
  conversion definitions exist in the supplied data. None are invented; every value
  that is unknowable from the supplied evidence is marked To Be Verified (Section 9).

### 1.3 Inputs
| Input | Reference | Status |
|---|---|---|
| Public VELOOP website evidence (referral FAQ wording, invite-history route) | SRC-007 (Help Center FAQ), SRC-002 (app bundle incl. `/Referral` and `/invite-history` routes); coverage-matrix row DCM-024 | Verified (Public Documentation) |
| Simulated workbook `VELOOP_Simulated_User_Behavior_1000.xlsx` — sheets `01_Users_1000`, `02_Sessions`, `03_Feature_Events`, `04_Daily_Activity`, `05_Task_Activity`, `06_Milestones`, `07_Feature_Usage` (+ dictionary/README sheets) | Supplied 2026-11-13; README sheet: "SIMULATED / FICTIONAL / FOR ANALYTICAL WORK ONLY"; analysis period 01 Apr 2026 – 15 Sep 2026 | Verified as supplied data — all content SIMULATED |
| Simulated workbook `VELoop_Rewards_Data_01.xlsx` — sheets `Users_1000_Clean`, `Users_Messy_Audit`, `Data_Dictionary`, `Synthetic_Summary`, `README_Data_Status` | Supplied 2026-11-13; README sheet: "SIMULATED / FICTIONAL / FOR ANALYTICAL WORK ONLY" | Verified as supplied data — all content SIMULATED |
| Brief §28 "Referrals" sheet (~900 records) | Listed in brief; **not present in either supplied workbook** (verified sheet inventory, Section 6.1 SIM-1) | To Be Verified |

---

## 2. Evidence Classification

All statements in this document use the project-wide three-tier classification
(the same legend used by D05 and D06):

| Label | Meaning | Rule of application |
|---|---|---|
| **Verified** | Observable in cited evidence (public documentation or supplied workbook) | Cited to SRC-xxx or to a named simulated sheet/column. For workbook facts the label reads "Verified (SIMULATED)": the *existence and shape* of the data is verified, while the *content* remains simulated by definition |
| **Proposed** | Analyst-designed requirement for future production implementation | Used for all E1/E2 production field definitions, events, guards, and formulas |
| **To Be Verified** | Unknown; requires product/engineering confirmation | Recorded as open questions (Section 9) and destined for the Assumption & Verification Register (D19) |

Classification of this document's building blocks (summary):

| Building block | Classification |
|---|---|
| Public FAQ referral statement ("platform-defined fixed reward logic rather than a public percentage system"; "only valid accepted referrals qualify"; self-referral prohibition) | Verified (Public Documentation — SRC-007; see also DCM-024, GAP-006) |
| Structure and contents of supplied simulated workbooks (Section 6) | Verified (SIMULATED) |
| Four-stage lifecycle model and guards G1–G4 | Proposed |
| All eight E1 production fields (Section 4) | Proposed (per-field SIMULATED proxies noted where verified proxies exist) |
| All seven E2 measure definitions (Section 5) | Proposed (formulas defined on proposed production events; SIMULATED proxies listed separately and never substituted for the measure) |
| Conversion qualification rule; activation definition; referrer→referee linkage mechanism; validity/fraud rules; reporting-period standard | To Be Verified (OQ-R1…OQ-R5) |

---

## 3. Four-Stage Referral Lifecycle

### 3.1 Stages (Work Package E requirement)

```
referral_created ──► user_registered ──► user_activated ──► referral_converted
   (S1)                  (S2)                 (S3)                 (S4)
```

| Stage | Definition (Proposed) | Triggering event (Proposed; schema in SG1) | Observable in supplied simulated data? |
|---|---|---|---|
| S1 `referral_created` | A referring user issues/shares a referral instrument (code/link) to a prospective user | `referral_created` | **Referrer-side proxy only (SIMULATED):** the event stream contains an event named `referral_created` (871 events / 514 users) plus `referral_shared` (834 / 515) and `referral_page_viewed` (816 / 490) under feature `Referral` (2,521 events total). These are *referrer activity* events carrying **no** referred-user linkage and no validated referral-instance lifecycle semantics — see §3.1.1 |
| S2 `user_registered` | The referred prospect completes account registration | `user_registered` | **No event exists.** Registration appears only as the field `registration_datetime` (SIMULATED, `01_Users_1000` / `Users_1000_Clean`). No registration event is present anywhere in `03_Feature_Events`; D04 specifies identity *requirements*, not this event. The event itself is Proposed |
| S3 `user_activated` | The referred user performs the platform-defined qualifying activation action | `user_activated` | **No** — no activation event or timestamp exists. Status flags only (Section 6.1 SIM-5/SIM-7); `onboarding_status='Completed'` is strictly a possible SIMULATED proxy (Section 6.3), never confirmed activation |
| S4 `referral_converted` | The referred user performs the platform-defined qualifying conversion action (definition To Be Verified, OQ-R1) | `referral_converted` | **No** — no conversion event or definition exists in the supplied data; the event stream contains no `*registered*`/`*activated*`/`*converted*` events (verified full event-name inventory, Section 6.1 SIM-9) |

### 3.1.1 Name collision note — `referral_created`

The event name `referral_created` appears in the simulated event stream (871 events /
514 users — SIMULATED, referrer-side feature activity). Its presence as a *name* does
**not** make the S1 lifecycle event "observed":

| Aspect | Simulated `referral_created` (observed) | Production S1 `referral_created` event (Proposed) |
|---|---|---|
| Actor | The referring user (referrer activity) | The referring user, at the moment a *specific referral instance* is created |
| Grain | Feature-usage event with no linkage fields | Referral-instance event carrying `referral_id`, `referring_user_id`, intended `referred_user_id` linkage |
| Lifecycle semantics | None — no state, no transition, no referred-side counterpart | Opens the referral instance state machine (SG1-3); guards G1–G4 apply downstream |
| Payload | `event_id`, `user_id`, `session_id`, `event_datetime`, `feature_name`, `event_status` (no referral payload) | Full E1-1…E1-8 payload (SG1-2) |

Therefore: the production lifecycle schema for `referral_created` remains **Proposed**;
the simulated events remain **Verified (SIMULATED)** referrer-side feature activity that
must not be counted as referral-funnel S1 population (§3.3 rule 5, §6.2 L-1).

### 3.2 Non-conversion guards (mandatory)

The tracker Day-11 constraint — *"Registration must not equal conversion by assumption"* —
and brief §11 ("Do not assume that registration automatically equals successful referral
conversion") are implemented as explicit guards:

| Guard | Rule (Proposed) |
|---|---|
| **G1** | `user_registered` (S2) must **never** be counted as `referral_converted` (S4). Registration only establishes the referred identity; conversion requires the separately defined qualifying action (OQ-R1). |
| **G2** | `user_registered` must **never** be counted as `user_activated` (S3). Activation requires its own qualifying action (OQ-R3). Onboarding completion is treated **only as a possible activation proxy** under the Section 6.3 proxy policy, never as confirmed activation. |
| **G3** | Each stage transition must emit its own event with its own timestamp. Stages may not be back-filled, inferred, or collapsed; a funnel stage without its event is unmeasured, not assumed. |
| **G4** | Only *valid* referrals may enter the funnel. Public documentation states referral rewards "use platform-defined fixed reward logic rather than a public percentage system" and "only valid accepted referrals qualify"; multiple accounts/self-referrals are prohibited (Verified — SRC-007; DCM-024; GAP-006). Validity mechanics (self-referral exclusion, code-sharing limits, acceptance criteria) are To Be Verified (OQ-R4) and must not be invented. |

### 3.3 Cohort-based lifecycle measurement rule (Proposed)

Stage counts must be produced with a **consistent referral cohort and observation
window**, not from same-period totals:

1. **Cohort definition.** A referral cohort is the set of referral instances
   (`referral_id`, E1-1) created within a defined intake window (e.g., calendar month
   or campaign period). The cohort intake window must be fixed before measurement and
   recorded with every published figure.
2. **Observation window.** Each cohort is observed for a fixed window from cohort
   intake (window length is an OQ-R5 decision). Stage counts for the cohort are the
   members whose S2/S3/S4 events fall within that window.
3. **Stage attribution.** A member's stage is determined by the furthest stage event
   it emitted within the observation window, subject to guards G1–G4. Members with no
   S2 event remain "created only"; they are never dropped from the denominator.
4. **Reporting form.** Funnels are reported per cohort: `created(n) → registered(n_k)
   → activated(n_a) → converted(n_c)`, each count carrying its own event-derived
   timestamp basis. A stage count may grow as later cohorts age, so cross-cohort
   comparisons must state cohort age; same-period totals across mixed cohorts must
   never be presented as a funnel.
5. **Applicability.** This rule is implementable only once production instrumentation
   (E1-1…E1-3, SG1 events) exists. **It cannot be applied to the supplied simulated
   workbooks today** (linkage and referred-side stage events are absent — Section 6.2),
   and no funnel is computed or claimed in this document.

---

## 4. E1 — Referral Data Specification

Eight fields mandated by brief §11 E1. Production definitions are **Proposed**; the
"Simulated proxy" column states what the supplied workbooks actually contain
(**SIMULATED**), which is generally *not* equivalent at event level.

| # | Field (Proposed) | Type | Meaning | Production source (Proposed) | Simulated proxy (Verified, SIMULATED) | Status |
|---|---|---|---|---|---|---|
| E1-1 | `referral_id` | String (unique key) | Identifier of one referral instrument instance (one share/invite), enabling per-referral funnels and cohort definition (Section 3.3) | Referral service, generated at S1 | **Absent.** `referral_code` exists per *user* (`01_Users_1000`, `Users_1000_Clean`). In `01_Users_1000` two codes (`VL644238`, `VL901676`) each appear for two users (4 users total); in `Users_1000_Clean` codes are unique per user. A per-user code cannot serve as a referral-instance ID in either workbook | Proposed |
| E1-2 | `referring_user_id` | String FK → `users.user_id` | The user who created/shared the referral | Referral service, set at S1 | **Absent** — no referrer→referee mapping in any sheet. Referrer-*side activity* exists (SIMULATED: `referral_created`/`referral_shared` events, `06_Milestones.first_referral_activity`), but never names a referred user | Proposed |
| E1-3 | `referred_user_id` | String FK → `users.user_id` | The user who registered via the referral | Referral service, set at S2 | **Absent** as a linkage. Closest non-equivalent proxy: `acquisition_source='Referral'` (154/1,000 users in `01_Users_1000`; 119/1,000 in `Users_1000_Clean`, consistent with that workbook's `Synthetic_Summary`) identifies *that* a user arrived via referral, not *who referred them* | Proposed |
| E1-4 | `referral_created_at` | Timestamp (UTC) | When the referral instrument was created (S1) | `referral_created` event | **Absent at referral-instance level.** Referrer-side event timestamps exist (SIMULATED: `03_Feature_Events.event_datetime` for the observed `referral_created` feature events; `06_Milestones.milestone_datetime` for `first_referral_activity`, 406 users) — these time the *referrer's* activity, not a linked referral instance (§3.1.1) | Proposed |
| E1-5 | `registration_timestamp` | Timestamp (UTC) | When the referred user completed registration (S2) | `user_registered` event | **Present as a user field (SIMULATED):** `registration_datetime` in `01_Users_1000` / `Users_1000_Clean` (Excel serial format — format observation flagged for D12/D13 profiling). It is not tied to a referral linkage | Proposed (field); Verified (SIMULATED proxy) |
| E1-6 | `activation_timestamp` | Timestamp (UTC) | When the referred user completed the qualifying activation action (S3) | `user_activated` event | **Absent.** Proxy *candidate* only: `onboarding_status='Completed'` — a status flag with no timestamp (685/1,000 in `01_Users_1000`; 722/1,000 in `Users_1000_Clean`). Activation definition unconfirmed (OQ-R3); see proxy policy §6.3 | Proposed |
| E1-7 | `referral_status` | Categorical | Referral-instance lifecycle state: `created` / `registered` / `activated` / `converted` / `invalid` / `expired` (value set Proposed) | Referral service | **Absent.** All existing flags describe *users*, not referrals: `onboarding_status` (Completed 685 / Started 162 / Not Started 153 in `01_Users_1000`; 722/146/132 in `Users_1000_Clean`), `account_status` (Active 568 / Inactive 283 / Suspended 77 / Pending Verification 72), `verification_status` (wb2) / `email_verification_status` (wb1: Verified 855 / Pending 145) | Proposed |
| E1-8 | `referral_source` | Categorical + detail | Acquisition channel of the referral (e.g., link share, code entry) and campaign detail | `referral_created` event payload | **Partial, channel-level only (SIMULATED):** `acquisition_source` (channel) and `referral_source_detail` (`Friend/Family`, non-null for exactly the Referral-sourced users: 154 in `01_Users_1000`; 119 in `Users_1000_Clean`); additionally `account_created_via` (`Web Registration` 661 / `Google Sign-In` 339, wb1 only). These attribute the *referred user's arrival channel*, not referrer-level campaign data | Proposed |

**E1 key-constraint statement (Proposed):** `referral_id` is the grain of referral
analytics; each instance links exactly one `referring_user_id` and one
`referred_user_id` (self-referral excluded per G4). None of these constraints can be
exercised against the supplied simulated data because the linkage fields are absent
(Section 6.2, L-1/L-5).

---

## 5. E2 — Engagement Measurement Definitions

Seven measures mandated by brief §11 E2. Each production definition is **Proposed**:
formulas are defined on the proposed production event model (D04 identity/field
requirements, SG1 referral events, D05 task events), with explicit numerator,
denominator, period and grain. The "SIMULATED proxy" column documents the closest
**verified (SIMULATED)** quantity in the supplied workbooks for future D12/D13
profiling — proxies are **not** the measure, must not be substituted for it, and
carry no production meaning (brief §34, rule 2).

### 5.1 Denominator standard (session-active users)

E2-1, E2-3 and E2-6 must use one consistent user denominator: **session-active users** —
distinct users with ≥1 session within the period, per the SD1 session definition
(identical to the E2-6 active-users definition). Where an event-based user count is
reported for comparison, it is reported **separately and explicitly labelled**
`event-active users` (distinct users with ≥1 event in the period) and must never be
used as the denominator of E2-1/E2-3. The final session-based vs event-based standard
is decided under OQ-R5; until then the session-based definition is the default
denominator of this document.

| # | Measure | Production formula (Proposed) | Grain | Limitations (Proposed) | SIMULATED proxy (Verified, SIMULATED) | Status |
|---|---|---|---|---|---|---|
| E2-1 | Feature adoption | adoption(F, P) = |session-active users (per §5.1) with ≥1 event for feature F within period P| ÷ |session-active users (per §5.1) within period P|; period P fixed per OQ-R5. Optional companion diagnostic, reported separately: event-adoption(F, P) over event-active users — labelled `event-active`, never a substitute | Per feature, per period | Depends on complete feature-event instrumentation (D08); the production feature/event set is To Be Verified vs engineering (ASM-008); denominator follows §5.1 | `03_Feature_Events` (35,704 rows; `feature_name`, `event_name`, `event_datetime`) enables the same computation *within the simulated fixture* (either denominator, labelled); `07_Feature_Usage` (15 features) provides pre-aggregated `unique_users`, `users_with_success_event`, `sessions_with_feature` per feature | Proposed |
| E2-2 | Repeat usage | repeat(F, P) = |users with ≥2 sessions containing feature F within P| ÷ |users with ≥1 session containing feature F within P|; sessions counted per SD1 session definition | Per user-feature, per period | Requires sessionized events; session definition owned by D04/SD1 | `02_Sessions` (7,913 rows; `session_id`, `user_id`) enables session-count grouping per user *within the simulated fixture*; per-session feature membership available via `03_Feature_Events.session_id` | Proposed |
| E2-3 | Task activity | task_activity(P) = |completed tasks within P| ÷ |distinct session-active users (per §5.1) within P| (rate), with the completed-task volume reported alongside; "completed" per D05 task-status definitions | Per user-period (rate), per period (volume) | Task taxonomy and failure classification owned by D05/SE1; completed ≠ rewarded (D05 decoupling); denominator follows §5.1 | `05_Task_Activity` (9,846 rows; `task_status`) profiled in D05; `04_Daily_Activity` carries `task_count` and `completed_task_count` per user-day | Proposed |
| E2-4 | Daily activity | DAU(d) = |distinct users with ≥1 qualifying activity on day d|; daily activity rate(d) = DAU(d) ÷ |users registered as of day d|; "qualifying activity" definition fixed once per OQ-R5 | Per day | The "active" definition (≥1 session vs ≥1 event) must be standardized (OQ-R5) before cross-period comparison | `04_Daily_Activity` (6,667 user-day rows; `activity_date`, `active_flag` Yes/No — both verified present). **Caution:** `active_flag` is a dataset-provided derived flag whose underlying rule is *not documented in the workbook* — any simulated DAU derived from it must state this dependency as To Be Verified | Proposed |
| E2-5 | Feature frequency | freq(F, P) = |feature-F events within P| ÷ |distinct users of feature F within P| (mean events per user); report distribution, not only mean, when data allows | Per feature, per period | Event-count quality depends on dedup rules (D13 controls); sequence semantics per `sequence_number` | `07_Feature_Usage`: `events_per_user`, `total_events`, `sessions_per_user` (pre-aggregated, 15 features incl. `Referral`); raw counts in `03_Feature_Events` | Proposed |
| E2-6 | Active users | active(P) = |distinct users with ≥1 session within P| (session = per SD1 definition); equivalent event-based definition only if OQ-R5 selects it | Per period | Sessions vs events distinction must not be blurred; definition must match §5.1 | `02_Sessions` (7,913 rows, `session_status` all `Completed`); wb1 `Users_1000_Clean` adds derived flags `is_active_7d` (Yes 78 / No 922) and `is_active_30d` (Yes 325 / No 675) — dataset-provided, rule undocumented (To Be Verified) | Proposed |
| E2-7 | Returning users | returning(P, W) = |users active in P and also active in at least one prior period within lookback W| ÷ |users active in P|; period length P and lookback W fixed per OQ-R5; "active" follows §5.1 | Per period (with lookback window) | Windows must be standardized (OQ-R5); cohort separation for referral cohorts requires E1 fields the simulated data lacks (L-1) | `04_Daily_Activity.activity_date` (verified) enables multi-day presence grouping *within the simulated fixture*; `Users_1000_Clean.active_days` (Integer, per-user) is a dataset-provided aggregate with undocumented rule | Proposed |

**E2 cross-cutting rule (Proposed):** every engagement metric computed on referral
cohorts must segment by referral stage population (S2/S3/S4, Section 3.3) using a
consistent cohort and observation window. Without E1-1/E1-2/E1-3 linkage fields such
segmentation is impossible — in the supplied simulated data and until production
instrumentation exists. Simulated proxy calculations may illustrate *dataset-level*
engagement profiling for D12/D13, but must be labelled "In the simulated dataset …"
and must never be presented as referral funnels.

---

## 6. Simulated-Data Observations and Limitations

**Everything in this section is SIMULATED** (supplied workbooks, 2026-11-13). These
observations describe the *test fixture* supplied for analytics development. They are
not VELOOP product facts and must never be quoted as production statistics
(brief §30/§34; the workbooks' own README sheets impose the same wording rule).

### 6.1 Verified SIMULATED facts (from read-only inspection)

| # | Observation | Location |
|---|---|---|
| SIM-1 | **No `Referrals` sheet exists in either workbook.** Brief §28 lists a Referrals sheet (~900 records). Workbook 1 contains 5 sheets (`Users_1000_Clean`, `Users_Messy_Audit`, `Data_Dictionary`, `Synthetic_Summary`, `README_Data_Status`); workbook 2 contains 10 sheets (`01_Users_1000` … `10_Event_Data_Quality_Audit`). None is named Referrals | Both workbooks |
| SIM-2 | Referral presence is limited to user-level fields (`referral_code`, `referral_source_detail`, `acquisition_source`; wb1 adds `account_created_via`) and one daily flag (`referral_activity`) | `01_Users_1000`, `Users_1000_Clean`, `04_Daily_Activity` |
| SIM-3 | Referral-sourced users: 154/1,000 in `01_Users_1000` (`acquisition_source='Referral'`; `referral_source_detail='Friend/Family'` non-null for exactly those users); 119/1,000 in `Users_1000_Clean` (consistent with its `Synthetic_Summary`) | `01_Users_1000`, `Users_1000_Clean` |
| SIM-4 | `referral_code` is a per-user string. In `01_Users_1000`, two codes (`VL644238`, `VL901676`) each appear for two users (4 users total); in `Users_1000_Clean`, codes are unique per user (0 duplicates). A per-user code cannot identify a referral *instance* in either workbook | `01_Users_1000`, `Users_1000_Clean` |
| SIM-5 | Onboarding status differs between fixtures: `01_Users_1000` Completed 685 / Started 162 / Not Started 153; `Users_1000_Clean` Completed 722 / Started 146 / Not Started 132. A **possible** activation proxy only (no timestamp; definition unconfirmed, OQ-R3) | `01_Users_1000`, `Users_1000_Clean` |
| SIM-6 | `04_Daily_Activity.referral_activity` flag: Yes 1,913 / No 4,754 (of 6,667 user-day rows) — a usage flag, not a lifecycle event | `04_Daily_Activity` |
| SIM-7 | User-state flags (`Users_1000_Clean`): `account_status` Active 568 / Inactive 283 / Suspended 77 / Pending Verification 72; `email_verification_status` Verified 855 / Pending 145; derived `is_active_7d` Yes 78, `is_active_30d` Yes 325 (rules undocumented in workbook). wb2 `01_Users_1000` carries `verification_status` (column name differs from wb1) | `Users_1000_Clean`, `01_Users_1000` |
| SIM-8 | `registration_datetime` is stored as an Excel serial number (e.g., `46220.634…`), not an ISO timestamp — a format observation for D12/D13 profiling. `last_login_datetime` (wb1) is the only login signal; there are no per-login event records (consistent with D04 §3.10) | `01_Users_1000`, `Users_1000_Clean` |
| SIM-9 | The event stream contains **no** `user_registered`, `user_activated`, or `referral_converted` events (full event-name inventory checked). An event *named* `referral_created` exists as referrer-side feature activity (see §3.1.1 — not a lifecycle event). Under feature `Referral`: `referral_created` (871 events / 514 users), `referral_shared` (834 / 515), `referral_page_viewed` (816 / 490); 314 users have both `referral_created` and `referral_shared` | `03_Feature_Events` |
| SIM-10 | Milestone table contains `first_referral_activity` for 406 users with `milestone_datetime` and `source_event` values (`referral_created` 132, `referral_shared` 105, `referral_page_viewed` 110 of its rows); 242 of those users also have `referral_created` events. This times *referrer-side* first referral activity only | `06_Milestones` |
| SIM-11 | Sessions may enter via `entry_point='Referral Page'` (1,290 of 7,913 sessions) — entry context only, not a referral-stage event | `02_Sessions` |
| SIM-12 | Engagement-adjacent tables exist and are usable as simulated proxies for E2 only: `02_Sessions` (7,913 rows), `03_Feature_Events` (35,704), `04_Daily_Activity` (6,667), `05_Task_Activity` (9,846 — profiled in D05), `06_Milestones` (4,799; 12 milestone types incl. `first_referral_activity` — consistent with D04 §3.9), `07_Feature_Usage` (15 features incl. `Referral`) | `VELOOP_Simulated_User_Behavior_1000.xlsx` |

### 6.2 Structural limitations (why stages cannot be distinguished today)

| Limitation | Blocked analysis |
|---|---|
| L-1 No referrer→referee linkage (no E1-2/E1-3 equivalent anywhere) | Per-referral funnels; referrer quality ranking; referral ROI; cohort definition per Section 3.3 |
| L-2 No referral-instance creation timestamps (E1-4 absent at instance level) | S1 population per cohort; time-to-register; share→signup decay |
| L-3 No activation events/timestamps (E1-6 absent) | S3 population; registered→activated rate; only status-flag proxies exist |
| L-4 No conversion events or qualification definition (OQ-R1) | S4 population; activated→converted rate; end-to-end conversion |
| L-5 `referral_code` is per-user and not referral-instance-unique (SIM-4) | Cannot reconstruct even approximate linkage from codes |
| L-6 `referral_activity` is a daily Yes/No flag (SIM-6) | Cannot distinguish share / click / signup / convert moments |

Consequently, **the referral funnel (S1→S2→S3→S4) cannot be calculated from the
supplied simulated workbooks**, and no such calculation is claimed in this document.
Registered / Activated / Converted cannot be empirically distinguished in the fixture.
Sections 3–5 define what *must* be instrumented so this becomes measurable.

### 6.3 Proxy policy
`onboarding_status='Completed'` (SIM-5) may be used **only** as a clearly-labelled
SIMULATED activation *proxy candidate* in exploratory simulated profiling (D12/D13).
It is **never** confirmed activation, **never** a conversion indicator (guard G2), and
must never silently become treated as fact (brief §34, rule 8). Adoption of any proxy
as the production activation definition is an OQ-R3 product decision, not an analyst
assumption. The same policy applies to all dataset-provided derived flags with
undocumented rules (`active_flag`, `is_active_7d`, `is_active_30d`, `active_days`):
usable for labelled simulated exploration, never as verified measure definitions.

---

## 7. GAP-006 Mapping

**GAP-006 (D03, `analytics_gaps.csv`; evidence SRC-007, SRC-002; priority High):**
*"Referral lifecycle stages (created → registered → activated → converted) are
undefined; public FAQ states only that 'only valid referrals accepted by the platform
may qualify' under fixed reward logic."* Recorded impact: "Referral funnel conversion,
quality, and ROI are unmeasurable; registration cannot be assumed equal to
conversion." D03 recorded mitigation: "Proposed referral lifecycle stages in DCM-024;
activation/conversion definitions to be proposed in Deliverable 07."

| GAP-006 aspect | Addressed in this document | Residual after D07 |
|---|---|---|
| Lifecycle stages undefined | Section 3 defines S1–S4 with events, guards G1–G4, and the cohort/window measurement rule (Section 3.3) | Stage *definitions* proposed; production confirmation of activation/conversion rules (OQ-R1, OQ-R3) |
| "Valid referrals" criterion vague | Guard G4 captures the FAQ requirement (Verified — SRC-007, DCM-024); validity mechanics isolated as OQ-R4 | Fraud/validity rules remain To Be Verified — deliberately not invented |
| Funnel conversion analysis impossible | Sections 4–5 define the fields/measures that make cohort-based funnel analysis computable once instrumented | Supplied simulated data still lacks linkage fields (Section 6.2); D08 must adopt the SG1 events |
| Referral quality/ROI undefined | E2 measures + cohort segmentation rule (Section 5) define the measurement frame | ROI needs reward-side linkage (SE2 events, D06 ledger) in production |

**Status effect:** GAP-006 moves from *unaddressed* to *specified — awaiting
instrumentation*; it is fully closeable only after D08 adopts the SG1 events and
engineering implements them.

---

## 8. SG1 — Supporting Artifact Specification

**Artifact:** SG1 — Referral Lifecycle
**Target file:** `submission\07_referral_engagement_analytics\sg1_referral_lifecycle.md`
**Register entry:** supporting-artifacts register — "SG1 | Referral Lifecycle | enables 07, 08"
**Consumers:** D07 (this document), D08 Event Tracking Plan, D15 Developer Handoff

SG1 shall contain (Proposed):

| SG1 component | Content |
|---|---|
| SG1-1 Event catalogue | Four lifecycle events — `referral_created`, `user_registered`, `user_activated`, `referral_converted` — plus `referral_invalidated` (Proposed, for G4 enforcement). **All are Proposed production lifecycle events.** The name `referral_created` exists in the simulated event stream (871 events) but only as referrer-side simulated feature activity, without validated referral-instance linkage or lifecycle semantics (§3.1.1, SIM-9); its production lifecycle schema therefore remains Proposed. `user_registered`, `user_activated`, `referral_converted`, and `referral_invalidated` are unobserved in the simulated event stream and Proposed. `user_registered`/`user_activated` must be harmonized with D04 identity requirements and any D08 naming standard |
| SG1-2 Event schemas | Per event: name, triggering actor (user vs system), payload fields (drawn from E1-1…E1-8), ID/key fields, timestamps, one example payload (synthetic, labelled SIMULATED) |
| SG1-3 State machine | Referral-instance state model `created → registered → activated → converted` with terminal states `invalid`, `expired`; transition table with From/To states, transition conditions, and guard references (G1–G4) |
| SG1-4 Transition legality | Illegal-transition examples (e.g., `invalid → converted`; `created → activated` without `registered`) listed as prohibited, mirroring the SF1 pattern |
| SG1-5 Emission points | Where each event is emitted in the product flow (Proposed; engineering confirmation To Be Verified). Public evidence notes `/Referral` and `/invite-history` routes exist in the app build (SRC-002/DCM-024); route presence does not prove event instrumentation (ASM-001/ASM-008) |
| SG1-6 Open questions link | OQ-R1…OQ-R5 carried into the SG1 question table |

**Naming conventions:** event names follow the project's `snake_case` past-tense
standard; no event may be described as existing in production until engineering
confirms its implementation; all SG1 production lifecycle event definitions remain
**Proposed**.

---

## 9. Open Questions and Implementation Considerations

### 9.1 Open questions (all To Be Verified; destined for the D19 Assumption & Verification Register)

| ID | Question | Why it matters | Owner |
|---|---|---|---|
| OQ-R1 | What qualifying action defines `referral_converted` (e.g., first validated task, first credited reward, first withdrawal)? | Determines S4; guard G1 depends on conversion being a distinct, verifiable action separate from registration | Product |
| OQ-R2 | How is referrer→referee linkage captured in production (code ownership, attribution window, multi-code users)? | E1-1/E1-2/E1-3 feasibility; enables per-referral funnels, cohorts (Section 3.3) and fraud checks | Engineering/Product |
| OQ-R3 | What is the formal activation definition (onboarding completion, first task start, first reward event)? Is `onboarding_status='Completed'` an acceptable activation proxy? | S3 definition; guard G2; prevents the SIMULATED proxy from silently becoming fact (brief §34, rule 8) | Product |
| OQ-R4 | What referral validity/fraud rules apply (self-referral exclusion, code-sharing limits, acceptance criteria, expiry)? | G4 enforcement; `referral_invalidated` event design; `expired` state definition | Product/Risk |
| OQ-R5 | What standard reporting period, lookback window, and "active" definition apply to E2 measures (session-based vs event-based)? | Comparability of E2-4/E2-6/E2-7; fixes cohort observation windows (Section 3.3); decides the §5.1 denominator standard | Analytics/Product |

### 9.2 Implementation considerations (Proposed)

1. **Event emission:** S1–S4 events must be emitted server-side at the moment of each
   transition (guard G3); client-side emission alone is insufficient for funnel
   integrity.
2. **ID strategy:** `referral_id` (E1-1) must be generated at S1 and carried through
   all downstream events; `referral_code` remains the user-facing share token only.
3. **Attribution window:** OQ-R2 resolution must define expiry of unredeemed referrals
   (`expired` state) and whether re-shares create new `referral_id`s.
4. **Reward integration:** `referral_converted` may trigger reward logic; such linkage
   must reuse SE2 reward events (`reward_credited`, `reward_pending`,
   `reward_reversed`, `reward_corrected`) and the D06 unified ledger — no parallel
   reward accounting.
5. **Privacy:** referral payloads must not add unnecessary personal-data fields
   (brief §34, rule 9); referred-user identity is already governed by D04 identity
   requirements.
6. **Downstream dependencies:** D08 (Event Tracking Plan) must register the SG1
   events; D13 (Data Quality Audit) should treat missing stage events as
   orphan/duplicate check targets once data exists; D12/D13 profiling of the referral
   columns (Section 6) must label all findings SIMULATED and must not compute funnel
   rates from proxies (L-1…L-6 make stage rates non-computable in the fixture).

---

## Revision History

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-23 | Initial draft: lifecycle model, E1/E2 specifications, SIMULATED observations, GAP-006 mapping, SG1 specification, OQ-R1…R5. |
| 0.2 | 2026-11-23 | Corrections: cohort-based lifecycle measurement rule replaces same-period inequality (§3.3); production-evidence statement aligned to supplied evidence (§1.2); all workbook columns re-verified against inspected schemas (wb2 `verification_status` vs wb1 `email_verification_status`; `activity_date`/`active_flag` confirmed; derived-flag rule provenance flagged); referrer-side SIMULATED events (`referral_created`/`referral_shared`/`referral_page_viewed`, `first_referral_activity`, `Referral Page` entry point) added as verified observations with non-linkage caveats; SRC-007 citation confirmed against source register; formulas restated with explicit numerator/denominator/period/grain and proxy separation; explicit statement that the funnel is not computable from the supplied workbooks. |
| 0.3 | 2026-11-23 | Two corrections: (1) §8 SG1-1 — `referral_created` acknowledged as present in the simulated event stream (871 events) but only as referrer-side simulated feature activity without validated referral-instance linkage or lifecycle semantics; its production lifecycle schema remains Proposed; `user_registered`, `user_activated`, `referral_converted`, `referral_invalidated` remain unobserved as lifecycle events and Proposed; new §3.1.1 name-collision note added and SIM-9/S1 rows aligned (no other content changed). (2) §5 — new §5.1 denominator standard: E2-1/E2-3 aligned to the session-based E2-6 definition, with any event-based count reported separately and explicitly labelled `event-active users`; formula, grain and explanatory text use the same definition throughout (no other content changed). Awaiting review. |
