# PHASE 4 — COMPLETION CHECK AND HANDOVER TO PHASE 5

`Project-CareLink_Phase-4-Completion-Check_v1.0` · **Date:** 26 June 2026

---

## 1. Definition of Done verification

*Checked against `00-06`: "Every core process has an SME-validated As-Is model; the data dictionary covers 100% of fields to be migrated."*

| Criterion | Status | Evidence |
|---|---|---|
| Every core process has an As-Is model | ✅ **Pass** | 4 modelled in full BPMN; PRC-03 and PRC-06 excluded with documented reasons at `04-01` §6 |
| Each model validated by its SME | ✅ **Pass** | PRC-01 ST-03/ST-04 · PRC-02 ST-04/05/06 · PRC-04 ST-07/FG-2/FG-5/ST-08 · PRC-05 ST-09/ST-02 |
| Data dictionary covers 100% of migration fields | ✅ **Pass** | **102 fields**, `04-10` §13 |
| ERD at all three levels | ✅ **Pass** | Conceptual, logical with resolved M:M, physical |
| DFD logical and physical | ✅ **Pass** | Level 0 and Level 1, both views |
| Retention and sensitivity classified and signed | ✅ **Pass** | ST-08, 24 June — gate G3 prerequisite met early |
| Process owners appointed | ✅ **Pass** | PRC-05 → ST-02; PRC-15 → ST-08. Gate G2 conditions 1 and 2 |
| Operational figures independently recomputable | ✅ **Pass** | `04-11` — every baseline a live formula |

---

## 2. Gate G2 conditions — status

| # | Condition | Status |
|---|---|---|
| 1 | Rule ownership assigned to ST-08 before build | ✅ **Met** — PRC-15, `04-01` §2.1 |
| 2 | Process ownership for claims assigned to ST-02 | ✅ **Met** — PRC-05, `04-01` §2.1 |
| 3 | Paper withdrawal date set and owned | ⏳ Due end of Sprint 2 |
| 4 | Offline capture field-tested in Regional | ⏳ Due end of Sprint 2 |
| 5 | CST-08 training budget non-transferable | ✅ **Met** at gate G2 |
| 6 | Knowledge transfer in the partner contract | ⏳ Due at contract signature |
| 7 | Coordinator role conversation held | ⏳ Due before go-live |
| 8 | **UR-07 participant consultation before baselining** | 🔴 **Outstanding — blocks gate G3** |

---

## 3. New identifiers created in Phase 4

| Prefix | Object | Range |
|---|---|---|
| `PRC-xx` | Business process | PRC-01 to PRC-16 |
| `ENT-xx` | Data entity | 20 entities, `04-08` |
| `FND-xx` | Investigation finding | **FND-37 to FND-74** *(38 new)* |

Running totals: `ST` 14 · `PP` 7 · `BO` 5 · `CON` 7 · `ASM` 7 *(all closed)* · `RSK` 20 · `DEC` 7 · `CSF` 6 · `KPI` 14 · `CAP` 14 · `ACT` 21 · `IQ` 12 · `FND` **74** · `TR` 14 · `RC` 4 · `UR` 9 · `GAP` 14 · `OPT` 6 · `IMP` 34 · `BEN` 6 · `CST` 11 · `PRC` 16 · `ENT` 20.

---

## 4. Risk movement

| Risk | Movement | Reason |
|---|---|---|
| **RSK-02** Data quality | **8 → 6** | Remediation scope confirmed by the 102-field dictionary; no new defect classes found |
| **RSK-09** Retention and access | **10 → 5** | ST-08 signed the classification on 24 June, ahead of the gate G3 deadline |
| **RSK-16** Key-person dependency | **9 → 6** | PRC-05 now has a documented 23-step model and an appointed owner. The process is no longer undocumented |
| **RSK-03 / RSK-17** Funder rule change | **12 / 16 → held** | `BUSINESS_RULE` is modelled as versioned and owned, but nothing is built yet |

**No new risks raised in Phase 4.** Three reduced on evidence.

---

## 5. Inputs carried into Phase 5

| Phase 4 output | How Phase 5 uses it |
|---|---|
| **Eight non-negotiable design constraints** *(`04-12` §7.1)* | The To-Be BPMN and data model are designed against these, not around them |
| Four As-Is BPMN models | Each gets a To-Be counterpart with the delta explicitly marked |
| **Logical ERD with two associative entities** | Becomes the To-Be data model and maps directly to platform tables |
| **102-field dictionary with retention classes** | Feeds the Solution Architecture Document and the migration specification |
| **The 7-vs-13 store comparison** | The To-Be must state its own store count. KPI-13 is how it is tested |
| Service blueprint gaps A, B, C | GAP C moves to Sprint 1 per the `04-12` §7.2 recommendation |
| Conversations C13, C14 absent | C13 is release 2 *(descoped)*; C14 must not require rework when RSK-13 lifts |
| `04-11` live-formula workbook | The Phase 9 re-measurement instrument. **Do not rebuild it — rerun it** |

---

## 6. What Phase 5 delivers

| Deliverable | Content |
|---|---|
| `05-01` To-Be BPMN pack | Four processes, with the delta against As-Is marked on each |
| `05-02` As-Is to To-Be comparison | Every gap mapped to a process change or a use case |
| `05-03` Context Diagram | System boundary for the solution |
| `05-04` Use Case Diagram | UML, with include / extend / generalization |
| `05-05` Use Case Specifications | Per use case, traced to UR roles |
| `05-06` To-Be Data Model | Carrying the eight constraints |
| `05-07` Solution Architecture Document | Produced with AI assistance, verified |
| `05-08` AI Usage Log and Responsible AI appendix | Prompts used, what was verified, what was rejected |

---

## 7. One thing to carry forward

Three of the most valuable findings in this phase came from the three artefacts most likely to be cut for time: the conversation diagram, the service blueprint, and the cardinality analysis.

| Finding | Notation | Effort |
|---|---|---|
| FND-54 — participants have no outbound channel, which is why they telephone 312 times a month | Conversation diagram | ~2 hours |
| FND-57 — three journey steps where the participant waits and RCS is invisible | Service blueprint | ~3 hours |
| FND-60 — a many-to-many relationship costing AUD 331,412 a year | Cardinality analysis | ~1 hour |

> Six hours of modelling produced three findings that none of the other eight artefacts could have produced. **That is the argument for choosing the notation to fit the question rather than reusing the notation you are comfortable with** — and it is the single most transferable lesson in Phase 4.
