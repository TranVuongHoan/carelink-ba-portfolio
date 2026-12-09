# 04-06 — COLLABORATION AND CONVERSATION DIAGRAMS

`Project-CareLink_04-06_Collaboration-and-Conversation_v1.0`
**Date:** 16 June 2026 · **Scope:** the multi-party claim and service cycle

> `[Applied knowledge: Ch 12.5 BPMN 2.0 — choreography, collaboration and conversation diagrams · Ch 12.4 The six element groups · Ch 10.6 Choosing the right model]`

---

## 1. Why BPMN 2.0 and not more process diagrams

`04-02` to `04-05` model what happens **inside** RCS. They are process diagrams: one pool, internal lanes, full detail.

They cannot show what happens **between** RCS and the four external parties it depends on, because a process diagram belongs to one organisation. The funder's internal process is not RCS's to model, and pretending otherwise produces a diagram that is wrong in a way nobody can check.

BPMN 2.0 provides three notations for exactly this, and they answer different questions.

| Notation | Question | Used here for |
|---|---|---|
| **Collaboration** | How do the parties interact, and what does each do internally? | The claim cycle — §3 |
| **Conversation** | Who talks to whom, about what, at what frequency? | The whole ecosystem — §4 |
| **Choreography** | What is the exact message sequence, with no internal detail? | The rejection and resubmission loop — §5 |

> **Choosing one and skipping the others would hide something specific.** The conversation diagram is the only place the subcontractor gap becomes visible; the choreography is the only place the rework loop's true length shows.

---

## 2. The parties

| Party | Type | Relationship |
|---|---|---|
| **RCS** | Internal | — |
| **Funding body (NDIA)** | External, regulator and payer | ST-11. 100% of revenue. High influence, low interest |
| **Participant and family** | External, customer | ST-10. ~400 households |
| **Allied health subcontractors** | External, supplier | ST-14. 4 firms, ~18 workers |
| **MYOB** | Internal system, external vendor | Accounting, receives exported data |

---

## 3. Collaboration diagram — the claim cycle

Each party is a pool. Internal detail is shown where RCS owns it, and deliberately omitted where it does not.

```mermaid
flowchart TB
    subgraph FUNDER["POOL — FUNDING BODY  (internal detail not modelled: not RCS's to know)"]
        FA(["Receive claim file"])
        FB{"Validation<br/>passes?"}
        FC["Issue payment"]
        FD["Return rejection<br/>with free-text reason"]
        FE["Publish plan<br/>and renewals"]
    end

    subgraph RCS["POOL — RIVERBEND CARE SERVICES"]
        subgraph LN1["Coordinator"]
            RA["Allocate shift"]
        end
        subgraph LN2["Support worker"]
            RB["Deliver and record<br/>on paper"]
        end
        subgraph LN3["Finance — ST-09"]
            RC["Assemble batch<br/>23 steps"]
            RD["Apply 14 tacit rules"]
            RE["Submit file"]
            RF{"Rejected?"}
            RG["Interpret free-text<br/>reason manually"]
            RH["Correct and resubmit<br/>TR-14"]
        end
        subgraph LN4["Compliance — ST-08"]
            RI["Hold claim if<br/>incident open · TR-11"]
        end
    end

    subgraph PART["POOL — PARTICIPANT AND FAMILY"]
        PA(["Receive service"])
        PB["Telephone to ask<br/>what is happening<br/>312 times a month"]
    end

    subgraph SUB["POOL — SUBCONTRACTORS"]
        SA["Deliver service"]
        SB["Email invoice<br/>reference, eventually"]
    end

    FE -.->|"message: plan document<br/>by email, to a person"| RA
    RA --> RB --> RC
    SA -.->|"message: service delivered<br/>no system link"| RC
    SB -.->|"message: invoice ref<br/>often after submission"| RC
    RC --> RD --> RI --> RE
    RE -->|"message: claim file<br/>CSV, 500-line limit"| FA
    FA --> FB
    FB -->|Yes| FC -.->|"message: payment<br/>31.1 days"| RF
    FB -->|No| FD -.->|"message: rejection<br/>free text, 32 wordings"| RF
    RF -->|Yes| RG --> RH --> RE
    RF -->|No| DONE(("Paid"))
    RB -.-> PA
    PA --> PB -.->|"message: enquiry<br/>no channel to self-serve"| RA

    classDef pool fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef ext fill:#F2F0E8,stroke:#A2461C,color:#12202A
    class FA,FC,FD,FE,PA,PB,SA,SB ext
    class RA,RB,RC,RD,RE,RG,RH,RI task
    class FB,RF gate
    class DONE pool
```

### 3.1 What the collaboration view exposes

| Observation | Consequence |
|---|---|
| **Four inbound message flows arrive by email, to a person, not to a system** | Plan documents, renewals, subcontractor invoice references, rejection reasons. Each is a manual re-entry point and each is an RC-01 contributor |
| **The rejection message carries free text, not a code** | 32 distinct wordings for 8 actual reasons. ST-09 interprets them by reading. This is why normalising the funder response is the highest-value single cleaning step |
| **The subcontractor pool has no system connection at all** | Services delivered by ST-14 enter RCS only through an emailed invoice reference that frequently arrives **after** submission — producing 324 R06 rejections |
| **The participant pool's only channel into RCS is a telephone call to a coordinator** | 312 repeat-type calls a month land on the person already carrying 11.40 hours of non-value-adding work |
| **RCS has no outbound message to the participant pool at all** | Nothing tells a family what is happening. They have to ask |

---

## 4. Conversation diagram — the ecosystem

A conversation diagram shows **which parties talk, and about what**, with no internal detail and no sequence. It is deliberately coarse, and it is the only view in which the gaps are visible as gaps.

```mermaid
flowchart LR
    RCS(("RIVERBEND<br/>CARE SERVICES"))
    FUND(("FUNDING<br/>BODY"))
    PART(("PARTICIPANT<br/>AND FAMILY"))
    SUBC(("SUB-<br/>CONTRACTORS"))
    WORK(("SUPPORT<br/>WORKERS"))
    AUD(("AUDITOR"))

    RCS ---|"C1 Claim submission<br/>weekly · file"| FUND
    RCS ---|"C2 Rejection and rework<br/>weekly · free text"| FUND
    RCS ---|"C3 Plan and renewal notice<br/>ad hoc · email to a person"| FUND
    RCS ---|"C4 Service agreement<br/>at intake · paper"| PART
    RCS ---|"C5 Service delivery<br/>daily"| PART
    RCS ---|"C6 Enquiry<br/>312/month · inbound only"| PART
    RCS ---|"C7 Allocation and run sheet<br/>weekly · printed"| WORK
    RCS ---|"C8 Shift change<br/>3.8/worker/week · telephone"| WORK
    RCS ---|"C9 Timesheet return<br/>85% of the time · paper"| WORK
    RCS ---|"C10 Service request<br/>ad hoc"| SUBC
    RCS ---|"C11 Invoice reference<br/>often late · email"| SUBC
    RCS ---|"C12 Evidence request<br/>per audit cycle · 68 hrs"| AUD
    PART -.->|"C13 MISSING<br/>no proactive update<br/>from RCS"| RCS
    SUBC -.->|"C14 MISSING<br/>no service record<br/>enters RCS systems"| RCS

    classDef party fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef gap fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    class RCS,FUND,PART,SUBC,WORK,AUD party
```

### 4.1 Conversation register

| ID | Parties | Subject | Frequency | Medium | Issue |
|---|---|---|---|---|---|
| C1 | RCS ↔ Funder | Claim submission | Weekly | CSV upload | 500-line silent truncation |
| C2 | RCS ↔ Funder | Rejection and rework | Weekly | Free text | 32 wordings, 8 reasons |
| C3 | Funder → RCS | Plan documents and renewals | Ad hoc | **Email to an individual** | 102 renewals found only in Outlook notes |
| C4 | RCS ↔ Participant | Service agreement | At intake | Paper | Audit evidence trail |
| C5 | RCS → Participant | Service delivery | Daily | In person | — |
| C6 | Participant → RCS | Enquiry | 312/month | Telephone | **Inbound only** |
| C7 | RCS → Worker | Allocation and run sheet | Weekly | **Printed** | Stale from Thursday |
| C8 | Worker ↔ RCS | Shift change | 3.8/worker/week | Telephone | 62% not recorded at the time |
| C9 | Worker → RCS | Timesheet return | 85% | Paper | 11,007 never arrive |
| C10 | RCS → Subcontractor | Service request | Ad hoc | Email | — |
| C11 | Subcontractor → RCS | Invoice reference | Late | Email | 324 R06 rejections |
| C12 | RCS → Auditor | Evidence | Per cycle | Manual assembly | 68 hrs, 6 locations |
| **C13** | **RCS → Participant** | **MISSING** | — | — | **No proactive update exists. C6 is the consequence** |
| **C14** | **Subcontractor → RCS** | **MISSING** | — | — | **No service record enters RCS. Release 2, RSK-13** |

> **The two dashed lines are the finding.** A conversation diagram is the only notation in which an absent conversation is visible, because every other diagram shows what happens rather than what does not.
>
> **C13 explains C6 entirely.** Families telephone 312 times a month because RCS has no outbound channel. FND-15 established that four of the six repeat enquiry types are requests for information RCS already holds — they are visibility failures, and C13 is the shape of that failure.

---

## 5. Choreography diagram — the rejection and resubmission loop

A choreography shows the message sequence between parties with **no internal detail on either side**. Used here because the rework loop's cost is in its length, and length is a property of the sequence.

```mermaid
sequenceDiagram
    participant RCS as RCS Finance
    participant F as Funding body
    Note over RCS: Monday batch · 4h 50m
    RCS->>F: 1. Claim file (CSV, ≤500 lines)
    Note over F: validation
    F-->>RCS: 2. Rejection, free text (9.0% of lines)
    Note over RCS: 3. Interpret 32 wordings<br/>to 8 reasons, by reading
    Note over RCS: 4. Locate source error<br/>across 7 systems
    Note over RCS: 5. Correct, apply TR-14<br/>original reference
    RCS->>F: 6. Resubmission
    F-->>RCS: 7. Payment, 31.1 days from submission
    Note over RCS,F: Mean elapsed, service to cash:<br/>35.8 days accepted · ~60 days reworked
```

### 5.1 What the choreography exposes

| Step | Cost | Why it exists |
|---|---|---|
| 3 — Interpret free text | ~22 min/batch | The funder sends prose; RCS needs a code |
| 4 — Locate the source error | ~35 min/batch | The error occurred in one of seven systems; none is authoritative |
| 5 — Correct and reapply TR-14 | ~18 min/batch | Omitting the original reference produces a fresh R03 |

> **Steps 3 and 4 together are 57 minutes a week of pure archaeology**, and step 4 exists only because of RC-01. With one authoritative record, locating the source of a rejection is a lookup rather than a search.
>
> The loop also doubles the cash cycle for 9% of revenue: 35.8 days becomes roughly 60. That is AUD 2.0 m of revenue arriving a month late every year, which is the DSO problem at `01-01` §A.5 expressed as a sequence rather than a ratio.

---

## 6. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-53** | Four inbound message flows arrive by email to an individual rather than to a system: plans, renewals, subcontractor references, rejection reasons. Each is a manual re-entry point and an RC-01 contributor | §3.1 |
| **FND-54** | **Conversation C13 does not exist.** RCS has no proactive outbound channel to participants, which fully explains the 312 inbound calls a month | §4.1 |
| **FND-55** | **Conversation C14 does not exist.** Subcontractor service records never enter RCS systems, producing 324 R06 rejections a year | §4.1, RSK-13 |
| **FND-56** | The rework choreography adds ~57 minutes a week of error archaeology, which exists only because no store is authoritative | §5.1 |

---

## 7. What the To-Be must change

1. **C3 must arrive in a system, not a mailbox.** 102 plan renewals currently exist only as free text in Outlook notes.
2. **C13 must exist** — a proactive outbound channel to participants. *(Descoped to release 2 at gate G2; the gap is recorded so the descope is visible rather than forgotten.)*
3. **C1 must carry a reconciliation** — lines submitted against lines acknowledged, closing FND-51.
4. **Step 4 of the choreography must become a lookup**, which is a property of RC-01 being closed rather than a feature to build.
5. **C14 is release 2 scope** and the Phase 4 data model must accommodate it without rework — the reason UR-09 was defined at `02-11` despite being out of scope.
