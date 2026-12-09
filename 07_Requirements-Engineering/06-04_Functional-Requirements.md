# 06-04 — FUNCTIONAL REQUIREMENTS CATALOGUE

`Project-CareLink_06-04_Functional-Requirements_v1.0`
**Date:** 11 August 2026 · **118 requirements** · **110 release 1, 8 release 2**

> `[Applied knowledge: Ch 18.3 Writing a well-formed requirement · Ch 18.1 Requirements documentation · Ch 19.1 Testability · Ch 20.2 Traceability]`

---

## 0. How to read this catalogue

| Column | Meaning |
|---|---|
| **UC** | The use case this requirement realises — `05-04`/`05-05` |
| **BR** | The business requirement it serves — `06-03`. **Every row has one** |
| **P** | MoSCoW — `06-08` carries the effort weighting |
| **Spr** | Sprint 1–4, or **R2** for release 2 |
| **V** | Verification: **T** test · **N** negative test · **I** inspection · **D** demonstration · **M** measurement |

Every requirement is written as *the solution shall…* and states one testable behaviour. Where a row enforces one of the eight design constraints, the constraint number is bolded in the text.

---

## EP-01 — Participant and plan management · FR-001 to FR-016

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-001 | capture a referral against a single standard form regardless of the channel it arrived by | UC-01 | BR-11 | Must | 1 | T |
| FR-002 | identify a possible existing person on name, date of birth and funder reference before a new record is committed | UC-01 | BR-11 | Must | 1 | T |
| FR-003 | create **exactly one** participant record, with all other role views derived from it — **constraint 1** | UC-01 | BR-11 | **Must** | 1 | **N** |
| FR-004 | prevent a partial participant record from being committed if capture is interrupted | UC-01 | BR-11 | Must | 1 | N |
| FR-005 | record a merge of two participant records with a reason and an author, under the signed precedence rule | UC-01 A1 | BR-11 | Must | 1 | T |
| FR-006 | hold an incomplete referral in an *awaiting information* state without creating a participant | UC-01 A2 | BR-11 | Must | 1 | T |
| FR-007 | remind the referrer at 5 working days and escalate to the Service Delivery Manager at 10, without human action | UC-01 A2 | BR-11 | Must | 1 | T |
| FR-008 | record a plan with a unique identifier, start date, end date, funder reference and line-item budgets | UC-02 | BR-13 | **Must** | 1 | T |
| FR-009 | prevent a shift being allocated to a participant with no current plan — `RULE-02` | UC-02 | BR-13 | Must | 1 | N |
| FR-010 | recompute the plan budget position whenever a plan or a claim changes | UC-02, UC-11 | BR-13 | Must | 1 | T |
| FR-011 | record consent and service-agreement execution as data, with its date and author | UC-01 | BR-10 | Must | 1 | T |
| FR-012 | show current allocated-versus-available capacity for the participant's region at intake | UC-01 | BR-05 | Should | 1 | T |
| FR-013 | record a capacity decline with a reason and place the participant on a waiting register | UC-01 A3 | BR-11 | Should | 1 | T |
| FR-014 | record an ineligible referral with its reason and author, retaining it under its retention class | UC-01 E1 | BR-10 | Should | 1 | T |
| FR-015 | present a participant's plan, services, incidents and notifications as one view | UC-06, UC-18 | BR-07 | Should | 2 | D |
| FR-016 | allow a coordinator to annotate a participant record with support preferences that are not clinical | UC-06 | BR-18 | Could | 2 | T |

**16 requirements · Must 11 · Should 4 · Could 1**

---

## EP-02 — Rostering and allocation · FR-017 to FR-035

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-017 | pre-populate a new week's roster from the participant's established service pattern | UC-03 | BR-05 | Must | 1 | T |
| FR-018 | show, for each candidate worker, availability and credential status at the moment of allocation | UC-03 | BR-09 | Must | 1 | T |
| FR-019 | prevent allocation of a worker whose required credential expires before the shift date — `RULE-04` | UC-03, UC-19 | BR-09 | **Must** | 1 | **N** |
| FR-020 | prevent allocation that would breach the consecutive-shift maximum — `RULE-08` | UC-03 | BR-09 | Must | 1 | N |
| FR-021 | publish a roster so that every allocated worker can see their own shifts without a coordinator action | UC-03, UC-05 | BR-05 | Must | 1 | T |
| FR-022 | make a published roster readable by a worker with no connectivity | UC-05 | BR-18 | Must | 1 | T |
| FR-023 | identify shifts that remain uncovered after roster publication | UC-03 | BR-05 | Must | 1 | T |
| FR-024 | suggest available, credential-current workers for an uncovered shift | UC-03 A | BR-05 | Should | 1 | T |
| FR-025 | record a shift in an **Unfilled** state with a reason, counted at KPI-02 | UC-04 A2 | BR-05 | Must | 1 | T |
| FR-026 | notify a coordinator of unfilled shifts in time to act on them | UC-04 A2 | BR-05 | Should | 1 | T |
| FR-027 | flag a credential expiring within 30 days to the Quality & Compliance Officer | UC-19 | BR-09 | Should | 1 | T |
| FR-028 | not disclose a credential document to a coordinator — currency only | UC-19 | BR-10 | Could | 1 | I |
| FR-029 | record every allocation as a `SHIFT_ALLOCATION` row, so one shift may carry two workers — **constraint 4** | UC-04 | BR-11 | **Must** | 2 | T |
| FR-030 | retain a released allocation and its release reason rather than overwriting it | UC-04 | BR-11 | Must | 2 | T |
| FR-031 | release an allocation and set the shift to unfilled **in the same action** — **constraint 2** | UC-04 | BR-12 | **Must** | 2 | **N** |
| FR-032 | expose **no** interface path that changes a shift's allocation without persisting the change — **constraint 2** | UC-04 | BR-12 | **Must** | 2 | **N** |
| FR-033 | complete a credential and availability check on reallocation within one second | UC-04 | BR-09 | Must | 2 | M |
| FR-034 | state, for each worker excluded from a reallocation, the reason for the exclusion | UC-04 A1 | BR-05 | Should | 2 | T |
| FR-035 | permit a credential override only with a countersignature, recorded against the shift and reported at KPI-09 | UC-04 A4 | BR-09 | Must | 2 | T |

**19 requirements · Must 14 · Should 4 · Could 1**

> **FR-031 and FR-032 are the project.** They are the two requirements that make RC-02 structurally impossible rather than discouraged, and they carry BEN-01 (AUD 73,626/yr) between them. Both are verified by negative test, because *"the change is always recorded"* cannot be proven by exhibiting a case where it was.

---

## EP-03 — Field service recording · FR-036 to FR-057

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-036 | present a worker's shifts for the current day on opening, without navigation | UC-05 | BR-18 | Must | 2 | T |
| FR-037 | show the participant's current support information, as at the moment of opening | UC-06 | BR-18 | Must | 2 | T |
| FR-038 | record arrival at a shift in a single action | UC-07 | BR-18 | **Must** | 2 | M |
| FR-039 | record completion of a shift in a single action | UC-07 | BR-18 | **Must** | 2 | M |
| FR-040 | record actual start and end times, distinct from the scheduled times | UC-07 | BR-06 | Must | 2 | T |
| FR-041 | record the service type delivered against the service type rostered | UC-07 | BR-06 | Must | 2 | T |
| FR-042 | route a delivered duration outside tolerance to the coordinator — `RULE-09` | UC-07 A2 | BR-06 | Must | 2 | T |
| FR-043 | require a progress note before a service record can be completed — `RULE-12` | UC-08 | BR-06 | **Must** | 2 | **N** |
| FR-044 | offer structured prompts for the progress note rather than an empty field | UC-08 | BR-18 | Should | 2 | D |
| FR-045 | record a participant or representative confirmation that the service occurred | UC-07 | BR-06 | Should | 2 | T |
| FR-046 | record a non-delivery with its reason, and apply `RULE-07` to its billability | UC-07 A3 | BR-04 | Must | 2 | T |
| FR-047 | allow each of two workers on one shift to record their own portion against their own allocation | UC-07 A4 | BR-11 | Must | 2 | T |
| FR-048 | record an incident within the shift, at the point after service delivery — `RULE-11` | UC-09 | BR-08 | **Must** | 2 | T |
| FR-049 | hold the claim line for any shift carrying an open incident — `RULE-11` | UC-09 | BR-08 | Must | 3 | T |
| FR-050 | allow a worker to report a shift change that reaches the coordinator without a telephone call | UC-10 | BR-05 | Must | 2 | T |
| FR-051 | permit an amendment within the correction window, retaining the original — `RULE-10` | UC-07 A5 | BR-06 | Must | 2 | T |
| FR-052 | capture a complete service record with no connectivity for the duration of a shift — **constraint 3** | UC-07 A1 | BR-06 | **Must** | 2 | **T** |
| FR-053 | synchronise a locally captured record automatically on reconnection, with no user action | UC-07 A1 | BR-06 | Must | 2 | T |
| FR-054 | key each uploaded record on a client-generated identifier so that a retry cannot create a second record | UC-07 A1 | BR-11 | **Must** | 2 | **N** |
| FR-055 | display the state of each record to the worker — captured, not yet sent, sent, confirmed | UC-07 | BR-18 | Must | 2 | T |
| FR-056 | escalate a record unsynchronised for more than 48 hours to the coordinator and to IT | UC-07 E2 | BR-06 | Should | 3 | T |
| FR-057 | record an entry made through the controlled paper exception path as `is_exception_entry`, counted at KPI-04 | UC-07 E1 | BR-06 | Should | 3 | T |

**22 requirements · Must 18 · Should 4 · Could 0**

> The highest Must proportion of any epic, and the reason is BO-02. **Every requirement in this epic that is not Must is a convenience; every one that is Must is either a registration condition or the thing BEN-03 is made of.**

> **FR-054 is the single highest-consequence line in this catalogue.** Without an idempotency key, a retry under poor connectivity creates duplicate service records, then duplicate claim lines, then R03 rejections — rebuilding the exact defect the project exists to remove, inside the new system, in its most expensive form. `05-07` §4 states it as the control; this is where it becomes testable.

---

## EP-04 — Claim preparation and submission · FR-058 to FR-078

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-058 | assemble a claim batch from completed service records with no manual re-keying | UC-13 | BR-01 | **Must** | 3 | T |
| FR-059 | bind a batch to the rule-set version in force at assembly | UC-14 E2 | BR-14 | Must | 3 | T |
| FR-060 | apply every rule in the bound version to every candidate line before submission | UC-14 | BR-02 | **Must** | 3 | T |
| FR-061 | relate claim lines to service records through `CLAIM_LINE_SHIFT`, supporting many-to-many — **constraint 4** | UC-14 | BR-11 | **Must** | 3 | T |
| FR-062 | merge two short same-day shifts for the same participant and service type into one line — `RULE-15` | UC-14 | BR-02 | Must | 3 | T |
| FR-063 | produce two claim lines where two workers delivered one shift — `RULE-16` | UC-14 | BR-02 | Must | 3 | T |
| FR-064 | mark each line as passed, failed with a named rule and reason, or held | UC-14 | BR-02 | **Must** | 3 | T |
| FR-065 | fail a line that cannot be evaluated for missing data, rather than passing it | UC-14 E1 | BR-02 | **Must** | 3 | **N** |
| FR-066 | present the exception list grouped by rule, ordered by claim value | UC-14 | BR-02 | Should | 3 | T |
| FR-067 | record the resolution and reason for each exception a user clears | UC-14 | BR-02 | Must | 3 | T |
| FR-068 | route a participant exceeding AUD 2,000 in one week to the Service Delivery Manager — `RULE-05` | UC-14 A1 | BR-02 | Must | 3 | T |
| FR-069 | report separately any line failing a rule whose `source_verified` is false | UC-14 A4 | BR-14 | Must | 3 | T |
| FR-070 | halt and escalate a batch where validation would reject more than 10% of lines | UC-14 E3 | BR-02 | Must | 3 | T |
| FR-071 | prevent submission of a batch containing any line not in a passed state | UC-15 | BR-02 | **Must** | 3 | **N** |
| FR-072 | allow a failed batch to be corrected and re-validated without re-keying any line | UC-14 | BR-01 | Must | 3 | T |
| FR-073 | split a batch automatically at the funder's 500-line limit, recording the split — `RULE-13` | UC-15 | BR-03 | **Must** | 3 | T |
| FR-074 | compare `lines_sent` against `lines_acknowledged` for every sub-batch — **constraint 6** | UC-15 | BR-03 | **Must** | 3 | **N** |
| FR-075 | raise an alert naming the specific unacknowledged lines where the two differ | UC-15 E1 | BR-03 | **Must** | 3 | **N** |
| FR-076 | keep a batch open until acknowledgement is complete, and escalate at 48 hours | UC-15 E2 | BR-03 | Must | 4 | T |
| FR-077 | map an incoming rejection to its code automatically, routing R01–R05 to remediation and R06–R08 to a person | UC-16 | BR-02 | Should | 4 | T |
| FR-078 | reconcile a remittance against the batch and lines it settles | UC-15 | BR-01 | Should | 4 | T |

**21 requirements · Must 18 · Should 3 · Could 0**

> **FR-074 and FR-075 are the two smallest requirements in the catalogue and the only ones that cannot be descoped.** 100% of RCS revenue passes through them. The As-Is had no equivalent, which is why FND-51's history is unrecoverable — nobody knows how often a batch was silently truncated, and nobody ever will.

---

## EP-05 — Business rule management · FR-079 to FR-089

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-079 | store every business rule as a record with text, an executable expression, and an owner — **constraint 5** | UC-17 | BR-14 | **Must** | 3 | I |
| FR-080 | version every rule, retaining prior versions as queryable | UC-17 | BR-14 | **Must** | 3 | T |
| FR-081 | record for each version: author, effective date, rationale, `source_authority` and `source_verified` | UC-17 | BR-14 | **Must** | 3 | T |
| FR-082 | allow a rule change to take effect with no software deployment — **constraint 5** | UC-17 | BR-15 | **Must** | 3 | **D** |
| FR-083 | restrict rule publication to the Quality & Compliance Officer role | UC-17 | BR-14 | Must | 3 | T |
| FR-084 | allow the Finance Officer to propose a rule change without being able to publish it | UC-17 | BR-16 | Should | 4 | T |
| FR-085 | simulate a proposed rule against the preceding eight weeks of claim lines and report what would change | UC-17 | BR-15 | **Must** | 3 | T |
| FR-086 | require a second authorisation where a simulation shows more than 5% of lines affected | UC-17 E1 | BR-15 | Should | 4 | T |
| FR-087 | block publication of a rule that conflicts with an existing published rule | UC-17 E3 | BR-14 | Must | 3 | N |
| FR-088 | hold the funder interface format as configuration rather than code | UC-15, UC-17 | BR-15 | Should | 4 | I |
| FR-089 | report all rules whose `source_verified` is false until each is closed | UC-17 E2 | BR-14 | Could | 4 | T |

**11 requirements · Must 7 · Should 3 · Could 1**

> **FR-082's verification is a demonstration, deliberately.** The acceptance test is ST-08 changing a rule, in a room, **with no developer present.** A unit test proving a configuration table is writable does not establish that a Quality & Compliance Officer can use it — and RSK-17 at 16 was about the organisation's ability to respond, not the database schema's.

---

## EP-06 — Participant notification · FR-090 to FR-096

*Scope set by `CR-01`. Outbound only; no participant account in release 1.*

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-090 | notify a participant that a service occurred, within 15 minutes of the record completing | UC-12.1 | BR-17 | Must | 1 | T |
| FR-091 | notify a participant of their plan balance monthly, and on crossing 75% and 90% of plan value | UC-12.2 | BR-17 | Must | 1 | T |
| FR-092 | warn of plan expiry at six, three and one weeks before the plan end date | UC-12.3 | BR-17 | **Must** | 1 | T |
| FR-093 | send the plan-expiry warning to the participant **and** to the coordinator in the same action | UC-12.3 | BR-13 | **Must** | 1 | T |
| FR-094 | record the delivery outcome of every notification and raise a human-visible action on failure | UC-12 E1/E2 | BR-17 | Must | 1 | T |
| FR-095 | honour an opt-out per channel and per notification type, while continuing to alert the coordinator | UC-12 E3 | BR-17 | Should | 3 | T |
| FR-096 | route an inbound reply to a notification to a person, not to a no-reply address | UC-12 E4 | BR-17 | Should | 3 | **T** |

**7 requirements · Must 5 · Should 2 · Could 0**

> **FR-096 exists because of FND-16**, where the focus group's condition for accepting any participant-facing channel was that a human remains reachable at every point. A no-reply number would satisfy the notification requirement and breach the condition that made it acceptable — so the acceptance criterion is *a reply reaches a person*, verified by test, not by configuration review.

---

## EP-07 — Reporting and performance measurement · FR-097 to FR-103

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-097 | compute all fourteen KPIs from CareLink data alone, with no external assembly | UC-21 | BR-07 | **Must** | 4 | T |
| FR-098 | report record latency and the proportion recorded within 24 hours, by region and by worker cohort | UC-21 | BR-06 | Must | 4 | T |
| FR-099 | report claim rejection rate by code and by claim value | UC-21 | BR-02 | Should | 4 | T |
| FR-100 | report unfilled shifts and shifts changed after allocation | UC-21 | BR-05 | Should | 4 | T |
| FR-101 | report exception entries and credential overrides separately from normal activity | UC-21 | BR-09 | Should | 4 | T |
| FR-102 | allow a report to be exported for the Board pack without manual reformatting | UC-21 | BR-07 | Could | 4 | T |
| FR-103 | allow a management user to define an additional operational report without a software change | UC-21 | BR-07 | Could | 4 | D |

**7 requirements · Must 2 · Should 3 · Could 2**

> **Reporting is Sprint 4 on purpose**, and it was conflict 4 at `06-02` §4. A dashboard built over partially migrated data reports the migration, not the business — and the first thing management would have seen is an artefact of incomplete capture, at exactly the moment the organisation is most sensitive to being measured *(`05-02` §5, last row)*.

---

## EP-08 — Access, audit, retention and migration · FR-104 to FR-110

| ID | The solution shall… | UC | BR | P | Spr | V |
|---|---|---|---|---|---|---|
| FR-104 | grant access by role, with no user holding more than their role requires — **constraint 7** | UC-20 | BR-10 | **Must** | 1 | T |
| FR-105 | log every access to a participant record, with user, timestamp and record | UC-18, UC-20 | BR-10 | **Must** | 1 | T |
| FR-106 | hold the audit log append-only, not deletable by **any** role including administrators — **constraint 7** | UC-20 | BR-10 | **Must** | 4 | **N** |
| FR-107 | enforce retention and deletion per the seven signed `RETENTION_CLASS` definitions — **constraint 7** | UC-20 | BR-10 | Must | 4 | T |
| FR-108 | retrieve the complete evidence set for a named participant over a stated period within four hours | UC-18 | BR-07 | Must | 4 | M |
| FR-109 | migrate the 218 conflicting participant records under the signed precedence rule, recording each decision | — | BR-11 | Must | 4 | T |
| FR-110 | carry the `SUBCONTRACTOR` entity and the INT-09 interface shape unpopulated — **constraint 8** | UC-22 | BR-04 | Should | 4 | I |

**7 requirements · Must 6 · Should 1 · Could 0**

> **FR-106 is append-only including for administrators**, and ST-12 agreed to the restriction on his own role. An audit trail an administrator can edit is not an audit trail, and the person who proposed the constraint being the person it binds is the reason it will survive contract negotiation.

---

## EP-09 — Release 2 · FR-111 to FR-118

*Classified **Won't** for release 1. Recorded, scoped and named — not forgotten.*

| ID | The solution shall… | UC | BR | P | Release | Why deferred |
|---|---|---|---|---|---|---|
| FR-111 | accept a service record from a subcontractor through INT-09 | UC-22 | BR-04 | **Won't** | 2 | DEC-05 · RSK-13 stays at full score |
| FR-112 | apply the same validation to a subcontractor record as to an internal one | UC-22 | BR-02 | **Won't** | 2 | Depends on FR-111 |
| FR-113 | reconcile subcontractor records against the shifts they claim to cover | UC-22 | BR-04 | **Won't** | 2 | Depends on FR-111 |
| FR-114 | authenticate a participant or nominated representative | UC-23 | BR-17 | **Won't** | 2 | DEC-05 — portal deferred |
| FR-115 | show a participant their own service history | UC-23 | BR-17 | **Won't** | 2 | Card sort rank 7 |
| FR-116 | show a participant their upcoming shifts and who is attending | UC-23 | BR-17 | **Won't** | 2 | Card sort ranks 3 and 4 |
| FR-117 | allow a participant to request a booking change | UC-24 | BR-17 | **Won't** | 2 | Card sort rank 6 |
| FR-118 | record and route a participant's feedback or complaint | UC-24 | BR-17 | **Won't** | 2 | Not prioritised at `05-00` |

**8 requirements · all Won't for release 1**

> **FR-116 is card sort ranks 3 and 4 — both 7 of 9 essential — and it is still deferred.** `05-00` found the top three needs are met by notification; ranks 3 and 4 are not, and they genuinely need a channel. That is an honest residual: three of the seven things participants said were essential are addressed in release 1, and two more require the portal that DEC-05 deferred.
>
> This is what `05-02` §2.1's *"1 gap partially closed"* means in concrete terms, and the Advisory Group was told so in the room.

---

## Summary and reconciliation

| Epic | FR | Must | Should | Could | Won't |
|---|---|---|---|---|---|
| EP-01 Participant and plan | 16 | 11 | 4 | 1 | — |
| EP-02 Rostering and allocation | 19 | 14 | 4 | 1 | — |
| EP-03 Field service recording | 22 | 18 | 4 | — | — |
| EP-04 Claims | 21 | 18 | 3 | — | — |
| EP-05 Business rule management | 11 | 7 | 3 | 1 | — |
| EP-06 Participant notification | 7 | 5 | 2 | — | — |
| EP-07 Reporting | 7 | 2 | 3 | 2 | — |
| EP-08 Access, audit, retention, migration | 7 | 6 | 1 | — | — |
| EP-09 Release 2 | 8 | — | — | — | **8** |
| | **118** | **81** | **24** | **5** | **8** |

> **81 of 110 release-1 requirements are Must — 73.6% by count.** That is above the discipline `06-01` §6.1 sets, and it needs an answer rather than a rounding.
>
> **The MoSCoW cap is on effort, not count,** and `06-08` §3 shows Must at **58.2% of release-1 effort**. The gap between the two figures is structural: the constraint-enforcing requirements are numerous and individually small — FR-031, FR-032, FR-065, FR-071, FR-074, FR-075, FR-106 are each a few days, and each one is either a registration condition or the mechanism a benefit line is made of.
>
> **Nine requirements were re-rated from Must to Should during analysis** to reach that figure: FR-012, FR-013, FR-014, FR-024, FR-026, FR-027, FR-034, FR-044, FR-066. Each failed all three tests at `06-01` §6.1 — no breach without it, no benefit line dependent on it, no design constraint unmet. **The count is high because this solution is mostly controls. The effort cap is what stops that being an excuse.**

### Sprint distribution — release 1

| Sprint | FR | Focus |
|---|---|---|
| **1** | **31** | Single participant record · roster build · **notification incl. plan expiry** · access control |
| **2** | **30** | Reallocation forcing function · **field capture and offline sync** |
| **3** | **27** | Claim validation · reconciliation · rule engine |
| **4** | **22** | Reporting · audit and retention · migration cutover |
| | **110** | |

### Verification method mix

| Method | Count | Note |
|---|---|---|
| Test | 88 | — |
| **Negative test** | **12** | The constraint-2, constraint-6 and fail-closed requirements |
| Measurement | 6 | Capture speed, check latency, evidence retrieval |
| Demonstration | 5 | Including **FR-082 — ST-08 changes a rule unaided** |
| Inspection | 7 | Schema and configuration shape |

> **Two things in this catalogue would survive a hostile review, and they are both small.**
>
> The twelve negative tests, because they are the only way to verify an absence — no path that skips the record, no line that passes unevaluated, no batch that closes unreconciled, no administrator who can edit the audit log.
>
> And **FR-054**, the idempotency key, because it is the one requirement whose omission would reproduce the problem the project was funded to solve, in the new system, at greater cost.
