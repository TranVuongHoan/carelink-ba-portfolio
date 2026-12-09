# 06-09 — REQUIREMENTS TRACEABILITY MATRIX

`Project-CareLink_06-09_Traceability-Matrix_v1.0`
**Date:** 25 August 2026

> `[Applied knowledge: Ch 20.2 Traceability · Ch 20.1 Requirements management · Ch 19.4 Coverage analysis · Ch 1.5 Demonstrating the BA's contribution]`

---

## 1. What this matrix is for

Traceability is usually described as *"being able to find things"*. It has two real jobs, and both are tests the project can fail.

| Direction | Question it answers | Failure it detects |
|---|---|---|
| **Forward** — objective → requirement → test | *Is everything the Board approved actually being built?* | **An approved benefit with nothing behind it** |
| **Backward** — requirement → source | *Is everything being built actually needed?* | **Gold-plating and scope creep** |

> The forward direction already caught something real. **BEN-05 had nothing behind it for six weeks** after DEC-05 descoped the portal, and nobody noticed until the gap matrix at `05-02` §6 was built. A traceability matrix maintained from Phase 3 would have caught it in the room.

---

## 2. Forward trace — objectives to delivery

| `BO` | Objective | `BR` | `FR` | `US` | Sprint | KPI | Status |
|---|---|---|---|---|---|---|---|
| **BO-01** | Restore net surplus margin to 3.0% | BR-01…05 | 29 | 24 | 1–4 | KPI-01, 03, 05 | ✅ Complete |
| **BO-02** | Eliminate registration-condition exposure | BR-06…10 | 34 | 29 | 1–4 | KPI-03, 04, 06, 07, 08, 09 | ✅ Complete |
| **BO-03** | Single authoritative record | BR-11…13 | 21 | 17 | 1–2 | KPI-11, 13 | ✅ Complete |
| **BO-04** | Reduce dependence on individual knowledge | BR-14…16 | 13 | 10 | 3–4 | KPI-10 | ✅ Complete |
| **BO-05** | Improve participant and workforce experience | BR-17, 18 | 13 | 11 | 1–3 | KPI-12, 14 | ⚠️ **Partial — §5.1** |

**5 of 5 objectives have requirements. 1 is partial, and it is declared.**

---

## 3. Benefit trace — the one that must be complete

Every benefit line the Board approved, mapped to the requirement that produces it and the sprint it arrives in.

| `BEN` | AUD/yr | `FR` | `US` | Sprint | KPI | Verified at |
|---|---|---|---|---|---|---|
| **BEN-01** Coordinator admin reduction | 73,626 | **FR-031, FR-032**, FR-017 | US-025, US-013 | **2** | KPI-01 | Phase 9 |
| **BEN-02** Rejection reduction | 142,308 | FR-060…FR-075 | US-048…US-060 | **3** | KPI-05 | Phase 9 |
| **BEN-03** Leakage recovery | 38,502 | FR-038, FR-039, **FR-052, FR-054** | US-030…US-035 | **2** | KPI-03 | Phase 9 |
| **BEN-04** Audit preparation | 7,840 | FR-105, FR-108 | US-085, US-088 | 4 | KPI-07 | Phase 9 |
| **BEN-05** Enquiry call reduction | 4,789 | **FR-090…FR-094** | US-070…US-074 | **1** | KPI-12 | Phase 9 |
| **BEN-06** Reporting effort | non-cash | FR-097 | US-077 | 4 | KPI-02 | Phase 9 |
| | **267,065** | | | | | |

**6 of 6 benefits have a requirement, a story, a sprint and a KPI. No orphans.**

> **BEN-01 and BEN-03 — AUD 112,128, 42% of the total benefit — both land in Sprint 2.** That is `06-08` §5.3 restated as a financial fact: if Sprint 2 fails its NFRs, nearly half the business case fails with it, and the project knows in week 29.

---

## 4. Design constraint trace — the eight

| # | Constraint | `FR` | `US` | Verification | Status |
|---|---|---|---|---|---|
| 1 | One record, created once | FR-003, FR-004 | US-003 | **Negative test** | ✅ |
| 2 | Recording the change **is** making the change | **FR-031, FR-032** | US-025 | **Negative test** | ✅ |
| 3 | Capture in-shift, offline, faster than a pen | FR-052, FR-053, NFR-01, NFR-08 | US-030, US-033 | **Measurement + test** | ✅ |
| 4 | `SHIFT_ALLOCATION`, `CLAIM_LINE_SHIFT` | FR-029, FR-061, FR-062, FR-063 | US-023, US-049…051 | Test vs `04-11` dataset | ✅ |
| 5 | `BUSINESS_RULE` first-class, versioned, owned | FR-079…FR-089, NFR-18 | US-062…US-069 | **Demonstration — ST-08 unaided** | ✅ |
| 6 | `lines_sent = lines_acknowledged` | **FR-074, FR-075** | US-060 | **Negative test** | ✅ |
| 7 | Retention, access, deletion designed in | FR-104…FR-107, NFR-11…14 | US-084…US-087 | Negative test + inspection | ✅ |
| 8 | `SUBCONTRACTOR` modelled, unpopulated | FR-110 | US-090 | Inspection | ✅ |

**8 of 8 constraints are named acceptance criteria on named requirements, with a verification method.**

> This table is the one `06-01` §2 was written to produce. **A design constraint that is not a testable criterion is a constraint the build will quietly drop** — and eight declared in Phase 4 would have had nothing holding them by Phase 7 without it.

---

## 5. Backward trace — coverage holes, named

A matrix that reports 100% coverage has not been checked. Four holes.

### 5.1 BO-05 is partial

| | |
|---|---|
| What is delivered | BR-17's three notification types *(card sort ranks 1, 2, 5)* · BR-18 in full |
| **What is not** | Card sort **ranks 3 and 4** — *who is coming tomorrow*, *who is replacing my regular worker* — both **7 of 9 essential** |
| Why | **DEC-05.** Both need the participant channel; neither works as an unsolicited notification |
| Where it goes | FR-116, release 2 |
| Told to whom | **The Advisory Group, in the room** — `05-00` §6 |

> Three of the seven things participants said were essential are addressed in release 1. **Two more are essential and deferred.** That is what `05-02` §2.1's *"1 gap partially closed"* means in concrete terms.

### 5.2 GAP-13 is not closed

324 R06 rejections a year survive release 1. `RSK-13` stays at **full score**. FR-110 ensures release 2 costs no rework; it does not reduce the rejections.

### 5.3 GAP-10 is partial

Reporting covers the four core processes modelled at Phase 4. **PRC-03 and PRC-06 were excluded from modelling with documented reasons** *(`04-01` §6)*, so no reporting requirement covers them. Not a defect — a declared scope boundary that reappears here as a coverage hole, which is the correct place for it to reappear.

### 5.4 Two requirements have a weak source

| ID | Source | Why it is weak |
|---|---|---|
| FR-016 participant preference annotation | A single coordinator's request | No `FND`. **Rated Could and first in the descope order** |
| FR-103 user-defined reports | Anticipated future need | **No stakeholder asked for it.** The BA added it, which is gold-plating. Rated Could, descope item 1 |

> **FR-103 is mine.** It is the clearest example in this baseline of a requirement that exists because the analyst thought it would be useful, not because anybody needed it. **The backward trace is what exposed it**, and the honest response is to leave it in at Could, first in the descope order, flagged — rather than quietly deleting it and presenting a clean matrix.

---

## 6. Finding-to-requirement coverage

| Finding range | Source | Findings | Addressed | Not addressed |
|---|---|---|---|---|
| FND-01…36 | Phase 2 investigation | 36 | 33 | 3 |
| FND-37…74 | Phase 4 modelling | 38 | 35 | 3 |
| FND-75, 76 | `05-00` consultation | 2 | 2 | — |
| | | **76** | **70 (92.1%)** | **6** |

### 6.1 The six findings not addressed

| Finding | Why not |
|---|---|
| FND-11 — recruitment lead time in the Regional area | Workforce matter. No `BO` trace; outside `05-03` boundary |
| FND-19 — two sites share one device with a custody problem | **Operational, for ST-03.** NFR-02 accommodates it; it does not solve it |
| FND-28 — informal mentoring sustains new worker competence | Positive finding. Nothing to fix; IMP-P01 protects it |
| FND-48 — 11,007 historical services with no evidence | **Unrecoverable.** `03-03` IMP-I07 carries it as an audit disclosure. **No requirement can create a record that never existed** |
| FND-55 — subcontractor records absent | GAP-13, release 2 |
| FND-67 — the funder feedback flow is ineffective | **Outside RCS's control.** Mitigated by FR-077 auto-coding; the funder's process is the funder's |

> **FND-48 is the one to sit with.** It is the single largest registration exposure in the project and it has no requirement, because no software creates evidence of a service delivered in 2025 and never recorded. The To-Be prevents recurrence; the gap before go-live is disclosed to the auditor in July 2027.
>
> **92.1% coverage with six named exclusions is a stronger claim than 100%.** A matrix reporting 100% would have had to pretend FND-48 was solved.

---

## 7. Requirement-to-test readiness

| Verification method | Requirements | Phase 8 test type |
|---|---|---|
| Test | 88 | Functional and integration |
| **Negative test** | **12** | **Dedicated suite — the release gate** |
| Measurement | 6 | Performance and timed observation |
| Demonstration | 5 | UAT, business-run |
| Inspection | 7 | Technical review with ST-12 |
| | **118** | |

Plus 18 NFRs, of which **6 are verified at Sprint 2 exit** rather than UAT *(`06-05` §5)*.

**Every requirement has exactly one primary verification method. None is unverifiable.**

---

## 8. Change control baseline

From gate G3, this matrix is the impact-analysis instrument. A proposed change is assessed by walking it in both directions.

| Question | Answered by |
|---|---|
| What business objective does this change serve? | Forward trace, §2 |
| What benefit does it add or put at risk? | Benefit trace, §3 |
| Does it breach a design constraint? | Constraint trace, §4 |
| What stories, sprints and tests move? | §5 to §7 |
| What is the cost, and who may approve it? | `06-01` §8 delegation |

> **`CR-01` is the worked example.** `05-00` §4 answers all five questions on one page — objective BO-05, benefit BEN-05 recovered, no constraint breached, five stories into Sprint 1, AUD 11,400 within the Project Board's delegation.
>
> That page took twenty minutes to write **because the traceability existed.** Without it, the same change request is a week of archaeology, and the usual outcome is that it gets approved without the analysis or rejected without the reason.


---

## 9. Closure update — version 2.0 *(Phase 9, 30 April 2027)*

The matrix was built at gate G3 as an impact-analysis instrument. At closure it is a **record of what was delivered**, and it passes to ST-12 as `HO-05` *(`09-06`)*.

### 9.1 Final position of every requirement class

| Class | Specified | **Delivered** | Not delivered | Where the remainder went |
|---|---|---|---|---|
| Functional requirements, release 1 | 113 | **109** | 4 | **Descoped at G4** → `R2-04` |
| Functional requirements, not in release 1 | 10 | — | 10 | Release 2, incl. `FR-114`–`FR-118` → `R2-02` |
| Non-functional requirements | 20 | **20** | 0 | `NFR-07` and `NFR-10` measured in February *(`09-01` §1)* |
| Business rules | 16 | **16** | 0 | All with a traceable `source_authority` *(`FND-81`)* |
| Design constraints | 8 | **7 · 1 degraded** | — | Constraint 6, `SP-03`, disclosed |

**Test coverage:** all 123 FRs and 20 NFRs trace to at least one of **412 test conditions** or to a dispositioned defect *(`08-02`)*. **All four Severity 1 defects sat inside that coverage** *(`08-07` §8)*; the matrix therefore records *what was tested* and is **not** a statement of what is correct.

### 9.2 Links added after go-live

| From | To | Evidence |
|---|---|---|
| `BEN-01`…`BEN-05` | `KPI-01`, `03`, `05`, `09` — **with the measuring file and method** | `09-02` §7, `09-05` §4 |
| `KPI-13` | **Split** into `13a`, `13b`, `13c` | `FND-85`, `DEC-09` |
| `KPI-14` | **Split** into `14a` adoption, `14b` capture time | `09-05` §4 |
| `GAP-13`, `RSK-13` | `R2-01` | `09-07` §4 |
| `BO-05`, `PP-07`, `FR-114`–`FR-118` | `R2-02` | `09-07` §5 |
| `FND-86`, `KPI-07`, `PP-01` | `R2-03` | `09-07` §3 |
| `CR-05`, `RSK-17`, `FR-088` | `R2-06` — **triggered** | `09-07` §6 |
| `DEF-001`–`DEF-087` | The requirement each violated, or *"not stated"* | `08-07`, `09-01` §4 |

> **The last row has a column that no earlier version of this matrix had: *"not stated."*** Four Severity 1 defects, and two of the hypercare Severity 2s, traced to a requirement that was **correct and incomplete** — or to none. The matrix was always going to show requirement → test; **what it could not show is requirement → what the requirement did not say.** `LL-06`.
