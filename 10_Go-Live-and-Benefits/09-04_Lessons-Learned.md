# 09-04 — LESSONS LEARNED

`Project-CareLink_09-04_Lessons-Learned_v1.0`
**Basis:** nine phases · 87 defects · 6 change requests · 86 findings · 24 risks

> `[Applied knowledge: Ch 20.1 The five project phases and the BA's role · Ch 26.6 Registers for measurement and monitoring · Ch 22.4 RAID log · Ch 18.5 Traceability of change · Ch 28.4 Test reporting and closure criteria · Ch 24.2 The six phases of an Agile project]`

---

## 1. How this document is organised

A lessons-learned list that says *"communicate more"* teaches nothing. Each lesson here has **an event that happened**, **the generalisation**, and **the artefact that now carries it** — a checklist line, a template field or an agenda item. A lesson that lives in a document nobody opens at the next kick-off has not been learned.

---

## 2. Technique by technique — what paid and what did not

*Effort is relative: High = a named, multi-day activity; Medium = a few days; Low = under a day.*

### 2.1 Investigation *(Phase 2)*

| Technique | Effort | What it produced | Verdict |
|---|---|---|---|
| **Activity sampling** — 420 randomised observations, 194-record audit | **High** | **4.6 hrs/wk of hidden work no interview mentioned**; the KPI-01 baseline, **repeated unchanged in week 11** | 🟢 **Paid most.** The baseline is the reason the benefit is believed |
| **Protocol analysis** — think-aloud on a live claim | Medium | 23 steps, **14 tacit rules**; closed `ISS-01`; raised `RSK-16` | 🟢 **Paid.** Became `RC-03` and the rule catalogue |
| **Focus group** — 6 workers, no management present | Low | Three dissenting views that **reshaped offline capture and messaging** | 🟢 **Paid, disproportionately.** A fraction of the survey's effort; `CR-02` descends from it |
| **Survey** — 104 of 120, **86.7%** | Medium | **Validated `ASM-03` organisation-wide; failed it in Regional; refuted `ASM-07`** | 🟢 **Paid** — and the *failure* in one region was worth more than the validation |
| Interviews and storytelling — 8 + 1 session | Medium | Audit evidence trace (68 hrs); a safety-adjacent finding escalated at once | 🟢 **Paid.** Storytelling found what the structured questions did not |
| **Workshops** — ranking, descope order | Medium | The **descope order** that dropped four requirements at G4 *without a debate* | 🟢 **Paid at the one moment it mattered** |
| Root-cause analysis — four causes | Low | `RC-01`–`RC-04`; **the test that told us `PP-01` and `PP-07` would stay open** *(`09-03` §3)* | 🟢 **Paid** — by being a prediction that came true |
| **Diagnosis of KPI-07** *(latency as the cause of misses)* | — | Attributed missed/late shifts to data latency | 🔴 **Wrong.** **15% was records.** *(`FND-86`)* — the investigation did not decompose a 6% into its causes |

### 2.2 Analysis and modelling *(Phases 3–5)*

| Technique | Effort | Verdict |
|---|---|---|
| **Options appraisal** — weighted scoring, five weightings, EMV | Medium | 🟢 Paid — the *"visible early"* criterion was the real decision, and it was tested in Sprint 2 |
| **Gap analysis, POPIT, 7S** | Medium | 🟡 Mixed. Gap analysis fed 14 gaps → the scope. **POPIT's workforce row (2 of 5) justified ring-fencing training, which paid.** Most of the 7S output was never referenced again |
| **BPMN As-Is / To-Be** *(PRC-01…16)* | High | 🟢 Paid — and **`PRC-05` found the process in one person's head** |
| **Context diagram · use-case diagram · 7 full use-case specifications** | High | 🟡 **Diagrams paid; specifications paid unevenly.** The 7 full specs were the most-referenced documents in test design; the other 17 use cases carry a shorter form, and **the shorter form was enough for the use cases that did not touch money or access** |
| **ERD / data model** — 25 entities, 7 stores | High | 🟢 Paid — and the source of **`DEF-038`**, the retention orphaning, by being *right enough to be wrong precisely* |
| **`04-11` data analysis workbook** — live formulas, no typed figures | High | 🟢 **Paid seven times.** Baseline; benefit sizing; migration reconciliation; defect coverage count; **benefits rerun; `DEF-068`** |
| Business case — NPV, BCR, sensitivity | Medium | 🟢 Paid — **survives on cash alone** *(`09-02` §7.3)*. 🔴 **Did not separate cash from time** |
| **Risk register — 23 risks, EMV, four identification techniques** | Medium | 🟡 **Two risks drove two decisions** *(`RSK-17` re-score; `RSK-03` headroom)*. The other 21 were maintained at each gate and changed nothing |

### 2.3 Requirements and delivery *(Phases 6–7)*

| Technique | Effort | Verdict |
|---|---|---|
| **RE framework** — 212 raw statements → 136 requirements | High | 🟢 Paid — **the reduction ratio was the finding** |
| **MoSCoW with an effort cap** — Must ≤ 60% of effort | Low | 🟢 **Paid more than any other single rule.** Count (81 Must) and effort (58.2%) disagreed, and **the effort number was the honest one** |
| **INVEST stories · Definition of Ready** — 96 stories | Medium | 🟡 **Paid at readiness, not at delivery.** Stories rejected at review: **1 of 103** |
| **Spikes** — 4, in Sprint 0 | Low | 🟢 **Paid best per hour in the project.** `SP-03` *(funder receipt returns a count)* changed a design constraint *before* build |
| **Wireframes** — `SCR-01`–`SCR-14` | Medium | 🟢 Paid; 🟡 *navigation* was where 38% of hypercare calls came from, **and the wireframes tested clicks, not "where would you look first"** |
| **Traceability matrix** | High | 🟢 **Paid only because it was forward and backward** — a `CR` impact took under a day. 🟡 It tracked requirement → test, **not "what is true that no requirement states"** |
| **Change control with delegation** — AUD 25,000 / 4 weeks | Low | 🟢 **Contained five CRs and declined one at a price** |

### 2.4 Testing and closure *(Phases 8–9)*

| Technique | Verdict |
|---|---|
| **Severity defined before testing** | 🟢 Made the Sev 2 downgrade request *(`08-07` §6.1)* answerable in one paragraph |
| **Negative test suite** — 15 | 🟢 **Found the worst defect in the project — one test, week 1** |
| **Coverage count** — conditions against thresholds | 🟢 **Found `DEF-004`.** Cost half an hour |
| **Independent penetration test** | 🟢 **Found `DEF-061`.** Six phases of internal review did not |
| **UAT by the business, nobody from the project in the room** | 🟢 **Found `CR-06`.** *"Nobody is coming"* |
| **Hypercare daily triage + weekly KPI read** | 🟢 Found `FND-83` in 14 days |
| **100% requirement coverage** | 🔴 **Misleading as a quality signal.** All four Sev 1 defects sat inside it |

### 2.5 The AI usage log *(`05-08`)*

The log recorded where a draft came from and where a human re-derived it. **The two errors in this pack that reached a file — the `RULE-03` / `RULE-07` collision and the FR ranges in `06-01` / `06-02` — were both hand-typed cross-references that no source recomputed.** Every figure that was *computed* from `04-11` agreed across nine phases; every reference that was *typed* twice drifted at least once. `LL-12`.

---

## 3. The pattern that ran through everything

> **Nine of the most serious defects and findings in this project were the same shape: two things, each correct on its own, never placed beside each other.**

| Where | The two things |
|---|---|
| `DEF-004` | split path · unsplit path |
| `DEF-017` | capture clock · sync clock |
| `DEF-038` | parent's retention · child's retention |
| `DEF-061` | access rule in the UI · access rule in the API |
| `DEF-055` | the record · the view of it |
| `DEF-058` | merge · retrieval |
| **`DEF-068`** | **the dashboard's clock · the baseline's clock** |
| **`DEF-074`** | **the access fix · the cover rule** |
| `FND-85` | KPI-13 as a definition · KPI-13 as a report |

**Nobody found these by inspecting a component.** They were found by a coverage *count*, a *boundary*, a *cross-entity question*, an *outsider*, a *rerun that disagreed*, and a *reading of a report against its baseline*. None is a test of a requirement. All six are cheap.

---

## 4. The thirteen lessons

| ID | Lesson | Event | **Carried by** |
|---|---|---|---|
| **LL-01** | **Fix the baseline's *method*, not only its value — and rerun it, never rebuild it** | `04-11` rerun found `DEF-068`; a rebuild would have agreed with the dashboard | **Template:** every KPI row names its measuring method and the file that holds it |
| **LL-02** | **One code, one measure** | KPI-13 meant three things across five gates *(`FND-85`)* | **Checklist:** a KPI that changes definition gets a new code; `09-05` splits KPI-13 |
| **LL-03** | **Classify every benefit — cash, salaried time, avoided risk — in the business case, not at closure** | A fifth of the run-rate never reaches a ledger *(`FND-84`)*; the case survived only because it was tested without it | **Template:** `03-05`-style benefit table gains a *"where does it show up?"* column |
| **LL-04** | **For every KPI, ask what fraction of the gap the solution can reach** | KPI-07: **15%** of a 6% problem was records *(`FND-86`)* | **Checklist at Phase 2:** decompose a headline problem rate into its causes before choosing a solution |
| **LL-05** | **When you fix something, ask what class of thing it is** | `DEF-038` found once, fixed once; `DEF-064` → **three** rounding defects in an afternoon | **Agenda:** the closing question of every Sev 1–2 triage — *which others are like this?* |
| **LL-06** | **Budget for the four mechanisms that look like overhead** — a coverage count · boundary conditions on every threshold · a cross-entity sweep · an outsider | All four Sev 1 defects, found by those four, in **zero requirements-based tests** | **Test strategy template:** four named, costed lines |
| **LL-07** | **A field must carry the distinctions the business makes** | `source_verified` = boolean; *"unknown"* and *"ours"* looked identical for four months *(`FND-81`)* | **Data-dictionary review question:** *"what are the values of this field's counterexample?"* |
| **LL-08** | **Defer in the open, and say it at the gate** | **NFR-07 deferred, not passed** · `SP-03` degraded and disclosed · `FR-088` partial | **Gate pack format:** a mandatory *"what this pack does not claim"* section |
| **LL-09** | **Ring-fence what gets raided before the pressure arrives** | `CST-08` training made non-transferable at G2 — **nine months before it would have been taken** | **Budget template:** a *non-transferable* flag on training and hypercare |
| **LL-10** | **Price the "no"** | `CR-05` declined at **AUD 9,800**; release 2 starts from a number | **Change register:** every declined CR carries a price and a trigger |
| **LL-11** | **A control that works looks like a defect to the person it stops** | **Seven** workers blocked by `FR-019` on day 1; *"the system's broken"* | **Training pack:** every hard-stop gets a *"why am I blocked"* line before go-live |
| **LL-12** | **References typed by hand drift; generate them from the catalogue** | `RULE-03/07` collision; FR ranges in `06-01` and `06-02` | **Practice:** cross-reference by code from the catalogue, never by retyping a range or total |
| **LL-13** | **Design for the person who is absent** | *"Nobody is coming"* — the participant is the one person **no screen is for** *(`FND-80`)* | **Elicitation checklist:** for every notification, ask *"what is the event that produces no message?"* |

---

## 5. Mistakes made by the BA, recorded

| # | What | Where found | What it cost |
|---|---|---|---|
| 1 | **`RULE-03` and `RULE-07` reused for new meanings** — collided with the catalogue | Phase 6 consistency check | Recode to `RULE-15` / `RULE-16`; three files edited |
| 2 | **FR ranges in `06-01`, `06-02` did not match `06-04`** | Phase 6 | Edited; no downstream effect |
| 3 | **Per-epic MoSCoW counts disagreed with the summary** | Phase 6 | Table replaced; 81/24/5/8 and **58.2% effort** now stated |
| 4 | **`RSK-17` scored 4 on the wrong evidence** | Gate G4 | Re-scored 7; **recorded as a finding, not silently fixed** |
| 5 | **`DEF-004` passed for the wrong reason for five months** — every test used a 920-line batch, which always splits | Phase 8 | The one that could have mattered most; **found by a count, not a test** |
| 6 | **The Phase 2 diagnosis of KPI-07** | Phase 9 | Not a cost — it is the **largest finding in the project** *(`FND-86`)* |
| 7 | **The business case did not separate cash from time** | Phase 9 | None — **but it would have been a Board argument in a worse month** |

> **None of the seven reached the client uncorrected.** Items 4 and 5 were found before the gate; 6 and 7 are disclosed in the closure pack. **The test of an error log is whether the Board reads it before the CFO finds the item himself** — `ST-02` has not found any of them, because they are in `09-08` §6.

---

## 6. What would be done in week 1 of the next project

| # | Action | Because |
|---|---|---|
| 1 | **Write every KPI as *code · measure · method · file · owner* — one row, one meaning** | `LL-01`, `LL-02` |
| 2 | **Split every benefit by where it appears** | `LL-03` |
| 3 | **Decompose every headline problem rate into causes before shortlisting any solution** | `LL-04` |
| 4 | **Cost the four test mechanisms in the first test strategy draft** | `LL-06` |
| 5 | **Name, for every notification, the event that produces no message** | `LL-13` |

> **Not on the list:** *"write better requirements."* Both the Phase 8 and Phase 9 findings say the same thing — **the failures lived in what the requirements did not say**, and a better description of what they do say would not have found any of them.
