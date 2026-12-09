# 00-06 — BUSINESS ANALYST WORK PLAN

`Project-CareLink_00-06_BA-Work-Plan_v1.0`

> `[Applied knowledge: Ch 1.3 Scope of BA work · Ch 1.5 The BA learning pathway · Ch 10.6 Choosing the right model · Ch 17.1 What the RE Framework is]`

---

## 1. How techniques are selected

I do not select techniques by habit. Each is chosen against three tests: **(a)** what question needs answering, **(b)** who holds the answer and what medium they communicate best in, and **(c)** whether the confidence required justifies the time cost.

A worked example. To answer *"how much coordinator time goes to what"*, interviewing is the cheapest method and the least reliable — people misestimate their own time, and they consistently underestimate repetitive work. Activity sampling costs roughly six times more but produces a figure that will survive the CFO's scrutiny at gate G2. Because PP-01 underpins BO-01 and will be examined closely by ST-02, I chose activity sampling for the number and used interviews to explain *why* the number is what it is.

That pattern — **quantitative method for the figure, qualitative method for the reason** — runs through the whole plan.

---

## 2. Phase plan

| Ph | Name | Weeks | Primary techniques | Deliverables | BA effort (days) | Dependencies |
|---|---|---|---|---|---|---|
| 0 | Initiation and governance | W1 | Stakeholder analysis, RACI, four risk identification methods | 00-01 → 00-06 | 5 | — |
| 1 | Organisational and strategic analysis | W2–W3 | Financial analysis, SWOT, culture assessment, BAM, CSF analysis, capability mapping | 01-01 → 01-04 | 8 | DEP-02, DEP-04 |
| 2 | Business problem investigation | W4–W8 | Activity sampling, protocol analysis, interviews, storytelling, focus group, survey, facilitated workshop, root cause analysis, mind mapping, user role analysis | 02-01 → 02-12 | 22 | ASM-05, DEP-02, DEP-03 |
| 3 | Business case | W9–W10 | Gap analysis, Nadler-Tushman, McKinsey 7S, POPIT, risk analysis, decision tree, Five-Case model | 03-01 → 03-06 | 9 | Gate G1 |
| 4 | As-Is modelling | W11–W14 | BPMN, collaboration and conversation diagrams, service blueprint, ERD, DFD, data dictionary, Excel analysis | 04-01 → 04-12 | 18 | Gate G2 |
| 5 | To-Be design | W15–W17 | To-Be BPMN, context diagram, use case diagram, AI-assisted solution architecture | 05-01 → 05-08 | 11 | — |
| 6 | Requirements engineering | W18–W21 | RE Framework five stages, MoSCoW, INVEST, Three Cs, RTM, change control | 06-01 → 06-11 | 19 | — |
| 7 | Sprint delivery | W22–W34 | Scrum, story points, Planning Poker, backlog refinement, configuration support | 07-01 → 07-13 | 24 *(part-time)* | Gate G3, DEP-05 |
| 8 | Quality and testing | W35–W39 | Requirement-to-test-case mapping, UAT, exit criteria | 08-01 → 08-08 | 15 | Gate G4 |
| 9 | Go-live and benefits | W40–W44 | Deployment strategy, change management, benefits realisation | 09-01 → 09-08 | 10 | Gate G5 |
| | | | | **Total** | **141 days** | |

---

## 3. Phase-level Definition of Done

| Ph | The phase is complete when… |
|---|---|
| 0 | The Charter is signed; the stakeholder register has no blank cells; every High risk has a named Risk Owner |
| 1 | Every `BO-xx` maps to at least one `CSF-xx`; every CSF has at least two KPIs with a measured baseline |
| 2 | Every `PP-xx` has at least two independent evidence sources; ST-03 has signed off the Problem Statement |
| 3 | The Business Case covers all five cases; every rejected option has a documented reason |
| 4 | Every core process has an SME-validated As-Is model; the data dictionary covers 100% of fields to be migrated |
| 5 | Every gap in `03-01` maps to at least one process change or use case |
| 6 | 100% of requirements trace to a `BO-xx` *(DEC-03)*; the RTM has no orphan rows; the baseline is signed |
| 7 | Every user story has acceptance criteria accepted by the BA before it moves to Done |
| 8 | Every Must and Should requirement has at least one executed test case; the RTM is complete in both directions |
| 9 | Every `BO-xx` has an operating measurement method and a named reporting owner |

---

## 4. Three professional failure modes, and how I guard against them

| Pitfall | How it will present on CareLink | Self-defence built into the plan |
|---|---|---|
| **Jumping to a solution too early** | In week one somebody will say *"we just need to buy product X"* | No technology is named anywhere in the Phase 1–3 documents, even where the outcome is foreseeable; the decision tree at `03-02` must genuinely evaluate at least three options |
| **Listening to the loudest voice** | ST-03 and ST-04 will occupy most of the meeting time; 120 support workers will have almost no voice | Hard allocation: at least 35% of Phase 2 investigation effort goes to support workers and participants, regardless of management availability |
| **Documenting to deliver rather than to decide** | Sixty deliverables risk becoming a dead library | Every document carries a "decision it drove" field; any document that drives no decision is removed from the plan |

---

## 5. Technique-to-question map

| Question to answer | Technique chosen | Technique rejected, and why |
|---|---|---|
| How much coordinator time goes where? | Activity sampling | Interviews alone — self-reported time estimates are unreliable and will not survive CFO scrutiny |
| Why is the rostering process shaped the way it is? | Protocol analysis with ST-04 | Process walkthrough in a meeting room — misses the undocumented steps people perform without noticing |
| What do 120 support workers think? | Survey plus focus group | Interviews alone — not scalable; survey alone — gives frequencies without reasons |
| Why are 9% of claims rejected? | Root cause analysis with a fishbone and 5 Whys, on real rejection data | Asking ST-09 directly — produces the proximate cause, not the systemic one |
| What does the organisation actually do? | Business Activity Model | The organisation chart — shows reporting lines, not activities or dependencies |
| Which capabilities should we invest in? | Capability maturity assessment | Prioritising by pain point alone — would miss CAP-11, which is invisible as a pain point but blocks everything |
