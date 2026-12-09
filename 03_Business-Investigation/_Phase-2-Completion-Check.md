# PHASE 2 — COMPLETION CHECK AND HANDOVER TO PHASE 3

`Project-CareLink_Phase-2-Completion-Check_v1.0` · **Date:** 10 April 2026

---

## 1. Definition of Done verification

*Checked against the phase-level Definition of Done in `00-06_BA-Work-Plan`.*

| Criterion | Status | Evidence |
|---|---|---|
| Every `PP-xx` has at least two independent evidence sources | ✅ **Pass** | 7 of 7; all have three. `02-12` §3 |
| At least one source per pain point is quantitative | ✅ **Pass** | `02-12` §3 |
| ST-03 has signed off the Problem Statement | ✅ **Pass** | `02-12` §13 |
| All 12 investigation questions answered | ✅ **Pass** | `02-01` §3 against `02-12` §2 |
| ≥ 35% of effort allocated to support workers and participants | ✅ **Pass** — 38.6% | `02-01` §5.1 |
| Survey response ≥ 85% | ✅ **Pass** — 86.7% | `02-07` §1 |
| ISS-01 closed | ✅ **Pass** | `02-03` §2 — 23 steps and 14 rules documented |
| ISS-03 closed | ✅ **Pass** | `02-02` §5.2 — KPI-04 baseline measured at 15.5% |
| Every pain point explained by at least one root cause | ✅ **Pass** | `02-09` §6.1 coverage test |
| ASM-03 resolved | ✅ **Pass with a regional exception** | `02-07` §2.1 |
| ASM-07 resolved | ✅ **Pass — refuted** | `02-07` §3.3 |
| ISS-02 resolved | ⚠️ **Closed by workaround** | 2024 data unrecoverable; analysis window reduced to 18 months as planned. No impact on findings |

---

## 2. Baselines established in Phase 2

These are the figures every Phase 9 benefit claim will be tested against. The measurement method is recorded in each source document so it can be repeated identically.

| KPI | Baseline | Method to repeat | Source |
|---|---|---|---|
| **KPI-01** Coordinator admin hours/week | **11.40** *(CI 10.3–12.5)* | 420 randomised observations, same taxonomy, March window | `02-02` §4.2 |
| **KPI-03** Mean record latency | **3.52 days** *(P90 5.8)* | Random audit, n=200, same timestamp definition | `02-02` §5.2 |
| **KPI-04** Recorded within 24 hrs | **15.5%** *(CI 10.4–20.6)* | As above | `02-02` §5.2 |
| **KPI-05** First-submission rejection | **9.0%** | Payment reconciliation, excluding resubmissions | `02-03` §5.1 |
| **KPI-11** Repeat enquiry calls | **310/month**, 40.3% of inbound | Call log coding, same six categories | `02-04` §B.7 |
| **KPI-13** Within-store duplication | **11.3%** | 400-record composite-key matching | `02-04` §B.4 |
| **KPI-13b** Cross-store field conflict *(new)* | **54.5%** | As above | `02-04` §B.4, amended `02-08` §6.1 |
| **KPI-09** Audit evidence hours | **68** | Document trace against a comparable request | `02-04` §B.6 |
| **KPI-14** Support worker adoption | **0%** | Application analytics, post go-live | n/a |

---

## 3. RAID position at gate G1

| Category | Opened in Phase 2 | Closed in Phase 2 | Carried forward |
|---|---|---|---|
| Risks | RSK-16 | — | 16 total: 1 Very high, 10 High, 5 Medium |
| Assumptions | ASM-07 | ASM-01, ASM-02, ASM-03*, ASM-05, ASM-07 | ASM-04, ASM-06 |
| Issues | ISS-03 | ISS-01, ISS-02, ISS-03 | none |
| Dependencies | — | DEP-01, DEP-02, DEP-03, DEP-04 | DEP-05 |

*ASM-03 closed organisation-wide; the Regional exception is carried in RSK-10.

**Parking lot carried to Phase 5 and beyond:** P1 participant visibility · P2 office-side connectivity · P3 post-go-live support model · P4 rule ownership · P5 subcontractor inclusion · P6 worker payment query *(referred to HR)*

---

## 4. Inputs carried into Phase 3

| Phase 2 output | How Phase 3 uses it |
|---|---|
| **AUD 427,797 verified leakage** *(`02-12` §6)* | The benefit pool in the Economic Case. The AUD 165,200 unverified line is disclosed separately, not added |
| **Four root causes, RC-01 prerequisite** *(`02-09` §6)* | Every option in `03-02` must address RC-01. An option that does not is not a candidate — this is the screening criterion |
| **The agreed problem ranking** *(`02-08` §6.3)* | Weighting for the options appraisal. The room ranked record latency and audit evidence above the larger monetary problem; the appraisal must reflect that |
| **Capability gaps re-confirmed** | `03-01` Gap Analysis builds directly on `01-04` with Phase 2 evidence attached to each gap |
| **The registration-risk framing** *(`02-12` §11)* | The Strategic Case. This is the argument, not efficiency |
| **FND-14 audit evidence trace** | Feeds the POPIT impact analysis at `03-03` under *Information* and *Organisation* |
| **RSK-16, RSK-10 re-scope, RSK-05 clarification** | `03-04` Risk Analysis re-scores with Phase 2 evidence; the ~7 Regional devices become a Business Case line item |
| **UR-01 to UR-09 role profiles** *(`02-11`)* | Phase 5 use cases and Phase 6 epics. The UR-02 split is what makes offline capture a Must rather than a Should |
| **14 tacit rules `TR-01` to `TR-14`** *(`02-03` §4)* | Become candidate `RULE-xx` at Phase 6 after validation against funding body guidance |
| **13 candidate user stories** *(`02-11` §6)* | Seeds for `06-03`. They carry no acceptance criteria, INVEST check or MoSCoW rating — all Phase 6 work |
| **§9 declared scope gap** | Condition attached to gate G3, not to G2 |

---

## 5. Identifier inventory after Phase 2

`ST-01..14` · `PP-01..07` · `BO-01..05` · `CON-01..07` · `ASM-01..07` · `RSK-01..16` · `ISS-01..03` · `DEP-01..05` · `DEC-01..03` · `CSF-01..06` · `KPI-01..14` *(plus KPI-13b)* · `CAP-01..14` · `ACT-P01..C03` · `IQ-01..12` · `FND-01..36` · `TR-01..14` · `RC-01..04` · `UR-01..09`

All frozen and referenced unchanged through Phases 3 to 9.

---

## 6. What Phase 3 delivers

| Deliverable | Content |
|---|---|
| `03-01` Gap Analysis | As-Is to To-Be at capability level, with Phase 2 evidence attached to each gap |
| `03-02` Options Appraisal and Decision Tree | At least three genuine options, screened on RC-01, with documented reasons for each rejection |
| `03-03` Impact Analysis — POPIT | People, Organisation, Process, Information, Technology |
| `03-04` Risk Analysis | Qualitative matrix plus EMV for the preferred option |
| `03-05` Business Case | Five-Case model — Strategic, Economic, Commercial, Financial, Management |
| `03-06` Business Case Presentation | The gate G2 pack for the Board, 30 May 2026 |

**Phase 3 also applies Nadler-Tushman and McKinsey 7S**, the two organisational diagnostic frameworks held back from Phase 1 because they require the Phase 2 evidence to be anything more than an academic exercise.
