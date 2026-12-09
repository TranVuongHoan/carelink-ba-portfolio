# 04-12 — AS-IS ANALYSIS REPORT

`Project-CareLink_04-12_AsIs-Analysis-Report_v1.0`
**Date:** 26 June 2026 · **Accountable:** Lead Business Analyst · **Approved:** ST-03 Fiona Grady, ST-12 Michael Chen

> `[Applied knowledge: Ch 10.6 Choosing the right model · Ch 12.1 Business process mapping · Ch 12.6 Business process improvement · Ch 13.1 Why data modelling matters · Ch 9.1 Why Business Analysts need visualisation]`

---

## EXECUTIVE SUMMARY

Phase 2 established **what** is wrong and **why**. Phase 4 establishes **how** — the specific process steps, data structures and information flows that produce the problem, modelled in the notation each question requires.

Eleven models were built across four notations. They agree.

| | |
|---|---|
| Processes inventoried | **16**, of which 4 modelled in full BPMN |
| Entities modelled | **20**, across conceptual, logical and physical levels |
| Fields documented | **102 — 100% of the migration scope** |
| Data stores, logical | **7** |
| **Data stores, physical** | **13 — a 1.9× fragmentation nobody designed** |
| New findings | **FND-37 to FND-74** |
| Process owners appointed | **2** — PRC-05 and PRC-15, previously unowned |

**The central result:** RC-01 is now demonstrable as a structural property rather than an inference. Four parallel record-creation paths at intake, thirteen physical stores where seven are needed, one entity (`BUSINESS_RULE`) whose authoritative source is a person, and a many-to-many relationship that every current system models as one-to-one.

---

## 1. Which notations were used, and why

> `[Applied knowledge: Ch 10.6]`
> Four notations, four questions. Using one for everything produces a diagram that answers none of them well, and that was the single most consequential modelling decision in this phase.

| Notation | Question | Deliverable | What only this showed |
|---|---|---|---|
| **BPMN** | In what sequence does work happen? | `04-02`–`04-05` | The 23-step claim process; the three modes of rostering |
| **BPMN 2.0 collaboration / conversation / choreography** | How do the parties interact? | `04-06` | **Two conversations that do not exist**; the 57-minute rework archaeology |
| **Service blueprint** | What does the participant experience? | `04-07` | **Three journey steps with no front-stage action** |
| **ERD** | What data exists and how is it related? | `04-08` | Shift ↔ Claim Line is many-to-many; `PLAN` has no identifier |
| **DFD** | How does data move and where does it rest? | `04-09` | **7 logical stores as 13 physical ones** |
| **Data dictionary** | What does each field mean and who owns it? | `04-10` | RCS has no dictionary of any kind |
| **Excel analysis** | What do the numbers actually say? | `04-11` | 2,227 high-risk records; value-Pareto ≠ count-Pareto |

### 1.1 Three things that would have been missed

| If we had used only… | We would have missed |
|---|---|
| BPMN | The two absent conversations — a process diagram cannot show an interaction that does not occur |
| ERD | The fragmentation — an ERD shows what data exists, not that it exists four times |
| Process models of any kind | The participant's experience. A blueprint was the only notation in which the 46-day silence appeared |

---

## 2. What the four process models establish

| Process | Modelled finding | Consequence |
|---|---|---|
| **PRC-01 Referral and Intake** | Four participant records created **in parallel**, from one source document, with no reconciliation step and no precedence rule | **RC-01 at the point of origin.** Every downstream conflict begins here |
| **PRC-02 Rostering** | Three modes. Mode 1 (build) is competent at 4 hrs/week; Modes 2 and 3 consume 11 hrs and appear in no description of the process | Gateway C6 has **no forcing function** — the process makes telephoning easier than recording |
| **PRC-04 Service Recording** | Three custody transfers of paper between delivery and record. **The second fails 15% of the time** | 11,007 services with no evidence. The registration exposure |
| **PRC-05 Claim Preparation** | 23 steps, 14 undocumented. **45% of elapsed time is one person applying rules from memory** at 48,000 claims a year | 85.1% of rejections are mechanical and would not survive codification |

> **The pattern across all four:** no process has a step that forces the record. Recording is always optional, always later, always somebody else's problem. That is RC-02 stated structurally, and it is why `03-03` IMP-PR02 identifies *"recording the change must be making the change"* as the behaviour change the whole benefit depends on.

---

## 3. What the data models establish

### 3.1 The comparison that settles RC-01

| | Logical | Physical |
|---|---|---|
| Data stores | 7 | **13** |
| Stores holding Participant | 1 | **4** |
| Stores holding Business Rule | 1 | **3** *(two spreadsheets, one memory)* |
| Stores under backup and access control | 7 | **9 of 13** |
| Entities with a single authoritative home | 20 | **0** |

> Placing `04-09` §3 beside §4 is the clearest single statement of RC-01 in the project. **The logical model is what RCS believes it has. The physical model is what it has.**
>
> Nobody designed the difference. It accreted, each store added to solve a local problem by somebody acting reasonably, over several years, with no step anywhere requiring reconciliation.

### 3.2 The relationship that costs AUD 331,412 a year

`SHIFT ↔ CLAIM_LINE` is genuinely many-to-many:

- **Two workers, one shift** *(TR-07)* → one shift generates two claim lines
- **Two short same-day shifts** *(TR-02)* → two shifts merge into one claim line

Every current system models it one-to-one. The compensation is a person who learned the rules from six years of rejections.

**713 R03 duplicate-line rejections a year, AUD 331,412 of claim value**, are an unresolved cardinality. The two associative entities at `04-08` §4.1–4.2 close it structurally — the rule stops needing to be remembered.

> This is the clearest demonstration in the project of what data modelling is for. **The defect is visible in the cardinality before any system is designed.**

### 3.3 The entity with no system

`BUSINESS_RULE` is read by the claim process and **written by nothing**. In the DFD it is a store with no write path; in the physical model it is two spreadsheets on one laptop and one person's memory; in the dictionary its `source_authority` field shows that **three of the fourteen rules cannot be traced to published funder guidance.**

Those three were derived empirically from rejections. Codifying them without verification would make a six-year-old guess permanent and invisible — flagged as a Phase 6 action owned by ST-08.

---

## 4. The two gaps found three times

Three notations independently identified the same two absences.

| Absence | Conversation diagram | DFD Level 0 | Service blueprint | Cost |
|---|---|---|---|---|
| **No proactive update to participants** | C13 missing | Dashed outbound flow | GAP B — journey step 7 | 312 calls/month |
| **No service record from subcontractors** | C14 missing | Dashed inbound flow | — | 324 R06 rejections/year |

> **An absence is hard to find.** Process models show what happens; only conversation diagrams and context-level DFDs make a missing interaction visible as a gap rather than as nothing at all. Both notations were used specifically because `02-08` §6.5 recorded that ST-10 — not the analyst — raised the participant-visibility question.

---

## 5. Findings produced in Phase 4

| Range | Source | Subject |
|---|---|---|
| FND-37 to FND-40 | `04-02` | Four parallel records; untimed referral loop; stale participant card; capacity judged on quarter-old data |
| FND-41 to FND-44 | `04-03` | Three rostering modes; gateway with no forcing function; credentials checked against a personal spreadsheet; the run sheet as the only field information |
| FND-45 to FND-48 | `04-04` | Three paper custody transfers; the two processes generating each other's work; notes from degraded memory; 11,007 records unrecoverable |
| FND-49 to FND-52 | `04-05` | 45% of the claim process is manual rule application; R07 is a PRC-11 failure; no truncation detection; one person can run 100% of revenue |
| FND-53 to FND-56 | `04-06` | Four inbound flows arrive by email to a person; C13 and C14 absent; 57 minutes a week of error archaeology |
| FND-57 to FND-59 | `04-07` | Three journey steps with no front stage; GAP C has a financial consequence; **service delivery is the highest-maturity core process** |
| FND-60 to FND-63 | `04-08` | Many-to-many modelled as one-to-one; `PLAN` in one mislabelled field; `BUSINESS_RULE` has no system; no entity has an authoritative home |
| FND-64 to FND-67 | `04-09` | 1.9× store fragmentation; four stores outside backup; a store with no write path; an ineffective feedback flow |
| FND-68 to FND-71 | `04-10` | No dictionary of any kind; `PLAN` has no identifier; three rules untraceable; two safety-relevant fields exist only on paper |
| FND-72 to FND-74 | `04-11` | 2,227 high-risk records; value-Pareto differs from count-Pareto; a function choice that would shift the KPI-04 baseline by 6 points |

**38 findings. None contradicts a Phase 2 finding; eleven quantify one that was previously qualitative.**

---

## 6. What Phase 4 changed about the problem

| Phase 2 said | Phase 4 adds |
|---|---|
| *"Four stores, none authoritative"* | **Thirteen physical stores where seven are needed**, and the exact creation path that produces the conflict |
| *"Fourteen rules in one person's head"* | **Three of them cannot be traced to any published source.** They were learned from rejections |
| *"9% of claims rejected"* | **713 of them are an unresolved many-to-many relationship**, not a data entry problem |
| *"3.5-day record latency"* | **Three paper custody transfers**, the second of which fails 15% of the time |
| *"312 enquiry calls a month"* | **Conversation C13 does not exist.** The calls are the only channel available |
| *"Audit evidence takes 68 hours"* | The two fields with a safety dimension exist **only on printed paper** |

> **Nothing was overturned.** Phase 4's job was to make the problem specific enough to design against, and it did — but a modelling phase that contradicted the investigation would have meant one of the two was wrong. The agreement is the result.

---

## 7. Carried into Phase 5

### 7.1 Design constraints — non-negotiable

| # | Constraint | Source |
|---|---|---|
| 1 | **One record, created once**, with other views derived. Removes the PRC-01 parallel gateway | FND-37 |
| 2 | **Recording the change must *be* making the change** — one action, not two | FND-42 |
| 3 | **Capture inside the shift**, faster than a pen, working offline with automatic sync | FND-45, FND-22, FND-24 |
| 4 | **`SHIFT_ALLOCATION` and `CLAIM_LINE_SHIFT`** carried into the To-Be data model | FND-60 |
| 5 | **`BUSINESS_RULE` as a first-class, versioned, owned entity** | FND-62, FND-66 |
| 6 | **`CLAIM_BATCH.lines_acknowledged`** — the reconciliation that closes the silent truncation | FND-51 |
| 7 | **Retention, access and deletion designed in**, signed by ST-08 before gate G3 | IMP-I04, RSK-09 |
| 8 | **`SUBCONTRACTOR` modelled now, populated in release 2** — no rework when RSK-13 lifts | FND-55 |

### 7.2 Sequencing recommendation

> **GAP C — plan expiry visibility — should move into Sprint 1**, not wait with the rest of the participant-facing scope.
>
> It requires no participant-facing channel, only that plan expiry becomes visible internally. It closes **24.0% of all claim rejections at source**, it is the cheapest of the three service-blueprint gaps, and it is the one with a direct financial consequence. `04-07` §6 carries the recommendation.

### 7.3 Open items for Phase 5

| Item | Owner | Due |
|---|---|---|
| Precedence rule for the 218 conflicting participants, written and signed | ST-12, signed ST-08 | Before G3 |
| Three untraceable rules verified against funder guidance | ST-08 | Phase 6 |
| **UR-07 participant consultation** — the gate G3 condition still stands | BA with ST-10 | Before Phase 5 ends |
| Data remediation workstream started alongside modelling | ST-12 | In progress, CST-06 |

---

## 8. A note on method

Eleven models in four notations is more modelling than a project this size usually warrants, and the temptation was to draw fewer and draw them larger.

Three findings argue against that, and all three came from a notation that would have been the one cut:

- **FND-54 and FND-55** — the two absent conversations — came from BPMN 2.0 conversation diagrams, the most easily skipped artefact in this phase.
- **FND-57** — three journey steps with no front stage — came from the service blueprint, which models nothing RCS does.
- **FND-60** — the many-to-many costing AUD 331,412 a year — came from cardinality analysis, which takes an afternoon.

> **The notation you are most tempted to skip is the one that shows what the others cannot.** Choosing the model to fit the question, rather than the question to fit the model, is the whole of Ch 10.6 — and it is worth more here than any individual diagram.
