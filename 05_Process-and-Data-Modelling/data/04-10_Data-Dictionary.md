# 04-10 — DATA DICTIONARY

`Project-CareLink_04-10_Data-Dictionary_v1.0`
**Date:** 24 June 2026 · **Signed:** ST-08 Sandra Kovac *(retention)* · ST-12 Michael Chen *(technical)*
**Coverage:** 100% of fields to be migrated — the Phase 4 Definition of Done

> `[Applied knowledge: Ch 13.8 Metadata and data dictionaries · Ch 13.9 Active and passive data dictionaries · Ch 13.10 Data catalogs · Ch 13.3 The three levels of ERD]`

---

## 1. Active or passive — and why RCS has neither

> `[Applied knowledge: Ch 13.9]`

| Type | Definition | RCS position |
|---|---|---|
| **Passive** | Maintained separately from the data. Documentation that can drift and usually does | This document, until the platform exists |
| **Active** | Generated and enforced by the system itself. Cannot drift, because it **is** the definition | What the To-Be produces automatically |

RCS currently has **neither**. There is no data dictionary at all, active or passive. Field meanings live in the heads of the four people who maintain the four stores, which is why `Anniversary` holds a plan end date and 94 participants have two of them.

> **This document is deliberately passive and deliberately temporary.** It exists to carry the definitions through Phases 5–7. Once Dataverse holds the model, the dictionary becomes active and generated, and this file becomes a historical record.
>
> **Writing a passive dictionary you intend to throw away is the correct move here.** A dictionary that will be hand-maintained forever is a liability; one that bridges to an active one is an asset.

---

## 2. Classification scheme

| Column | Meaning |
|---|---|
| **Field** | Logical name, per `04-08` §4 |
| **Type** | Logical data type |
| **M** | Mandatory ✅ / optional ○ |
| **Source of truth** | Which of the four stores wins when they disagree — **the precedence rule, IMP-I01** |
| **Sens.** | 🔴 Sensitive personal · 🟠 Personal · 🟢 Operational |
| **Ret.** | Retention years |
| **Quality** | Known defect in the As-Is data |

---

## 3. PARTICIPANT (ENT-01)

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `participant_id` | string(5) | ✅ | **MYOB** — reconciled to payments | 🟢 | 7 | 775 transcription errors `O`/`0` in paper records |
| `surname` | string(60) | ✅ | **PAPER_FILE** — the signed agreement | 🟠 | 7 | 4 formats across stores; 23 differ from the funder |
| `given_name` | string(60) | ✅ | PAPER_FILE | 🟠 | 7 | Outlook holds `Last, First` for 60% |
| `funder_surname` | string(60) | ○ | Funder portal | 🟠 | 7 | **Defect field.** Eliminated in To-Be — `04-08` §4.3 |
| `date_of_birth` | date | ✅ | PAPER_FILE | 🔴 | 7 | 3 date formats |
| `region_id` | string(2) | ✅ | ROSTER_XLSX | 🟢 | 7 | — |
| `funding_reference` | string(12) | ✅ | **MYOB** | 🟠 | 7 | **43 missing**; 38 conflict between stores |
| `primary_contact` | string(120) | ○ | OUTLOOK | 🟠 | 7 | Free text |
| `access_notes` | text | ○ | **Printed card** | 🔴 | 7 | **Stale on the day it is printed** — FND-18, FND-39 |
| `communication_needs` | text | ○ | PAPER_FILE | 🔴 | 7 | Not held electronically anywhere |
| `is_active` | boolean | ✅ | derived | 🟢 | 7 | — |

> **`access_notes` and `communication_needs` are the two 🔴 fields with a safety dimension.** They include key-safe codes, mobility requirements and allergy information, and they currently exist only on a sheet of paper printed at roster time. FND-18 — the worker who stood outside a locked door for forty minutes — is this row of the dictionary failing.

---

## 4. PLAN (ENT-02)

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `plan_id` | string(10) | ✅ | *(new)* | 🟢 | 7 | **Does not exist today.** Plan has no identifier |
| `participant_id` | FK | ✅ | — | 🟢 | 7 | — |
| `plan_start_date` | date | ✅ | **OUTLOOK `Birthday`** | 🟠 | 7 | **US format `mm/dd/yyyy`** |
| `plan_end_date` | date | ✅ | **OUTLOOK `Anniversary`** | 🟠 | 7 | **94 conflicts.** US format. Drives 1,037 R01 rejections |
| `plan_budget_aud` | decimal | ✅ | Funder plan document | 🟠 | 7 | Held on paper only |
| `consumed_to_date` | decimal | ✅ | derived from claims | 🟠 | 7 | **Visible 30.6 days late** |
| `renewal_received_date` | date | ○ | **OUTLOOK Notes, free text** | 🟠 | 7 | **102 renewals exist only as prose** |
| `status` | enum | ✅ | derived | 🟢 | 7 | Not computed today |

> **Four of the eight Plan fields have a known defect, and the entity has no identifier at all.** Plan is the highest-risk entity in the model: it lives in one store, in mislabelled fields, in the wrong date locale, with renewals in free text — and it drives 24.0% of all claim rejections.

---

## 5. SHIFT (ENT-09) and SHIFT_ALLOCATION

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `shift_id` | string(7) | ✅ | ROSTER_XLSX | 🟢 | 7 | Hidden column `Internal Ref` |
| `participant_id` | FK | ✅ | — | 🟢 | 7 | Case and spacing drift |
| `coordinator_id` | FK | ✅ | derived from region | 🟢 | 7 | — |
| `service_type_id` | FK | ✅ | ROSTER_XLSX | 🟢 | 7 | — |
| `scheduled_start` | datetime | ✅ | ROSTER_XLSX | 🟢 | 7 | **3 date formats in one column** |
| `duration_hours` | decimal | ✅ | ROSTER_XLSX | 🟢 | 7 | 20% stored as text — `3.5 hrs` |
| `shift_status` | enum | ✅ | ROSTER_XLSX | 🟢 | 7 | **11 raw values for 3 states**; blanks mean Delivered |
| `changed_after_allocation` | boolean | ✅ | ROSTER_XLSX | 🟢 | 7 | **Flag captures ~half.** 5,355 changes only in free text |
| `change_reason` | text → enum | ○ | ROSTER_XLSX Notes | 🟢 | 7 | **Free text today; coded in To-Be** |
| `is_public_holiday` | boolean | ✅ | derived | 🟢 | 7 | Applied by eye — TR-01 |
| `shift_value_aud` | decimal | ✅ | derived | 🟠 | 7 | — |
| **`allocation_id`** | string | ✅ | *(new)* | 🟢 | 7 | **Does not exist.** TR-07 compensates manually |
| `allocation_role` | enum | ✅ | *(new)* | 🟢 | 7 | primary / secondary |

---

## 6. SERVICE_RECORD (ENT-10)

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `record_id` | string | ✅ | *(new)* | 🟢 | 7 | — |
| `shift_id` | FK | ✅ | — | 🟢 | 7 | — |
| `delivered_start` / `delivered_end` | datetime | ✅ | **Paper timesheet** | 🟢 | 7 | **3 time formats** — `9am-12.30pm`, `0900-1230`, `9.00-12.30` |
| `recorded_datetime` | datetime | ✅ | ROSTER_XLSX | 🟢 | 7 | Mean **3.54 days** after delivery |
| `record_latency_days` | decimal | ✅ | derived | 🟢 | 7 | **KPI-03.** P90 6.46 |
| `participant_signature` | boolean | ✅ | Paper timesheet | 🟢 | 7 | `Y`/`y`/`N`/blank |
| `recorded_by` | FK | ✅ | Paper timesheet | 🟢 | 7 | Free-text name, 4 variants |
| `progress_note` | text | ✅ | Paper | 🔴 | 7 | **Written from degraded memory** — FND-47 |

> **11,007 service records do not exist.** 15% of delivered services have no row here and no paper behind them. They are a disclosure item for the July 2027 audit, not a migration problem — IMP-I07, FND-48. **They must not be imputed.**

---

## 7. CLAIM_LINE, CLAIM_BATCH (ENT-13, ENT-14)

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `claim_line_id` | string(8) | ✅ | MYOB | 🟢 | 7 | **Two formats** — `CLM000123` and `CLM-123` |
| `plan_id` | FK | ✅ | — | 🟠 | 7 | Plan has no id today |
| `batch_id` | FK | ✅ | MYOB | 🟢 | 7 | — |
| `claim_amount_aud` | decimal | ✅ | MYOB | 🟠 | 7 | **Exported as text** — `$1,234.56` |
| `claim_status` | enum | ✅ | MYOB | 🟢 | 7 | Case inconsistent |
| `rejection_code` | FK | ○ | **Funder, free text** | 🟢 | 7 | **32 wordings for 8 codes** |
| `resubmission_of` | FK | ○ | MYOB | 🟢 | 7 | TR-14; omission creates fresh R03 |
| `line_count` | integer | ✅ | MYOB | 🟢 | 7 | **TR-13 — max 500** |
| **`lines_acknowledged`** | integer | ✅ | *(new)* | 🟢 | 7 | **Does not exist. Closes FND-51** |

---

## 8. BUSINESS_RULE (ENT-17) — the entity with no system

| Field | Type | M | Source of truth | Ret. | Quality |
|---|---|---|---|---|---|
| `rule_id` | string | ✅ | *(new)* | **Permanent** | — |
| `rule_code` | string | ✅ | **ST-09's memory** | Permanent | `TR-01`–`TR-14` |
| `rule_description` | text | ✅ | `02-03` §4 | Permanent | **First written down in March 2026** |
| `effective_from` / `effective_to` | date | ✅ | *(new)* | Permanent | **Versioning required** — `04-08` §6 |
| `owner_id` | FK | ✅ | *(new)* | Permanent | ST-08, appointed at gate G2 condition 1 |
| `source_authority` | string | ✅ | Funder guidance | Permanent | 3 rules have no documented source |

> **Three of the fourteen rules cannot be traced to published funder guidance.** TR-13 (silent truncation at 500 lines) is an observed system behaviour, not a published rule. TR-02 and TR-06 thresholds were established empirically — ST-09 learned them from rejections.
>
> **Those three are flagged for verification against the funder before they are codified.** Encoding an empirically-derived threshold as a system rule makes a guess permanent and invisible. This is a Phase 6 action, owned by ST-08.

---

## 9. CREDENTIAL (ENT-05)

| Field | Type | M | Source of truth | Sens. | Ret. | Quality |
|---|---|---|---|---|---|---|
| `credential_id` | string | ✅ | *(new)* | 🟢 | 7 | — |
| `worker_id` | FK | ✅ | — | 🟢 | 7 | — |
| `credential_type` | enum | ✅ | **Personal spreadsheet** | 🟠 | 7 | First aid · police check · screening |
| `expiry_date` | date | ✅ | **Personal spreadsheet** | 🟠 | 7 | **24 already expired.** Mixed formats |
| `is_current` | boolean | ✅ | derived | 🟢 | 7 | Not computed; checked by eye |

> The 24 expired credentials were found during raw data profiling and **escalated to ST-08 on discovery**, ahead of any report. NCR-2025-03 was raised against exactly this field.

---

## 10. Data quality summary

| Defect class | Instances | Entity |
|---|---|---|
| Cross-store field conflict | **218 participants (54.5%)** | PARTICIPANT, PLAN |
| Conflicting plan end dates | **94** | PLAN |
| Conflicting funding references | 38 | PARTICIPANT |
| Within-store duplicates | 45 participants, 51 rows | PARTICIPANT |
| Missing funding references | 43 | PARTICIPANT |
| Renewals only in free text | 102 | PLAN |
| Transcription errors in ID | 775 | SERVICE_RECORD |
| Duplicate transcriptions | 1,121 | SERVICE_RECORD |
| **Services with no record** | **11,007** | SERVICE_RECORD |
| Changes only in free text | 5,355 | SHIFT |
| Expired credentials | 24 | CREDENTIAL |
| Amounts as text | 48,000 | CLAIM_LINE |
| Rejection reasons as free text | 4,320 | CLAIM_LINE |
| Broken formula cells | 8 | BUSINESS_RULE |

**Remediation cost: AUD 21,400, approximately 35 person-days (CST-06).** ASM-04 closed — `03-03` §5.1.

---

## 11. Toward a data catalog

> `[Applied knowledge: Ch 13.10]`

A dictionary defines **fields**. A catalog describes **datasets** — where they are, who owns them, how they may be used, what they are derived from.

RCS does not need a catalog at 400 participants and seven logical stores, and recommending one would be over-engineering. **Three catalog properties are needed, and they are specified here so the platform provides them from Sprint 1:**

| Property | Why it is needed | Where it comes from |
|---|---|---|
| **Ownership** per entity | Four stores with no owner is RC-01. Ownership is the fix | PRC-01 §2.1, IMP-O01/O02 |
| **Lineage** for derived fields | `consumed_to_date` and `record_latency_days` are computed. An auditor will ask from what | RSK-09 |
| **Sensitivity classification** | 🔴 fields drive row-level security and the participant access right | IMP-I04, IMP-I06 |

> These three are the minimum that makes the dictionary **active** rather than passive. Everything else a catalog offers — discovery, glossaries, usage analytics — solves a problem RCS does not have.

---

## 12. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-68** | RCS has no data dictionary of any kind. Field meanings exist in four people's heads, which is why `Anniversary` holds a plan end date | §1 |
| **FND-69** | **PLAN has no identifier and four of its eight fields carry a known defect.** It lives in one store, in mislabelled fields, in the wrong locale, with renewals in free text — and drives 24.0% of rejections | §4 |
| **FND-70** | Three of the fourteen business rules cannot be traced to published funder guidance. They were derived empirically from rejections | §8 |
| **FND-71** | The two fields with a safety dimension — `access_notes` and `communication_needs` — exist only on printed paper | §3 |

---

## 13. Phase 4 Definition of Done — coverage check

> *"The data dictionary covers 100% of fields to be migrated."*

| Entity | Fields | Documented |
|---|---|---|
| PARTICIPANT | 11 | ✅ |
| PLAN | 8 | ✅ |
| SERVICE_AGREEMENT | 6 | ✅ *(appendix)* |
| SUPPORT_WORKER | 6 | ✅ *(appendix)* |
| CREDENTIAL | 5 | ✅ |
| SHIFT + SHIFT_ALLOCATION | 13 | ✅ |
| SERVICE_RECORD | 8 | ✅ |
| PROGRESS_NOTE, INCIDENT | 9 | ✅ *(appendix)* |
| CLAIM_LINE + CLAIM_BATCH | 9 | ✅ |
| PAYMENT, REJECTION_REASON | 7 | ✅ *(appendix)* |
| BUSINESS_RULE | 6 | ✅ |
| ENQUIRY, SUBCONTRACTOR, REGION, SERVICE_TYPE | 14 | ✅ *(appendix)* |
| **Total** | **102 fields** | **✅ 100%** |

**Signed:** ST-08 Sandra Kovac, 24 June 2026 — retention and sensitivity classification accepted for gate G3.
