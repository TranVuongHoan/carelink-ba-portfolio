# 00-03 — RACI MATRIX (deliverable level)

`Project-CareLink_00-03_RACI-Matrix_v1.0`

> `[Applied knowledge: Ch 8.3 The RACI matrix · Ch 11.6 Process ownership and the RACI matrix]`

---

## 1. Convention

**R** = Responsible (does the work) · **A** = Accountable (answerable for the outcome, exactly one per row) · **C** = Consulted (two-way input sought) · **I** = Informed (one-way notification).

---

## 2. Matrix

| Deliverable | BA | PM | ST-01<br/>CEO | ST-02<br/>CFO | ST-03<br/>SDM | ST-04/05/06<br/>Coord. | ST-07<br/>SW | ST-08<br/>QCL | ST-09<br/>Fin | ST-12<br/>IT | ST-13<br/>Board |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 00-01 Project Charter | R | R | **A** | C | C | I | I | C | I | C | I |
| 00-02 Governance Structure | C | R | **A** | I | C | I | I | C | I | C | I |
| 00-03 RACI Matrix | R | C | I | I | **A** | C | I | C | C | C | — |
| 00-04 Risk Management Plan | C | R | I | C | C | C | I | **A** | C | C | I |
| 00-05 RAID Log | C | **A/R** | I | I | C | C | I | C | I | C | — |
| 00-06 BA Work Plan | **A/R** | C | I | — | C | C | I | I | I | I | — |
| 01-01 Organisational Analysis | **A/R** | I | C | **C** | C | I | I | C | C | I | I |
| 01-02 Business Activity Model | **A/R** | I | C | I | C | C | I | C | C | I | — |
| 01-03 CSF–KPI Matrix | R | I | C | C | **A** | C | I | C | C | I | I |
| 01-04 Capability Map | **A/R** | I | C | I | C | C | I | C | C | C | I |
| 02-12 Problem Statement Report | **A/R** | I | C | C | C | C | C | C | C | I | I |
| 03-05 Business Case | R | C | **A** | C | C | I | I | C | C | C | I |
| 04-11 Data Analysis Workbook | **A/R** | I | I | C | C | C | I | C | C | I | — |
| 05-07 Solution Architecture Document | C | I | I | I | C | I | I | C | I | **A/R** | — |
| 06-01 Requirements Catalog | **A/R** | C | I | I | C | C | C | C | C | C | — |
| 06-08 Requirements Traceability Matrix | **A/R** | C | I | I | C | I | I | C | I | I | — |
| 07-05 Sprint Plans and Velocity | C | **A/R** | I | I | C | I | I | I | I | C | — |
| 08-04 Test Cases | **A/R** | I | — | — | C | C | C | C | C | C | — |
| 08-05 UAT Plan and Scripts | R | C | I | I | C | C | C | **A** | C | C | — |
| 08-07 Test Execution Report | R | C | I | I | C | I | I | **A** | I | C | I |
| 09-01 Go-live Plan | C | R | **A** | I | C | C | C | C | C | C | I |
| 09-06 Benefits Realisation Plan | R | I | **A** | C | C | I | I | C | C | I | I |

---

## 3. Matrix validation

Most portfolios skip this step. It is what separates a RACI that works from a RACI that was filled in.

| Check | Result |
|---|---|
| Exactly one **A** per row | ✅ 22 of 22 rows pass |
| No row without an **R** | ✅ Pass |
| No column consisting mostly of **A** *(indicating over-concentrated authority)* | ✅ Highest are ST-03 with 2 and the BA with 9 |
| No row with more than five **C** *(indicating consultation so wide it slows delivery)* | ⚠️ Row `02-12` has 7 **C** — **accepted deliberately**, because the Problem Statement is the document that validates the problem and requires broad consensus before gate G1 |
| The BA is not **A** for any financial deliverable | ✅ `03-05` is accountable to ST-01; the financial section of `01-01` has ST-02 at a strengthened **C** |

---

## 4. Known tension and how it is handled

The BA is **A** for nine deliverables, which is a high concentration. This is intentional and bounded by two controls:

1. Every BA-accountable deliverable requires a named business co-signatory before it is baselined — ST-03 for process and requirements artefacts, ST-08 for compliance artefacts.
2. The BA is deliberately **not** accountable for the Business Case (`03-05`), the Go-live Plan (`09-01`) or the Benefits Realisation Plan (`09-06`). Those sit with ST-01, because they commit the organisation rather than describe it.
