# 06-07 — EPICS AND USER STORIES

`Project-CareLink_06-07_Epics-and-User-Stories_v1.0`
**Date:** 19 August 2026 · **9 epics · 96 user stories · 509 release-1 story points**

> `[Applied knowledge: Ch 21.2 Epics and user stories · Ch 21.3 INVEST · Ch 21.4 Acceptance criteria and the definition of ready · Ch 18.4 MoSCoW in an agile delivery]`

---

## 1. Why both a requirements catalogue and a backlog

`06-04` is the contractual statement of what the solution must do. This is the **delivery** view — the same scope, cut into increments a sprint can complete and a user can accept.

| | `06-04` FR catalogue | `06-07` backlog |
|---|---|---|
| Written for | The contract, the traceability matrix, gate G3 | The sprint, the developer, the demo |
| Unit | One testable system behaviour | One increment of user-visible value |
| Survives change how | Via `CR-xx` against the baseline | Re-estimated and re-ordered freely within the baseline |
| Count | 118 | 96 |

> **This is not duplication, and keeping both is a deliberate cost.** `03-02` chose OPT-03 — buy the platform, configure the process — with a delivery partner. A fixed baseline is what the partner is contracted against; a backlog is what the partner's team actually works from. Having only a backlog would leave nothing to hold the contract to; having only a catalogue would mean writing stories inside the sprint, which is where acceptance criteria get invented by whoever is nearest.
>
> The mapping between them is in `06-09` and it is **many-to-many**: some FRs span several stories, some stories satisfy several FRs.

---

## 2. INVEST applied

> `[Applied knowledge: Ch 21.3]`

| Letter | How it was tested on this backlog | Where it was hard |
|---|---|---|
| **I**ndependent | Each story deliverable without another in the same sprint | **`US-033` offline capture cannot precede `US-030` online capture.** Dependency declared rather than pretended away |
| **N**egotiable | The story states the need; the screen design is Phase 7 | — |
| **V**aluable | Every story names the role that benefits | 6 stories failed this and were merged — §6 |
| **E**stimable | Estimated by the team in planning poker | 4 spikes raised where it was not — §5 |
| **S**mall | ≤ 13 points; anything larger split | **`US-046` claim validation came in at 34 and was split into five** |
| **T**estable | Acceptance criteria written before estimation | **No story enters a sprint without them** — §4 |

---

## 3. The nine epics

| ID | Epic | FR | US | Points | Sprint | Benefit |
|---|---|---|---|---|---|---|
| **EP-01** | Participant and plan management | 16 | 12 | 58 | 1–2 | Enables all |
| **EP-02** | Rostering and allocation | 19 | 15 | 84 | 1–2 | **BEN-01** 73,626 |
| **EP-03** | Field service recording | 22 | 18 | **109** | 2–3 | **BEN-03** 38,502 |
| **EP-04** | Claim preparation and submission | 21 | 16 | 97 | 3–4 | **BEN-02** 142,308 |
| **EP-05** | Business rule management | 11 | 8 | 53 | 3–4 | Enables BEN-02 |
| **EP-06** | Participant notification | 7 | 7 | 29 | 1, 3 | **BEN-05** 4,789 |
| **EP-07** | Reporting and performance measurement | 7 | 7 | 34 | 4 | **BEN-06** non-cash |
| **EP-08** | Access, audit, retention and migration | 7 | 8 | 45 | 1, 4 | **BEN-04** 7,840 |
| | **Release 1** | **110** | **91** | **509** | | **267,065** |
| **EP-09** | Release 2 — subcontractors and participant channel | 8 | 5 | 63 | **R2** | Release 2 |
| | **Total** | **118** | **96** | **572** | | |

### 3.1 Sprint load

| Sprint | Points | Note |
|---|---|---|
| **1** | **139** | Single record, roster build, notification, access control |
| **2** | **140** | **Field capture and offline sync** — the heaviest technical sprint |
| **3** | **148** | Claim validation, reconciliation, rule engine |
| **4** | **82** | Reporting, audit, retention, **migration cutover** |
| | **509** | |

> **Sprint 4 is deliberately 45% lighter.** It carries the migration cutover, the 218-record reconciliation, UAT preparation and the Phase 8 handover — work that consumes calendar and people without producing story points. Loading it like Sprint 3 is how a project arrives at go-live with a tested system and untested data.

---

## 4. The backlog

### EP-01 — Participant and plan management · US-001 to US-012

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-001 | As a **coordinator** I want to capture a referral on one form whatever channel it came by, so that nothing is lost in a translation between formats | 001 | 5 | 1 |
| US-002 | As a **coordinator** I want to be warned of a possible existing person before I create a record, so that I do not create the 46th duplicate | 002 | 5 | 1 |
| US-003 | As a **coordinator** I want a participant to exist once, so that nobody downstream sees a different answer from mine | 003, 004 | **8** | 1 |
| US-004 | As a **compliance officer** I want a record merge to carry a reason and an author, so that a later audit can see why two became one | 005 | 3 | 1 |
| US-005 | As a **coordinator** I want an incomplete referral to wait without becoming a participant, so that half-finished intakes do not pollute the roster | 006 | 3 | 1 |
| US-006 | As a **service delivery manager** I want a stalled referral escalated to me automatically, so that a family is not waiting on a chase nobody owns | 007 | 5 | 1 |
| US-007 | As a **coordinator** I want a plan recorded with its own identifier and line-item budgets, so that a plan is a thing and not a cell in a spreadsheet | 008 | **8** | 1 |
| US-008 | As a **coordinator** I want allocation blocked where no current plan exists, so that I cannot create an R01 rejection by accident | 009 | 5 | 1 |
| US-009 | As a **finance officer** I want plan balance recomputed on every change, so that the figure I quote is the figure that is true | 010 | 5 | 1 |
| US-010 | As a **compliance officer** I want consent recorded as data with its date, so that I can answer the question without opening a filing cabinet | 011 | 3 | 1 |
| US-011 | As a **coordinator** I want to see regional capacity at intake, so that I am not accepting a referral I cannot staff | 012, 013 | 5 | 1 |
| US-012 | As a **support worker** I want one view of a participant's plan, services and preferences, so that I arrive knowing what I need to know | 015, 016 | 3 | 2 |

**12 stories · 58 points**

### EP-02 — Rostering and allocation · US-013 to US-027

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-013 | As a **coordinator** I want next week pre-populated from the service pattern, so that I start from 90% done | 017 | **8** | 1 |
| US-014 | As a **coordinator** I want availability and credential status shown as I allocate, so that I am not checking a second spreadsheet | 018 | 5 | 1 |
| US-015 | As a **compliance officer** I want allocation to an expired credential to be impossible, so that currency is a property of the system and not of somebody's diligence | 019 | **8** | 1 |
| US-016 | As a **coordinator** I want the consecutive-shift limit enforced, so that I do not breach workforce policy while solving a coverage problem | 020 | 3 | 1 |
| US-017 | As a **support worker** I want to see my own shifts without being sent a printout, so that Wednesday's paper stops being the only truth I have | 021 | 5 | 1 |
| US-018 | As a **regional support worker** I want my roster readable with no signal, so that the 54.2% of shifts where I have none are not a problem | 022 | 5 | 1 |
| US-019 | As a **coordinator** I want uncovered shifts identified after publication, so that a gap is a state and not an absence | 023 | 3 | 1 |
| US-020 | As a **coordinator** I want suggestions of available credential-current workers, so that filling a gap is a selection rather than a search | 024 | 5 | 1 |
| US-021 | As a **service delivery manager** I want unfilled shifts counted and reported, so that KPI-02 measures something that exists | 025, 026 | 3 | 1 |
| US-022 | As a **compliance officer** I want a credential expiring in 30 days flagged, so that renewal happens before it becomes a coverage crisis | 027, 028 | 3 | 1 |
| US-023 | As a **coordinator** I want every allocation recorded so one shift can carry two workers, so that the reality of a double-up is expressible | 029 | **8** | 2 |
| US-024 | As a **compliance officer** I want a released allocation retained with its reason, so that history survives a reallocation | 030 | 5 | 2 |
| US-025 | As a **coordinator** I want releasing a shift and marking it unfilled to be **one** action, so that there is no second step for me to forget | 031, 032 | **13** | 2 |
| US-026 | As a **coordinator** I want the credential check on reallocation to be instant, so that doing it properly is not slower than not doing it | 033, 034 | 5 | 2 |
| US-027 | As a **compliance officer** I want an override to need a countersignature and appear in a report, so that exceptions are visible rather than private | 035 | 5 | 2 |

**15 stories · 76 points**

> **`US-025` is the most valuable story in the backlog**, and at 13 points it is also the largest single one kept unsplit. Splitting it would allow the release of a version in which the two halves are separate — which is the As-Is. It is estimated as one story because it only has value as one.

### EP-03 — Field service recording · US-028 to US-045

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-028 | As a **support worker** I want today's shifts on opening, so that the app costs me no navigation before it costs me no time | 036 | 5 | 2 |
| US-029 | As a **support worker** I want the participant's current information, so that I am not working from a printout made last Wednesday | 037 | 5 | 2 |
| US-030 | As a **support worker** I want to record arrival in one tap, so that starting a shift is faster than signing a sheet | 038 | **8** | 2 |
| US-031 | As a **support worker** I want to record completion in one tap, so that finishing a shift costs me nothing | 039 | 5 | 2 |
| US-032 | As a **coordinator** I want actual times recorded distinctly from scheduled, so that variance is a fact and not an inference | 040, 041 | 5 | 2 |
| US-033 | As a **regional support worker** I want to capture a whole shift with no signal, so that my working conditions are not a data quality problem | 052 | **13** | 2 |
| US-034 | As a **regional support worker** I want my records to send themselves when signal returns, so that I am not chasing a sync | 053 | **8** | 2 |
| US-035 | As a **compliance officer** I want each upload keyed so a retry cannot duplicate it, so that poor connectivity does not create phantom services | 054 | **8** | 2 |
| US-036 | As a **support worker** I want to see whether a record arrived, so that I stop wondering | 055 | 5 | 2 |
| US-037 | As a **compliance officer** I want a progress note required before completion, so that a service without evidence cannot be claimed | 043 | 5 | 2 |
| US-038 | As a **support worker** I want prompts rather than a blank box, so that writing a good note is the easy path | 044 | 5 | 2 |
| US-039 | As a **participant** I want to confirm the service happened, so that the record is not only the provider's account of it | 045 | 3 | 2 |
| US-040 | As a **coordinator** I want a duration outside tolerance routed to me, so that I see variance before finance does | 042 | 3 | 2 |
| US-041 | As a **coordinator** I want a non-delivery recorded with its reason, so that a visit that did not happen is still a fact | 046 | 5 | 2 |
| US-042 | As a **support worker** I want to record only my own portion of a shared shift, so that two of us do not produce one confused record | 047 | 5 | 2 |
| US-043 | As a **support worker** I want to record an incident in the shift, so that a safety matter is not written from memory on Sunday | 048, 049 | **8** | 2 |
| US-044 | As a **support worker** I want to report a shift change without telephoning, so that the message and the record are the same act | 050 | 5 | 2 |
| US-045 | As a **compliance officer** I want amendments to retain the original and exception entries to be flagged, so that the exception path is measurable | 051, 056, 057 | **8** | 3 |

**18 stories · 112 points — the largest epic**

### EP-04 — Claim preparation and submission · US-046 to US-061

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-046 | As a **finance officer** I want a batch assembled from service records with no re-keying, so that four transcription steps stop existing | 058 | **8** | 3 |
| US-047 | As a **compliance officer** I want a batch bound to a rule version, so that a past batch can be explained by the rules in force then | 059 | 5 | 3 |
| US-048 | As a **finance officer** I want every line checked against every rule before submission, so that I find the problem before the funder does | 060 | **13** | 3 |
| US-049 | As a **finance officer** I want shifts and claim lines related many-to-many, so that the rules I have carried in my head become the system's | 061 | **8** | 3 |
| US-050 | As a **finance officer** I want short same-day shifts merged into one line, so that `RULE-15` stops being something I remember | 062 | 5 | 3 |
| US-051 | As a **finance officer** I want two workers on one shift to produce two lines, so that `RULE-16` stops being something I remember | 063 | 5 | 3 |
| US-052 | As a **finance officer** I want each line marked passed, failed with a named rule, or held, so that no line is in a state I cannot explain | 064 | 5 | 3 |
| US-053 | As a **compliance officer** I want a line with missing data to fail rather than pass, so that absence is never read as compliance | 065 | 5 | 3 |
| US-054 | As a **finance officer** I want exceptions grouped by rule and ordered by value, so that I work the expensive ones first | 066 | 3 | 3 |
| US-055 | As a **compliance officer** I want every exception resolution to carry a reason, so that a pattern of overrides is visible | 067 | 3 | 3 |
| US-056 | As a **service delivery manager** I want participants over the weekly threshold routed to me, so that `RULE-05` is applied as written rather than as remembered | 068 | 3 | 3 |
| US-057 | As a **compliance officer** I want lines failing an unverified rule reported separately, so that a guess is never invisible | 069 | 3 | 3 |
| US-058 | As a **CFO** I want a batch rejecting over 10% halted and escalated, so that a rule or data change is caught in hours not weeks | 070 | 5 | 3 |
| US-059 | As a **finance officer** I want submission blocked unless every line has passed, and correction without re-keying, so that fixing a batch is not rebuilding it | 071, 072 | 5 | 3 |
| US-060 | As a **CFO** I want the batch split at 500 and **sent compared against acknowledged**, so that we can never again lose claims without knowing | 073, 074, 075 | **13** | 3 |
| US-061 | As a **finance officer** I want unacknowledged batches escalated, rejections auto-coded and remittances reconciled, so that the cycle closes | 076, 077, 078 | **8** | 4 |

**16 stories · 96 points**

### EP-05 — Business rule management · US-062 to US-069

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-062 | As a **compliance officer** I want every rule stored with text, an expression and an owner, so that the rules stop living on a laptop | 079 | **8** | 3 |
| US-063 | As a **compliance officer** I want rules versioned with prior versions queryable, so that history is explicable | 080 | **8** | 3 |
| US-064 | As a **compliance officer** I want each version to carry its author, date, rationale and source, so that nobody inherits a rule with no provenance | 081 | 5 | 3 |
| US-065 | As a **compliance officer** I want to change a rule without a developer, so that a funder update takes a day instead of a release | 082 | **13** | 3 |
| US-066 | As a **compliance officer** I want to simulate a change against eight weeks of lines, so that I learn the cost before the funder teaches me | 085 | **8** | 3 |
| US-067 | As a **CFO** I want publication restricted and a second signature over 5% impact, so that a financial event needs two people | 083, 086 | 3 | 3 |
| US-068 | As a **finance officer** I want to propose a rule change without being able to publish it, so that the person who knows the rules and the person who owns them are both involved | 084 | 3 | 4 |
| US-069 | As a **compliance officer** I want conflicting rules blocked at publication and unverified rules reported, so that the catalogue stays coherent | 087, 088, 089 | 5 | 4 |

**8 stories · 52 points**

### EP-06 — Participant notification · US-070 to US-076

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-070 | As a **participant** I want to be told my service happened, so that I stop telephoning to ask | 090 | 5 | 1 |
| US-071 | As a **participant** I want to know my plan balance monthly and at 75% and 90%, so that I am not surprised by a figure | 091 | 5 | 1 |
| US-072 | As a **participant** I want warning six, three and one weeks before my plan ends, so that I can chase the renewal myself | 092 | 5 | 1 |
| US-073 | As a **coordinator** I want the same expiry warning, so that the participant and I are told together rather than neither of us | 093 | 3 | 1 |
| US-074 | As a **coordinator** I want a failed notification to become my action, so that silence is never mistaken for delivery | 094 | 5 | 1 |
| US-075 | As a **participant** I want to opt out per channel and per type, so that being informed is not all-or-nothing | 095 | 3 | 3 |
| US-076 | As a **participant** I want my reply to reach a person, so that the condition I set for accepting any of this is kept | 096 | 3 | 3 |

**7 stories · 29 points**

> **`US-076` is three points and it is the reason the Advisory Group accepted the feature.** FND-16's condition was that a human remains reachable at every point. A no-reply number would satisfy every other story in this epic and break the one that mattered.

### EP-07 — Reporting and performance measurement · US-077 to US-083

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-077 | As a **service delivery manager** I want all 14 KPIs computed from CareLink alone, so that reporting stops being a spreadsheet assembly job | 097 | **8** | 4 |
| US-078 | As a **service delivery manager** I want latency and 24-hour compliance by region and cohort, so that I can see where the problem is rather than that there is one | 098 | 5 | 4 |
| US-079 | As a **CFO** I want rejection rate by code and by value, so that I work the expensive codes not the frequent ones | 099 | 5 | 4 |
| US-080 | As a **service delivery manager** I want unfilled and changed shifts reported, so that the work that was invisible becomes managed | 100 | 5 | 4 |
| US-081 | As a **compliance officer** I want exception entries and overrides reported separately, so that the exception path cannot quietly become the normal one | 101 | 5 | 4 |
| US-082 | As a **CFO** I want a Board-ready export, so that the pack is not retyped every month | 102 | 3 | 4 |
| US-083 | As a **service delivery manager** I want to define a report without a software change, so that a new question does not need a release | 103 | 3 | 4 |

**7 stories · 34 points**

### EP-08 — Access, audit, retention and migration · US-084 to US-091

| ID | As a… I want… so that… | FR | Pts | Spr |
|---|---|---|---|---|
| US-084 | As a **system administrator** I want access granted by role only, so that nobody holds a permission their job does not need | 104 | **8** | 1 |
| US-085 | As a **compliance officer** I want every access to a participant record logged, so that I can answer who saw what | 105 | 5 | 1 |
| US-086 | As a **compliance officer** I want the audit log append-only for everyone including administrators, so that the trail is a trail | 106 | **8** | 4 |
| US-087 | As a **compliance officer** I want retention and deletion enforced per the signed classes, so that policy is executed rather than intended | 107 | 5 | 4 |
| US-088 | As a **compliance officer** I want a participant's full evidence set in under four hours, so that an audit request stops consuming a working fortnight | 108 | 5 | 4 |
| US-089 | As a **system administrator** I want the 218 conflicting records migrated under the precedence rule with each decision recorded, so that the merge is reviewable | 109 | **8** | 4 |
| US-090 | As a **service delivery manager** I want the subcontractor entity and interface present but unpopulated, so that release 2 needs no schema change | 110 | 3 | 4 |
| US-091 | As a **coordinator** I want migrated data visibly marked where a conflict was resolved, so that I know which records were reconstructed | 109 | 3 | 4 |

**8 stories · 40 points**

### EP-09 — Release 2 · US-092 to US-096

| ID | Story | FR | Pts | Release |
|---|---|---|---|---|
| US-092 | As a **subcontractor** I want to submit a service record, so that RCS can claim for work it commissioned | 111, 112 | **21** | 2 |
| US-093 | As a **compliance officer** I want subcontractor records reconciled against the shifts they cover, so that R06 rejections stop | 113 | **13** | 2 |
| US-094 | As a **participant** I want to sign in securely, so that I can see my own information | 114 | **13** | 2 |
| US-095 | As a **participant** I want to see my service history and upcoming shifts, so that I know who is coming and when | 115, 116 | **8** | 2 |
| US-096 | As a **participant** I want to request a change and raise feedback, so that the channel works in both directions | 117, 118 | **8** | 2 |

**5 stories · 63 points**

---

## 5. Four spikes raised

A story that cannot be estimated is not refined enough to commit. Four were put to a time-boxed spike rather than guessed.

| Spike | Question | Box | Blocks |
|---|---|---|---|
| **SP-01** | Can the platform's offline store meet NFR-01 at 1.5 s on a 4-year-old handset? | **3 days, Sprint 0** | US-030, US-033 — **and the solution approach** |
| **SP-02** | Does the platform's rules engine support versioning and simulation, or must it be built? | 3 days, Sprint 0 | US-063, US-065, US-066 |
| **SP-03** | What exactly does the funder return in an acknowledgement, and can it be parsed line by line? | 2 days, Sprint 0 | **US-060 — reconciliation** |
| **SP-04** | Can the 218 conflicting records be resolved mechanically under the precedence rule, or does each need review? | 3 days, Sprint 1 | US-089 |

> **SP-01 is the one that could stop the project.** If the platform cannot meet NFR-01, FND-22 says workers return to paper, and BEN-03 plus the registration case both fail. It is scheduled in **Sprint 0**, before AUD 400,000 is committed, for exactly that reason.
>
> **SP-03 is uncomfortable.** The reconciliation requirement — FR-074, the control carrying 100% of revenue — assumes the funder's acknowledgement identifies lines individually. `06-06` located the 500-line limit in the interface specification on 31 July; whether line-level acknowledgement is available has not been confirmed. **If it is not, FR-075 cannot be built as written** and the control becomes a count comparison rather than a named-line comparison. That is weaker, still worth having, and it must be known in Sprint 0 rather than Sprint 3.

---

## 6. Six stories merged for failing *Valuable*

| Merged | Into | Why |
|---|---|---|
| *"As a developer I want a participant table"* | US-003 | Not a user story. A task |
| *"As a coordinator I want a search box"* | US-002 | A mechanism, not a need |
| *"As a user I want the app to be fast"* | **NFR-01** | Not a story at all |
| *"As a coordinator I want to export to Excel"* | US-082 | The need is a Board pack; Excel is one way |
| *"As a worker I want a nicer interface"* | **NFR-15, NFR-16** | Measurable as training time and accessibility |
| *"As a manager I want everything on one screen"* | US-077 | Restated as the 14 KPIs from one source |

> **Three of the six were not stories, they were tasks or non-functional requirements wearing the story template.** *"As a developer I want…"* is the most common one, and it is how a backlog fills with work that no user can accept at a demo.

---

## 7. Definition of Ready

A story enters a sprint only when all seven hold:

1. Written in role–need–reason form, with a **real role** from `02-11`.
2. **Acceptance criteria written**, before estimation.
3. Traced to at least one `FR` and one `BR`.
4. Estimated by the team, at **13 points or fewer**.
5. Dependencies declared, and the dependency is in an earlier sprint.
6. Any business rule it enforces exists in `06-06` **with a version**.
7. The role that will use it has seen it — `06-10`.

> **Criterion 2 is the one that gets skipped.** Acceptance criteria written after estimation describe what was built; written before, they describe what was wanted. `05-05` already carries them for the seven fully-specified use cases, which is why `EP-02`, `EP-03`, `EP-04` and `EP-05` were ready first.

---

## 8. Definition of Done

| Level | Done means |
|---|---|
| **Story** | Code complete · acceptance criteria demonstrated · unit and integration tests pass · no new defect above minor · demonstrated to the owning role |
| **Sprint** | Every story Done · regression suite green · **sprint-exit NFRs verified** *(`06-05` §5)* · increment deployed to Test |
| **Release** | Phase 8 complete · UAT signed · gate G5 passed · **all 12 negative tests passing** |

> **"All 12 negative tests passing" is the release gate that matters.** They are the only evidence for the absences the project depends on: no path that skips the record, no line that passes unevaluated, no batch that closes unreconciled, no administrator who can edit the audit log.
