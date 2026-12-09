# 05-01 — TO-BE BPMN PACK

`Project-CareLink_05-01_ToBe-BPMN-Pack_v1.0`
**Date:** 8 July 2026 · **Validated by:** ST-03, ST-04/05/06, ST-07, ST-08, ST-09

> `[Applied knowledge: Ch 12.6 Business process improvement — As-Is and To-Be · Ch 12.4 BPMN — the six element groups · Ch 11.4 The five components of a process · Ch 11.7 Maintaining and improving processes]`

---

## 1. The design constraints these models are built against

Eight constraints from `04-12` §7.1. They are not preferences, and each traces to a measured finding.

| # | Constraint | Source |
|---|---|---|
| 1 | One record, created once; other views derived | FND-37 |
| 2 | Recording the change must **be** making the change | FND-42 |
| 3 | Capture inside the shift, faster than a pen, offline with automatic sync | FND-45, FND-22, FND-24 |
| 4 | `SHIFT_ALLOCATION` and `CLAIM_LINE_SHIFT` carried into the data model | FND-60 |
| 5 | `BUSINESS_RULE` as a first-class, versioned, owned entity | FND-62, FND-66 |
| 6 | `CLAIM_BATCH.lines_acknowledged` reconciliation | FND-51 |
| 7 | Retention, access and deletion designed in | IMP-I04, RSK-09 |
| 8 | `SUBCONTRACTOR` modelled now, populated in release 2 | FND-55 |

**Plus, from this phase:** outbound notification for service confirmation, plan balance and plan expiry — `CR-01`, approved by Project Board 7 July 2026.

> **No technology is named in these models.** They describe the process; `05-07` describes how it is built. Keeping the two apart is what allows the process to be validated by ST-09 and ST-07, neither of whom should need to care about the platform.

---

## 2. PRC-01 To-Be — Referral and Intake

### What changes

| As-Is | To-Be | Constraint |
|---|---|---|
| Four records created in parallel by four people | **One record, created once.** Views derived | 1 |
| No standard intake capture | Standard capture regardless of channel | — |
| Information-request loop with no timer | **Timer and escalation at 5 and 10 working days** | FND-38 |
| Participant card printed, stale from day one | **Live, no print step** | FND-39 |
| Capacity checked informally against quarter-old data | Capacity checked against current allocation | FND-40 |

```mermaid
flowchart TB
    subgraph EXT["REFERRER / PARTICIPANT"]
        E1(["Referral received"])
        E2["Supply missing<br/>information"]
        E3["Sign agreement"]
        E9(("Participant active"))
        E8(("Referral declined"))
    end

    subgraph INTAKE["INTAKE — ST-03"]
        A1["Capture referral<br/>standard form, any channel"]
        G1{"Eligible?"}
        A2["Request missing information"]
        T1{{"TIMER<br/>5 days: remind<br/>10 days: escalate"}}
        G2{"Complete?"}
        A3["Check current<br/>regional capacity"]
        G3{"Capacity?"}
        A4["Generate agreement"]
    end

    subgraph SYS["THE RECORD"]
        R1[("ONE PARTICIPANT RECORD<br/>created once<br/>precedence rule applied")]
        R2["Derived: coordinator view"]
        R3["Derived: compliance view"]
        R4["Derived: finance view"]
    end

    subgraph COORD["COORDINATOR"]
        A6["Allocate first shift"]
    end

    E1 --> A1 --> G1
    G1 -->|No| E8
    G1 -->|Yes| G2
    G2 -->|No| A2 --> T1 --> E2 --> G2
    T1 -.->|"10 days"| ESC["Escalate to ST-03"]
    G2 -->|Yes| A3 --> G3
    G3 -->|No| E8
    G3 -->|Yes| A4 --> E3 --> R1
    R1 --> R2 & R3 & R4
    R2 --> A6 --> E9

    classDef ext fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef rec fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class E1,E2,E3,E8,E9 ext
    class A1,A2,A3,A4,A6,ESC task
    class G1,G2,G3,T1 gate
    class R1,R2,R3,R4 rec
```

> **The parallel gateway is gone.** That single structural change is what closes 54.5% cross-store conflict, 94 plan-date disagreements and 38 funding-reference disagreements — and with them rejection codes R01 and R02, **44.6% of all rejections.**

---

## 3. PRC-02 To-Be — Rostering and Allocation

### What changes

| As-Is | To-Be | Constraint |
|---|---|---|
| Three modes; Modes 2 and 3 consume 11 hrs/week | **Mode 3 eliminated.** Workers see their own information | 1 |
| Gateway C6 has no forcing function; 62% of changes unrecorded | **Recording the change is how the change is made.** No separate update step | **2** |
| Credential currency checked against a personal spreadsheet | System blocks allocation to an expired credential | FND-43 |
| Run sheet printed Wednesday | **No print step.** Live information | FND-44 |

```mermaid
flowchart TB
    subgraph BUILD["ROSTER BUILD"]
        W0(["Wednesday"])
        W1["Open next week<br/>pre-populated from pattern"]
        W2["System shows availability<br/>and credential status"]
        G1{"Credential<br/>expired?"}
        W3["Worker not offered<br/>alert to ST-08"]
        W4["Match worker<br/>to participant"]
        G2{"All shifts<br/>covered?"}
        W5["System suggests<br/>available workers"]
        W6["Publish"]
        W9(("Roster live<br/>visible to all workers"))
    end

    subgraph CHANGE["CHANGE — the forcing function"]
        C0(["Shift falls through"])
        C1["Worker or participant<br/>reports in the system"]
        C2["Coordinator reassigns<br/>IN the system"]
        C3{"Replacement<br/>available?"}
        C4["System offers<br/>qualified available workers"]
        C5["Mark unfilled<br/>escalate to ST-03"]
        C6(("Change recorded<br/>because it was made<br/>no second step exists"))
    end

    subgraph NOTIFY["NOTIFICATION — CR-01"]
        N1["Worker notified"]
        N2["Participant notified<br/>of replacement"]
    end

    W0 --> W1 --> W2 --> G1
    G1 -->|Yes| W3 --> W4
    G1 -->|No| W4 --> G2
    G2 -->|No| W5 --> G2
    G2 -->|Yes| W6 --> W9
    W9 --> C0 --> C1 --> C2 --> C3
    C3 -->|No| C4 --> C3
    C3 -->|"No, exhausted"| C5 --> C6
    C3 -->|Yes| C6
    C6 --> N1 & N2

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef good fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class W0,W9,C0,C6 ev
    class W1,W2,W3,W4,W5,W6,C1,C2,C4,C5 task
    class G1,G2,C3 gate
    class N1,N2 good
```

> **Constraint 2 made structural.** In the As-Is, gateway C6 asked *"spreadsheet updated?"* and 62% of the time the answer was no. In the To-Be **that gateway does not exist**, because reassigning is done in the system rather than agreed by telephone and entered afterwards.
>
> You cannot make the change without recording it. That is the difference between a process redesign and a training campaign.

---

## 4. PRC-04 To-Be — Service Recording

### What changes

| As-Is | To-Be | Constraint |
|---|---|---|
| Three paper custody transfers; the second fails 15% of the time | **Zero transfers.** Captured once, at delivery | **3** |
| Written later from degraded memory | Captured in the shift | 3 |
| Offline impossible; Regional loses signal 54.2% of the time | **Offline capture, automatic sync, no user action** | 3 |
| Worker cannot confirm a report registered; 34.6% have no confidence | **Visible confirmation state** | FND-31 |
| Information printed Wednesday | Live participant information | FND-39 |

```mermaid
flowchart TB
    subgraph FIELD["SUPPORT WORKER — in the shift"]
        F0(["Shift begins"])
        F1["Open shift<br/>live participant information"]
        F2["Confirm arrival<br/>one tap"]
        F3["Deliver the service"]
        G1{"Incident?"}
        F4["Record incident<br/>in the shift"]
        F5["Confirm completion<br/>one tap"]
        F6["Record progress note<br/>while still present"]
        F7["Participant confirms"]
        F8(("Record complete<br/>before leaving"))
    end

    subgraph SYNC["CONNECTIVITY — UR-02 Regional"]
        G2{"Signal<br/>available?"}
        S1["Store locally<br/>visible 'not yet sent' state"]
        S2["Automatic retry<br/>no user action"]
        S3(("Synced<br/>worker sees confirmation"))
    end

    subgraph DOWN["DOWNSTREAM — immediate"]
        D1["Visible to coordinator"]
        D2["Available to claim preparation"]
        D3["Counts against plan budget"]
        D4["Audit evidence exists"]
        D5["Participant notified<br/>CR-01"]
    end

    F0 --> F1 --> F2 --> F3 --> G1
    G1 -->|Yes| F4 --> F5
    G1 -->|No| F5 --> F6 --> F7 --> F8
    F8 --> G2
    G2 -->|Yes| S3
    G2 -->|No| S1 --> S2 --> S3
    S3 --> D1 & D2 & D3 & D4 & D5

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef good fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class F0,F8,S3 ev
    class F1,F2,F3,F4,F5,F6,F7,S1,S2 task
    class G1,G2 gate
    class D1,D2,D3,D4,D5 good
```

> **The "later" lane is gone.** In the As-Is there were two lanes — the shift, and Sunday. The To-Be has one.
>
> **FND-22 is the hardest constraint in this model.** Paper is genuinely faster than a screen at the moment of use, and the most experienced focus group participant defended it on exactly those grounds. The To-Be answers it with **two taps for the common case** — arrive, complete — and typed input only for the progress note, which was always typed eventually.
>
> If the common case takes longer than a pen, this model fails and the benefit case fails with it. That is RSK-19, and it is measured at KPI-14.

---

## 5. PRC-05 To-Be — Claim Preparation and Submission

### What changes

| As-Is | To-Be | Constraint |
|---|---|---|
| 23 steps, 14 undocumented | **7 steps**, all documented | — |
| 45% of time applying rules from memory | **Rules applied by the system**, validated before submission | 5 |
| 4 manual re-keying events | Zero | 1 |
| Silent truncation at 500 lines, no detection | **Submit-versus-acknowledge reconciliation** | **6** |
| Rejection discovered after submission | Validation before submission | — |
| 5 control artefacts on one laptop | All absorbed; `BUSINESS_RULE` owned by ST-08 | 5 |

```mermaid
flowchart TB
    T0(["Monday batch cycle"])
    T1["System assembles<br/>completed service records"]
    T2["Rules engine applies<br/>RULE-01 to RULE-16"]
    G1{"Validation<br/>passes?"}
    T3["Exception list<br/>to ST-09 for review"]
    T4["Resolve exception<br/>reason recorded"]
    G2{"Participant over<br/>AUD 2,000 this week?"}
    T5["Route to ST-03<br/>for approval · RULE-05"]
    G3{"Open incident<br/>on any shift?"}
    T6["Hold affected lines<br/>RULE-11"]
    T7["Submit batch<br/>auto-split at 500 · RULE-13"]
    T8["RECONCILE<br/>lines sent = lines acknowledged"]
    G4{"Reconciled?"}
    T9["ALERT ST-02<br/>submission incomplete"]
    E1(("Submitted and reconciled"))
    E2(("Rejected lines<br/>target under 2%"))
    T10["Rejection mapped<br/>to code automatically"]

    T0 --> T1 --> T2 --> G1
    G1 -->|No| T3 --> T4 --> T2
    G1 -->|Yes| G2
    G2 -->|Yes| T5 --> G3
    G2 -->|No| G3
    G3 -->|Yes| T6 --> T7
    G3 -->|No| T7 --> T8 --> G4
    G4 -->|No| T9
    G4 -->|Yes| E1
    E1 -.-> E2 --> T10 --> T4

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef ctrl fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    class T0,E1 ev
    class T1,T2,T3,T4,T5,T6,T7,T10 task
    class G1,G2,G3,G4 gate
    class T8 ctrl
    class T9,E2 bad
```

### 5.1 The two new controls

| Control | Closes | Why it is a control and not a feature |
|---|---|---|
| **Pre-submission validation (T2, G1)** | 85.1% of rejections — R01 to R05 | The rules exist whether or not a system enforces them. The control is enforcement |
| **Reconciliation (T8, G4)** | FND-51 — silent truncation | A batch that cannot compare lines sent against lines acknowledged **cannot detect its own loss**. Without this, the To-Be inherits a defect whose history is unknowable |

> ST-09's role changes from *applying* the rules to *resolving exceptions* and *authoring* the rules. That is IMP-P04, and the framing matters: he is not being replaced by the system, he is the reason the system can exist.

---

## 6. Measured effect of the To-Be

| Measure | As-Is | To-Be target | KPI |
|---|---|---|---|
| Claim process steps | 23 | **7** | — |
| Claim process elapsed per batch | 4h 50m | **~55 min** | — |
| Manual re-keying events | 4 | **0** | — |
| Rejection rate | 9.00% | **≤ 2.0%** | KPI-05 |
| Record latency, mean | 3.54 days | **≤ 1.0 day** | KPI-03 |
| Recorded within 24 hours | 15.57% | **≥ 92%** | KPI-04 |
| Coordinator admin burden | 11.40 hrs/wk | **≤ 7.70** | KPI-01 |
| Cross-store conflict | 54.5% | **≤ 1.0%** | KPI-13 |
| Services with no evidence | 11,007/year | **0 going forward** | — |

> **The 11,007 historical records remain unrecoverable.** The To-Be prevents recurrence; it does not retrieve the past. `03-03` IMP-I07 carries that as a disclosure item for the July 2027 audit, and no process model changes it.

---

## 7. What the To-Be does not solve

| Problem | Why it survives |
|---|---|
| **R07 — exceeds remaining plan budget (4.9%)** | Reduced, not eliminated. Visibility prevents overruns it can see; a participant may still consume a plan faster than any alert anticipates |
| **Subcontractor services (RSK-13)** | Release 2. The data model accommodates them; the process does not yet |
| **Funder format change** | Mitigated by configuration, not removed. RSK-17 stays live and sits with ST-08 |
| **Historical evidence gaps** | Unrecoverable |
| **Paper as a fallback** | If signal and device both fail, a worker still needs a way to record. **The To-Be must define a controlled exception path, not pretend the case does not exist** — flagged for Phase 6 |

> The last row is deliberate. A To-Be model with no exception path is a model that has not met reality, and the first time a worker's phone dies they will invent a paper process nobody designed. **Better to design it.**
