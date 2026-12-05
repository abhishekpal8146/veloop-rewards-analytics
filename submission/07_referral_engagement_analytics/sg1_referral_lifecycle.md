# SG1 — Referral Lifecycle (Supporting Artifact)

**Artifact ID:** SG1
**Register entry:** supporting-artifacts register — "SG1 | Referral Lifecycle | enables 07, 08"
**Parent specification:** D07 — Referral & Engagement Analytics (`referral_engagement_analytics_specification.md`, same folder; SG1 content specified in D07 §8)
**Target file:** `sg1_referral_lifecycle.md` (this document)
**Version / Status:** 1.0 — **Complete** *(historical authoring version: 0.1 Draft — awaiting review; OQ-SG1-1–5 remain `To Be Verified`)*
**Date:** 2026-11-23
**Analyst:** Abhishek Pal
**Requirement source:** D07 §8 (components SG1-1…SG1-6); brief §11 (Work Package E), §28 (Simulated Data Working Pack), §30/§34 (integrity rules)
**Consumers:** D07 (parent), D08 Event Tracking Plan (downstream — must register the SG1 events), D15 Developer Handoff (downstream)
**Classification of this document:** every event (E-1…E-5), payload field, state, transition, idempotency key and emission point is **Proposed** until engineering confirms implementation (D07 §8 naming conventions). No production event existence is claimed anywhere in this document (brief §30).

---

## 1. Purpose and Scope

### 1.1 Purpose
SG1 concretizes the four-stage referral lifecycle defined in D07 §3 into an
implementation-ready event specification, as required by D07 §8 (SG1-1…SG1-6):

1. a catalogue of five lifecycle events (Section 3 — SG1-1);
2. per-event payload schemas with one synthetic example each (Section 4 — SG1-2);
3. a referral-instance state machine with terminal states (Section 5 — SG1-3);
4. transition-legality rules with prohibited transitions (Section 6 — SG1-4);
5. proposed emission points in the product flow (Section 7 — SG1-5);
6. open questions — OQ-R1…OQ-R5 carried verbatim from D07 plus SG1-specific
   questions OQ-SG1-1…SG1-5 (Section 8 — SG1-6).

### 1.2 Scope boundary
- This document is an **instrumentation specification**, not a report. Production
  referral evidence was not supplied or verified for this assignment; no production
  referral statistics exist in the evidence base and none are claimed here
  (brief §30; D07 §1.2).
- The event name `referral_created` appears in the simulated event stream (871
  events / 514 users — Verified SIMULATED, `03_Feature_Events`) **only as
  referrer-side feature activity**, without referral-instance linkage or lifecycle
  semantics (D07 §3.1.1, SIM-9). Its production lifecycle schema (E-1) therefore
  remains Proposed and must not be treated as "observed".
- `user_registered`, `user_activated`, `referral_converted` and `referral_invalidated`
  are unobserved in any supplied data and are entirely Proposed.
- Guards G1–G4 (D07 §3.2) bind every event, transition and emission point in this
  document.
- All example payloads are **synthetic and labelled SIMULATED**; no value in them
  originates from the supplied workbooks, and none may be quoted as a VELOOP metric
  (brief §34, rule 2).

### 1.3 Naming conventions
Event names use the project's `snake_case` past-tense standard; no event may be
described as existing in production until engineering confirms its implementation;
all SG1 production lifecycle event definitions remain **Proposed** (D07 §8).

---

## 2. Evidence Classification

Same three-tier legend as D07 §2 (Verified / Proposed / To Be Verified).

| Building block | Classification |
|---|---|
| `/Referral` and `/invite-history` routes exist in the app build | Verified (Public Documentation — SRC-002 app bundle route map; D02 audit row 23; DCM-024) |
| FAQ validity wording ("platform-defined fixed reward logic rather than a public percentage system"; "only valid accepted referrals qualify"; self-referral prohibition) | Verified (Public Documentation — SRC-007; DCM-024; GAP-006) |
| Simulated referrer-side feature events under feature `Referral` (`referral_created` 871 / `referral_shared` 834 / `referral_page_viewed` 816 events) | Verified (SIMULATED — `03_Feature_Events`); feature activity only, never lifecycle transitions (D07 §3.1.1) |
| Five lifecycle events E-1…E-5 and all their payload schemas | Proposed |
| State machine, all transitions, idempotency keys, emission points | Proposed |
| Conversion definition (OQ-R1), activation definition (OQ-R3), validity/fraud rules (OQ-R4), attribution/linkage mechanism (OQ-R2), expiry mechanism (OQ-SG1-2), `referral_id` generation (OQ-SG1-1), DCM-024 name harmonization and event-envelope standard (OQ-SG1-4) | To Be Verified |

---

## 3. Event Catalogue (SG1-1)

### 3.1 Catalogue (Proposed)

| # | Event | Lifecycle stage | Triggering actor (Proposed) | Observed in supplied data? |
|---|---|---|---|---|
| E-1 | `referral_created` | S1 — instance created | Referring user (server-side emission) | **Name only**, as referrer-side SIMULATED feature activity (871 events / 514 users); no instance linkage, no lifecycle semantics — production schema Proposed (D07 §3.1.1) |
| E-2 | `user_registered` | S2 — referred user registered | Referred user (server-side emission at registration completion) | **No.** Absent from the event stream (SIM-9); registration exists only as the field `registration_datetime` (SIMULATED). Must be harmonized with D04 identity requirements and any D08 naming standard (OQ-SG1-4) |
| E-3 | `user_activated` | S3 — referred user activated | Referred user (server-side emission at the qualifying activation action) | **No.** Absent (SIM-9); activation definition To Be Verified (OQ-R3) |
| E-4 | `referral_converted` | S4 — referral converted | Referred user (qualifying action) + system (qualification and reward linkage) | **No.** Absent (SIM-9); conversion definition To Be Verified (OQ-R1) |
| E-5 | `referral_invalidated` | G4 enforcement — instance invalid (terminal) | System (validity/fraud review outcome) | **No.** Absent; validity rules To Be Verified (OQ-R4) |

### 3.2 Attribution and identity-field conventions (Proposed)

1. `user_id` in every payload is the D04 §2.1 identity field (stable, unique,
   persistent; never an email). SG1 introduces **no alias or secondary identity
   field** anywhere.
2. **E-1 carries `referring_user_id` only.** At S1 the referred user does not exist
   in the referral instance yet; E-1 therefore contains **no `referred_user_id`**
   and no user identity for the prospect.
3. **E-2/E-3/E-4 carry `referred_user_id`**, which **is** the D04 §2.1 `user_id` of
   the referred user (`referred_user_id ≡ user_id` in those payloads). It is a role
   label on the same identity field, not a separate identifier.
4. The referred user attaches to the referral instance at S2 only: the linkage
   `referral_id ↔ referred_user_id` is established by E-2 and reused by E-3/E-4.
5. `referral_id` (E1-1) is the referral-instance grain (D07 §4); it must be carried
   by every event E-1…E-5 so all transitions of one instance are joinable. Its
   generation mechanism is To Be Verified (OQ-SG1-1).

---

## 4. Event Schemas (SG1-2)

Common envelope (Proposed): every event carries `event_id` (D04 §2.2 semantics),
`event_name`, `event_datetime` (UTC), `referral_id`, and the identity fields stated
per event. All schemas and every field below are **Proposed**. All examples are
**synthetic, labelled SIMULATED** — no value originates from the supplied workbooks.

Placeholders `TO_BE_DEFINED_OQ-R1` / `OQ-R3` / `OQ-R4` etc. mark fields whose values
or enumerations are owned by an open question and must not be invented.

### 4.1 E-1 `referral_created` (S1 — Proposed)

Emitted when a referring user creates/shares a referral instrument instance. At this
moment the referral instance exists; the referred user does not (attaches at S2).

```json
{
  "event_id": "EVT-RF-000001",
  "event_name": "referral_created",
  "event_datetime": "2026-08-04T10:12:00Z",
  "referral_id": "REF-2026-000001",
  "referring_user_id": "USR_1001",
  "referral_code_used": "VL644238",
  "referral_source": "link_share",
  "referral_source_detail": null,
  "expiry_at": "2026-09-03T10:12:00Z",
  "idempotency_key": "sha256:9f2c…"
}
```

Field notes (Proposed):
- `referral_code_used` — the user-facing share token (D07 §4 E1-1); NOT the instance
  identity. In the simulated workbook this column is per-user (SIM-4) and cannot
  identify an instance.
- `expiry_at` — Proposed; mechanism To Be Verified (OQ-SG1-2).
- `idempotency_key` — Proposed mechanism, Section 4.6.

### 4.2 E-2 `user_registered` (S2 — Proposed)

Emitted when a referred prospect completes account registration **and** the referral
attribution is accepted (attribution rules: OQ-R2). Establishes the
`referral_id ↔ referred_user_id` linkage.

```json
{
  "event_id": "EVT-RG-000001",
  "event_name": "user_registered",
  "event_datetime": "2026-08-05T18:40:00Z",
  "referral_id": "REF-2026-000001",
  "user_id": "USR_1042",
  "referred_user_id": "USR_1042",
  "registration_method": "email",
  "account_created_via": "Web Registration",
  "attribution_status": "accepted",
  "idempotency_key": "sha256:1a7b…"
}
```

Field notes (Proposed):
- `referred_user_id ≡ user_id` (Section 3.2, convention 3).
- `attribution_status` — enum Proposed (`accepted` / `rejected` / `indeterminate`);
  acceptance mechanics are OQ-R2. A rejected attribution means the instance never
  reaches S2 (state machine §5).
- `account_created_via` echoes a wb1 field name (`Users_1000_Clean`) — a Proposed
  payload field name only; no simulated value is being reported.
- Name harmonization with D04 identity requirements and any D08 naming standard is
  OQ-SG1-4.

### 4.3 E-3 `user_activated` (S3 — Proposed)

Emitted when the referred user completes the platform-defined qualifying activation
action (definition To Be Verified, OQ-R3). Guard G2 applies: registration never
implies activation.

```json
{
  "event_id": "EVT-AC-000001",
  "event_name": "user_activated",
  "event_datetime": "2026-08-07T09:05:00Z",
  "referral_id": "REF-2026-000001",
  "user_id": "USR_1042",
  "referred_user_id": "USR_1042",
  "activation_action": "TO_BE_DEFINED_OQ-R3",
  "activation_proxy_used": null,
  "idempotency_key": "sha256:44e1…"
}
```

Field notes (Proposed):
- `activation_action` — the qualifying action enum is owned by OQ-R3; until resolved
  the field value is a placeholder and the event cannot be emitted in production.
- `activation_proxy_used` — reserved: if a product decision adopts a proxy as the
  production definition (OQ-R3), that decision must be recorded here (D07 §6.3
  proxy policy). It is **not** a licence to treat simulated proxy data as fact.

### 4.4 E-4 `referral_converted` (S4 — Proposed)

Emitted when the referred user completes the platform-defined qualifying conversion
action (definition To Be Verified, OQ-R1). Guard G1 applies: registration and
activation never imply conversion.

```json
{
  "event_id": "EVT-CV-000001",
  "event_name": "referral_converted",
  "event_datetime": "2026-08-12T20:15:00Z",
  "referral_id": "REF-2026-000001",
  "user_id": "USR_1042",
  "referred_user_id": "USR_1042",
  "conversion_action": "TO_BE_DEFINED_OQ-R1",
  "conversion_evidence_ref": "TO_BE_DEFINED_OQ-R1",
  "reward_linkage": {
    "mode": "TO_BE_DEFINED_OQ-R1",
    "se2_event_id": null,
    "ledger_transaction_id": null
  },
  "idempotency_key": "sha256:88c0…"
}
```

Field notes (Proposed):
- `conversion_action` / `conversion_evidence_ref` — owned by OQ-R1.
- `reward_linkage` — must reuse SE2 reward events and the D06 unified ledger
  (D07 §9.2 rule 4); no parallel reward accounting. If conversion triggers reward
  logic, the SE2/ledger references are recorded here; whether that linkage is
  automatic or manual is To Be Verified (part of OQ-R1 ownership).

### 4.5 E-5 `referral_invalidated` (G4 enforcement — Proposed)

Emitted by the system when a referral instance is determined invalid (self-referral,
fraud, duplicate accounts, or other OQ-R4 rules). Terminal state `invalid` is entered
with this event.

```json
{
  "event_id": "EVT-IV-000001",
  "event_name": "referral_invalidated",
  "event_datetime": "2026-08-06T14:22:00Z",
  "referral_id": "REF-2026-000003",
  "referring_user_id": "USR_1007",
  "referred_user_id": null,
  "invalidity_reason_category": "TO_BE_DEFINED_OQ-R4",
  "invalidity_evidence_ref": "TO_BE_DEFINED_OQ-R4",
  "idempotency_key": "sha256:bb3f…"
}
```

Field notes (Proposed):
- This is the **only** event that moves an instance to `invalid`; there is no
  counterpart `referral_expired` event — expiry is a state reached by the mechanism
  fixed under OQ-SG1-2 (Section 5 note).
- `invalidity_reason_category` enum is owned by OQ-R4; no reason codes are invented.
- `referred_user_id: null` — invalidity may be determined before a prospect registers
  (e.g., self-referral detected at S1); it may also occur after S2.

### 4.6 Idempotency keys (Proposed)

Pattern follows SE2 (`Idempotency Key = SHA256(user_id ‖ activity_id ‖
reward_event_type ‖ provider_id)`), adapted to referral grain. Because a reliable
server-side `referral_id` generation mechanism is itself To Be Verified (OQ-SG1-1),
**no idempotency key in this document contains a timestamp**, and all keys remain
Proposed:

| Event | Proposed idempotency key (all Proposed) |
|---|---|
| E-1 | `SHA256(referring_user_id ‖ referral_code_used ‖ "referral_created" ‖ event_datetime_date)` |
| E-2 | `SHA256(referring_user_id ‖ referred_user_id ‖ "user_registered" ‖ referral_id)` |
| E-3 | `SHA256(referral_id ‖ "user_activated" ‖ activation_action)` |
| E-4 | `SHA256(referral_id ‖ "referral_converted" ‖ conversion_action)` |
| E-5 | `SHA256(referral_id ‖ "referral_invalidated" ‖ invalidity_reason_category)` |

Notes (Proposed):

1. E-1's key includes `event_datetime_date` (calendar date only, not a timestamp)
   to de-duplicate same-day re-shares; whether re-shares create new `referral_id`s
   is an OQ-R2/OQ-SG1-1 decision — if they do, this key definition changes.

2. **E-2 provenance of `referring_user_id`:** the E-2 payload (Section 4.2)
   intentionally does not carry `referring_user_id`; it carries the referred-side
   identity as described in Section 3.2. The E-2 idempotency key nevertheless
   references `referring_user_id`. This value is resolved from the referral
   instance via `referral_id` at the time the key is computed
   (`referral_id → referring_user_id`, set at S1 per D07 §4 E1-2). This is a
   **Proposed implementation dependency** on referral-instance lookup,
   **not a confirmed production behavior**. It adds no field to the E-2 payload
   and introduces no new identity source; both role-labelled identifiers refer to
   the canonical `user_id` identity described in D04 §2.1 and SG1 §3.2. It does
   not alter the Section 4.2 attribution/linkage description: the
   `referral_id ↔ referred_user_id` linkage established by E-2 remains unchanged.
   Key computation is not an attribution decision; attribution mechanics remain
   pending OQ-R2.

All keys remain Proposed and must be finalized together with OQ-SG1-1.

---

## 5. State Machine (SG1-3)

Referral-instance states (all Proposed):

| State | Meaning | Entered by | Terminal? |
|---|---|---|---|
| `created` | Instance created at S1; awaiting referred-user registration | E-1 | No |
| `registered` | Referred user registered with accepted attribution (S2) | E-2 | No |
| `activated` | Referred user completed qualifying activation (S3; OQ-R3) | E-3 | No |
| `converted` | Referred user completed qualifying conversion (S4; OQ-R1) | E-4 | Yes |
| `invalid` | Instance failed validity/fraud review (G4; OQ-R4) | E-5 | Yes |
| `expired` | Instance expired before S2 (mechanism To Be Verified, OQ-SG1-2) | Mechanism TBD | Yes |

```
                E-1                  E-2                E-3               E-4
 (none) ─────────► created ───────────► registered ──────► activated ──────► converted
                      │                      │                 │            (terminal)
                      │ E-5                  │ E-5             │ E-5
                      ▼                      ▼                 ▼
                      └─────────────────► invalid ◄────────────┘
                                        (terminal)

 expiry branch — separate from the E-5 paths:
    created ── expiry mechanism (TBD, OQ-SG1-2) ──► expired
                                                  (terminal)
```

E-5 paths (`created` / `registered` / `activated` → `invalid`) include the E-2
attribution-rejected case: a rejected attribution means the instance never reaches
S2 (Section 4.2), so that path originates at `created` and is entered via E-5
(Section 4.5: the only event that moves an instance to `invalid`); acceptance
mechanics remain Proposed/pending OQ-R2. No path exists between `invalid` and
`converted` in either direction (§6.2).

From `created` only, separate from the E-5 path: `created` → `expired`
(expiry mechanism TBD, OQ-SG1-2).

Terminal states are `converted`, `invalid`, `expired`.

**Expiry note (To Be Verified):** the expiry mechanism (job, attribution window
check, or event) and whether `activated`/`converted` instances can expire are not
defined by any supplied evidence — OQ-SG1-2. Until resolved, `expired` is drawn as
reachable only from `created` and its emission mechanism is explicitly unknown.

---

## 6. Transition Legality (SG1-4)

### 6.1 Allowed transitions (Proposed; full table)

| From | To | Trigger | Timestamp recorded (Proposed field) |
|---|---|---|---|
| (none) | `created` | E-1 `referral_created` emitted | `referral_created_at` (E1-4) |
| `created` | `registered` | E-2 `user_registered` with accepted attribution | `registration_timestamp` (E1-5) |
| `registered` | `activated` | E-3 `user_activated` (qualifying action per OQ-R3) | `activation_timestamp` (E1-6) |
| `activated` | `converted` | E-4 `referral_converted` (qualifying action per OQ-R1) | conversion timestamp (E1 payload, D07 §4) |
| `created`/`registered`/`activated` | `invalid` | E-5 `referral_invalidated` (OQ-R4 rules) | `event_datetime` of E-5 |
| `created` | `expired` | Expiry mechanism (OQ-SG1-2) | TBD (OQ-SG1-2) |

### 6.2 Prohibited transitions (SG1-4 requirement)

The following are **prohibited** (mirroring the SF1 pattern of listing illegal
transitions explicitly). The platform must reject — not silently accept — any
violating transition:

| Prohibited transition | Guard / reason |
|---|---|
| `created → activated` (without `registered`) | Guard G3 — stages may not be collapsed or back-filled; S2 event required first |
| `registered → converted` (without `activated`) | Guard G3 — same staging rule |
| `invalid → registered` / `invalid → activated` / `invalid → converted` | Guard G4 — terminal; invalid instances never re-enter the funnel |
| `expired → registered` / `expired → activated` / `expired → converted` | Terminal; expired instances never re-enter (re-share rules: OQ-R2 — a re-share may create a **new** instance) |
| `converted → invalid` | **Pending design decision (§6.3 rule 4, OQ-SG1-3)** — deferred from the current transition set; must not be implemented either way until resolved |

### 6.3 Transition rules (Proposed)

1. One transition record per status change (SF1/DCM-023 pattern): `referral_id`,
   `state_from`, `state_to`, `transition_timestamp`, plus reason fields where
   applicable.
2. Every instance has exactly one creation transition and at most one terminal
   transition (to `converted`, `invalid`, or `expired`).
3. Guards G1–G4 (D07 §3.2) hold for every transition: registration never implies
   activation (G2) or conversion (G1); only valid instances enter the funnel (G4);
   every stage emits its own event with its own timestamp (G3).
4. Whether a post-conversion invalidation path must exist (fraud discovered after
   reward crediting — handled via SE2 `reward_reversed` instead of a lifecycle
   rollback) is a **pending design decision**, tracked as OQ-SG1-3; until resolved,
   `converted` is treated as terminal and no `converted → invalid` transition is
   defined.

---

## 7. Emission Points (SG1-5)

All emission points are **Proposed**; engineering confirmation is To Be Verified
(ASM-001/ASM-008 pattern — route presence does not prove event instrumentation).

| Event | Proposed emission point | Public evidence anchor |
|---|---|---|
| E-1 `referral_created` | Server-side, when the referral instance is created — user action on `/Referral` (share/create) | Route existence: Verified (SRC-002 app bundle route map; D02 audit row 23; DCM-024). Instrumentation: Proposed |
| E-2 `user_registered` | Server-side, at registration completion with accepted referral attribution (OQ-R2) | No public route evidence for attribution capture; Proposed |
| E-3 `user_activated` | Server-side, at completion of the qualifying activation action (OQ-R3) | None — action itself undefined; Proposed |
| E-4 `referral_converted` | Server-side, at qualification decision; reward linkage via SE2 events / D06 ledger | None — action itself undefined; Proposed |
| E-5 `referral_invalidated` | Server-side, at validity/fraud review outcome | `/invite-history` route existence: Verified (SRC-002; D02 audit row 23); review-outcome instrumentation: Proposed (SRC-004 records referral validity as a withdrawal-verification aspect) |

Rules (Proposed):
1. All emissions are server-side (D07 §9.2 rule 1; guard G3). Client-side emission
   alone is insufficient for funnel integrity.
2. `/Referral` and `/invite-history` route presence (Verified — SRC-002) establishes
   only that UI surfaces exist; it does not evidence any event emission (D07 §8
   SG1-5; ASM-008).

---

## 8. Open Questions (SG1-6)

### 8.1 Carried verbatim from D07 §9.1 (owners unchanged)

| ID | Question | Why it matters | Owner |
|---|---|---|---|
| OQ-R1 | What qualifying action defines `referral_converted` (e.g., first validated task, first credited reward, first withdrawal)? | Determines S4; guard G1 depends on conversion being a distinct, verifiable action separate from registration | Product |
| OQ-R2 | How is referrer→referee linkage captured in production (code ownership, attribution window, multi-code users)? | E1-1/E1-2/E1-3 feasibility; enables per-referral funnels, cohorts (Section 3.3) and fraud checks | Engineering/Product |
| OQ-R3 | What is the formal activation definition (onboarding completion, first task start, first reward event)? Is `onboarding_status='Completed'` an acceptable activation proxy? | S3 definition; guard G2; prevents the SIMULATED proxy from silently becoming fact (brief §34, rule 8) | Product |
| OQ-R4 | What referral validity/fraud rules apply (self-referral exclusion, code-sharing limits, acceptance criteria, expiry)? | G4 enforcement; `referral_invalidated` event design; `expired` state definition | Product/Risk |
| OQ-R5 | What standard reporting period, lookback window, and "active" definition apply to E2 measures (session-based vs event-based)? | Comparability of E2-4/E2-6/E2-7; fixes cohort observation windows (Section 3.3); decides the §5.1 denominator standard | Analytics/Product |

### 8.2 SG1-specific open questions (new, all To Be Verified)

| ID | Question | Why it matters | Owner |
|---|---|---|---|
| OQ-SG1-1 | How is `referral_id` generated (server-side at S1) and is it guaranteed unique/persistent? Do re-shares create new `referral_id`s? | Instance grain for every event and the idempotency keys (Section 4.6) | Engineering |
| OQ-SG1-2 | What mechanism expires unredeemed referrals (job vs event), and can `activated`/`converted` instances expire? | `expired` state definition, terminal-state integrity, transition table completeness | Engineering/Product |
| OQ-SG1-3 | Is a post-conversion invalidation path required (`converted → invalid`), or is fraud-after-conversion handled solely via SE2 `reward_reversed` / ledger? | Transition table completeness (§6.2/§6.3 rule 4); avoids double-encoding fraud handling | Product/Risk |
| OQ-SG1-4 | DCM-024 proposed event names (`referral_created` / `referral_registered` / `referral_accepted`) differ from D07/SG1 names; which standard applies for D08 registration? | Prevents event-name drift between DCM-024, SG1 and D08; harmonization is pending, not decided — DCM-024 is not "superseded" | Analytics/Product |
| OQ-SG1-5 | Is there a D08 event-envelope standard (common fields) that SG1 payloads must conform to? | Envelope compatibility of Section 4 schemas with the downstream tracking plan | Analytics/Engineering |

---

## 9. Traceability

| SG1 component | Addressed in | Verified anchors | Status |
|---|---|---|---|
| SG1-1 Event catalogue | Section 3 | SIM-9 (event-name inventory); D07 §3.1.1 | Proposed (catalogue); Verified (SIMULATED observations) |
| SG1-2 Event schemas | Section 4 | D07 §4 (E1-1…E1-8); D04 §2.1/§2.2 | Proposed |
| SG1-3 State machine | Section 5 | D07 §3.1; SF1 §2/§3 pattern | Proposed |
| SG1-4 Transition legality | Section 6 | SF1 §3 pattern; guards G1–G4 (D07 §3.2) | Proposed |
| SG1-5 Emission points | Section 7 | SRC-002 (routes); D02 audit row 23; DCM-024; SRC-004 (referral-validity review aspect) | Proposed (points); Verified (route existence) |
| SG1-6 Open questions | Section 8 | D07 §9.1 (OQ-R1…R5 verbatim) | To Be Verified |
| DCM-024 harmonization | §3.1, §8.2 (OQ-SG1-4) | DCM-024 | Pending — names differ, harmonization open (not "superseded") |

**Downstream obligations:** D08 must register the five SG1 events (D07 §9.2 rule 6);
D15 must receive the schemas verbatim; D12/D13 must not compute referral funnels from
the simulated data (D07 §6.2 L-1…L-6).

---

## Revision History

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-23 | Initial draft: five-event catalogue (SG1-1) with attribution/identity conventions; per-event JSON payload schemas with synthetic SIMULATED examples and open-question placeholders (SG1-2); Proposed idempotency keys (timestamp-free, pending OQ-SG1-1); state machine with terminal `invalid`/`expired` (SG1-3); allowed/prohibited transition tables and pending OQ-SG1-3 design decision (SG1-4); proposed emission points with public route evidence (SG1-5); OQ-R1…R5 carried verbatim plus OQ-SG1-1…SG1-5 (SG1-6); traceability table. Awaiting review. |
