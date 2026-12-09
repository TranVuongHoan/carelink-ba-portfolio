# PHASE 3 — COMPLETION CHECK AND HANDOVER TO PHASE 4

`Project-CareLink_Phase-3-Completion-Check_v1.0` · **Date:** 29 May 2026 · **Gate G2 passed**

---

## 1. Definition of Done verification

*Checked against the phase-level Definition of Done in `00-06_BA-Work-Plan`: "The Business Case covers all five cases; every rejected option has a documented reason."*

| Criterion | Status | Evidence |
|---|---|---|
| All five cases present | ✅ **Pass** | `03-05` §1–5: Strategic, Economic, Commercial, Financial, Management |
| Every rejected option has a documented reason | ✅ **Pass** | OPT-01 `03-02` §3.1 · OPT-05 §3.2 · OPT-02 and OPT-04 §5 |
| Benefits traced to measured Phase 2 baselines | ✅ **Pass** | `03-05` §2.3 — every BEN line cites a measured figure and a stated recovery rate |
| Unverifiable benefit excluded, not inflated | ✅ **Pass** | AUD 165,200 excluded with reason, `03-05` §2.3.1 |
| Options appraisal tested for weighting sensitivity | ✅ **Pass** | `03-02` §6.1 — five weightings, same winner |
| Risk re-scored against the chosen option | ✅ **Pass** | `03-04` §2 — 16 re-scored, 4 added |
| Impact assessed across all five POPIT dimensions | ✅ **Pass** | `03-03` — 34 impacts, 14 High |
| Nadler-Tushman and 7S applied with evidence | ✅ **Pass** | `03-01` §3–4 — held back from Phase 1 deliberately, applied here |
| Affordability tested against CON-01 | ✅ **Pass** | `03-05` §4.1 — overrun identified, descope recommended |

---

## 2. Assumptions closed at Phase 3

| ID | Assumption | Outcome |
|---|---|---|
| **ASM-04** | Existing data is of sufficient quality to migrate after cleansing | ✅ **VALIDATED WITH A CONDITION.** Migratable; remediation bounded, specified and funded at AUD 21,400 (CST-06). Open since 17 Feb — the longest-running assumption in the project. Closed by profiling the raw data, not by discussion |
| **ASM-06** | The Board will approve configuration over purchase | ✅ **VALIDATED** at gate G2. It was a genuine question until `03-02` answered it |

**All seven project assumptions are now closed.** ASM-01 ✅ · ASM-02 ✅ · ASM-03 ✅ with a Regional exception · ASM-04 ✅ conditional · ASM-05 ✅ · ASM-06 ✅ · ASM-07 ❌ refuted favourably.

---

## 3. Risk position at gate G2

| Rating | Phase 0 | Phase 2 | **Gate G2** |
|---|---|---|---|
| Very high | 1 | 1 | **0** |
| High | 10 | 11 | **8** |
| Medium | 5 | 4 | **11** |
| Low | 0 | 0 | **1** |
| **Total** | **16** | **16** | **20** |

**Four risks added by choosing an option:** RSK-17 (RCS owns regulatory change), RSK-18 (partner dependency), RSK-19 (paper not withdrawn), RSK-20 (coordinator role resistance).

**Six risks reduced on evidence:** RSK-02 16→8, RSK-06 12→4, RSK-15 16→8, RSK-05 20→16, RSK-09 15→10, RSK-16 15→9.

> Six of the eight remaining High risks are People or Organisation, not Technology. Nadler-Tushman, POPIT and the risk register agree independently.

---

## 4. Decisions taken at gate G2

| ID | Decision | Date |
|---|---|---|
| **DEC-04** | OPT-03 approved — configure on the existing low-code platform | 29 May 2026 |
| **DEC-05** | Participant self-service channel deferred to release 2; approved envelope AUD 495,893 | 29 May 2026 |
| **DEC-06** | Seven conditions attached to approval, recorded verbatim in the Board minute | 29 May 2026 |
| **DEC-07** | Benefits measured against the Phase 2 baselines using the documented methods; KPI-10 confirmed as tracking-only, not a committed benefit | 29 May 2026 |

---

## 5. New identifiers created in Phase 3

| Prefix | Object | Range |
|---|---|---|
| `GAP-xx` | Capability gap | GAP-01 to GAP-14 |
| `OPT-xx` | Option appraised | OPT-00 to OPT-05 |
| `IMP-xx` | POPIT impact | IMP-P01…P07, O01…O06, PR01…PR07, I01…I07, T01…T07 |
| `BEN-xx` | Benefit | BEN-01 to BEN-06 |
| `CST-xx` | Cost line | CST-01 to CST-11 |

Added to the convention in the README. All frozen and referenced unchanged through Phases 4 to 9.

---

## 6. Inputs carried into Phase 4

| Phase 3 output | How Phase 4 uses it |
|---|---|
| **DEC-04 — OPT-03 approved** | Phase 4 models the As-Is knowing the To-Be will be configured on a low-code platform. Data modelling must map cleanly to platform tables |
| **GAP-01 to GAP-10, prioritised** | Defines which four processes get detailed As-Is BPMN: ACT-D02, D04, D05, D01 |
| **IMP-I01 — precedence rule required** | The Phase 4 data model must carry a written, signed precedence rule for the 218 conflicting participants |
| **IMP-I04 — retention designed in** | Seven-year retention, participant access and deletion are Phase 4 data design inputs, signed by ST-08 before G3. **Not a Phase 7 retrofit** |
| **IMP-I03 — 14 tacit rules** | `TR-01` to `TR-14` validated against funder guidance during Phase 4, converted to `RULE-xx` at Phase 6 |
| **CST-06 — data remediation funded** | The remediation workstream starts in Phase 4 alongside modelling, not at Phase 9 |
| **Condition 4 — Regional field test** | Offline behaviour becomes an explicit modelling consideration for ACT-D04 |
| **UR-01 to UR-09 profiles** | Drive the Phase 5 use cases; the UR-02 split keeps offline capture a Must |
| **IMP-O01, IMP-O02 — ownership** | Process owner and rule owner must appear in the Phase 4 process inventory, not be left to Phase 9 |

---

## 7. What Phase 4 delivers

| Deliverable | Content |
|---|---|
| `04-01` Process Inventory | Core vs supporting, process owner per process — now including the claim process owner appointed under IMP-O01 |
| `04-02` to `04-05` As-Is BPMN | Referral & intake, rostering, service recording, claim preparation |
| `04-06` Collaboration and Conversation diagrams | RCS ↔ funder ↔ participant ↔ subcontractor |
| `04-07` Service Blueprint | Participant journey against front-stage, back-stage and support processes |
| `04-08` ERD | Conceptual, logical and physical, with the precedence rule |
| `04-09` DFD | Level 0 and Level 1, logical and physical |
| `04-10` Data Dictionary | Every field to be migrated, with retention classification |
| `04-11` Data Analysis Workbook | Excel analysis of the 18-month operational dataset |
| `04-12` As-Is Analysis Report | Synthesis |

---

## 8. Observation for the project record

The Business Case was approved on a benefit–cost ratio of 1.67 and a payback of 2.6 years. Those are respectable numbers and they are not what carried the decision.

**What carried it was slide 5** — that RCS cannot prove who delivered which service, that 15% of delivered services have no signed record, and that the practice-standards audit falls in July 2027.

That argument did not exist at Phase 1. It came from a single interview question at `02-04` I-04, where instead of discussing audit preparation in general terms the analyst traced the **actual** evidence request behind NCR-2025-03 backwards to source. It took forty minutes and it changed the shape of the investment case.

> Recorded here because the Phase 2 effort allocation — 38.6% to support workers and participants, 15.9% to finance and compliance — was challenged at the time as disproportionate to those groups' seniority. **The highest-value finding in the project came out of the compliance allocation.**
