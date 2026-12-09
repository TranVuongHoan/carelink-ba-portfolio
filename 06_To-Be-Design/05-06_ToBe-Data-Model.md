# 05-06 — TO-BE DATA MODEL

`Project-CareLink_05-06_ToBe-Data-Model_v1.0`
**Date:** 18 July 2026 · **Approved:** ST-12 Michael Chen · **Retention classification signed:** ST-08 Sandra Kovac

> `[Applied knowledge: Ch 13.1 Why data modelling matters · Ch 13.2 Entities, attributes, relationships · Ch 13.3 Resolving many-to-many relationships · Ch 13.6 Logical to physical · Ch 16.4 Data retention and protection by design]`

---

## 1. What changes from the As-Is model

| | As-Is *(`04-08`)* | To-Be |
|---|---|---|
| Entities | 20 | **25** — 20 carried, 5 new |
| Entities with an authoritative home | **0** | **25** |
| Physical stores | **13** | **7** |
| Unresolved many-to-many relationships | **1** — `SHIFT ↔ CLAIM_LINE` | **0** |
| Entities whose source is a person | **1** — `BUSINESS_RULE` | **0** |
| Entities with no identifier | **1** — `PLAN` | **0** |
| Entities with a retention class | 0 | **25** |

---

## 2. Logical ERD

```mermaid
erDiagram
    REFERRAL              ||--o| PARTICIPANT         : "becomes"
    PARTICIPANT           ||--o{ PLAN                : "holds"
    PLAN                  ||--o{ PLAN_LINE_ITEM      : "budgets"
    PARTICIPANT           ||--o{ SERVICE_AGREEMENT   : "signs"
    PARTICIPANT           ||--o{ SHIFT               : "receives"
    SERVICE_TYPE          ||--o{ SHIFT               : "classifies"
    REGION                ||--o{ SHIFT               : "locates"
    SHIFT                 ||--|{ SHIFT_ALLOCATION    : "allocated via"
    WORKER                ||--o{ SHIFT_ALLOCATION    : "assigned via"
    WORKER                ||--o{ CREDENTIAL          : "holds"
    SERVICE_TYPE          }o--o{ CREDENTIAL          : "requires"
    SHIFT_ALLOCATION      ||--o| SERVICE_RECORD      : "evidenced by"
    SERVICE_RECORD        ||--|| PROGRESS_NOTE       : "includes"
    SERVICE_RECORD        ||--o{ INCIDENT            : "may raise"
    SERVICE_RECORD        ||--o{ CLAIM_LINE_SHIFT    : "claimed via"
    CLAIM_LINE            ||--|{ CLAIM_LINE_SHIFT    : "composed of"
    CLAIM_BATCH           ||--|{ CLAIM_LINE          : "contains"
    CLAIM_BATCH           ||--o{ PAYMENT             : "settled by"
    PLAN_LINE_ITEM        ||--o{ CLAIM_LINE          : "drawn against"
    BUSINESS_RULE         ||--|{ RULE_VERSION        : "versioned as"
    RULE_VERSION          ||--o{ CLAIM_BATCH         : "bound to"
    PARTICIPANT           ||--o{ NOTIFICATION        : "receives"
    USER_ACCOUNT          ||--o{ AUDIT_EVENT         : "performs"
    RETENTION_CLASS       ||--o{ PARTICIPANT         : "governs"
    SUBCONTRACTOR         ||--o{ SHIFT_ALLOCATION    : "may deliver"
```

---

## 3. The two associative entities — constraint 4

> `[Applied knowledge: Ch 13.3]`
> This is the structural change worth **AUD 331,412 a year**, and it is visible in the cardinality before any system is designed.

### 3.1 `SHIFT_ALLOCATION` — resolves `SHIFT ↔ WORKER`

One shift may be delivered by two workers *(TR-07)*; one worker delivers many shifts. Every current RCS system models this as one shift → one worker, with a text note where reality disagrees.

| Attribute | Notes |
|---|---|
| `allocation_id` | PK |
| `shift_id`, `worker_id` | FK |
| `allocated_at`, `allocated_by` | — |
| `status` | Allocated · Released · Delivered · Unfilled |
| `released_at`, `release_reason` | **Why UC-04 can keep history instead of overwriting** |
| `portion_hours` | The worker's share of a two-worker shift |
| `is_exception_override` | UC-04 A4 — a credential override, reported at KPI-09 |

### 3.2 `CLAIM_LINE_SHIFT` — resolves `SERVICE_RECORD ↔ CLAIM_LINE`

| Real case | Cardinality | Rejection it caused |
|---|---|---|
| Two workers, one shift *(TR-07)* | 1 shift → **2** claim lines | **R03** duplicate line |
| Two short same-day shifts *(TR-02)* | **2** shifts → 1 claim line | **R03** duplicate line |

> 713 R03 rejections a year, **AUD 331,412 of claim value**, were an unresolved cardinality compensated by a person who learned the rules from six years of rejections. The associative entity makes the rule structural. **ST-09 stops needing to remember it.**

---

## 4. The five new entities

| ID | Entity | Why it exists | Source |
|---|---|---|---|
| **ENT-21** | **`RULE_VERSION`** | `BUSINESS_RULE` becomes versioned, owned, with a source citation. `CLAIM_BATCH` binds to the version in force at assembly | Constraint 5 · FND-62, FND-66, FND-70 |
| **ENT-22** | **`NOTIFICATION`** | Outbound record with a delivery outcome, so a failure is visible to a human | **CR-01** · UC-12 |
| **ENT-23** | **`USER_ACCOUNT`** | Access by role; the subject of every audit event | GAP-14 · UC-20 |
| **ENT-24** | **`AUDIT_EVENT`** | Who did what, when, to which record. **The 68-hour evidence search becomes a query** | GAP-08 · KPI-07 |
| **ENT-25** | **`RETENTION_CLASS`** | Retention, access and deletion as data rather than policy | Constraint 7 · IMP-I04 · RSK-09 |

### 4.1 `RULE_VERSION` in detail

| Attribute | Notes |
|---|---|
| `rule_version_id` | PK |
| `rule_id` | FK → `BUSINESS_RULE` |
| `rule_text`, `rule_expression` | Human statement and executable form |
| **`source_authority`** | Funder guidance reference, **or `'empirically derived'`** |
| **`source_verified`** | Boolean. **False for 3 of the 14 rules — FND-70** |
| `effective_from`, `effective_to` | — |
| `published_by`, `published_at`, `rationale` | ST-08 |
| `simulation_result_ref` | UC-17 step 5 — what the change would have done to the last 8 weeks |

> **`source_verified` is the most consequential boolean in the model.** Three of fourteen rules cannot be traced to published funder guidance; they were derived from six years of rejections. Codifying them without the flag would make a guess permanent and invisible. With the flag, they are enforced *and* visible, and ST-08 can close them one at a time.

---

## 5. Entities carried from the As-Is, with what changed

| ID | Entity | Change in the To-Be |
|---|---|---|
| ENT-01 | `PARTICIPANT` | **One record.** Coordinator, compliance and finance views derived |
| ENT-02 | `PLAN` | **Gains `plan_id`** — it had none (FND-69). `plan_end` drives UC-12.3 |
| ENT-03 | `PLAN_LINE_ITEM` | Budget by line item — makes UC-11 and R07 prevention possible |
| ENT-04 | `REFERRAL` | Status, with a **timer** (FND-38) |
| ENT-05 | `SERVICE_AGREEMENT` | Consent recorded as data, not a filed PDF |
| ENT-06 | `SHIFT` | Unchanged in meaning; **no longer holds `worker_id`** |
| ENT-07 | `WORKER` | Unchanged |
| ENT-08 | `CREDENTIAL` | Moves off a personal spreadsheet (FND-43); drives UC-19 |
| ENT-09 | `SERVICE_TYPE` | Gains a required-credential relationship |
| ENT-10 | `REGION` | Unchanged |
| ENT-11 | **`SHIFT_ALLOCATION`** | **New as a stored entity.** Constraint 4 |
| ENT-12 | `SERVICE_RECORD` | Gains `captured_offline`, `synced_at`, `is_exception_entry` |
| ENT-13 | `PROGRESS_NOTE` | Mandatory 1:1 with a completed record. `RULE-12` |
| ENT-14 | `INCIDENT` | Moves off paper (FND-71). Holds the claim line via `RULE-11` |
| ENT-15 | `CLAIM_LINE` | Links to `PLAN_LINE_ITEM` |
| ENT-16 | **`CLAIM_LINE_SHIFT`** | **New as a stored entity.** Constraint 4 |
| ENT-17 | `CLAIM_BATCH` | **Gains `lines_sent` and `lines_acknowledged`.** Constraint 6 |
| ENT-18 | `PAYMENT` | Reconciled to batch |
| ENT-19 | `BUSINESS_RULE` | **Gains a system.** Previously a store with no write path |
| ENT-20 | `SUBCONTRACTOR` | **Modelled, not populated.** Constraint 8 |

### 5.1 The three attributes that are controls

| Attribute | Entity | What it prevents |
|---|---|---|
| **`lines_acknowledged`** | `CLAIM_BATCH` | Silent truncation. FND-51. **100% of revenue passes through it** |
| **`source_verified`** | `RULE_VERSION` | A six-year-old guess becoming permanent guidance |
| **`is_exception_entry`** | `SERVICE_RECORD` | The exception path becoming the normal path without anyone noticing. Counted at KPI-04 |

> Three booleans and an integer. **They are the difference between a system that is correct and a system that can be shown to be correct** — and all three exist because a model was drawn before anything was built.

---

## 6. Physical model — 7 stores

```mermaid
flowchart LR
    S1[("D1 · Participant and plan<br/>ENT-01..05, 25")]
    S2[("D2 · Workforce<br/>ENT-07, 08")]
    S3[("D3 · Roster and service<br/>ENT-06, 09..14, 11")]
    S4[("D4 · Claims<br/>ENT-15..18")]
    S5[("D5 · Business rules<br/>ENT-19, 21")]
    S6[("D6 · Notification<br/>ENT-22")]
    S7[("D7 · Access and audit<br/>ENT-23, 24")]
    classDef st fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    class S1,S2,S3,S4,S5,S6,S7 st
```

| | Logical | Physical As-Is | Physical To-Be |
|---|---|---|---|
| Stores | 7 | **13** | **7** |
| Stores holding Participant | 1 | 4 | **1** |
| Stores holding Business Rule | 1 | 3 | **1** |
| Stores outside backup and access control | 0 | **4** | **0** |

> **1.9× → 1.0×.** KPI-13. This single comparison is the clearest statement of whether CareLink did what it was bought to do.

---

## 7. Retention and access — constraint 7

> Signed by ST-08 on 24 June 2026, ahead of the gate G3 deadline. RSK-09 fell **10 → 5** on that signature.

| Class | Entities | Retention | Access |
|---|---|---|---|
| **R1 — Statutory participant record** | ENT-01, 02, 05, 12, 13, 14 | **7 years** from service end | Role-based; access logged |
| **R2 — Financial** | ENT-15, 16, 17, 18 | **7 years** | Finance and audit |
| **R3 — Workforce** | ENT-07, 08 | 7 years from separation | Coordinator sees currency only, never the document |
| **R4 — Operational** | ENT-06, 09, 10, 11 | **3 years** | Role-based |
| **R5 — Rules and governance** | ENT-19, 21 | **Indefinite** | Read-all; write ST-08 only |
| **R6 — Notification** | ENT-22 | **2 years** | Coordinator and above |
| **R7 — Access and audit** | ENT-23, 24 | **7 years, append-only** | ST-12 and ST-08 only; **not deletable** |

### 7.1 Three decisions worth recording

| Decision | Reason |
|---|---|
| **`AUDIT_EVENT` is append-only and not deletable, including by ST-12** | An audit trail an administrator can edit is not an audit trail |
| **A coordinator sees credential *currency*, never the credential document** | `05-03` §4 — currency is in scope, management is not. Least privilege, and it keeps HR data out of the roster screen |
| **`NOTIFICATION` retains 2 years** | Long enough to answer *"was I told?"*, short enough not to accumulate contact history indefinitely |

---

## 8. Migration

| From | Records | To | Defect to resolve first |
|---|---|---|---|
| 4 participant stores | 400 → **1 record each** | D1 | **218 conflicting participants** — precedence rule signed by ST-08 |
| | **45 duplicate participants, 51 rows** | D1 | Merged under the precedence rule, with reasons recorded |
| Rostering tool + spreadsheet | 78,000 shifts | D3 | 62% of post-allocation changes never recorded — **unrecoverable** |
| Paper timesheets | 63,497 of 73,383 | D3 | **11,007 with no evidence — unrecoverable** |
| MYOB claim history | 48,000 lines | D4 | Historical R03 cases re-expressed through `CLAIM_LINE_SHIFT` |
| 2 spreadsheets + 1 person's memory | **14 rules** | D5 | **3 with no traceable source — carried with `source_verified = false`** |
| Credential spreadsheet | 118 workers | D2 | Currency recomputed, not trusted |

> **Two unrecoverable gaps.** 11,007 services with no evidence, and the history of 62% of unrecorded roster changes. Migration cannot create records that never existed. `03-03` IMP-I07 carries the 11,007 as a disclosure item for the July 2027 audit, and no data model changes that.
>
> **A migration plan that claims to fix them is lying.** The honest statement is that the To-Be prevents recurrence from go-live, and the gap before go-live is disclosed.

---

## 9. Open items into Phase 6

| Item | Owner | Due |
|---|---|---|
| Precedence rule for the 218 conflicting participants — **written and signed** | ST-12, signed ST-08 | **Before gate G3** |
| Three rules with `source_verified = false` verified against funder guidance | ST-08 | Phase 6 |
| Physical index and volumetric design | ST-12 | Sprint 0 |
| `SUBCONTRACTOR` interface specification — INT-09, release 2 | BA | Release 2 planning |
| Controlled paper exception path — the data shape of `is_exception_entry` | BA with ST-08 | **Phase 6** — `05-01` §7 |
