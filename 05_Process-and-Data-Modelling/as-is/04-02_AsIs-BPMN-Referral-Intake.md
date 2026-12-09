# 04-02 — AS-IS BPMN: REFERRAL AND INTAKE (PRC-01)

`Project-CareLink_04-02_AsIs-BPMN-Referral-Intake_v1.0`
**Date:** 10 June 2026 · **Validated by:** ST-03 Fiona Grady, ST-04 Tomas Nilsen · **Maturity:** 2

> `[Applied knowledge: Ch 12.1 Business process mapping · Ch 12.3 Flow charts and their limits · Ch 12.4 BPMN — the six element groups · Ch 11.4 The five components of a process]`

---

## 1. Why this process is modelled

PRC-01 produces the participant record that every downstream process depends on. 54.5% of participants carry a conflicting field across the four stores, and 94 disagree on plan end date — the single largest driver of claim rejection code R01, 24.0% of all rejections.

**The conflicts do not appear during claims. They are created here**, at the moment a record is first written into whichever store the person handling the referral happens to use.

---

## 2. BPMN element inventory

> `[Applied knowledge: Ch 12.4 — the six groups]`

| Group | Used in this model | Count |
|---|---|---|
| **Events** | Start: referral received · Intermediate: information missing, consent outstanding · End: participant active, referral declined | 6 |
| **Activities** | Tasks performed by intake, coordinator and compliance | 13 |
| **Gateways** | Exclusive (eligibility, completeness, capacity), parallel (record creation) | 6 |
| **Artifacts** | Referral form, plan document, service agreement, consent form | 4 |
| **Connections** | Sequence flows, message flows to the funder and participant | — |
| **Swimlanes** | Referrer *(external)* · Intake / SDM · Coordinator · Compliance · **the four stores** | 5 |

---

## 3. The As-Is model

```mermaid
flowchart TB
    subgraph EXT["REFERRER / PARTICIPANT — external"]
        E1(["Referral received<br/>email, phone or funder portal"])
        E2["Supply missing<br/>information"]
        E3["Sign service<br/>agreement"]
        E9(("Participant<br/>active"))
        E8(("Referral<br/>declined"))
    end

    subgraph SDM["INTAKE / SERVICE DELIVERY MANAGER — ST-03"]
        A1["Open referral<br/>no standard form"]
        G1{"Eligible?"}
        A2["Request missing<br/>information by email"]
        G2{"Information<br/>complete?"}
        A3["Check regional<br/>capacity informally"]
        G3{"Capacity<br/>available?"}
        A4["Draft service<br/>agreement"]
        A5["Email participant<br/>list update"]
    end

    subgraph COORD["COORDINATOR — ST-04/05/06"]
        A6["Add participant to<br/>rostering spreadsheet"]
        A7["Create printed<br/>participant card"]
        A8["Allocate first shift"]
    end

    subgraph COMP["COMPLIANCE — ST-08"]
        A9["Open paper file"]
        A10["File consent and<br/>agreement"]
    end

    subgraph STORES["THE FOUR STORES — no precedence"]
        S1[("ROSTER_XLSX<br/>coordinator types<br/>name and dates")]
        S2[("OUTLOOK<br/>contact created<br/>US date format")]
        S3[("PAPER_FILE<br/>physical file<br/>regional office")]
        S4[("MYOB<br/>customer card<br/>finance creates")]
    end

    E1 --> A1 --> G1
    G1 -->|No| E8
    G1 -->|Yes| G2
    G2 -->|No| A2 --> E2 --> G2
    G2 -->|Yes| A3 --> G3
    G3 -->|No| E8
    G3 -->|Yes| A4 --> E3

    E3 --> PAR{{"PARALLEL<br/>four records created<br/>independently"}}
    PAR --> A5 --> S2
    PAR --> A6 --> S1
    PAR --> A9 --> S3
    PAR --> CF["Finance creates<br/>customer card"] --> S4

    A6 --> A7 --> A8 --> E9
    A9 --> A10

    S1 -.->|"no reconciliation"| CONF
    S2 -.-> CONF
    S3 -.-> CONF
    S4 -.-> CONF
    CONF(["54.5% of participants<br/>carry a conflicting field<br/>94 disagree on plan end date"])

    classDef ext fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef store fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A

    class E1,E2,E3,E8,E9 ext
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,CF task
    class G1,G2,G3,PAR gate
    class S1,S2,S3,S4 store
    class CONF bad
```

---

## 4. Step inventory

| # | Step | Lane | Artefact touched | Issue |
|---|---|---|---|---|
| 1 | Open referral | SDM | Email, portal export or handwritten note | **No standard intake form.** Three channels, three formats |
| 2 | Eligibility check | SDM | Funder plan document | Judgement, undocumented criteria |
| 3 | Request missing information | SDM | Email | Loop with no timer — a referral can sit indefinitely |
| 4 | Informal capacity check | SDM | Conversation with coordinator | **Not data-driven.** PRC-12 output is a quarter old |
| 5 | Draft service agreement | SDM | Word template | Template version not controlled |
| 6 | Participant signs | External | Paper | Returned by post or in person |
| 7 | **Four records created in parallel** | Multiple | All four stores | **The defect.** See §5 |
| 8 | Add to rostering spreadsheet | Coordinator | ROSTER_XLSX | Name and dates typed, not selected |
| 9 | Create printed participant card | Coordinator | Paper | Access codes, preferences, allergies — **becomes stale immediately** *(FND-18)* |
| 10 | Allocate first shift | Coordinator | ROSTER_XLSX | Enters PRC-02 |
| 11 | Open paper file | Compliance | PAPER_FILE | Regional office, physical |
| 12 | File consent and agreement | Compliance | PAPER_FILE | The audit evidence trail begins |
| 13 | Create customer card | Finance | MYOB | Separate name and reference entry |

---

## 5. The defect at step 7

Four records are created **in parallel, by four people, from the same source document, into four systems with no shared field validation and no reconciliation step.**

| Store | Created by | Name format | Date format | Funding reference |
|---|---|---|---|---|
| ROSTER_XLSX | Coordinator | Typed, as heard | `dd/mm/yyyy` | Often omitted |
| OUTLOOK | SDM | `Last, First` or `First Last` | **`mm/dd/yyyy`** | Typed from the plan |
| PAPER_FILE | Compliance | As on the signed agreement | As written by hand | On the agreement |
| MYOB | Finance | As on the funder plan | `dd/mm/yy` | Reconciled to payments |

> **Nobody is doing anything wrong.** Each person creates an accurate record in the system they are responsible for. The process has no step at which the four are compared, and no rule saying which wins if they differ.
>
> This is RC-01 at the moment of creation. Every later symptom — the 94 conflicting plan end dates, the 892 R02 name-mismatch rejections, the 23-entry name translation list ST-09 maintains by hand — originates in a parallel gateway that should have been a single task.

### 5.1 Why the name translation list exists

`TR-08` — *"Twenty-three of them are spelled differently on their system than ours. I've got the list."*

The list is the manual reconciliation step that step 7 omits, performed six years later by a different person in a different department, **triggered by a claim rejection rather than by the process.** It is a control, and it lives in a spreadsheet on one laptop.

---

## 6. Process metrics

| Measure | Value | Source |
|---|---|---|
| Referrals received, FY2026 | ~180 | SDM records |
| Mean elapsed time, referral to first shift | 11.4 days | Sample of 40, Phase 2 |
| Longest observed | 46 days | Stalled in the step 3 loop |
| Participants with at least one conflicting field | **54.5% (218)** | FND-13 |
| Conflicting plan end dates | **94** | FND-13 |
| Within-store duplicates | 45 participants, 51 rows | FND-13 |
| Missing funding references at creation | 43 | Raw profiling |

---

## 7. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-37** | Four participant records are created in parallel from one source document with no reconciliation step and no precedence rule. **This is RC-01 at the point of origin** | §5, FND-13 |
| **FND-38** | The step 3 information-request loop has no timer or escalation. One referral sat 46 days | §6 |
| **FND-39** | The printed participant card created at step 9 is **never updated**. It carries access codes, preferences and allergies into the field and goes stale on the day it is printed | FND-18, §4 |
| **FND-40** | Capacity is checked informally against data a quarter old, so intake decisions are made without knowing current load | §4 step 4, `01-02` F3 |

---

## 8. What the To-Be must change

Recorded here so that Phase 5 designs against a stated requirement rather than an intuition.

1. **One record, created once**, with the other views derived rather than entered. Removes the parallel gateway.
2. **A precedence rule for the 218 existing conflicts** — IMP-I01, signed by ST-08 before gate G3.
3. **Standard intake capture** regardless of referral channel.
4. **The participant card must be live, not printed** — FND-39, and it is the same mechanism as FND-18.
5. **A timer and escalation on the information-request loop.**
6. **Capacity checked against current data**, which depends on PRC-12 being fixed, which depends on PRC-04.
