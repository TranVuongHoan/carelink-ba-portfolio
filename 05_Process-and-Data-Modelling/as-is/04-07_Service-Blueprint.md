# 04-07 — SERVICE BLUEPRINT

`Project-CareLink_04-07_Service-Blueprint_v1.0`
**Date:** 17 June 2026 · **Validated by:** ST-10 Participant Advisory Group representative, ST-03

> `[Applied knowledge: Ch 11.8 Service blueprints — connecting the customer journey to internal processes · Ch 11.5 Core and supporting processes · Ch 10.6 Choosing the right model]`

---

## 1. What a blueprint shows that BPMN cannot

`04-02` to `04-05` model processes from RCS's side. A participant does not experience processes; they experience a sequence of moments, most of which RCS cannot see.

A service blueprint puts the **customer journey on top** and arranges everything RCS does underneath it, separated by two lines: the **line of interaction** (what the participant sees RCS do) and the **line of visibility** (what RCS does that the participant never sees).

The value is in the vertical alignment. A gap directly beneath a journey step is a moment where the participant is waiting and nothing is happening.

---

## 2. The blueprint

```mermaid
flowchart TB
    subgraph JOURNEY["PARTICIPANT JOURNEY — what the participant experiences"]
        direction LR
        J1["1. Referred<br/>by GP, family<br/>or funder"]
        J2["2. Waits<br/>mean 11.4 days<br/>max 46"]
        J3["3. Signs service<br/>agreement"]
        J4["4. First shift<br/>arrives"]
        J5["5. Ongoing<br/>service"]
        J6["6. Something<br/>changes"]
        J7["7. Wonders what<br/>is happening"]
        J8["8. Plan nears<br/>its end"]
        J1 --> J2 --> J3 --> J4 --> J5 --> J6 --> J7 --> J8
    end

    LOI["— — — — —  LINE OF INTERACTION  — — — — —"]

    subgraph FRONT["FRONT STAGE — RCS actions the participant sees"]
        direction LR
        F1["Acknowledge<br/>referral"]
        F2["silence"]
        F3["Send and collect<br/>agreement"]
        F4["Worker attends"]
        F5["Service delivered<br/>PRC-03 maturity 3"]
        F6["Telephone call<br/>if they initiate it"]
        F7["Answer the call<br/>312/month"]
        F8["silence"]
    end

    LOV["— — — — —  LINE OF VISIBILITY  — — — — —"]

    subgraph BACK["BACK STAGE — RCS actions the participant never sees"]
        direction LR
        B1["PRC-01 eligibility<br/>and capacity check"]
        B2["PRC-01 four records<br/>created in parallel"]
        B3["PRC-01 paper file<br/>opened"]
        B4["PRC-02 allocation<br/>run sheet printed"]
        B5["PRC-04 paper record<br/>written 3.5 days later"]
        B6["PRC-02 verbal change<br/>62% unrecorded"]
        B7["Coordinator reads<br/>the spreadsheet aloud"]
        B8["PRC-05 claim rejected<br/>R01, 1,037/year"]
    end

    LOII["— — — — —  LINE OF INTERNAL INTERACTION  — — — — —"]

    subgraph SUPPORT["SUPPORT PROCESSES"]
        direction LR
        S1["PRC-15 approval control<br/>maturity 1"]
        S2["PRC-07 four stores<br/>maturity 1"]
        S3["PRC-13 compliance<br/>paper files"]
        S4["PRC-08 credentials<br/>personal spreadsheet"]
        S5["PRC-11 budget monitoring<br/>30.6 days late"]
        S6["PRC-12 performance<br/>quarterly"]
    end

    JOURNEY --> LOI --> FRONT --> LOV --> BACK --> LOII --> SUPPORT

    J2 -.->|"GAP A"| F2
    J7 -.->|"GAP B"| F7
    J8 -.->|"GAP C"| F8

    classDef j fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef f fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef b fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef s fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef line fill:#FFFFFF,stroke:#8B2F2F,stroke-dasharray:5 5,color:#8B2F2F
    class J1,J2,J3,J4,J5,J6,J7,J8 j
    class F1,F2,F3,F4,F5,F6,F7,F8 f
    class B1,B2,B3,B4,B5,B6,B7,B8 b
    class S1,S2,S3,S4,S5,S6 s
    class LOI,LOV,LOII line
```

---

## 3. The three gaps

A gap is a journey step with no meaningful front-stage action beneath it. The participant is in the process; RCS is not visible to them.

### GAP A — the wait after referral

| | |
|---|---|
| Journey step | 2 — waits |
| Front stage | **Nothing** |
| Back stage | Eligibility check, informal capacity check, information-request loop with no timer |
| Duration | Mean 11.4 days, maximum observed 46 |
| What the participant knows | That they were referred. Nothing else |

> The 46-day case was a referral stalled in the step-3 information loop at `04-02`. Nobody was ignoring it; **no step in PRC-01 owns the elapsed time**, so nothing escalated. The participant experienced six and a half weeks of silence from an organisation they had been told would help them.

### GAP B — the enquiry that has no channel

| | |
|---|---|
| Journey step | 7 — wonders what is happening |
| Front stage | RCS answers **if the participant telephones** |
| Volume | 312 repeat-type calls a month, 40.6% of all inbound |
| What four of the six types are | Requests for information RCS already holds — who is coming, who is replacing them, how much budget is left, did the service happen |

> This is conversation **C14** at `04-06` §4 seen from the participant's side. There is no outbound channel, so the only way to find out is to ask. The call lands on the coordinator already carrying 11.40 hours of non-value-adding work, which is how a service gap becomes an operational cost.

### GAP C — the plan ending

| | |
|---|---|
| Journey step | 8 — plan nears its end |
| Front stage | **Nothing** |
| Back stage | 1,037 claims a year rejected for R01, plan not active at service date |
| What the participant knows | Often nothing, until a service is questioned |

> **This is the gap with a financial consequence attached.** TR-04 exists because ST-09 compensates manually — *"if their plan runs out within a fortnight I go looking in my email for the renewal"* — six weeks downstream, in a different department, triggered by a rejection rather than by the plan.
>
> The participant, meanwhile, is the person most motivated to ensure their plan is renewed and the one least informed that it is expiring.

---

## 4. What the blueprint shows about support processes

Four of the six support processes sit at maturity 1.

| Journey step | Supported by | Maturity | Consequence |
|---|---|---|---|
| 2 Waits | PRC-12 performance *(quarterly)* | 1 | Capacity judged on data a quarter old |
| 4 First shift | PRC-08 credentials *(personal spreadsheet)* | 2 | 24 expired credentials; NCR-2025-03 |
| 5 Ongoing service | PRC-07 four stores | 1 | The run sheet is stale from Thursday |
| 8 Plan nears end | PRC-11 budget *(30.6 days late)* | 1 | Overrun discovered after write-off |

> **PRC-03 Service Delivery — the one thing the participant actually experiences — is the highest-rated core process at maturity 3.** Everything around it is at 1.
>
> This is worth stating plainly to a workforce whose dominant risk is scepticism: **the care is not the problem.** Every measured failure in this project happens before the worker arrives or after they leave.

---

## 5. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-57** | Three journey steps have no front-stage action: the post-referral wait, the enquiry, and the plan ending. The participant is in the process and RCS is invisible to them | §3 |
| **FND-58** | GAP C has a direct financial consequence — 1,037 R01 rejections a year — and the person best placed to prevent it, the participant, is the one not told | §3 |
| **FND-59** | PRC-03 Service Delivery is the highest-maturity core process. Every failure occurs in the processes surrounding the service, not in the service | §4 |

---

## 6. What the To-Be must change

1. **GAP A** — a timer and escalation on the referral loop, and an acknowledgement to the participant with an expected timeframe.
2. **GAP B** — an outbound channel. *(Descoped to release 2 at gate G2; recorded so the descope stays visible.)*
3. **GAP C** — plan expiry surfaced to the participant, the coordinator and finance **before** it causes a rejection. This is the cheapest of the three and it closes 24.0% of all claim rejections at source.
4. Support processes at maturity 1 beneath journey steps 2, 5 and 8 are the GAP-01, GAP-05 and GAP-11 priorities already carried into Phase 5.

> **Recommendation for sequencing.** GAP C should be addressed in Sprint 1 alongside the data foundation, not deferred with the rest of the participant-facing scope. It requires no participant-facing channel — only that plan expiry becomes visible internally — and it is the single highest-value item in this blueprint.
