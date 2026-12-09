# 06-08 — MOSCOW PRIORITISATION AND RELEASE PLAN

`Project-CareLink_06-08_MoSCoW-and-Release-Plan_v1.0`
**Date:** 21 August 2026 · **Approved:** Project Board, 26 August 2026

> `[Applied knowledge: Ch 18.4 MoSCoW prioritisation · Ch 21.5 Release planning and incremental delivery · Ch 15.5 Sequencing by risk and dependency · Ch 11.7 Benefit sequencing]`

---

## 1. The three tests a Must had to pass

> `[Applied knowledge: Ch 18.4]` · *Declared at `06-01` §6.1, before anything was prioritised.*

1. Is RCS in **breach of its registration conditions** without it?
2. Does a **`BEN-xx` line in the approved Business Case fail** without it?
3. Does a **design constraint go unmet** without it?

**Any yes → Must. No yes → not a Must, whoever is asking.**

> Writing the tests before applying them is the whole technique. Applied afterwards, a test is a justification; applied before, it is a filter — and nine requirements were re-rated from Must to Should by it *(§4)*.

---

## 2. The distribution

| Priority | `FR` | `NFR` | Total | % by count |
|---|---|---|---|---|
| **Must** | 81 | 9 | **90** | 70.3% |
| **Should** | 24 | 6 | **30** | 23.4% |
| **Could** | 5 | 3 | **8** | 6.3% |
| | **110** | **18** | **128** | |
| **Won't — release 1** | 8 | — | **8** | *(release 2)* |
| | **118** | **18** | **136** | |

---

## 3. The effort check — the figure that matters

> **The MoSCoW cap is on effort, not count.** A count-based cap rewards writing fewer, larger requirements, which is the opposite of what a traceable baseline needs.

| Priority | Requirements | Story points | % of release-1 effort |
|---|---|---|---|
| **Must** | 90 | **296** | **58.2%** ✅ |
| **Should** | 30 | 155 | 30.5% |
| **Could** | 8 | 58 | 11.3% |
| | **128** | **509** | |

**Must = 58.2% of release-1 effort, inside the 60% discipline.**

### 3.1 Why 70% by count and 58% by effort

The gap is structural, not a rounding.

| | Must | Should / Could |
|---|---|---|
| Requirements | 90 | 38 |
| Points | 296 | 213 |
| **Average size** | **3.3 points** | **5.6 points** |

The Must set is dominated by **small control requirements** — FR-031, FR-032, FR-065, FR-071, FR-074, FR-075, FR-106 are a few days each, and each one is either a registration condition or the mechanism a benefit line is made of.

Meanwhile several of the **largest** items are not Must:

| Not Must | Points | Why not |
|---|---|---|
| **EP-07 reporting** — 5 of 7 FRs Should or Could | 34 | Painful to omit for one release. Nothing breaches, no benefit fails |
| FR-017 roster pre-population *(US-013)* | 8 | Saves real time; a coordinator can build a week manually |
| FR-024 worker suggestions *(US-020)* | 5 | A workaround exists — the coordinator searches |
| FR-044 structured note prompts *(US-038)* | 5 | The note is Must; the prompts are what make it pleasant |

> **A solution that is mostly controls will have a high Must count.** The effort cap is what stops that being an excuse — and `03-04`'s contingency analysis is the reason it is enforced at all: this project has **AUD 24,107 of headroom after CR-01**, so a 70% effort Must set would leave nothing to descope if a sprint overran.

---

## 4. The nine re-rated from Must to Should

Each failed all three tests. The re-rating was done in analysis, before `06-04` v1.0 was issued.

| ID | Requirement | Who argued Must | Workaround for one release |
|---|---|---|---|
| FR-012 | Regional capacity shown at intake | ST-03 | Coordinator checks the roster |
| FR-013 | Capacity decline with waiting register | ST-03 | Recorded in a note |
| FR-014 | Ineligible referral recorded with reason | ST-08 | Recorded in a note |
| FR-024 | Suggest available credential-current workers | ST-04 | Coordinator searches |
| FR-026 | Notify coordinator of unfilled shifts | ST-05 | Coordinator checks the roster |
| FR-027 | Credential expiring within 30 days flagged | ST-08 | **Monthly manual review** — the As-Is, retained for one release |
| FR-034 | State the reason each worker was excluded | ST-04 | Coordinator checks individually |
| FR-044 | Structured prompts for the progress note | FG participants | Free-text note |
| FR-066 | Exception list grouped by rule, ordered by value | ST-09 | Unsorted list; ST-09 sorts it |

> **FR-027 was the hard one.** ST-08 argued that a credential lapsing undetected is a registration matter, which is test 1 — and she was right about the consequence and wrong about the requirement. **FR-019 makes allocation to an expired credential impossible**, so a lapse cannot produce a non-compliant service. FR-027 makes the lapse *convenient to prevent* rather than *impossible to breach*.
>
> The distinction took twenty minutes to establish and it is the difference between a Must and a Should. ST-08 accepted it on that basis, and the monthly manual review continues for one release.

---

## 5. Release plan

```mermaid
flowchart LR
    S0["**SPRINT 0**<br/>W22–W23<br/>4 spikes<br/>platform setup"]
    S1["**SPRINT 1**<br/>W24–W26<br/>139 pts<br/>one record · roster<br/>**notification**"]
    S2["**SPRINT 2**<br/>W27–W29<br/>140 pts<br/>**field capture**<br/>**offline sync**"]
    S3["**SPRINT 3**<br/>W30–W32<br/>148 pts<br/>claims · rules<br/>**reconciliation**"]
    S4["**SPRINT 4**<br/>W33–W34<br/>82 pts<br/>reporting · audit<br/>**migration cutover**"]
    G4{{"**G4**<br/>build complete"}}
    P8["**PHASE 8**<br/>W35–W39<br/>test and UAT"]
    G5{{"**G5**<br/>go-live"}}

    S0 --> S1 --> S2 --> S3 --> S4 --> G4 --> P8 --> G5

    classDef sp fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef key fill:#FBF0E2,stroke:#A2461C,stroke-width:2px,color:#12202A
    classDef gate fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class S0,S1,S3,S4,P8 sp
    class S2 key
    class G4,G5 gate
```

### 5.1 Sprint 0 — W22 to W23

| | |
|---|---|
| Content | **SP-01 to SP-04**, platform provisioning, environments, team onboarding |
| Produces | No user-visible function |
| **Why it exists** | **SP-01 asks whether the platform can meet NFR-01 at 1.5 seconds on a 4-year-old handset.** If it cannot, FND-22 says workers return to paper and BEN-03 plus the registration case both fail |
| Decision point | **A Sprint 0 answer costs three days. A Sprint 3 answer costs AUD 400,000 and a choice between two bad options** |

### 5.2 Sprint 1 — W24 to W26 · 139 points

| Delivers | Why first |
|---|---|
| Single participant record, plan with an identifier | **RC-01 is prerequisite to the other three root causes** *(`02-09` §5)*. Nothing else is safe to build on four stores |
| Roster build, credential blocking, worker self-view | Highest-frequency coordinator work |
| **All three notification types, including plan expiry** | `04-07` §6 and `05-00` §3.3 both recommended GAP C into Sprint 1 — **24.0% of all claim rejections, from two independent justifications** |
| Role-based access and access logging | Built in from the first record, not retrofitted |

### 5.3 Sprint 2 — W27 to W29 · 140 points · **the sprint that decides the project**

| Delivers | Why here |
|---|---|
| **The reallocation forcing function** — US-025 | BEN-01, AUD 73,626/yr |
| **Field capture, two taps, offline, idempotent sync** | BEN-03 and the registration exposure |
| Incident capture in the shift | BO-02 |

**Sprint 2 exit verifies six NFRs: NFR-01, 02, 08, 09, 12, 15.** Also **gate G2 conditions 3 and 4** — the paper withdrawal date, and the Regional field test.

> **This is the honest decision point.** If the field app is slower than paper at Sprint 2 exit, the project does not have a usability defect; it has the wrong solution, with two sprints and AUD 250,000 unspent. **Finding out in week 29 is recoverable. Finding out at UAT in week 38 is not.**

### 5.4 Sprint 3 — W30 to W32 · 148 points

| Delivers | Benefit |
|---|---|
| Pre-submission validation against 16 versioned rules | **BEN-02, AUD 142,308 — the largest line** |
| `CLAIM_LINE_SHIFT`, `RULE-15`, `RULE-16` | AUD 331,412 of R03 rejections |
| **Submit-versus-acknowledge reconciliation** | FND-51 — 100% of revenue |
| Rule engine with versioning and simulation | RSK-17 from 16 to 12 |

### 5.5 Sprint 4 — W33 to W34 · 82 points

| Delivers | Why last |
|---|---|
| KPI dashboard and operational reporting | **`06-02` §4 conflict 4** — a dashboard over partial data reports the migration, not the business |
| Append-only audit, retention enforcement, evidence retrieval | Depends on a full record set |
| **Migration cutover — the 218 conflicting records** | Depends on SP-04 and the signed precedence rule |

> Lighter by 45% on purpose. Migration cutover, the 218-record reconciliation, UAT preparation and Phase 8 handover consume calendar and people without producing points.

---

## 6. What gets descoped if a sprint overruns

> A release plan with no descope order is a plan that will be descoped by whoever is in the room at the time.

**Descope order — Could first, by sprint, lowest value last-in:**

| Order | Candidate | Points | Lost |
|---|---|---|---|
| 1 | FR-103 user-defined reports *(US-083)* | 3 | A new question needs a release |
| 2 | FR-102 Board-pack export *(US-082)* | 3 | Monthly retyping continues |
| 3 | FR-016 participant preference annotation | 3 | Preferences stay verbal |
| 4 | FR-089 unverified-rule reporting *(part US-069)* | 2 | **ISS-05 tracked manually by ST-08** |
| 5 | FR-028 credential document concealment | 2 | Reviewed as an access matter instead |
| 6 | FR-017 roster pre-population *(US-013)* | **8** | **Coordinators build each week manually — directly reduces BEN-01** |
| **Stop** | — | **21** | |

> **The list stops at 21 points.** Below that line every remaining item is Must or is a Should carrying measurable benefit, and descoping further means amending the Business Case — not a delivery decision.
>
> **Item 6 is where it gets real.** FR-017 is 8 points and it is the largest non-Must item in the plan. Cutting it is legitimate and it visibly reduces BEN-01, so it goes to the Project Board rather than to a sprint retrospective.

---

## 7. What is not descopable, whatever happens

| Requirement | Why |
|---|---|
| **FR-003** one record | RC-01 is prerequisite to everything. There is no partial version |
| **FR-031, FR-032** the forcing function | RC-02. Without both, BEN-01 is zero and the system is the As-Is with a nicer screen |
| **FR-043** mandatory progress note | Registration condition |
| **FR-052, FR-054** offline capture, idempotent | 37 Regional workers; and FR-054's absence **recreates the problem the project exists to solve** |
| **FR-065, FR-071** fail closed, submit only passed lines | Absence must never read as compliance |
| **FR-074, FR-075** reconciliation | 100% of revenue. The As-Is had no equivalent and its history is unrecoverable |
| **FR-106** append-only audit | An audit log an administrator can edit is not an audit log |
| **NFR-01, NFR-08** 1.5 s, capture independent of the back end | FND-22. Relax either and workers return to paper |

> **Eight requirements and two NFRs.** They are the project. Everything else in this plan is how much of the benefit arrives in release 1 and how pleasant it is to use — real questions, but negotiable ones.

---

## 8. Board decision, 26 August 2026

| | |
|---|---|
| Release plan | **Approved** |
| MoSCoW distribution | **Approved** — Must at 58.2% of effort |
| Sprint 0 spikes | **Approved**, with **SP-01 as a stage decision point** |
| Descope order | **Approved to item 5.** Item 6 reserved to the Board |
| **New condition** | **SP-01's result reported to the Board in writing before Sprint 2 begins** |

> The new condition is the Board doing its job. It read §5.1, saw that one three-day spike determines whether the chosen solution can work at all, and declined to let that answer stay inside the delivery team.
