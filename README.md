# Project CareLink — Business Analysis Portfolio

**Client (fictional):** Riverbend Care Services Pty Ltd (RCS) — community & allied health services provider, Adelaide, South Australia
**Project code:** RCS-2026-PRJ-014
**Role performed in this case study:** Lead Business Analyst
**Status of this pack:** **Phases 0 to 9 complete — all gates passed. Gate G6 (benefits confirmed and closure): 30 April 2027.** Live since 1 February 2027


> **This is a fictional case study.** Riverbend Care Services, its people, figures and quotations are invented for portfolio purposes. It demonstrates end-to-end business analysis method — investigation, business case, requirements, delivery, testing and benefits realisation. It is **not** a record of a real engagement. I built it with AI as a working tool, one phase at a time (see [How this was built](#how-this-was-built)).

**Start here:** `09-08_Gate-G6-Pack` (closure) · `09-02_Benefits-Realisation-Measurement` · `03-05_Business-Case` · `06-09_Traceability-Matrix` · `08-08_Gate-G5-Pack`.

---

## See it in 2 minutes

> **[Open the interactive dashboard](https://tranvuonghoan.github.io/carelink-ba-portfolio/)** (GitHub Pages) — live filters by region and service type, process models, screen mockups, the 14-KPI scorecard with definitions, and a benefits what-if slider. Every chart can be viewed as a table or downloaded as CSV.

![Headline results](docs/assets/screens/headline.png)

### The problem, in the data

![Problem](docs/assets/screens/problem.png)

### Measured results, 12 weeks after go-live

![Results](docs/assets/screens/results.png)

### Benefits what-if (does the investment survive decay?)

![Benefits](docs/assets/screens/benefits.png)

### Key screens

![Wireframes](docs/assets/screens/wireframes.png)

### Models (generated from the Mermaid source inside the deliverables)

Full-size images, one per row so the text stays readable:

![To-Be claim process](docs/assets/diagrams/tobe_claim.png)

![Data model](docs/assets/diagrams/erd.png)

![Architecture](docs/assets/diagrams/arch.png)

More diagrams (context, capability map, use cases, As-Is claim process) are in the [interactive dashboard](https://tranvuonghoan.github.io/carelink-ba-portfolio/).

---

## How this was built

I used AI (Claude) as a working tool, and I set the method rather than asking it for the whole project at once:

1. **One phase at a time.** Ten phases, from governance to benefits realisation. Each phase was delivered, then I confirmed it before the next one started. Nothing was produced "in one go".
2. **Five rules for every deliverable**, set by me up front: use real figures (not invented ones), keep 100% traceability of codes (stakeholder, requirement, story, test), draw the models as Mermaid diagrams, add an `[Applied knowledge: ...]` line naming the business-analysis technique behind the deliverable, and move to the next phase only after confirmation.
3. **Figures come from data.** The baselines (9.00% claim rejection, 3.54-day latency, 15.57% recorded within 24 hours and the rest) are recomputed from the synthetic dataset; the analysis workbook `05_Process-and-Data-Modelling/04-11_Data-Analysis-Workbook.xlsx` holds them as live formulas. The dashboard re-computes them live when you filter, and its "Data checks" panel compares the page's totals with the source files.
4. **Checking between phases.** Numbers and codes were cross-checked across documents as the project grew, and the errors found were fixed in the files rather than left in (for example a double-counted funding wave, placeholder rule codes and wrong cross-references).
5. **Who did what.** The AI drafted, calculated and formatted inside that structure. I chose the case, set the rules and scope, steered each phase, and approved it before moving on.

The project itself is fictional, and the AI-usage log in `06_To-Be-Design/05-08` is part of that fictional engagement's narrative.

---

## What this project is

RCS is a 180-staff disability and aged-care provider serving 400 participants across three regions. Revenue grew 21.4% over two years while the net surplus margin fell from 3.4% to 1.5%. The cause is not pricing — rates are set externally — it is administrative cost growing faster than scale, driven by a fragmented toolset with no single source of truth.

**Project CareLink** replaces that toolset with one integrated solution covering referral and intake, rostering, field service recording, claim preparation, operational reporting, and a self-service channel for participants and families.

This repository contains the full set of business analysis deliverables produced end-to-end, from project initiation through to benefits realisation.

---

## Deliverable index

| Folder | Deliverable | What it is | Decision it drove |
|---|---|---|---|
| `01_Project-Governance` | `00-01_Project-Charter` | Scope, objectives, constraints, assumptions, stage gates | Board authorised the discovery budget at gate G0 |
| | `00-02_Governance-Structure` | Stakeholder register, governance tiers, decision rights, escalation | Set the AUD 25k / 4-week delegation threshold that later contained scope creep |
| | `00-03_RACI-Matrix` | Deliverable-level accountability | Prevented the BA from being accountable for financial deliverables |
| | `00-04_Risk-Management-Plan` | ISO-aligned method, four identification techniques, 14-risk register, EMV analysis | Moved offline capability from "nice to have" to a mandatory design constraint |
| | `00-05_RAID-Log` | Live risks, assumptions, issues, dependencies | Surfaced that the claim process existed only in one person's head |
| | `00-06_BA-Work-Plan` | Technique selection, effort, phase-level Definition of Done | Justified spending on activity sampling instead of relying on interviews |
| `02_Strategic-Analysis` | `01-01_Organisational-Analysis` | Financial analysis, culture readiness assessment, SWOT and TOWS | Reframed CareLink from an improvement project to a viability project |
| | `01-02_Business-Activity-Model` | 21 activities across five activity types, with dependency map | Identified the four processes to model in detail at Phase 4 |
| | `01-03_CSF-KPI-Matrix` | Six critical success factors, 14 SMART KPIs, full traceability map | Established the measurement baseline every later benefit claim is tested against |
| | `01-04_Capability-Map` | 14 capabilities, maturity assessment, prioritisation | Set the build sequence for the four delivery sprints |
| `03_Business-Investigation` | `02-01_Investigation-Plan` | 12 investigation questions, technique selection, bias controls, ethics, evidence standard | Committed 38.6% of investigation effort to support workers and participants |
| | `02-02_Activity-Sampling` | 420 randomised observations plus a 194-record audit | Found 4.6 hrs/week of hidden non-value-adding work that no other method could see |
| | `02-03_Protocol-Analysis` | Think-aloud on the live claim process; 23 steps and 14 tacit rules recovered | Closed ISS-01 and raised RSK-16 key-person risk, with action taken inside Phase 2 |
| | `02-04_Interviews-and-Storytelling` | 8 semi-structured interviews plus a storytelling session | Produced the audit evidence trace and a safety-adjacent finding escalated immediately |
| | `02-05_Focus-Group-Report` | 6 support workers, no management present | Captured three dissenting views that reshaped the offline and messaging requirements |
| | `02-06_Survey-Instrument` | 22-item census instrument with pilot and analysis plan fixed in advance | Pilot wording change prevented ASM-03 being falsely recorded as failed |
| | `02-07_Survey-Results` | 104 of 120 responses, 86.7% | Validated ASM-03 organisation-wide but failed it in the Regional area; refuted ASM-07 |
| | `02-08_Workshop-Pack` | Half-day facilitated workshop, four stages, 16 attendees | Produced the single agreed problem ranking the Business Case is built on |
| | `02-09_Root-Cause-Analysis` | Two fishbones and two five-whys chains | Established four root causes, with RC-01 prerequisite to the other three |
| | `02-10_Findings-MindMap` | All 36 findings in one radial view | Exposed the cross-links between problems that the fishbones could not show |
| | `02-11_User-Role-Analysis` | Nine user roles with environment, constraint and task profiles | Split Metro and Regional support workers, making offline capture a Must rather than a Should |
| | `02-12_Problem-Statement-Report` ⭐ | The gate G1 artefact — evidence standard, seven problems, four root causes, revised leakage | Reframed the investment from an efficiency case to a viability and registration-risk case |
| `04_Business-Case` | `03-01_Gap-Analysis` | 14 capability gaps, Nadler-Tushman congruence, McKinsey 7S readiness | Showed a technology-only change would restore the same misfit around a newer system |
| | `03-02_Options-Appraisal` | Six options, two screened out, decision tree with EMV, five weighting scenarios | Closed ASM-06; documented why a sector product was not bought |
| | `03-03_Impact-Analysis-POPIT` | 34 impacts across People, Organisation, Process, Information, Technology | Closed ASM-04 by profiling the raw data; made process and rule ownership explicit scope |
| | `03-04_Risk-Analysis` | 20 risks re-scored against the chosen option, EMV, contingency adequacy | Showed the contingency does not cover the two risks that matter, and why no reserve would |
| | `03-05_Business-Case` ⭐ | Five-Case model, NPV +332,642, BCR 1.67, payback 2.6 years | Carried the investment on registration risk, not on ROI |
| | `03-06_Business-Case-Presentation` | 12-slide Board pack with anticipated questions | Gate G2 approved with seven conditions and a descope |
| `05_Process-and-Data-Modelling` | `04-01_Process-Inventory` | 16 processes, owners, RACI, dependency map | Appointed owners for two processes that had none, including the one carrying 100% of revenue |
| | `04-02`–`04-05` As-Is BPMN | Referral, rostering, service recording, claim preparation | Showed no process has a step that forces the record |
| | `04-06_Collaboration-and-Conversation` | BPMN 2.0 — collaboration, conversation, choreography | Found two conversations that do not exist |
| | `04-07_Service-Blueprint` | Participant journey against front stage, back stage, support | Found three journey steps where the participant waits and RCS is invisible |
| | `04-08_ERD` | Conceptual, logical, physical, with retention classification | Found a many-to-many relationship costing AUD 331,412 a year |
| | `04-09_DFD` | Level 0 and Level 1, logical and physical | 7 logical stores exist as 13 physical ones — RC-01 as a structural fact |
| | `04-10_Data-Dictionary` | 102 fields, sources of truth, defects, retention | Closed the Phase 4 DoD at 100% migration coverage |
| | `04-11_Data-Analysis-Workbook.xlsx` ⭐ | 126,000 rows, every baseline a live formula | Made every operational figure auditable rather than asserted |
| | `04-12_AsIs-Analysis-Report` | Synthesis across eleven models in four notations | Showed the three most skippable artefacts produced the three best findings |
| `06_To-Be-Design` | `05-00_UR-07-Consultation` | Advisory Group card sort and storytelling; closed the gate G3 condition | Found the top three participant needs require no portal — raised CR-01 and recovered an unsupported benefit line |
| | `05-01_ToBe-BPMN-Pack` | Four To-Be processes against the eight design constraints | Removed the gateway that made telephoning easier than recording |
| | `05-02_AsIs-to-ToBe-Comparison` | Gap → process change → use case → KPI, plus what gets worse | Showed 12 of 14 gaps closed and named the one that is not |
| | `05-03_Context-Diagram` | System boundary, nine interfaces, what is deliberately out | Excluded rostering automation as a capability to protect, not an inefficiency |
| | `05-04_Use-Case-Diagram` | UML, 24 use cases, include / extend / generalization | Specialised rejection handling on the measured 85.1% / 14.9% split |
| | `05-05_Use-Case-Specifications` ⭐ | Seven full specs with alternate and exception flows, fourteen summary | Made all eight design constraints testable acceptance criteria |
| | `05-06_ToBe-Data-Model` | 25 entities, 7 stores, both associative entities, 7 retention classes | Resolved the many-to-many costing AUD 331,412 a year |
| | `05-07_Solution-Architecture-Document` | Logical components, sync design, 13 NFR areas from the measured baseline | Identified idempotency as the control preventing the old defect inside the new system |
| | `05-08_AI-Usage-Log` | Seven uses, three rejections, one data-protection exception | Rejected a plausible AI-drafted migration taxonomy that would have missed every real defect |
| `07_Requirements-Engineering` | `06-01_RE-Approach` | The five RE activities, traceability rule, how the eight design constraints are protected | Closed elicitation deliberately, so thoroughness could not become scope creep |
| | `06-02_Requirements-Analysis` | 212 raw statements filtered to 136; four rejections recorded | Found two tacit rules were each two rules conflated, and one rule applied more strictly than the funder requires |
| | `06-03_Business-Requirements` | `BR-01`–`BR-18` against five business objectives | Rewrote "improve morale" as a measurable claim with a stopwatch behind it |
| | `06-04_Functional-Requirements` ⭐ | 121 requirements, 12 verified by negative test | Made "the change is always recorded" provable by failing to find a path where it wasn't |
| | `06-05_Non-Functional-Requirements` | 19 NFRs, every one with a number and a measurement condition | Scheduled six NFRs for Sprint 2 exit rather than UAT |
| | `06-06_Business-Rules` | `RULE-01`–`RULE-16`, owned by ST-08, three flagged unverified | Found a live compliance exposure in a rule applied as "about a day" |
| | `06-07_Epics-and-User-Stories` | 9 epics, 96 stories, 509 points, four spikes | Raised the spike that decides whether the chosen solution can work at all |
| | `06-08_MoSCoW-and-Release-Plan` | Must at 58.2% of effort; descope order agreed to 21 points | Put the descope order in writing before it was needed |
| | `06-09_Traceability-Matrix` | Bidirectional, with six findings and four coverage holes named | Exposed a requirement the analyst had added that nobody asked for |
| | `06-10_Requirements-Validation` | Six sessions, 34 defects, 7 sign-offs, 3 qualified | A Regional worker found a gap five phases of analysis had missed |
| | `06-11_Requirements-Baseline` ⭐ | The gate G3 pack — what is approved and what is open | Gate G3 approved with six conditions, including two spikes the Board reserved to itself |
| `08_Sprint-Delivery` | `07-01_Sprint-0-Report` ⭐ | Four spikes answered before AUD 400k was committed | Found NFR-01 unachievable as written and produced a better design than the one it tested |
| | `07-02_Wireframes` | 14 screens with layouts and interaction flows | 26 changes from four review sessions, before a screen was built |
| | `07-03_Sprint-1` | One record, roster, notification, access | A developer's question found a gap no requirement covered |
| | `07-04_Sprint-2` ⭐ | Field capture, offline sync, the forcing function | Three days of fieldwork found that the phones go flat on an 11-hour round |
| | `07-05_Sprint-3` | Claim validation, rules, reconciliation | Quantified AUD 106,418/yr under-claimed and lodged AUD 61,340 of voluntary disclosure |
| | `07-06_Sprint-4` | Reporting, audit, retention, migration | The dashboard reproduced the FY2026 baseline exactly |
| | `07-07_Sprint-Reviews` | 103 stories demonstrated, 1 rejected | A coordinator tried four routes to break the central control and failed |
| | `07-08_Rule-Configuration` | 16 rules published by ST-08, not by the project | Four of sixteen rules were wrong as practised |
| | `07-09_Interface-Specifications` | 9 interfaces, 8 built | Found a risk score that had been improved on the wrong evidence |
| | `07-10_Migration` | 218 conflicts, 11,007 declared gap, 41-minute rollback | Refusing to trust one data source found six live expired credentials |
| | `07-11_Change-Requests` | Five CRs — three approved, one noted, one declined with a price | The nil-cost change was the most consequential one |
| | `07-12_Training-and-Transition` | Role-based, CST-08 intact, management briefing before go-live | Ring-fenced AUD 34,200 against AUD 1,827 of project headroom |
| | `07-13_Gate-G4-Pack` ⭐ | Build complete — 12 of 12 negative tests passing | Re-scored a risk upward at the gate rather than leaving it flattering |
| `09_Quality-and-Testing` | `08-01_Test-Strategy` | Six test levels, severity agreed before testing began | Ran the negative suite in week 1, which turned a three-day problem into a three-week one |
| | `08-02_Test-Conditions` | 412 conditions, 100% requirement coverage | A half-hour coverage count found the condition that found the worst defect in the project |
| | `08-03_System-Integration-Test` ⭐ | 323 conditions, 54 defects, 3 Severity 1 | Found that the control carrying 100% of revenue had been passing for the wrong reason |
| | `08-04_Non-Functional-Test` | 20 NFRs at full production volume | Three of the four that failed did so only because the requirement stated a number |
| | `08-05_UAT-Plan` | 189 scripts of real work, nobody from the project in the room | Four scripts designed to fail, because every control the project depends on is an absence |
| | `08-06_UAT-Execution` ⭐ | 20 testers, 6 roles, 98.4% passed, 3 qualified sign-offs | A coordinator asked who tells the participant nobody is coming |
| | `08-07_Defect-Register` | 66 defects, 4 critical, 4 requirement issues, 3 training gaps | All four critical defects were two correct things never placed side by side |
| | `08-08_Gate-G5-Pack` ⭐ | The go-live decision across system, data, people and process | Recorded that a Severity 1 reclassification had been proposed under deadline pressure and refused |
| `10_Go-Live-and-Benefits` | `09-01_Hypercare-Report` | Four weeks of production: 247 calls, 21 defects, 99.65% availability | Found that a control one click away decays to 61% use in 14 days, and fixed it before it was a habit |
| | `09-02_Benefits-Realisation-Measurement` ⭐ | All 14 KPIs re-measured by rerunning the 2026 workbook: 5 met, 1 on track, 1 behind, 7 not yet readable | Showed 61% of missed shifts are a supply problem, and that the case holds on cash benefits alone |
| | `09-03_Post-Implementation-Review` | Problem-by-problem, root-cause-by-root-cause verdict with evidence grades | Said the solution fixed the problem commissioned, not entirely the problem the client had |
| | `09-04_Lessons-Learned` | Technique-by-technique verdict, 13 lessons each carried by an artefact | Recorded seven of the BA's own errors before the CFO found them |
| | `09-05_Benefits-Realisation-Plan` | Owners, recognition rule, calendar to August 2028, triggers | Separated cash from released time, and kept the measuring instrument frozen |
| | `09-06_Handover-and-Operational-Ownership` | 14 handover items, process and rule ownership, the BA's exit | Wrote down what only the BA knew, and the five places it will fail first |
| | `09-07_Release-2-Recommendation` | Six priced items and a sequence | Funded a discovery into the biggest loss before any build |
| | `09-08_Gate-G6-Pack` ⭐ | Closure, financial close-out, risk position, disclosures | Closed the project with a section listing what it does not claim |

---

## Coding convention

This is the traceability backbone. Every identifier below is created once and referenced unchanged for the rest of the project.

| Prefix | Object | Created in | Example |
|---|---|---|---|
| `ST-xx` | Stakeholder | Phase 0 | ST-03 |
| `PP-xx` | Pain Point | Phase 0 | PP-04 |
| `BO-xx` | Business Objective | Phase 0 | BO-02 |
| `CON-xx` | Constraint | Phase 0 | CON-01 |
| `ASM-xx` | Assumption | Phase 0 | ASM-03 |
| `RSK-xx` | Risk | Phase 0 | RSK-07 |
| `ISS-xx` / `DEP-xx` | Issue / Dependency | Phase 0 | DEP-02 |
| `DEC-xx` | Decision taken | Phase 0 | DEC-01 |
| `CSF-xx` | Critical Success Factor | Phase 1 | CSF-03 |
| `KPI-xx` | Key Performance Indicator | Phase 1 | KPI-05 |
| `CAP-xx` | Business Capability | Phase 1 | CAP-06 |
| `ACT-xx` | Business Activity | Phase 1 | ACT-D02 |
| `PRC-xx` | Business process | Phase 4 | PRC-05 |
| `ENT-xx` | Data entity | Phase 4 | ENT-09 |
| `GAP-xx` | Capability gap | Phase 3 | GAP-01 |
| `OPT-xx` | Option appraised | Phase 3 | OPT-03 |
| `IMP-xx` | POPIT impact | Phase 3 | IMP-PR03 |
| `BEN-xx` / `CST-xx` | Benefit / Cost line | Phase 3 | BEN-04 |
| `FND-xx` | Investigation Finding | Phase 2 | FND-08 |
| `IQ-xx` | Investigation Question | Phase 2 | IQ-03 |
| `TR-xx` | Tacit business rule, pending validation | Phase 2 | TR-13 |
| `UR-xx` | User Role | Phase 2 | UR-03 |
| `RC-xx` | Root Cause | Phase 2 | RC-01 |
| `PRC-xx` | Business Process | Phase 4 | PRC-02 |
| `ENT-xx` | Data Entity | Phase 4 | ENT-05 |
| `UC-xx` | Use Case | Phase 5 | UC-09 |
| `INT-xx` | Interface | Phase 5 | INT-01 |
| `AP-xx` | Architecture principle | Phase 5 | AP-02 |
| `BR-xx` | Business Requirement | Phase 6 | BR-04 |
| `FR-xxx` | Functional Requirement | Phase 6 | FR-021 |
| `NFR-xx` | Non-Functional Requirement | Phase 6 | NFR-07 |
| `RULE-xx` | Business Rule | Phase 6 | RULE-12 |
| `EP-xx` / `US-xxx` | Epic / User Story | Phase 6 | US-034 |
| `SCR-xx` | Screen / Wireframe | Phase 7 | SCR-03 |
| `TC-xxx` | Test condition | Phase 8 | TC-118 |
| `DEF-xxx` | Defect | Phase 8–9 | DEF-004 |
| `LL-xx` | Lesson learned | Phase 9 | LL-05 |
| `HO-xx` | Handover item | Phase 9 | HO-03 |
| `R2-xx` | Release 2 item | Phase 9 | R2-03 |
| `CR-xx` | Change Request | Phase 6–9 | CR-02 |
| `SP-xx` | Spike | Phase 6 | SP-01 |

**Document versioning:** `v0.x` internal draft · `v1.0` approved baseline · `v1.x` post-baseline amendment, which must cite a `CR-xx`.

---

## Phase roadmap

| Phase | Name | Weeks | BA effort (days) | Gate |
|---|---|---|---|---|
| 0 | Project initiation and governance | W1 | 5 | **G0 Charter approval ✅** |
| 1 | Organisational and strategic analysis | W2–W3 | 8 | — |
| 2 | Business problem investigation | W4–W8 | 22 | **G1 Problem validated ✅** |
| 3 | Business case and approval | W9–W10 | 9 | **G2 Investment approved ✅** |
| 4 | As-Is process and data modelling | W11–W14 | 18 | **complete ✅** |
| 5 | To-Be design and solution options | W15–W17 | 11 | **complete ✅** |
| 6 | Requirements engineering and backlog | W18–W21 | 19 | **G3 Requirements baselined ✅** |
| 7 | Sprint delivery on the platform | W22–W34 | 24 | **G4 Build complete ✅** |
| 8 | Quality, testing and UAT | W35–W39 | 15 | **G5 Go-live decision ✅ GO** |
| 9 | Go-live, handover and benefits | W40–W44 | 10 | **G6 Benefits confirmed and closure ✅** |
| | | | **141 days** | |

---

## How to read this pack

1. Start with `00-01_Project-Charter` for scope and objectives.
2. Read `01-01_Organisational-Analysis` for the financial and cultural case for change.
3. Read `01-03_CSF-KPI-Matrix` for the measurement framework — this is the document everything later is tested against.
4. Every deliverable opens with an `[Applied knowledge: ...]` note identifying the technique being demonstrated.

> All organisations, people, figures and incidents in this pack are fictional. They are constructed to be internally consistent and realistic for the sector, and are used to demonstrate business analysis practice.
