# PHASE 5 — COMPLETION CHECK AND HANDOVER TO PHASE 6

`Project-CareLink_Phase-5-Completion-Check_v1.0` · **Date:** 25 July 2026

---

## 1. Definition of Done verification

*Checked against `00-06`: "Every capability gap maps to a To-Be process change or a use case; the solution boundary is approved; the To-Be data model carries every design constraint."*

| Criterion | Status | Evidence |
|---|---|---|
| Every gap maps to a process change or a use case | ✅ **Pass** | `05-02` §2 — 12 closed, 1 partial, **1 declared not closed** |
| Four To-Be process models, delta marked | ✅ **Pass** | `05-01` — PRC-01, 02, 04, 05 |
| Solution boundary approved | ✅ **Pass** | `05-03` — ST-12 and ST-03, 11 July |
| Use case model with include / extend / generalization | ✅ **Pass** | `05-04` — 21 release-1 use cases, 3 release-2 |
| Use case specifications traced to UR roles | ✅ **Pass** | `05-05` — 7 in full, 14 summary, 9 of 9 roles as actors |
| To-Be data model carries all eight constraints | ✅ **Pass** | `05-06` — 25 entities, 7 stores, both associative entities |
| Retention and access designed in | ✅ **Pass** | `05-06` §7 — 7 classes, signed ST-08 24 June |
| Solution architecture with a non-functional envelope | ✅ **Pass** | `05-07` — 13 NFR areas derived from the `04-11` baseline |
| AI usage logged and verified | ✅ **Pass** | `05-08` — 7 uses, **3 rejected, 1 data-protection exception recorded** |
| Every Business Case benefit has a use case behind it | ✅ **Pass** | `05-05` §10 — 6 of 6 |

---

## 2. Gate G2 conditions — status

| # | Condition | Status |
|---|---|---|
| 1 | Rule ownership to ST-08 | ✅ Met, Phase 4 |
| 2 | Claims process ownership to ST-02 | ✅ Met, Phase 4 |
| 3 | Paper withdrawal date set and owned | ⏳ Due end of Sprint 2 |
| 4 | Offline capture field-tested in Regional | ⏳ Due end of Sprint 2 — **acceptance criterion written at `05-05` §3** |
| 5 | CST-08 training budget non-transferable | ✅ Met at gate G2 |
| 6 | Knowledge transfer in the partner contract | ⏳ Due at contract signature |
| 7 | Coordinator role conversation held | ⏳ Due before go-live — **IMP-P02, `05-02` §5** |
| 8 | **UR-07 participant consultation before baselining** | ✅ **CLOSED 2 July — `05-00`** |

> **Condition 8 was the one blocking gate G3.** It closed, and it produced `CR-01` — a scope increase that recovered a benefit line the descope had quietly left unsupported.

---

## 3. New identifiers created in Phase 5

| Prefix | Object | Range |
|---|---|---|
| `UC-xx` | Use case | **UC-01 to UC-24** *(21 release 1, 3 release 2)* |
| `ENT-xx` | Data entity | **ENT-21 to ENT-25** *(5 new)* |
| `INT-xx` | Interface | **INT-01 to INT-09** |
| `AP-xx` | Architecture principle | AP-01 to AP-08 |
| `CR-xx` | Change request | **CR-01** |
| `FND-xx` | Finding | **FND-75, FND-76** |

Running totals: `ST` 14 · `PP` 7 · `BO` 5 · `CON` 7 · `ASM` 7 *(closed)* · `RSK` 20 · `DEC` 7 · `CSF` 6 · `KPI` 14 · `CAP` 14 · `ACT` 21 · `IQ` 12 · `FND` **76** · `TR` 14 · `RC` 4 · `UR` 9 · `GAP` 14 · `OPT` 6 · `IMP` 34 · `BEN` 6 · `CST` 11 · `PRC` 16 · `ENT` **25** · `UC` **24** · `INT` 9 · `CR` **1**.

---

## 4. Risk movement

| Risk | Movement | Reason |
|---|---|---|
| **RSK-14** Participant channel inadequate | **9 → 5** | `05-00` established what participants actually need; CR-01 delivers it |
| **RSK-16** Key-person dependency | **6 → 4** | UC-17 makes rule maintenance a business task with a named owner |
| **RSK-09** Retention and access | **held at 5** | Designed in at `05-06` §7; nothing built yet |
| **RSK-19** Field app slower than paper | **held at 12 — High** | `05-05` §3 AC-1 and KPI-14 make it testable. **Not reduced; made measurable** |
| **RSK-11** Sync duplicates | **raised to 12 — High** | `05-07` §4 identified idempotency as the control. **The risk was always there; the design made it explicit** |
| **RSK-13** Subcontractor records | **held at full score** | GAP-13 is not closed in release 1 |
| **RSK-17** Funder format change | **16 → 12** | Handled as configuration under UC-17, with simulation before publication |

**One risk raised, three reduced, three held.** RSK-11 rising is the correct outcome: designing the sync layer revealed a defect mode that the As-Is could not have.

---

## 5. Two things Phase 5 got wrong, recorded

| | |
|---|---|
| **1. The participant consultation should have been held before gate G2** | `02-12` §9 declared the gap and left it to be closed "before Phase 5 ends". Had it been held before the Business Case, CR-01 would have been original scope rather than a change against an approved baseline — and the descope decision would have had better information |
| **2. BEN-05 had nothing behind it for six weeks** | DEC-05 descoped the portal on 28 May. BEN-05 (AUD 4,789/yr) was produced by that portal. From 28 May to 7 July, an approved Business Case carried a benefit with no deliverable behind it, and **nobody noticed until the gap matrix at `05-02` §6 was built** |

> The second is the more instructive. A descope decision was taken on the scope, and the benefit register was not re-tested against it. **A benefit traceability matrix built at Phase 3 rather than Phase 5 would have caught it in the room.** That is a process change for the next project, not a defect in this one — but it is worth writing down.

---

## 6. Inputs carried into Phase 6

| Phase 5 output | How Phase 6 uses it |
|---|---|
| **21 release-1 use cases** | Become epics and user stories — `06-05`. Each AC becomes a test condition |
| **7 full specifications** | The flows and exception paths become `FR-xxx` directly |
| **The eight design constraints as acceptance criteria** | Any `FR` that contradicts one is rejected, not negotiated |
| **13 NFR areas** | Become `NFR-01` to `NFR-18` |
| **The 14 tacit rules with `source_verified`** | Validated and catalogued in Phase 6. **Two were conflated and resolve into four — the catalogue is 16 rules, not 14** *(`06-06` §3)*. Three remain unverified against funder guidance |
| **`05-03` boundary** | The scope test for every requirement. Outside it → a `CR-xx` |
| **CR-01** | Notification requirements are in the release-1 baseline |
| **Controlled paper exception path** | **Must be specified in Phase 6.** `05-01` §7, UC-07 E1 |

---

## 7. Gate G3 — readiness

| Prerequisite | Status |
|---|---|
| UR-07 consultation held | ✅ `05-00` |
| Retention classification signed | ✅ ST-08, 24 June |
| Solution boundary approved | ✅ ST-12 and ST-03, 11 July |
| Precedence rule for 218 conflicting participants | 🔴 **Outstanding — due before G3** |
| Three untraceable rules verified | ⏳ Phase 6, ST-08 |
| Requirements baselined | ⏳ **Phase 6 — this is what G3 approves** |

> **One prerequisite remains outstanding.** The precedence rule for the 218 conflicting participants is owned by ST-12 and signed by ST-08, and it must exist before migration requirements can be baselined. It is carried forward visibly rather than assumed.

---

## 8. One thing to carry forward

Phase 5's best outcome came from closing a gap the analyst had failed to find.

`02-12` §9 recorded, in the gate G1 document, that participants were never asked what they want to see — and that **ST-10 raised it, not the analyst.** Closing that gap five weeks after a descope decision produced:

- **FND-75** — the three highest-ranked participant needs require no portal at all
- **CR-01** — AUD 11,400 against a descoped AUD 30,240, inside the existing headroom
- **A recovered benefit line** that had been unsupported for six weeks
- **A second, independent justification** for moving GAP C into Sprint 1

> **Declaring the gap was what made it closable.** Had `02-12` presented the investigation as complete, there would have been nothing to come back to, the descope would have stood unexamined, and release 2 would eventually have built a portal that participants ranked below three things a text message delivers.
>
> **The most valuable sentence in the Phase 2 report was the admission that the analyst missed something.** That is the transferable lesson from Phase 5.
