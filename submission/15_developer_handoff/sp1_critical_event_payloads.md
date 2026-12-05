# SP1 — Critical-Event Payload Specifications (Supporting Artifact for D15)

## Document Control & Metadata

| Field | Value |
|---|---|
| **Artifact ID** | SP1 (Critical-Event Payload Specifications) |
| **Parent Deliverable** | D15 — Developer Analytics Handoff (`submission/15_developer_handoff/D15_Developer_Analytics_Handoff.md`) |
| **Register Entry** | `docs/requirements_and_deliverable_register.md` (`SP1 \| Critical-Event Payload Specifications \| enables 15`) |
| **Date** | 2026-12-01 |
| **Status** | **Complete / Internally Approved & Closed (2026-12-01)** (historical authoring status: Draft — Awaiting Independent Review; **All 23 events & payloads are `Proposed`; `ASM-008` applies**) |
| **Authoritative Sources** | D08 (`event_tracking_plan.xlsx`, `sh1_event_naming_standard.md`), D09 (`data_dictionary.xlsx`), D04 (`SD1`), D05 (`SE1`, `SE2`), D06 (`SF1`), D07 (`SG1`), D13 (`RUL-001`–`RUL-016`) |

> **Illustrative Payload Notice:** Every JSON example in this document is an **illustrative `Proposed` schema example** constructed from D08/D09/SE1/SE2/SF1/SG1 specifications. **None of these examples represent live VELOOP production payloads or real user data** (`ASM-008`, `RUL-017`). Unresolved ID formats (`OQ-SG1-5`), enums (`OQ-6`), and production behaviors remain **`To Be Verified`**.

---

## 1. Selection Criteria & Inventory (23 Critical Events)

Out of the **44 Proposed events** in D08 (`event_tracking_plan.xlsx` Sheet 2), **23 critical events** are specified individually below because they govern:
1. **Identity & Session Integrity (3 events):** `user_registered` (`#1`), `user_logged_in` (`#2`), `session_started` (`#23`)
2. **Task & Failure Funnel (5 events):** `task_viewed` (`#6`), `task_started` (`#8`), `task_completed` (`#9`), `task_validated` (`#10`), `task_failed` (`#11`)
3. **Reward Ledger & Solvency (4 events):** `reward_credited` (`#12`), `reward_pending` (`#13`), `reward_reversed` (`#14`), `reward_corrected` (`#15`)
4. **Wallet & Withdrawal Lifecycle (6 events):** `wallet_transaction_created` (`#37`), `withdrawal_requested` (`#32`), `withdrawal_under_review` (`#33`), `withdrawal_completed` (`#34`), `withdrawal_rejected` (`#35`), `withdrawal_reversed` (`#36`)
5. **Referral Attribution & Fraud Prevention (5 events):** `referral_created` (`#25`), `user_registered` *(referral context, `#26`)*, `user_activated` *(referral context, `#27`)*, `referral_converted` (`#28`), `referral_invalidated` (`#29`)

---

## 2. Common Event Envelope (Inherited by All 23 Events)

Every critical event payload below inherits the Common Event Envelope (`D08` Sheet 4, `Proposed`):

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id` | `String` | Required | `NOT NULL` | Non-empty; production format `To Be Verified` (`OQ-SG1-5`). | Globally unique per event; 24h dedup key (`RUL-004`). | `D04 §2.2`; `D08` Sheet 4 |
| `event_name` | `String` | Required | `NOT NULL` | Exact `SH1` `snake_case` past-tense name from `D08`. | Must match registered `D08` event name. | `SH1 §3`; `D08` Sheet 4 |
| `event_datetime` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ` or `.sssZ`). | Valid calendar month (`01`–`12`) and day (`RUL-003`). | `SE1 §5`; `D08` Sheet 4 |
| `user_id` | `String` | Required (note `referral_invalidated` below) | `NOT NULL` | Canonical immutable ID (`D04 §2.1`); never email/phone. For `referral_invalidated`, referring user is represented by `referring_user_id` while `referred_user_id` is nullable pre-S2 (`D08 #29`, `SG1 §4.5`). | Non-empty; unique across active accounts (`RUL-001`). | `D04 §2.1`; `D08 #29`; `SG1 §4.5` |
| `session_id` | `String` | Conditional | `NULL` allowed for async/server or `RUL-011` reg. events | Unique per session; prod format `To Be Verified` (`OQ-SG1-5`). | Non-null values must exist in `sessions` (`RUL-011`). | `D04 §2.3`; `D08` Sheet 4 |
| `transaction_id` | `String` | Conditional (wallet/ledger) | `NOT NULL` on ledger events | Unique per ledger movement (`D04 §2.4`); prod format `To Be Verified`. | Never shared across transactions (`D04 §2.5`). | `D04 §2.4`; `D06 §4.4`; `GAP-003` |
| `referral_id` | `String` | Conditional (all 5 `SG1` events) | `NOT NULL` on referral events | Instance-grain ID; generation mechanism `To Be Verified` (`OQ-SG1-1`). | Server-generated at `S1`; unique per instance. | `SG1 §3.2`; `D07 E1-1` |
| `idempotency_key` | `String` | Conditional (reward & referral; **`To Be Verified`** for `reward_corrected`) | `NOT NULL` where required; **`To Be Verified`** for `reward_corrected` | SHA-256 hex digest (`SE2 §5.1`, `SG1 §4.6`); `reward_corrected` key composition **`To Be Verified`** (`D08 #15` omits `provider_id`). | Deterministic key preventing duplicate writes. | `SE2 §5.1`; `SG1 §4.6`; `D08 #15` |

---

## 3. Identity & Session Critical Events (Events 1–3)

### 3.1 Event 1: `user_registered` (Account Context — `D08 #1`)
*Reconciliation Note (`AUD-02`):* Raw pre-completion client telemetry may omit `acquisition_channel` (`D08 #1` Optional, `GAP-010`), whereas the completed user profile's `acquisition_source` (`D09`/`D13`) must satisfy `RUL-002` (`NOT NULL` at registration completion, with `'Unknown'` API Gateway fallback). Production naming reconciliation (`acquisition_channel` vs. `acquisition_source`) is **`To Be Verified`**.

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `user_id` unique (`RUL-001`, HTTP 409 on collision). | `D08 #1`; `RUL-001` |
| `session_id` | `String` | Conditional | `NULL` allowed | Per Common Envelope (`§2`). | Non-null must exist in `sessions` (`RUL-011`). | `D04 §2.3` |
| `registration_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`Proposed`). | Valid calendar date/time (`RUL-003`). | `D08 #1`; `D09 users` |
| `registration_method` | `String` | Required | `NOT NULL` | `Proposed` enum (e.g., `email`, `google_oauth`, `phone_otp` — `To Be Verified`). | Non-empty string. | `D08 #1`; `SG1 §4.2` |
| `acquisition_channel` | `String` | Optional (`D08 #1` raw telemetry) | `NULL` allowed on raw pre-completion telemetry; `NOT NULL` as `acquisition_source` at completed profile (`RUL-002`) | `Supplied Data` / `D14 §16.3`: `Organic Search`, `Direct`, `Social Media`, `Referral`, `WhatsApp`, `Telegram`, `Other`; Gateway fallback `'Unknown'`. | At profile completion (`RUL-002`), impute `'Unknown'` if missing; alert **P2** if $>1\%$. | `D08 #1`; `D09`; `RUL-002`; `D14 §16.3` |
| `device_platform` | `String` | Optional | `NULL` allowed (`RUL-002` requires `primary_device` at profile) | `Proposed`: `Android`, `iOS`, `Web Desktop`, `Web Mobile` (`D14 §6`). | Within allowed platform list (`Proposed`). | `D08 #1`; `D14 §6` |
| `account_created_via` | `String` | Optional | `NULL` allowed | `Proposed` (echoes `Users_1000_Clean` field name, `SG1 §4.2`). | Non-empty if present. | `D08 #1`; `SG1 §4.2` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_ur_000101",
  "event_name": "user_registered",
  "event_datetime": "2026-12-01T10:15:00.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009001",
  "registration_timestamp": "2026-12-01T10:15:00.000Z",
  "registration_method": "google_oauth",
  "acquisition_channel": "Organic Search",
  "device_platform": "Android",
  "account_created_via": "mobile_app"
}
```
> **PII Guardrail:** Do not include `email`, `full_name`, or `age` (`D09 Restricted`).

---

### 3.2 Event 2: `user_logged_in` (`D08 #2`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #2`; `DCM-002` |
| `session_id` | `String` | Conditional | `NULL` allowed on failed login | Per Common Envelope (`§2`). | Non-null on successful session creation. | `D04 §2.3` |
| `login_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`D08 #2`). | Valid UTC timestamp (`RUL-003`). | `D08 #2` |
| `outcome` | `String` | Required | `NOT NULL` | `Proposed` enum: `success`, `failed` (`To Be Verified`). | Must be within outcome enum. | `D08 #2`; `DCM-002` |
| `device_platform` | `String` | Optional | `NULL` allowed | `Proposed`: `Android`, `iOS`, `Web Desktop`, `Web Mobile`. | Within platform list (`Proposed`). | `D08 #2`; `D14 §6` |
| `failure_reason` | `String` | Optional | `NULL` allowed (only when `outcome == "failed"`) | `Proposed` taxonomy (`To Be Verified`); no PII/secrets. | Must be `NULL` if `outcome == "success"`. | `D08 #2` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_ul_000201",
  "event_name": "user_logged_in",
  "event_datetime": "2026-12-01T10:20:00.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "login_timestamp": "2026-12-01T10:20:00.000Z",
  "outcome": "success",
  "device_platform": "Android"
}
```

---

### 3.3 Event 3: `session_started` (`D08 #23`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #23`; `DCM-034` |
| `session_id` | `String` | Required | `NOT NULL` | Unique per session; prod format `To Be Verified` (`OQ-SG1-5`). | Non-empty; unique per session (`D04 §2.3`). | `D08 #23`; `D04 §2.3` |
| `start_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`D08 #23`). | Valid UTC timestamp (`RUL-003`). | `D08 #23` |
| `device_platform` | `String` | Optional | `NULL` allowed | `Proposed`: `Android`, `iOS`, `Web Desktop`, `Web Mobile`. | Within platform list (`Proposed`). | `D08 #23`; `DCM-034` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_ss_000301",
  "event_name": "session_started",
  "event_datetime": "2026-12-01T10:20:00.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "start_timestamp": "2026-12-01T10:20:00.000Z",
  "device_platform": "Android"
}
```

---

## 4. Task & Failure Funnel Critical Events (Events 4–8)

### 4.1 Event 4: `task_viewed` (`D08 #6`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #6`; `D05 §3.1` |
| `session_id` | `String` | Conditional | `NULL` allowed if non-session | Per Common Envelope (`§2`). | Non-null must exist in `sessions` (`RUL-011`). | `D04 §2.3` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`: simulated `TASK0071`). | Non-empty (`D08 #6`). | `D08 #6`; `D10 §4.3` |
| `task_type` | `String` (Categorical) | Required | `NOT NULL` | `Supplied Data` has 8 categories; prod enum `Proposed`. | Within category enum (`D08 #6`). | `D08 #6`; `D05 C1` |
| `provider_id` | `String` | Optional | `NULL` allowed | `NULL` for first-party tasks; partner ID otherwise (`Proposed`). | Non-empty if third-party. | `D08 #6` |
| `placement` | `String` | Optional | `NULL` allowed | `Proposed` UI surface/slot identifier (`To Be Verified`). | Non-empty string if present. | `D08 #6` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_tv_000401",
  "event_name": "task_viewed",
  "event_datetime": "2026-12-01T10:21:00.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "task_id": "TSK_000045",
  "task_type": "Advertisement",
  "provider_id": "ADMOB_NETWORK",
  "placement": "home_feed_top"
}
```

---

### 4.2 Event 5: `task_started` (`D08 #8`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #8`; `D05 §3.2` |
| `session_id` | `String` | Conditional | `NULL` allowed if non-session | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #8` |
| `task_type` | `String` | Required | `NOT NULL` | `Proposed` (`D05 §3.2`). | Within task type enum. | `D08 #8` |
| `task_category` | `String` (Categorical) | Required | `NOT NULL` | `Proposed` (e.g., `Advertisement`, `Survey`, `Captcha`). | Non-empty (`D08 #8`). | `D08 #8`; `D05 C1` |
| `feature` | `String` | Required | `NOT NULL` | `Proposed` route/feature (e.g., `/watch-Ads`, `/surveys`). | Non-empty (`D08 #8`). | `D08 #8`; `D05 §4` |
| `client_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`D08 #8` / `start_time`). | Valid UTC (`RUL-003`). | `D08 #8`; `D05 §3.2` |
| `sdk_params` | `Object` (`Proposed`) | Optional | `NULL` allowed | SDK initialization metadata (`D05 §3.2`). | Must exclude PII/secrets. | `D08 #8`; `D05 §3.2` |
| `partner_placement_id` | `String` | Optional | `NULL` allowed | Partner offerwall/ad placement ID (`D05 §3.2`). | Non-empty string if present. | `D08 #8`; `D05 §3.2` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_ts_000501",
  "event_name": "task_started",
  "event_datetime": "2026-12-01T10:21:15.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "task_id": "TSK_000045",
  "task_type": "Rewarded Video",
  "task_category": "Advertisement",
  "feature": "/watch-Ads",
  "client_timestamp": "2026-12-01T10:21:15.000Z",
  "partner_placement_id": "admob_slot_01"
}
```

---

### 4.3 Event 6: `task_completed` (`D08 #9`)
*Critical Rule:* User-claimed completion only; **must never directly credit a wallet (`GAP-002`, `RUL-012`)**.

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #9`; `D05 §3.3` |
| `session_id` | `String` | Conditional | `NULL` allowed if non-session | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #9` |
| `task_completed_at` | `Datetime` | Required | `NOT NULL` (on `task_completed` event; `NULL` in `task_activity` when uncompleted per `RUL-008`) | ISO-8601 UTC (`D08 #9` `completion_time`). | `task_completed_at >= start_time` (`D08 #9`). | `D08 #9`; `RUL-008` |
| `elapsed_seconds` | `Integer` | Required | `NOT NULL` | `>= 0` (`D05 §3.3`). | Non-negative integer. | `D08 #9`; `D05 §3.3` |
| `interaction_step_count` | `Integer` | Required | `NOT NULL` | `>= 1` (`Proposed`, `D05 §3.3`). | Positive integer (`>= 1`). | `D08 #9`; `D05 §3.3` |
| `reward_preview_amount` | `Decimal(18,4)` | Optional | `NULL` allowed | `>= 0` (`Proposed` — absent from simulated data). | Non-negative if present. | `D08 #9` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_tc_000601",
  "event_name": "task_completed",
  "event_datetime": "2026-12-01T10:21:48.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "task_id": "TSK_000045",
  "task_completed_at": "2026-12-01T10:21:48.000Z",
  "elapsed_seconds": 33,
  "interaction_step_count": 2,
  "reward_preview_amount": 25.0000
}
```

---

### 4.4 Event 7: `task_validated` (`D08 #10`)
*Emission Tier:* **Server-side only** (`D05 §3.4`).

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `validation_timestamp >= completion_time` (`D08 #10`). | `D08 #10`; `D05 §3.4` |
| `session_id` | `String` | Conditional | `NULL` allowed (async server) | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #10` |
| `validation_status` | `String` (Categorical) | Required | `NOT NULL` | `D08 #10`: `"VALIDATED"` on this event (`D05 C1` full enum: `VALIDATED`, `PENDING_VALIDATION`, `FAILED_VALIDATION`, `EXEMPT`). | Must equal `"VALIDATED"` (`D08 #10`). | `D08 #10`; `D05 §4` |
| `provider_id` | `String` | Optional | `NULL` allowed | Partner ID if third-party mediated. | Non-empty if present. | `D08 #10` |
| `validation_ruleset_version` | `String` | Optional | `NULL` allowed | `Proposed` ruleset version string. | Non-empty if present. | `D08 #10` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_tval_000701",
  "event_name": "task_validated",
  "event_datetime": "2026-12-01T10:21:50.000Z",
  "user_id": "USR_001001",
  "session_id": "SES_009002",
  "task_id": "TSK_000045",
  "validation_status": "VALIDATED",
  "provider_id": "ADMOB_NETWORK",
  "validation_ruleset_version": "v1.0"
}
```

---

### 4.5 Event 8: `task_failed` (`D08 #11`, `SE1 §5`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #11`; `SE1 §5` |
| `session_id` | `String` | Conditional | `NULL` allowed (async server) | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `activity_id` | `String` | Required | `NOT NULL` | `Proposed` task attempt ID (`SE1 §5`). | Non-empty. | `D08 #11`; `SE1 §5` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #11`; `SE1 §5` |
| `task_category` | `String` | Required | `NOT NULL` | `Proposed` category (`Advertisement`, `Survey`, etc.). | Non-empty. | `D08 #11`; `SE1 §5` |
| `failure_category` | `String` (Enum) | Required | `NOT NULL` | **Strictly 5 `SE1` values:** `task_failed`, `tracking_failed`, `validation_failed`, `user_abandoned`, `system_error`. | Reject unknown at Client SDK; fallback `'system_error'` at Gateway (`RUL-009`). | `D08 #11`; `SE1 §2`; `RUL-009` |
| `failure_reason_code` | `String` | Required | `NOT NULL` | `Proposed` taxonomy (`SE1 §2` — no invented internal prod codes). | Must conform to `Proposed` taxonomy (`D08 #11`). | `D08 #11`; `SE1 §2` |
| `failure_stage` | `String` (Enum) | Required | `NOT NULL` | `D08 #11`: `DISCOVERY`, `START`, `EXECUTION`, `VALIDATION` (`Proposed` stage enum). | Within `failure_stage` enum (`D08 #11`). | `D08 #11`; `SE1 §5` |
| `elapsed_seconds` | `Integer` | Required | `NOT NULL` | `>= 0` (`SE1 §5`). | Non-negative integer. | `D08 #11`; `SE1 §5` |
| `device` | `String` | Required | `NOT NULL` | `Proposed` platform/device string (`Android`, `iOS`, etc.). | Non-empty. | `D08 #11`; `SE1 §5` |
| `provider_id` | `String` | Optional | `NULL` allowed | Partner ID (`NULL` for first-party tasks). | Non-empty if third-party. | `D08 #11`; `SE1 §5` |
| `error_details` | `String` | Optional | `NULL` allowed | Diagnostic message (`SE1 §5`). | **Zero PII/secrets permitted** (`SE1 §5`). | `D08 #11`; `SE1 §5` |

**Illustrative JSON (`Proposed`, aligned with `SE1 §5` — not production data):**
```json
{
  "event_id": "evt_f781a90c-34",
  "event_name": "task_failed",
  "event_datetime": "2026-11-16T14:30:00Z",
  "user_id": "USR_000842",
  "session_id": "SES_004128",
  "activity_id": "ACT_009840",
  "task_id": "TSK_000045",
  "task_category": "Advertisement",
  "failure_category": "tracking_failed",
  "failure_reason_code": "PARTNER_POSTBACK_TIMEOUT",
  "failure_stage": "VALIDATION",
  "elapsed_seconds": 305,
  "device": "Android",
  "provider_id": "ADMOB_NETWORK",
  "error_details": "Callback SLA exceeded without partner confirmation"
}
```

---

## 5. Reward Ledger Critical Events (Events 9–12, `SE2`)

> **Idempotency Formula & `provider_id` Availability (`AUD-04`):**
> `SE2 §5.1` defines `idempotency_key = SHA256(user_id || activity_id || reward_event_type || provider_id)`.
> However, per `D08 #12–#15` and `SE2 §3.1–§3.4`:
> - `provider_id` is **Required** on `reward_pending` (`#13`),
> - `provider_id` is **Optional** on `reward_credited` (`#12`) and `reward_reversed` (`#14`), and
> - `provider_id` is **not defined** in `D08 #15` for `reward_corrected`.
> The canonical null-handling sentinel for `provider_id` (when absent) and the exact key composition for `reward_corrected` remain **`To Be Verified`** with Engineering.

### 5.1 Event 9: `reward_credited` (`D08 #12`, `SE2 §3.1`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #12`; `SE2 §3.1` |
| `session_id` | `String` | Conditional | `NULL` allowed (async server) | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `idempotency_key` | `String` | Conditional | `NOT NULL` (`Proposed`) | SHA-256 hex (`SE2 §5.1`; `provider_id` null sentinel `To Be Verified`). | Duplicate within cache returns `HTTP 200` & drops. | `SE2 §5.1`; `RUL-004` |
| `activity_id` | `String` | Required | `NOT NULL` | `Proposed` task/activity attempt ID (`SE2 §3.1`). | Non-empty. | `D08 #12`; `SE2 §3.1` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #12`; `SE2 §3.1` |
| `task_category` | `String` | Required | `NOT NULL` | `Proposed` category (`Advertisement`, `Survey`, etc.). | Non-empty. | `D08 #12`; `SE2 §3.1` |
| `feature` | `String` | Required | `NOT NULL` | Feature generating the reward (e.g., `/watch-Ads`). | Non-empty. | `D08 #12`; `SE2 §3.1` |
| `reward_amount` | `Decimal(18,4)` | Required | `NOT NULL` | `> 0` (`RUL-013` requires positive credit; `D08 #12` `>= 0`). | Must be `> 0` for credit (`RUL-013`). | `D08 #12`; `RUL-013` |
| `reward_unit` | `String` (Categorical) | Required | `NOT NULL` | Documented currency set (`D06 §3` / `SRC-005`: e.g., `VEs`, `XP`, `Gems`). | Within documented currency set (`D08 #12`). | `D08 #12`; `SE2 §3.1` |
| `status` | `String` (Enum) | Required | `NOT NULL` | `"CREDITED"` (`D08 #12`). | Must equal `"CREDITED"`. | `D08 #12`; `SE2 §3.1` |
| `ledger_transaction_id` | `String` | Required | `NOT NULL` | Maps to `wallet_ledger.transaction_id` (`D06 §4.4`). | Appends `reward_credit` row (`RUL-013`). | `D08 #12`; `SE2 §3.1` |
| `provider_id` | `String` | Optional | `NULL` allowed | Partner ID (`NULL` for first-party rewards). | Non-empty if third-party. | `D08 #12`; `SE2 §3.1` |
| `external_transaction_id` | `String` | Optional | `NULL` allowed | Partner postback transaction reference (`SE2 §3.1`). | Non-empty if partner-provided. | `D08 #12`; `SE2 §3.1` |
| `wallet_balance_after` | `Decimal(18,4)` | Optional | `NULL` allowed | `>= 0` (`RUL-014` prohibits unauthorized negative balance). | Non-negative balance snapshot. | `D08 #12`; `SE2 §3.1` |

**Illustrative JSON (`Proposed`, aligned with `SE2 §3.1` — not production data):**
```json
{
  "event_id": "evt_rc_901824a",
  "event_name": "reward_credited",
  "event_datetime": "2026-11-16T14:35:10.120Z",
  "user_id": "USR_000842",
  "session_id": "SES_004128",
  "idempotency_key": "8f3b2c1a9e...sha256",
  "activity_id": "ACT_009846",
  "task_id": "TSK_000045",
  "task_category": "Advertisement",
  "feature": "/watch-Ads",
  "reward_amount": 25.0000,
  "reward_unit": "VEs",
  "status": "CREDITED",
  "ledger_transaction_id": "WTX00048102",
  "provider_id": "ADMOB_NETWORK",
  "external_transaction_id": "adm_tx_881924",
  "wallet_balance_after": 325.0000
}
```

---

### 5.2 Event 10: `reward_pending` (`D08 #13`, `SE2 §3.2`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #13`; `SE2 §3.2` |
| `session_id` | `String` | Conditional | `NULL` allowed (async server) | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `idempotency_key` | `String` | Conditional | `NOT NULL` (`Proposed`) | SHA-256 hex (`SE2 §5.1`). | Deduplicate duplicate pending signals. | `SE2 §5.1` |
| `activity_id` | `String` | Required | `NOT NULL` | `Proposed` attempt ID (`SE2 §3.2`). | Non-empty. | `D08 #13`; `SE2 §3.2` |
| `task_id` | `String` | Required | `NOT NULL` | `To Be Verified` (`D10 U6`). | Non-empty. | `D08 #13`; `SE2 §3.2` |
| `reward_amount_estimated` | `Decimal(18,4)` | Required | `NOT NULL` | `>= 0` (`D08 #13`). | Non-negative; **zero available balance impact** (`SE2 §3.2`). | `D08 #13`; `SE2 §3.2` |
| `reward_unit` | `String` | Required | `NOT NULL` | Documented currency set (`VEs`, etc.). | Within documented currency set. | `D08 #13`; `SE2 §3.2` |
| `status` | `String` (Enum) | Required | `NOT NULL` | `"PENDING"` (`D08 #13`). | Must equal `"PENDING"`. | `D08 #13`; `SE2 §3.2` |
| `pending_reason` | `String` (Categorical) | Required | `NOT NULL` | `Proposed` values (e.g., `PARTNER_AUDIT_WINDOW`). | Non-empty (`D08 #13`). | `D08 #13`; `SE2 §3.2` |
| `expected_resolution_window_hours` | `Integer` | Required | `NOT NULL` | `> 0` (`D08 #13`). | Strictly positive integer. | `D08 #13`; `SE2 §3.2` |
| `provider_id` | `String` | Required | `NOT NULL` (`D08 #13`) | Partner ID (`SE2 §3.2`). | Non-empty. | `D08 #13`; `SE2 §3.2` |
| `external_session_id` | `String` | Optional | `NULL` allowed | Partner-side session ID (`SE2 §3.2`). | Non-empty if present. | `D08 #13`; `SE2 §3.2` |

**Illustrative JSON (`Proposed`, aligned with `SE2 §3.2` — not production data):**
```json
{
  "event_id": "evt_rp_104829b",
  "event_name": "reward_pending",
  "event_datetime": "2026-11-16T14:30:05.450Z",
  "user_id": "USR_000842",
  "session_id": "SES_004128",
  "idempotency_key": "2c4d6e8f...sha256",
  "activity_id": "ACT_009846",
  "task_id": "TSK_000082",
  "reward_amount_estimated": 150.0000,
  "reward_unit": "VEs",
  "status": "PENDING",
  "pending_reason": "PARTNER_AUDIT_WINDOW",
  "expected_resolution_window_hours": 24,
  "provider_id": "BITLABS_SURVEYS",
  "external_session_id": "bl_ses_991823"
}
```

---

### 5.3 Event 11: `reward_reversed` (`D08 #14`, `SE2 §3.3`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #14`; `SE2 §3.3` |
| `idempotency_key` | `String` | Conditional | `NOT NULL` (`Proposed`) | SHA-256 hex (`SE2 §5.1`; `provider_id` null sentinel `To Be Verified`). | Deduplicates duplicate reversal webhooks. | `SE2 §5.1` |
| `activity_id` | `String` | Required | `NOT NULL` | Original activity ID (`SE2 §3.3`). | Non-empty. | `D08 #14`; `SE2 §3.3` |
| `original_event_id` | `String` | Required | `NOT NULL` | References original `reward_credited.event_id` (`SE2 §3.3`). | Must reference existing credit (or buffer in DLQ if out-of-order, `SE2 §5.1`). | `D08 #14`; `SE2 §3.3` |
| `reversal_amount` | `Decimal(18,4)` | Required | `NOT NULL` | `> 0` (`Proposed`). | Positive magnitude of reversal. | `D08 #14`; `SE2 §3.3` |
| `reversal_unit` | `String` | Required | `NOT NULL` | Documented currency set (`VEs`, etc.). | Must match original credit unit. | `D08 #14`; `SE2 §3.3` |
| `status` | `String` (Enum) | Required | `NOT NULL` | `"REVERSED"` (`D08 #14`). | Must equal `"REVERSED"`; `NONE -> REVERSED` & `PENDING -> REVERSED` prohibited (`SE2 §4.2`). | `D08 #14`; `SE2 §4.2` |
| `reversal_reason_category` | `String` (Categorical) | Required | `NOT NULL` | `Proposed` taxonomy (`D06 OQ-6`, e.g., `PARTNER_CHARGEBACK`). | Non-empty; within `Proposed` taxonomy. | `D08 #14`; `SE2 §3.3` |
| `ledger_transaction_id` | `String` | Required | `NOT NULL` | New offsetting `wallet_ledger.transaction_id` (`SE2 §3.3`). | Append-only row; never mutates original row. | `D08 #14`; `D06 §4.4` |
| `reversal_ref_id` | `String` | Required | `NOT NULL` | FK to original credited `transaction_id` (`D08 #14`). | Must reference existing credited transaction (`SE2 §3.3`). | `D08 #14`; `SE2 §3.3` |
| `provider_id` | `String` | Optional | `NULL` allowed | Partner ID if third-party chargeback. | Non-empty if third-party. | `D08 #14`; `SE2 §3.3` |
| `wallet_balance_after` | `Decimal(18,4)` | Optional | `NULL` allowed | Post-reversal balance (`OQ-SE2-2` governs negative recovery). | Checked against `RUL-014`. | `D08 #14`; `OQ-SE2-2` |

**Illustrative JSON (`Proposed`, aligned with `SE2 §3.3` — not production data):**
```json
{
  "event_id": "evt_rr_552194c",
  "event_name": "reward_reversed",
  "event_datetime": "2026-11-17T09:15:22.880Z",
  "user_id": "USR_000842",
  "idempotency_key": "7d9e1f3a...sha256",
  "activity_id": "ACT_009846",
  "original_event_id": "evt_rc_901824a",
  "reversal_amount": 25.0000,
  "reversal_unit": "VEs",
  "status": "REVERSED",
  "reversal_reason_category": "PARTNER_CHARGEBACK",
  "ledger_transaction_id": "WTX00049510",
  "reversal_ref_id": "WTX00048102",
  "provider_id": "ADMOB_NETWORK",
  "wallet_balance_after": 300.0000
}
```

---

### 5.4 Event 12: `reward_corrected` (`D08 #15`, `SE2 §3.4`)
*Note (`AUD-04`, `AUD-07`, `AUD-10`):* `D08 #15` does not define `provider_id` for `reward_corrected`; its idempotency key composition is `To Be Verified`. Documented optional governance/audit properties `authorized_by` (`SE2 §3.4`, `D08 #15`) and `reversal_ref_id` (`SE2 §3.4`) are included below.

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #15`; `SE2 §3.4` |
| `idempotency_key` | `String` | **`To Be Verified`** | **`To Be Verified`** | SHA-256 digest if required; key composition **`To Be Verified`** (`D08 #15` omits `provider_id`). | Requirement and key composition **`To Be Verified`** with Engineering before production freeze. | `SE2 §5.1`; `D08 #15`; `D15 §8` |
| `activity_id` | `String` | Required | `NOT NULL` | Related activity ID (`D08 #15`). | Non-empty. | `D08 #15`; `SE2 §3.4` |
| `correction_delta` | `Decimal(18,4)` | Required | `NOT NULL` | Signed magnitude (`D08 #15`). | Sign consistent with `direction` (`D08 #15`). | `D08 #15`; `SE2 §3.4` |
| `direction` | `String` (Enum) | Required | `NOT NULL` | `"CREDIT"`, `"DEBIT"` (`D08 #15`). | Strictly `"CREDIT"` or `"DEBIT"`. | `D08 #15`; `SE2 §3.4` |
| `reward_unit` | `String` | Required | `NOT NULL` | Documented currency set (`VEs`, etc.). | Within documented currency set. | `D08 #15`; `SE2 §3.4` |
| `status` | `String` (Enum) | Required | `NOT NULL` | `"CORRECTED"` (`D08 #15`). | Must equal `"CORRECTED"`. | `D08 #15`; `SE2 §3.4` |
| `correction_reason_category` | `String` (Categorical) | Required | `NOT NULL` | `Proposed` taxonomy (`D06 OQ-6`, e.g., `SUPPORT_DISPUTE_RESOLUTION`). | Within `Proposed` taxonomy. | `D08 #15`; `SE2 §3.4` |
| `ticket_reference` | `String` | Required in `D08 #15`; conditional scope **`To Be Verified`** | `NOT NULL` for support-originated corrections; nullability for automated/system corrections **`To Be Verified`** | Support/ops ticket ID (`D08 #15`, `SE2 §3.4`). | Required for support-originated corrections (`D08 #15`, `SE2 §3.4`); whether automated/platform-wide corrections require a ticket/change reference is **`To Be Verified`**. | `D08 #15`; `SE2 §3.4` |
| `authorized_by` | `String` | Optional | `NULL` allowed | Authorized admin ID or certified script ID (`D08 #15`, `SE2 §3.4`). | Governance audit field; non-empty if admin action. | `D08 #15`; `SE2 §3.4` |
| `reversal_ref_id` | `String` | Optional | `NULL` allowed | Original ledger `transaction_id` being adjusted (`SE2 §3.4`). | Must reference existing transaction if present. | `SE2 §3.4` |

**Illustrative JSON (`Proposed`, aligned with `SE2 §3.4` — not production data):**
```json
{
  "event_id": "evt_rco_771829d",
  "event_name": "reward_corrected",
  "event_datetime": "2026-11-17T11:45:00.000Z",
  "user_id": "USR_000842",
  "activity_id": "ACT_009846",
  "correction_delta": 10.0000,
  "direction": "CREDIT",
  "reward_unit": "VEs",
  "status": "CORRECTED",
  "correction_reason_category": "SUPPORT_DISPUTE_RESOLUTION",
  "ticket_reference": "SUP_TKT_44819",
  "authorized_by": "ADMIN_OPS_04",
  "reversal_ref_id": "WTX00048102"
}
```

---

## 6. Wallet & Withdrawal Critical Events (Events 13–18, `D06`, `SF1`)

### 6.1 Event 13: `wallet_transaction_created` (`D08 #37`, `D06 §4.4`)
*Naming Variance Note (`AUD-10`):* `D08 #37` specifies the property name **`currency`** (and adds **`direction`**), whereas `D06 §4.4` D1 Master Model specifies **`unit`** (and omits a separate `direction` field). Both names are preserved here without silent unification; final production column alignment is **`To Be Verified`**.

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #37`; `D06 §4.4` |
| `transaction_id` | `String` | Required | `NOT NULL` | Unique per ledger movement (`D04 §2.4`); prod format `To Be Verified` (`GAP-003`). | Unique PK; append-only (`RUL-013`, `RUL-014`). | `D08 #37`; `D04 §2.4` |
| `transaction_type` | `String` (Categorical) | Required | `NOT NULL` | `D06 §4.4`: `reward_credit`, `redemption_withdrawal`, `exchange_conversion`, `system_correction`, `reversal`. | Within `D06 §4.4` enum (`D08 #37`). | `D08 #37`; `D06 §4.4` |
| `currency` | `String` (Categorical) | Required | `NOT NULL` | `"VEs"`, `"INR"` (strict isolation — `OQ-8`; `D06 §4.4` names this `unit`). | No cross-currency summing (`OQ-8`). | `D08 #37`; `D06 §4.4` |
| `amount` | `Decimal(18,4)` | Required | `NOT NULL` | `> 0` (`RUL-013` / `D06 §4.4`). | Positive magnitude; double-entry balanced (`RUL-014`). | `D08 #37`; `RUL-014` |
| `direction` | `String` (Enum) | Required | `NOT NULL` | `D08 #37`: `"CREDIT"`, `"DEBIT"` (`Credit(+)/Debit(-)`). | Strictly `"CREDIT"` or `"DEBIT"`. | `D08 #37` |
| `status` | `String` (Enum) | Required | `NOT NULL` | `D08 #37`: `"posted"`, `"pending"` (`D06 §4.4` / `SE2`). | Within status enum. | `D08 #37`; `D06 §4.4` |
| `source` | `String` | Required | `NOT NULL` | Originating feature/service (e.g., `watch_ads`, `payout_engine`). | Non-empty. | `D08 #37`; `D06 §4.4` |
| `reference_id` | `String` | Required | `NOT NULL` | Polymorphic parent ID (`activity_id`, `withdrawal_id`, etc.; `D10 U8`). | Non-empty (`RUL-013`). | `D08 #37`; `D06 §4.4` |
| `reversal_ref_id` | `String` | Conditional / Optional | `NOT NULL` when `transaction_type == "reversal"`; `NULL` otherwise | Points to original `transaction_id` (`D06 §4.4`). | Must reference existing ledger row (`D06 §4.4`). | `D08 #37`; `D06 §4.4` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_wtc_000901",
  "event_name": "wallet_transaction_created",
  "event_datetime": "2026-12-01T10:30:00.000Z",
  "user_id": "USR_000842",
  "transaction_id": "WTX00048102",
  "transaction_type": "reward_credit",
  "currency": "VEs",
  "amount": 25.0000,
  "direction": "CREDIT",
  "status": "posted",
  "source": "watch_ads",
  "reference_id": "ACT_009846",
  "reversal_ref_id": null
}
```

---

### 6.2 Event 14: `withdrawal_requested` (`D08 #32`, `SF1 §5`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #32`; `SF1 §5` |
| `session_id` | `String` | Conditional | `NULL` allowed if non-session | Per Common Envelope (`§2`). | Non-null must exist in `sessions`. | `D04 §2.3` |
| `withdrawal_id` | `String` | Required | `NOT NULL` | Unique per withdrawal request (`SF1 §5`); prod format `To Be Verified`. | Exactly one `withdrawal_requested` per `withdrawal_id` (`SF1 §3`). | `D08 #32`; `SF1 §3` |
| `payout_method` | `String` (Categorical) | Required | `NOT NULL` | **Dimension frozen `To Be Verified`** (`ASM-003`, `GAP-009` — sources conflict). | Must match confirmed `OQ-2` list once resolved. | `D08 #32`; `SF1 §5` |
| `requested_amount` | `Decimal(18,4)` | Required | `NOT NULL` | `> 0`; subject to documented `10 INR` minimum (current model value, `ASM-007`). | `>= 10` INR equivalent per `ASM-007` (`To Be Verified`). | `D08 #32`; `SF1 §5` |
| `currency` | `String` (Categorical) | Required | `NOT NULL` | `"VEs"` / `"INR"` (`SF1 §5`). | Within documented currency set. | `D08 #32`; `SF1 §5` |
| `requested_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`SF1 §5`). | Valid UTC (`RUL-003`). | `D08 #32`; `SF1 §5` |
| `eligibility_flags` | `Array<String>` (Categorical set) | Optional | `NULL` allowed | `SRC-004` 5 check types: `login_status`, `region_eligibility`, `payout_details`, `task_completion_validity`, `referral_validity` (`SF1 §5`). | Values from `SRC-004` check categories (`Proposed`). | `D08 #32`; `SF1 §5` |

**Illustrative JSON (`Proposed`, aligned with `SF1 §5` — not production data):**
```json
{
  "event_id": "evt_wr_300112",
  "event_name": "withdrawal_requested",
  "event_datetime": "2026-12-01T11:00:00.000Z",
  "user_id": "USR_000842",
  "session_id": "SES_004128",
  "withdrawal_id": "WDR_000512",
  "payout_method": "UPI",
  "requested_amount": 50.00,
  "currency": "INR",
  "requested_timestamp": "2026-12-01T11:00:00.000Z",
  "eligibility_flags": ["login_status", "region_eligibility"]
}
```

---

### 6.3 Event 15: `withdrawal_under_review` (`D08 #33`, `SF1 §3`)
*Naming Conflict Preserved:* Brief WP F L434 names this `withdrawal_processing` (`D06 OQ-3/OQ-5`).

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #33`; `SF1 §3` |
| `withdrawal_id` | `String` | Required | `NOT NULL` | Existing `withdrawal_id` (`SF1 §5`). | Must exist in `withdrawal_requested`. | `D08 #33`; `SF1 §3` |
| `status_from` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_requested"` (`SF1 §3`). | Enforce `SF1` transition matrix (`RUL-015`). | `D08 #33`; `SF1 §3` |
| `status_to` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_under_review"` (`SF1 §3`). | One record per status change (`SF1 §3` Rule 1). | `D08 #33`; `SF1 §3` |
| `transition_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`SF1 §5`). | `transition_timestamp >= requested_timestamp`. | `D08 #33`; `SF1 §3` |
| `check_types` | `Array<String>` | Optional | `NULL` allowed | `SRC-004` 5 check types (`D08 #33`). | Within `SRC-004` check categories (`Proposed`). | `D08 #33`; `SRC-004` |
| `verifier_type` | `String` (Categorical) | Optional | `NULL` allowed | `Proposed`: `automated`, `manual` (`SF1 §5`). | Within enum (`Proposed`). | `D08 #33`; `SF1 §5` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_wur_300113",
  "event_name": "withdrawal_under_review",
  "event_datetime": "2026-12-01T11:01:00.000Z",
  "user_id": "USR_000842",
  "withdrawal_id": "WDR_000512",
  "status_from": "withdrawal_requested",
  "status_to": "withdrawal_under_review",
  "transition_timestamp": "2026-12-01T11:01:00.000Z",
  "check_types": ["account_level", "task_completion_validity"],
  "verifier_type": "automated"
}
```

---

### 6.4 Event 16: `withdrawal_completed` (`D08 #34`, `SF1 §3`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #34`; `SF1 §3` |
| `withdrawal_id` | `String` | Required | `NOT NULL` | Existing `withdrawal_id`. | Must be in `withdrawal_under_review` (`RUL-015`). | `D08 #34`; `RUL-015` |
| `status_from` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_under_review"` (`SF1 §3`). | Enforce `SF1` transition matrix (`RUL-015`). | `D08 #34`; `SF1 §3` |
| `status_to` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_completed"` (`SF1 §3`). | At most one terminal transition (`SF1 §3` Rule 2). | `D08 #34`; `SF1 §3` |
| `transition_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`D08 #34`). | Valid UTC (`RUL-003`). | `D08 #34`; `SF1 §5` |
| `provider_reference` | `String` | Optional | `NULL` allowed | Payout provider reference (`Proposed`, `D08 #34`). | Non-empty if present. | `D08 #34` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_wc_300114",
  "event_name": "withdrawal_completed",
  "event_datetime": "2026-12-01T11:15:00.000Z",
  "user_id": "USR_000842",
  "withdrawal_id": "WDR_000512",
  "status_from": "withdrawal_under_review",
  "status_to": "withdrawal_completed",
  "transition_timestamp": "2026-12-01T11:15:00.000Z",
  "provider_reference": "UPI_REF_998123"
}
```

---

### 6.5 Event 17: `withdrawal_rejected` (`D08 #35`, `SF1 §3`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #35`; `SF1 §3` |
| `withdrawal_id` | `String` | Required | `NOT NULL` | Existing `withdrawal_id`. | Must be in `withdrawal_under_review` (`RUL-015`). | `D08 #35`; `RUL-015` |
| `status_from` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_under_review"` (`SF1 §3`). | Enforce `SF1` transition matrix (`RUL-015`). | `D08 #35`; `SF1 §3` |
| `status_to` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_rejected"` (`SF1 §3`). | Terminal state (`SF1 §2`). | `D08 #35`; `SF1 §2` |
| `transition_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`SF1 §5`). | Valid UTC (`RUL-003`). | `D08 #35`; `SF1 §5` |
| `reason_category` | `String` (Categorical) | Required | `NOT NULL` | Taxonomy **`Proposed` / `To Be Verified`** (`D06 OQ-6` — no public codes exist). | Within `OQ-6` taxonomy once confirmed. | `D08 #35`; `SF1 §5` |
| `verifier_type` | `String` | Optional | `NULL` allowed | `Proposed`: `automated`, `manual` (`D08 #35`). | Within enum (`Proposed`). | `D08 #35`; `SF1 §5` |
| `check_detail_references` | `Array<String>` | Optional | `NULL` allowed | Check detail refs (`D08 #35`). | Must exclude PII/secrets. | `D08 #35` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_wrj_300115",
  "event_name": "withdrawal_rejected",
  "event_datetime": "2026-12-01T11:10:00.000Z",
  "user_id": "USR_000843",
  "withdrawal_id": "WDR_000513",
  "status_from": "withdrawal_under_review",
  "status_to": "withdrawal_rejected",
  "transition_timestamp": "2026-12-01T11:10:00.000Z",
  "reason_category": "TO_BE_DEFINED_OQ-6",
  "verifier_type": "automated"
}
```

---

### 6.6 Event 18: `withdrawal_reversed` (`D08 #36`, `SF1 §3` — Added per `AUD-05`)
*Open Questions Preserved:* `D06 OQ-5` (whether `withdrawal_completed` $\rightarrow$ `withdrawal_reversed` is permitted — **must NOT be assumed allowed** until resolved) and `D06 OQ-7` (naming alignment with `reward_reversed`).

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; non-empty `user_id`. | `D08 #36`; `SF1 §3` |
| `withdrawal_id` | `String` | Required | `NOT NULL` | Existing `withdrawal_id`. | Must exist in withdrawal lifecycle (`RUL-015`). | `D08 #36`; `RUL-015` |
| `status_from` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_under_review"` always; `"withdrawal_completed"` **only if `D06 OQ-5` resolves yes** (`D08 #36`). | Enforce `SF1 §3` Row 6 & `RUL-015`. | `D08 #36`; `SF1 §3` |
| `status_to` | `String` (Enum) | Required | `NOT NULL` | `"withdrawal_reversed"` (`SF1 §3`). | Terminal state (`SF1 §2`). | `D08 #36`; `SF1 §2` |
| `transition_timestamp` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`SF1 §5`). | Valid UTC (`RUL-003`). | `D08 #36`; `SF1 §5` |
| `reason_category` | `String` (Categorical) | Required | `NOT NULL` | Taxonomy **`Proposed` / `To Be Verified`** (`D06 OQ-6`). | Within `OQ-6` taxonomy once confirmed. | `D08 #36`; `SF1 §5` |
| `reversal_ref_id` | `String` | Optional | `NULL` allowed | `Proposed` — analogous to `SE2` `reversal_ref_id` (`D08 #36`). | References original ledger/payout transaction if present. | `D08 #36` |

**Illustrative JSON (`Proposed` — not production data):**
```json
{
  "event_id": "evt_wrv_300116",
  "event_name": "withdrawal_reversed",
  "event_datetime": "2026-12-01T11:30:00.000Z",
  "user_id": "USR_000844",
  "withdrawal_id": "WDR_000514",
  "status_from": "withdrawal_under_review",
  "status_to": "withdrawal_reversed",
  "transition_timestamp": "2026-12-01T11:30:00.000Z",
  "reason_category": "TO_BE_DEFINED_OQ-6",
  "reversal_ref_id": "WTX00049901"
}
```

---

## 7. Referral Attribution Critical Events (Events 19–23, `SG1`, `D07`)

### 7.1 Event 19: `referral_created` (`D08 #25`, `SG1 §4.1`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `referral_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `referral_id` unique per instance (`OQ-SG1-1`). | `D08 #25`; `SG1 §4.1` |
| `user_id` | `String` | Required (Envelope) | `NOT NULL` | Equals `referring_user_id` at `S1` (referred user does not exist yet). | Canonical ID (`D04 §2.1`). | `D08` Sheet 4; `SG1 §4.1` |
| `referring_user_id` | `String` | Required | `NOT NULL` | Canonical `user_id` of referrer (`SG1 §3.2`). | Must exist in `users`. | `D08 #25`; `SG1 §4.1` |
| `referral_code_used` | `String` | Required | `NOT NULL` | User-facing share token (`D07 §4 E1-1`). | Unique per user (`RUL-005`). | `D08 #25`; `RUL-005` |
| `referral_source` | `String` (Categorical) | Required | `NOT NULL` | `Proposed` share channel (e.g., `link_share`, `whatsapp`). | Non-empty. | `D08 #25`; `SG1 §4.1` |
| `expiry_at` | `Datetime` | Required | `NOT NULL` | ISO-8601 UTC (`SG1 §4.1`; mechanism `To Be Verified`, `OQ-SG1-2`). | `expiry_at > event_datetime`. | `D08 #25`; `SG1 §4.1` |
| `referral_source_detail` | `String` | Optional | `NULL` allowed (`RUL-010`) | Secondary campaign/share detail (`SG1 §4.1`). | Preserve raw `NULL` (`D14 §16.3`). | `D08 #25`; `SG1 §4.1` |
| `idempotency_key` | `String` | Optional (`D08 #25`) | `NULL` allowed / `Proposed` | `SHA256(CONCAT(referring_user_id, referral_code_used, "referral_created", event_datetime_date))` (`SG1 §4.6`). | Calendar-date dedup for same-day re-share (`OQ-SG1-1`). | `D08 #25`; `SG1 §4.6` |

**Illustrative JSON (`Proposed`, aligned with `SG1 §4.1` — not production data):**
```json
{
  "event_id": "EVT-RF-000001",
  "event_name": "referral_created",
  "event_datetime": "2026-08-04T10:12:00Z",
  "user_id": "USR_1001",
  "referral_id": "REF-2026-000001",
  "referring_user_id": "USR_1001",
  "referral_code_used": "VL644238",
  "referral_source": "link_share",
  "referral_source_detail": null,
  "expiry_at": "2026-09-03T10:12:00Z",
  "idempotency_key": "sha256:9f2c..."
}
```

---

### 7.2 Event 20: `user_registered` *(referral context, `D08 #26`, `SG1 §4.2`)*
*Naming Conflict Preserved:* Brief WP F L425 names this `referral_registered`; `DCM-024` names it `referral_accepted` (`OQ-SG1-4`).

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id`, `referral_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `user_id` = `referred_user_id` (`SG1 §3.2`). | `D08 #26`; `SG1 §4.2` |
| `referred_user_id` | `String` | Required | `NOT NULL` | Canonical `user_id` of referred user (`SG1 §4.2`). | Self-referral blocked (`referring_user_id != referred_user_id`, `RUL-016`). | `D08 #26`; `RUL-016` |
| `registration_method` | `String` | Required | `NOT NULL` | `Proposed` enum (`email`, `google_oauth`, etc.). | Non-empty. | `D08 #26`; `SG1 §4.2` |
| `attribution_status` | `String` (Enum) | Required | `NOT NULL` | `SG1 §4.2` (`Proposed`, `OQ-R2`): `accepted`, `rejected`, `indeterminate`. | Rejected attribution $\rightarrow$ instance never reaches `S2` (`SG1 §5`). | `D08 #26`; `SG1 §4.2` |
| `account_created_via` | `String` | Optional | `NULL` allowed | `Proposed` (`SG1 §4.2`). | Non-empty if present. | `D08 #26`; `SG1 §4.2` |
| `idempotency_key` | `String` | Optional (`D08 #26`) | `NULL` allowed / `Proposed` | `SHA256(CONCAT(referring_user_id, referred_user_id, "user_registered", referral_id))` (`referring_user_id` resolved via `referral_id` lookup, `SG1 §4.6`). | Finalize with `OQ-SG1-1`. | `D08 #26`; `SG1 §4.6` |

**Illustrative JSON (`Proposed`, aligned with `SG1 §4.2` — not production data):**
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
  "idempotency_key": "sha256:1a7b..."
}
```

---

### 7.3 Event 21: `user_activated` *(referral context, `D08 #27`, `SG1 §4.3`)*
*Naming Conflict Preserved:* Brief WP F L426 names this `referral_activated` (`OQ-SG1-4`).

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id`, `referral_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `user_id` = `referred_user_id` (`SG1 §4.3`). | `D08 #27`; `SG1 §4.3` |
| `referred_user_id` | `String` | Required | `NOT NULL` | Canonical `user_id` (`SG1 §4.3`). | Cannot transition directly from `S1` (`referral_created -> user_activated` prohibited). | `D08 #27`; `SG1 §5` |
| `activation_action` | `String` (Enum) | Required | `NOT NULL` | `TO_BE_DEFINED_OQ-R3` (cannot emit in production until `OQ-R3` resolved, `SG1 §4.3`). | `onboarding_completed` must **never** be equated to activation (`D07 §6.3`). | `D08 #27`; `SG1 §4.3` |
| `activation_proxy_used` | `String` | Optional | `NULL` allowed | Reserved for `D07 §6.3` proxy policy if adopted under `OQ-R3` (`SG1 §4.3`). | `NULL` unless `OQ-R3` approves proxy. | `D08 #27`; `SG1 §4.3` |

**Illustrative JSON (`Proposed`, aligned with `SG1 §4.3` — not production data):**
```json
{
  "event_id": "EVT-AC-000001",
  "event_name": "user_activated",
  "event_datetime": "2026-08-07T09:05:00Z",
  "referral_id": "REF-2026-000001",
  "user_id": "USR_1042",
  "referred_user_id": "USR_1042",
  "activation_action": "TO_BE_DEFINED_OQ-R3",
  "activation_proxy_used": null
}
```

---

### 7.4 Event 22: `referral_converted` (`D08 #28`, `SG1 §4.4`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `user_id`, `referral_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | `user_id` = `referred_user_id` (`SG1 §4.4`). | `D08 #28`; `SG1 §4.4` |
| `referred_user_id` | `String` | Required | `NOT NULL` | Canonical `user_id` (`SG1 §4.4`). | Cannot skip `S3` (`user_registered -> referral_converted` prohibited, `G3`). | `D08 #28`; `SG1 §5` |
| `conversion_action` | `String` (Enum) | Required | `NOT NULL` | `TO_BE_DEFINED_OQ-R1` (`SG1 §4.4`). | Owned by `OQ-R1`. | `D08 #28`; `SG1 §4.4` |
| `conversion_evidence_ref` | `String` | Required | `NOT NULL` | `TO_BE_DEFINED_OQ-R1` (`SG1 §4.4`). | References qualifying evidence record. | `D08 #28`; `SG1 §4.4` |
| `reward_linkage` | `Object` | Required | `NOT NULL` | `SG1 §4.4` object: `mode` (`String`, `TO_BE_DEFINED_OQ-R1`), `se2_event_id` (`String` nullable), `ledger_transaction_id` (`String` nullable). | Must reuse `SE2` + `D06` ledger (no parallel reward accounting, `D07 §9.2` Rule 4). | `D08 #28`; `SG1 §4.4` |
| `idempotency_key` | `String` | Optional (`D08 #28`) | `NULL` allowed / `Proposed` | `SHA256(CONCAT(referral_id, "referral_converted", conversion_action))` (`SG1 §4.6`). | Finalize with `OQ-SG1-1`. | `D08 #28`; `SG1 §4.6` |

**Illustrative JSON (`Proposed`, aligned with `SG1 §4.4` — not production data):**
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
  "idempotency_key": "sha256:88c0..."
}
```

---

### 7.5 Event 23: `referral_invalidated` (`D08 #29`, `SG1 §4.5`)

| Field Name | Data Type | Req / Opt | Nullability | Allowed Values / Constraints | Validation Rule | Source Reference |
|---|---|---|---|---|---|---|
| `event_id`, `event_name`, `event_datetime`, `referral_id` | `String` / `Datetime` | Required | `NOT NULL` | Per Common Envelope (`§2`). | Valid UTC; terminal state (`SG1 §5`). | `D08 #29`; `SG1 §4.5` |
| `referring_user_id` | `String` | Required (`D08 #29`) | `NOT NULL` | Canonical `user_id` of referrer (`D08 #29` `User ID` column). | Non-empty; satisfies envelope identity. | `D08 #29`; `SG1 §4.5` |
| `referred_user_id` | `String` | Required (key present) | **`NULL` allowed pre-S2** (`SG1 §4.5`) | Canonical `user_id` of referred user if post-S2; `null` if pre-S2. | May occur before or after `S2` (`SG1 §4.5`). | `D08 #29`; `SG1 §4.5` |
| `invalidity_reason_category` | `String` (Categorical) | Required | `NOT NULL` | `TO_BE_DEFINED_OQ-R4` (enum owned by `OQ-R4`; no codes invented). | Terminal state; cannot resurrect (`SG1 §5`). | `D08 #29`; `SG1 §4.5` |
| `invalidity_evidence_ref` | `String` | Required | `NOT NULL` | `TO_BE_DEFINED_OQ-R4` (`SG1 §4.5`). | Non-empty reference. | `D08 #29`; `SG1 §4.5` |
| `idempotency_key` | `String` | Optional (`D08 #29`) | `NULL` allowed / `Proposed` | `SHA256(CONCAT(referral_id, "referral_invalidated", invalidity_reason_category))` (`SG1 §4.6`). | Finalize with `OQ-SG1-1`. | `D08 #29`; `SG1 §4.6` |

**Illustrative JSON (`Proposed`, aligned with `SG1 §4.5` — not production data):**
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
  "idempotency_key": "sha256:bb3f..."
}
```

---

## 8. Invalid-Payload Examples & Rejection Behavior (`D13` Enforcement)

| Scenario | Invalid Payload Snippet (Illustrative) | Violated Rule | Expected System Action |
|---|---|---|---|
| **Malformed Calendar Date** | `"event_datetime": "2026-02-30T10:00:00Z"` or `"INVALID_TIMESTAMP"` | `RUL-003` (`D15 §3.2`) | Reject from main stream; route to **DLQ**; fire **P1 alert** if $> 10$/hr. |
| **Non-Standard Failure Enum** | `"event_name": "task_failed", "failure_category": "crashed"` | `RUL-009` (`SE1 §2`) | Reject at Tier 1 Client SDK; or map to `'system_error'` at Tier 2 Gateway + **P2 alert**. |
| **Inconsistent Completion Null** | `"task_status": "Abandoned", "task_completed_at": "2026-12-01T10:05:00Z"` | `RUL-008` | Flag & quarantine in Staging Mart (`task_completed_at` must be `NULL` unless `Completed`). |
| **PII Leakage in Error** | `"error_details": "Auth failed for john.doe@example.com"` | Register Constraint 6 / `SE1 §5` | Fail staging schema/PII lint check; scrub email before emission. |
| **Unbacked Ledger Credit** | `"event_name": "reward_credited", "reward_amount": 0, "ledger_transaction_id": null` | `RUL-013` | Reject at Ledger Service; fire **P0 alert** immediately. |

---

## 9. Payload-Level QA Test Cases (`Proposed`, Testable)

| Test ID | Target Event(s) | Test Input / Condition | Expected Testable Result |
|---|---|---|---|
| **SP1-QA-01** | Common Envelope (`§2`, `§7.5`, `D15 §7`, `D15 §14`) | (a) Emit any ordinary event missing `event_id` or `user_id`; (b) emit `referral_invalidated` missing `referring_user_id` (no separate `user_id` required); (c) emit `referral_invalidated` pre-`S2` with `referring_user_id` non-null and `referred_user_id: null`. | Cases (a) and (b) are **rejected** by schema validator (`0` rows written); Case (c) is **accepted** without requiring `user_id` (`referred_user_id` may be `NULL` before `S2`). |
| **SP1-QA-02** | `reward_credited` | Replay identical `reward_credited` webhook twice with same `idempotency_key`. | Both calls return `HTTP 200 OK` (`SE2 §5.1`); `wallet_ledger` contains **exactly 1** `reward_credit` row. |
| **SP1-QA-03a** | `reward_reversed` (Out-of-Order) | Emit `reward_reversed` for `ACT_200` *before* its parent `reward_credited` webhook arrives. | Buffered in **DLQ / Hold Queue** (`SE2 §5.1` Rule 3); **0 negative orphan rows** written until credit posts. |
| **SP1-QA-03b** | `reward_reversed` (Illegal State) | Attempt `reward_reversed` on an activity in state `NONE` or `PENDING` (no credit exists or will exist). | State machine **rejects** `NONE -> REVERSED` / `PENDING -> REVERSED` (`SE2 §4.2`); **0 ledger rows** created. |
| **SP1-QA-04** | `withdrawal_*` | Attempt `withdrawal_completed` directly from `withdrawal_requested` (skipping `withdrawal_under_review`). | Withdrawal Service **validation rejects** transition (`RUL-015`); state remains `withdrawal_requested`; **P0 alert** fired. *(HTTP status code `Proposed — To Be Verified`, e.g., `HTTP 409 Conflict`.)* |
| **SP1-QA-05** | `withdrawal_reversed` | Attempt `withdrawal_reversed` from `withdrawal_completed` while `D06 OQ-5` remains unresolved. | Transition **blocked** until `D06 OQ-5` is explicitly approved (`SF1 §3` Row 6); reversal from `withdrawal_under_review` is permitted. |
| **SP1-QA-06** | `referral_converted` | Attempt `referral_converted` for `referral_id` currently in `S2` (`user_registered`, skipping `user_activated`). | Blocked (`SG1` Guardrail `G3`); state remains `S2`. |
| **SP1-QA-07** | `task_failed` | Emit `task_failed` with each of the 5 `SE1` categories (`task_failed`, `tracking_failed`, `validation_failed`, `user_abandoned`, `system_error`). | All 5 accepted cleanly; `error_details` passes PII-free regex check. |
