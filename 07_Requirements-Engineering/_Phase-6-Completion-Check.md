# PHASE 6 — COMPLETION CHECK AND HANDOVER TO PHASE 7

`Project-CareLink_Phase-6-Completion-Check_v1.0` · **Date:** 10 September 2026

---

## 1. Definition of Done verification

*Checked against `00-06` and `06-01` §10.*

| Criterion | Status | Evidence |
|---|---|---|
| Every requirement traced to a business objective **and** a use case | ✅ **Pass** | `06-09` §2 — 119 of 121 with a strong source, two weak sources named |
| Every requirement testable | ✅ **Pass** | `06-09` §7 — one primary method each, **12 negative tests** |
| MoSCoW applied, Must ≤ 60% of release-1 effort | ✅ **Pass** | `06-08` §3 — **58.4%** |
| The 14 tacit rules validated or carried as explicitly unverified | ✅ **Pass** | `06-06` — **14 → 16**, 3 corrections, 3 flagged |
| Each affected role validated its own requirements | ✅ **Pass** | `06-10` — six sessions, 34 defects, 7 sign-offs |
| All eight design constraints are named acceptance criteria | ✅ **Pass** | `06-09` §4 — 8 of 8 with a verification method |
| Every approved benefit has a requirement, story, sprint and KPI | ✅ **Pass** | `06-09` §3 — 6 of 6, no orphans |
| Baseline approved at gate G3 | ✅ **Pass** | `06-11` §8 — approved 9 September with six conditions |

---

## 2. Gate status

| Gate | Status |
|---|---|
| **G3 Requirements baselined** | ✅ **APPROVED 9 September 2026**, six conditions |

### Gate G2 conditions still live

| # | Condition | Status |
|---|---|---|
| 3 | Paper withdrawal date set and owned | ⏳ Sprint 2 |
| 4 | Offline capture field-tested in Regional | ⏳ **Sprint 2 — now has NFR-08 and V1's test format behind it** |
| 6 | Knowledge transfer in the partner contract | ⏳ Contract signature |
| 7 | Coordinator role conversation held | ⏳ Before go-live |
| 1, 2, 5, 8 | | ✅ Closed |

---

## 3. New identifiers created in Phase 6

| Prefix | Object | Range |
|---|---|---|
| `BR-xx` | Business requirement | **BR-01 to BR-18** |
| `FR-xxx` | Functional requirement | **FR-001 to FR-118, plus FR-051a, FR-053a, FR-108a** — **121** |
| `NFR-xx` | Non-functional requirement | **NFR-01 to NFR-19** |
| `RULE-xx` | Business rule | **RULE-01 to RULE-16** |
| `EP-xx` / `US-xxx` | Epic / user story | **EP-01 to EP-09 · US-001 to US-096** |
| `SP-xx` | Spike | **SP-01 to SP-04** |
| `ISS-xx` | Issue | **ISS-04 to ISS-07** *(4 new)* |
| `RSK-xx` | Risk | **RSK-21** |

Running totals: `ST` 14 · `PP` 7 · `BO` 5 · `CON` 7 · `ASM` 7 *(closed)* · **`RSK` 21** · **`ISS` 7** · `DEP` 5 · `DEC` 7 · `CSF` 6 · `KPI` 14 · `CAP` 14 · `ACT` 21 · `IQ` 12 · `FND` 76 · `TR` 14 *(all closed → `RULE`)* · `RC` 4 · `UR` 9 · `GAP` 14 · `OPT` 6 · `IMP` 34 · `BEN` 6 · `CST` 11 · `PRC` 16 · `ENT` 25 · `UC` 24 · `INT` 9 · `AP` 8 · `CR` 1 · **`BR` 18** · **`FR` 121** · **`NFR` 19** · **`RULE` 16** · **`EP` 9** · **`US` 96** · **`SP` 4**.

---

## 4. Risk movement

| Risk | Movement | Reason |
|---|---|---|
| **RSK-16** key-person dependency | **6 → 3** | 16 rules documented, owned by ST-08; proposal segregated from publication |
| **RSK-17** funder rule change | **12 → 8** | FR-082 verified by demonstration, not by schema inspection |
| **RSK-14** participant channel | **9 → 5** | `CR-01` approved and in Sprint 1 |
| **RSK-02** migration data quality | **6 → 4** | Precedence rule signed 1 Sep; SP-04 scheduled |
| **RSK-19** field app slower than paper | **held, 12 High** | **V1 measured the prototype at 4.2 s against NFR-01's 1.5.** Not worse — now known |
| **RSK-11** sync duplicates | **held, 12 High** | FR-054 specified; nothing built |
| **RSK-13** subcontractors | **held, full score** | Release 2 |
| **`RSK-21`** reconciliation may not be buildable as specified | **NEW, 12 High** | `ISS-06` — FR-075 assumes line-level acknowledgement, unverified |

**One raised, four reduced, three held. 21 risks, 8 High, 0 Very High.**

---

## 5. Three things Phase 6 got wrong, recorded

| | |
|---|---|
| **1. Two `TR` codes each held two rules** | `02-03` recorded ST-09's sentences, not the decisions inside them. He described both halves in one breath because in his head they are one consideration. **Caught only because `05-05` had to cite a specific rule ID at a specific step and the citation would not resolve** |
| **2. `RULE-15`'s threshold was wrong in the catalogue I wrote** | Two hours, where the funder specifies three. Caught in V3 **because ST-09 was asked to check the guidance rather than confirm from memory** — the question the 31 July workshop should have asked of all sixteen rules and asked of thirteen |
| **3. FR-075 was written in Phase 5 on an unverified assumption** | The control carrying 100% of revenue assumes the funder acknowledges claim lines individually. It passed verification and the traceability check. **ST-12 exposed it in V6 by asking a blunt question** |

> **All three are the same failure in different clothes: writing something down and treating that as having checked it.** A documented tacit rule is not a validated rule. A traceable requirement is not a feasible requirement.
>
> The methodological lesson is specific and transferable: **when a Phase 2 artefact records what somebody said, the Phase 6 job is to check it against its source — not to tidy its wording.** Thirteen of sixteen rules were checked properly. The three that were not are the three that moved.

---

## 6. Inputs carried into Phase 7

| Phase 6 output | How Phase 7 uses it |
|---|---|
| **121 FR / 19 NFR baseline** | The contract. A change needs a `CR-xx` |
| **96 user stories with acceptance criteria** | Sprint backlogs. Re-orderable; scope is not |
| **4 spikes, Sprint 0** | **SP-01 and SP-03 are Board-reportable before Sprint 2** |
| **12 negative tests** | The release gate at `06-07` §8 |
| **6 NFRs verified at Sprint 2 exit** | **Not at UAT** — `06-05` §5 |
| **Descope order to 21 points** | Agreed before it is needed. Item 6 reserved to the Board |
| **16 rules with `source_verified`** | `RULE_VERSION` seed data. Three flagged |
| **Non-descopable set — 8 FR + 2 NFR** | `06-08` §7. These are the project |

---

## 7. What Phase 7 delivers

| Deliverable | Content |
|---|---|
| `07-01` Sprint 0 report | SP-01 to SP-04 results, **including the two the Board is waiting on** |
| `07-02` Wireframe and UI specification | `SCR-xx`, against NFR-01 and NFR-15 |
| `07-03`–`07-06` Sprint 1–4 BA packs | Refined stories, rules configured, data for each sprint |
| `07-07` Sprint review and demo records | What was accepted, what was rejected |
| `07-08` Rule configuration record | `RULE_VERSION` seed data, authored by ST-08 |
| `07-09` Interface specifications | INT-01 to INT-08, **INT-01/02 built to SP-03's answer** |
| `07-10` Migration specification and dry run | 218 conflicts, 11,007 declared gap |
| `07-11` Change requests raised in build | `CR-02` onward |
| `07-12` Training and transition material | CST-08, against NFR-15's 20 minutes |
| `07-13` Gate G4 pack | Build complete, negative tests passing |

---

## 8. One thing to carry forward

Phase 6's three most valuable findings came from **asking somebody to check, rather than asking them to confirm.**

| Finding | The question that found it |
|---|---|
| `RULE-05` applied per claim, not per participant per week | *"Can you show me where that's written?"* |
| `RULE-15` threshold two hours, not three | *"Can you look it up rather than tell me?"* |
| FR-075 may not be buildable | *"Does the funder actually identify the lines?"* |

> Each took under a minute to ask. Each overturned something the project had been treating as settled for months — one of them **a requirement carrying 100% of revenue, already through verification and traceability.**
>
> **The opposite question — *"so it's two hours, is that right?"* — gets a yes every time.** `02-01` §6.2 set out bias controls for investigation interviews and then the project stopped applying them once it moved from eliciting to documenting. Validation is where that habit has to come back, and the three findings above are what it is worth.
