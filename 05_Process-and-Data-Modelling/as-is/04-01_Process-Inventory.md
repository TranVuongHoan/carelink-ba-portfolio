# 04-01 — PROCESS INVENTORY

`Project-CareLink_04-01_Process-Inventory_v1.0`
**Date:** 8 June 2026 · **Owner:** Lead Business Analyst · **Approved:** ST-03 Fiona Grady

> `[Applied knowledge: Ch 11.3 Business processes — definition and distinction from activities · Ch 11.4 The five components of a process · Ch 11.5 Core and supporting processes · Ch 11.6 Process ownership and the RACI matrix · Ch 11.7 Maintaining and improving processes · Ch 10.6 Choosing the right model]`

---

## 1. Activity versus process

`01-02` modelled **what** RCS does — 21 activities across five types. This document moves to **how**: the processes that execute those activities.

The distinction is operationally real here. ACT-D02 *"Scheduling and allocating support workers"* is an activity RCS will always perform. PRC-02, the process that currently performs it, runs on a spreadsheet that is unreliable after Wednesday. The activity survives the project; the process does not.

**Every process below traces to exactly one activity.** A process with no activity is a workaround somebody invented; an activity with no process is work nobody owns. Both were found.

---

## 2. Process inventory

| ID | Process | Activity | Type | **Process owner** | Maturity | Scope |
|---|---|---|---|---|---|---|
| **PRC-01** | Referral and Intake | ACT-D01 | **Core** | ST-03 Fiona Grady | 2 | ✅ In |
| **PRC-02** | Rostering and Allocation | ACT-D02 | **Core** | ST-03 Fiona Grady | 1 | ✅ In |
| **PRC-03** | Service Delivery | ACT-D03 | **Core** | ST-03 Fiona Grady | 3 | ✅ In |
| **PRC-04** | Service Recording | ACT-D04 | **Core** | ST-03 Fiona Grady | 1 | ✅ In |
| **PRC-05** | Claim Preparation and Submission | ACT-D05 | **Core** | **ST-02 Raj Patel** *(appointed under IMP-O01)* | 2 | ✅ In |
| **PRC-06** | Participant and Family Communication | ACT-D06 | **Core** | ST-03 Fiona Grady | 2 | ⚪ Release 2 |
| **PRC-07** | Information Systems Provision | ACT-E04 | Supporting | ST-12 Michael Chen | 1 | ✅ In |
| **PRC-08** | Credential Management | ACT-E02 | Supporting | ST-08 Sandra Kovac | 2 | ⚪ Partial |
| **PRC-09** | Policy and Procedure Maintenance | ACT-E03 | Supporting | ST-08 Sandra Kovac | 3 | ⚪ Partial |
| **PRC-10** | Subcontractor Management | ACT-E05 | Supporting | ST-03 Fiona Grady | 2 | ❌ Release 2 |
| **PRC-11** | Plan Budget Monitoring | ACT-M01 | Monitoring | ST-03 Fiona Grady | 1 | ✅ In |
| **PRC-12** | Operational Performance Monitoring | ACT-M02 | Monitoring | ST-03 Fiona Grady | 1 | ✅ In |
| **PRC-13** | Compliance Monitoring and Audit Evidence | ACT-M03 | Monitoring | ST-08 Sandra Kovac | 2 | ✅ In |
| **PRC-14** | Incident and Complaint Management | ACT-C01 | Control | ST-08 Sandra Kovac | 3 | ⚪ Partial |
| **PRC-15** | Policy and Approval Control | ACT-C02 | Control | **ST-08 Sandra Kovac** *(appointed under IMP-O02)* | 1 | ✅ In |
| **PRC-16** | Data Governance and Access Control | ACT-C03 | Control | ST-12 Michael Chen | 1 | ✅ In |

**16 processes · 6 core · 4 supporting · 3 monitoring · 3 control.** Ten fully in scope.

### 2.1 Two ownership appointments made by this document

| Process | Position before | Position now | Source |
|---|---|---|---|
| **PRC-05 Claim Preparation** | **No owner.** 100% of revenue ran through a process nobody was accountable for | ST-02 Raj Patel accountable, ST-09 Colin Baptiste responsible | **IMP-O01**, condition 2 of gate G2 |
| **PRC-15 Policy and Approval Control** | Policy existed; **no owner for the 14 rules that enforce it** | ST-08 Sandra Kovac owns rule governance; ST-09 maintains; changes route through the change register | **IMP-O02**, condition 1 of gate G2 |

> This is the Nadler-Tushman Formal ↔ Informal misfit closing. `03-01` §3.2 scored that pair "poor" because the formal organisation believed the claim process had nine steps when it had twenty-three. **An owner is the mechanism by which the formal organisation finds out.**
>
> Both appointments cost nothing. Both are conditions of the Board's approval. Both are recorded here with a date so that in October nobody can claim they were implied.

---

## 3. Process RACI

> `[Applied knowledge: Ch 11.6]`
> Process-level, distinct from the deliverable-level RACI at `00-03`.

| Process | ST-02 | ST-03 | ST-04/05/06 | ST-07 | ST-08 | ST-09 | ST-12 |
|---|---|---|---|---|---|---|---|
| PRC-01 Referral and Intake | I | **A** | R | — | C | I | C |
| PRC-02 Rostering and Allocation | — | **A** | R | C | I | — | C |
| PRC-03 Service Delivery | — | **A** | C | R | C | — | — |
| PRC-04 Service Recording | — | **A** | C | **R** | C | I | C |
| PRC-05 Claim Preparation | **A** | C | C | I | C | **R** | C |
| PRC-11 Plan Budget Monitoring | C | **A/R** | C | — | I | C | — |
| PRC-12 Performance Monitoring | I | **A/R** | C | — | C | — | C |
| PRC-13 Compliance and Audit Evidence | I | C | C | C | **A/R** | C | C |
| PRC-15 Policy and Approval Control | C | C | I | I | **A/R** | C | C |
| PRC-16 Data Governance | I | C | — | — | C | — | **A/R** |
| PRC-07 Information Systems | I | C | C | I | C | C | **A/R** |

**Validation:** every row has exactly one **A**; no row lacks an **R**; no individual holds more than three **A** roles. ST-08 holds three, which is appropriate — all three are control processes.

---

## 4. The five components, per core process

> `[Applied knowledge: Ch 11.4 — inputs, outputs, events, tasks, decisions]`

### PRC-02 Rostering and Allocation

| Component | Content |
|---|---|
| **Inputs** | Participant service agreements · worker availability · worker skills and credentials · prior week's roster |
| **Outputs** | Published weekly roster · worker run sheets *(printed)* · allocation records |
| **Events** | *Start:* Wednesday roster build · *Interrupting:* shift falls through, participant cancels, worker unavailable |
| **Tasks** | Match worker to participant · check credential currency · check travel feasibility · publish · communicate changes |
| **Decisions** | Who covers a vacant shift · whether to leave a shift unfilled · whether a change needs participant consent |

### PRC-04 Service Recording

| Component | Content |
|---|---|
| **Inputs** | Printed run sheet · the shift itself · paper timesheet form |
| **Outputs** | Signed paper timesheet · progress note · *(eventually)* a spreadsheet entry |
| **Events** | *Start:* shift ends · *Interrupting:* incident occurs · *End:* record transcribed, 3.54 days later on average |
| **Tasks** | Complete timesheet · write progress note · obtain signature · return paper to office · admin transcribes |
| **Decisions** | Whether an incident requires a report · what to record when memory is uncertain |

### PRC-05 Claim Preparation and Submission

| Component | Content |
|---|---|
| **Inputs** | Rostering spreadsheet export · paper timesheets · participant list from Outlook · rate card PDF · **five private workbooks** |
| **Outputs** | Claim file in funder format · submission reference · rejection list for rework |
| **Events** | *Start:* Monday batch cycle · *Interrupting:* missing timesheet, open incident, manager co-signature required · *End:* file accepted or returned |
| **Tasks** | 23, of which **14 were undocumented** before `02-03` |
| **Decisions** | 14 tacit rules, `TR-01` to `TR-14` |

> **PRC-05 is the only process whose inputs include artefacts that exist on one person's laptop.** `02-03` §4 found five. That is not a process characteristic; it is a process defect, and it is why RSK-16 was raised during investigation rather than filed for later.

---

## 5. Process dependency

```mermaid
flowchart LR
    subgraph CORE["CORE VALUE CHAIN"]
        direction LR
        P01["PRC-01<br/>Referral and Intake<br/>maturity 2"]
        P02["PRC-02<br/>Rostering and<br/>Allocation<br/>maturity 1"]
        P03["PRC-03<br/>Service Delivery<br/>maturity 3"]
        P04["PRC-04<br/>Service Recording<br/>maturity 1"]
        P05["PRC-05<br/>Claim Preparation<br/>maturity 2"]
        P01 --> P02 --> P03 --> P04 --> P05
    end

    subgraph SUP["SUPPORTING"]
        P07["PRC-07 Information Systems<br/>maturity 1"]
        P08["PRC-08 Credentials<br/>maturity 2"]
    end

    subgraph MON["MONITORING"]
        P11["PRC-11 Plan Budget<br/>maturity 1"]
        P12["PRC-12 Performance<br/>maturity 1"]
        P13["PRC-13 Compliance<br/>maturity 2"]
    end

    subgraph CTRL["CONTROL"]
        P15["PRC-15 Policy and Approval<br/>maturity 1"]
        P16["PRC-16 Data Governance<br/>maturity 1"]
    end

    P07 ==>|"feeds every<br/>core process"| CORE
    P08 --> P02
    P04 --> P11
    P04 --> P13
    P02 --> P12
    P05 --> P11
    P11 -.->|"30.6-day delay<br/>loop effectively broken"| P02
    P12 -.->|"quarterly, too slow<br/>to inform"| P01
    P15 --> P01
    P15 --> P05
    P16 --> P07
    P13 --> P15

    classDef core fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef sup fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef mon fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef ctrl fill:#F7E9E9,stroke:#8B2F2F,color:#12202A
    class P01,P02,P03,P04,P05 core
    class P07,P08 sup
    class P11,P12,P13 mon
    class P15,P16 ctrl
```

### 5.1 What the dependency map shows

| Observation | Consequence |
|---|---|
| **PRC-07 feeds all five core processes and sits at maturity 1** | The `01-02` F1 finding restated at process level. Nothing downstream can exceed maturity 2 while it stays there |
| **Two feedback loops are drawn as dashed lines because they do not function** | PRC-11 → PRC-02 arrives 30.6 days late *(FND-12)*; PRC-12 → PRC-01 runs quarterly *(`01-02` F3)*. A monitoring process whose output arrives after the decision is not monitoring |
| **PRC-03 at maturity 3 is the highest-rated core process** | Service delivery itself is competent. **The problem is never the care.** Worth saying to a workforce whose dominant risk is scepticism |
| **PRC-15 controls both ends of the chain, at maturity 1** | Intake and submission — the two points where bad data enters and bad data leaves — are both controlled by the least mature process in the inventory |

---

## 6. Which processes get modelled in detail, and why

Four processes are modelled with full As-Is BPMN. The selection is not by size.

| Rank | Process | Deliverable | Justification |
|---|---|---|---|
| **1** | PRC-02 Rostering and Allocation | `04-03` | Largest labour-hour leakage — 11.40 hrs/week *(FND-01)*. Maturity 1 |
| **2** | PRC-04 Service Recording | `04-04` | The F6 leverage point — the only core activity producing no data directly. Drives both PP-03 and PP-06 |
| **3** | PRC-05 Claim Preparation | `04-05` | Largest monetary leakage — AUD 179,888 *(FND-08)*. 23 steps, 14 of them recovered only by protocol analysis |
| **4** | PRC-01 Referral and Intake | `04-02` | Origin of the dirty data. 54.5% cross-store conflict begins here *(FND-13)* |

**Not modelled in detail, with reasons:**

| Process | Why not |
|---|---|
| PRC-03 Service Delivery | Maturity 3 and unchanged by the project. Modelling it would produce a diagram nobody acts on |
| PRC-06 Participant Communication | Descoped to release 2 at gate G2 *(DEC-05)*. Modelling descoped scope is how a project quietly un-descopes itself |
| PRC-11, PRC-12, PRC-13 | Covered as swimlanes and data flows within the four core models rather than as standalone diagrams — they have no independent trigger |
| PRC-07, PRC-15, PRC-16 | Not sequential processes. Represented in the DFD at `04-09` and the data model at `04-08`, which is the right notation for them |

> `[Applied knowledge: Ch 10.6 — choosing the right model]`
> **A process that is not sequential should not be drawn as a flow.** PRC-16 Data Governance has no start event and no end event; it is a set of standing controls. Forcing it into BPMN would produce a diagram that is technically valid and conceptually wrong.

---

## 7. Process maintenance — what happens after the project

> `[Applied knowledge: Ch 11.7]`

The inventory is a living artefact, not a Phase 4 output.

| Obligation | Frequency | Owner |
|---|---|---|
| Review process ownership and RACI | Annually, and on any role change | ST-03 |
| Re-assess maturity against the `01-04` scale | At gate G6 and annually thereafter | BA, then ST-08 |
| Review the 14 codified rules against funder guidance | Annually and on bulletin | **ST-08** *(PRC-15 owner)* |
| Confirm no process has reverted to an undocumented state | At each internal audit | ST-08 |

> The last line exists because of what happened to PRC-05. It was documented when Rachel handed it over in 2020, and by 2026 it had drifted to 23 steps with 14 of them in one person's memory. **Processes do not stay documented by themselves.** A control that checks for drift is the difference between this inventory and the one that existed six years ago.
