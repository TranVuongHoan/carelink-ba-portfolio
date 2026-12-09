# 02-09 — ROOT CAUSE ANALYSIS

`Project-CareLink_02-09_Root-Cause-Analysis_v1.0`
**Date:** 2–3 April 2026 · **Inputs:** FND-01 to FND-33 · **Resolves:** IQ-04 (causal layer)

> `[Applied knowledge: Ch 2.5 Root cause analysis and 5 Whys · Ch 9.3 Fishbone diagrams · Ch 9.4 Comparing the two tools · Ch 11.4 The five components of a process · Ch 4.4 Common pitfalls of quantitative methods]`

---

## 1. Purpose and discipline

The workshop at `02-08` produced four **convergence points** — places where multiple causal lines met on the wall. Those were the room's intuition. This deliverable tests them formally.

Two tools, used for different jobs:

| Tool | Job | Why it is used here |
|---|---|---|
| **Fishbone (Ishikawa)** | **Breadth.** Force consideration of every category of cause, so the analysis does not follow the first plausible thread | Protects against the analyst's Phase 1 hypothesis determining the answer |
| **5 Whys** | **Depth.** Follow one branch down until it reaches something the organisation controls | A fishbone stops at "the spreadsheet is unreliable". 5 Whys asks why that was ever acceptable |

> **The discipline that matters.** A 5 Whys chain stops when it reaches a cause RCS can act on. It does not stop at a cause that is comfortable, and it does not continue to "because the funding system is designed badly", which is true and useless. Each chain below records explicitly where it stopped and why.

---

## 2. Fishbone 1 — Service records arrive late and cannot be trusted as evidence

*Workshop rank 1. Merges problem statements 3 and 6 as the room agreed in `02-08` §6.3.*

```mermaid
flowchart LR
    PEOPLE["PEOPLE"] --> SPINE
    PROCESS["PROCESS"] --> SPINE
    INFO["INFORMATION<br/>AND DATA"] --> SPINE
    TECH["TECHNOLOGY"] --> SPINE
    ENV["ENVIRONMENT"] --> SPINE
    POLICY["POLICY AND<br/>GOVERNANCE"] --> SPINE

    P1["Recording is unpaid<br/>time after the shift<br/>FND-19"] --> PEOPLE
    P2["Workers batch records<br/>on a single day<br/>67.3% — FND-20"] --> PEOPLE
    P3["Records written from<br/>degraded memory<br/>'something that covers it'"] --> PEOPLE
    P4["Fear that a timestamp<br/>is a monitoring tool<br/>26.9% — FND-32"] --> PEOPLE

    PR1["Recording is a separate<br/>act, later, elsewhere<br/>FND-19 / FND-20"] --> PROCESS
    PR2["No step requires the record<br/>before the next shift"] --> PROCESS
    PR3["Paper is faster than any<br/>alternative at the moment<br/>of use — FND-22"] --> PROCESS
    PR4["Changes agreed verbally,<br/>entered retrospectively<br/>FND-11"] --> PROCESS

    I1["Roster is authoritative only<br/>on Wednesday — FND-11"] --> INFO
    I2["No contemporaneous record<br/>of who delivered what<br/>FND-14 item 7"] --> INFO
    I3["Evidence lives in 6 locations,<br/>4 of them paper — FND-14"] --> INFO
    I4["Worker has no way to confirm<br/>a change registered<br/>34.6% — FND-31"] --> INFO

    T1["No capture tool exists<br/>at the point of delivery"] --> TECH
    T2["Signal lost often in Regional<br/>54.2% — FND-27"] --> TECH
    T3["Only 70.8% of Regional workers<br/>have a capable device<br/>FND-26"] --> TECH

    E1["Shifts end at night,<br/>paperwork sits in the car"] --> ENV
    E2["Regional travel removes<br/>the worker from any office"] --> ENV
    E3["Workload headroom 2.0 of 5<br/>Phase 1 culture survey"] --> ENV

    PO1["No policy requires recording<br/>within a defined window"] --> POLICY
    PO2["No control detects a shift<br/>delivered without a record"] --> POLICY
    PO3["Audit evidence assembled<br/>reactively, never maintained<br/>FND-14"] --> POLICY

    SPINE(["EFFECT<br/>Mean record latency 3.52 days<br/>Only 15.5% within 24 hours<br/>68 hours to assemble audit evidence<br/>Delivery evidence reconstructable only<br/>from an unreliable spreadsheet"])

    classDef cat fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef cause fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef effect fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class PEOPLE,PROCESS,INFO,TECH,ENV,POLICY cat
    class P1,P2,P3,P4,PR1,PR2,PR3,PR4,I1,I2,I3,I4,T1,T2,T3,E1,E2,E3,PO1,PO2,PO3 cause
    class SPINE effect
```

### 2.1 What the fishbone shows that a single thread would have missed

| Observation | Significance |
|---|---|
| **Technology is the thinnest category**, with 3 causes against Process (4) and Information (4) | A technology-first reading of this problem is not supported by the evidence. The tool is missing, but the deeper causes are structural |
| **Policy contributes three causes, all of them absences** | No window, no detection control, no maintained evidence. Nothing is being done wrongly — nothing is being required at all |
| **PR3 (paper is faster) sits under Process, not People** | It is a property of the current process, not a preference to be trained away. FND-22 established this is correct, defended by the most experienced worker in the focus group |
| **P4 and I4 point in opposite directions** | Some workers fear being timestamped; a third of workers cannot confirm their reports were registered and want more visibility, not less. The same feature serves both — this is the FND-32 framing finding |

---

## 3. 5 Whys — Chain A, from the deepest Process branch

**Starting point:** PR1 — recording is a separate act, performed later and elsewhere.

| # | Question | Answer | Evidence |
|---|---|---|---|
| **Why 1** | Why do service records arrive 3.52 days after delivery? | Because recording is a separate act performed later, not part of delivering the service | FND-19, FND-20 — 67.3% record next day or in bulk |
| **Why 2** | Why is recording a separate act? | Because the only recording medium is a paper form that must be physically returned to an office or transcribed by someone else | FND-10, `02-03` step 3 and 5 — 4 manual re-keying events per claim batch |
| **Why 3** | Why is paper the only medium? | Because no capture mechanism exists at the point of delivery, and the one that would replace it must be faster than a pen while standing in a hallway | FND-22, T1 |
| **Why 4** | Why has no capture mechanism been provided? | Because no system holds the authoritative picture of what is scheduled for a worker to capture against. There is nothing to capture *into* | FND-11, FND-13 — four stores, 54.5% field conflict, no master |
| **Why 5** | Why is there no authoritative source? | Because RCS grew from 320 to 400 participants by adding people and spreadsheets to a model designed for a smaller organisation, and no decision was ever taken to establish one | `01-01` A.3 — administrative headcount +50% against revenue +21.4% |
| **Stop** | Can RCS act on Why 5? | **Yes.** Establishing an authoritative source is a decision within RCS's control, funded within CON-01 | — |

> **Chain A terminates at: no single authoritative source of what is scheduled, changed and delivered.**
>
> Note where the chain did **not** go. At Why 3 the obvious next step was "because workers do not prioritise paperwork" — a People cause that would have led to a training and compliance response. The fishbone had already recorded FND-19 and FND-22 under Process, which blocked that turn. **Had this analysis started with 5 Whys instead of the fishbone, it would plausibly have ended at a training recommendation.**

---

## 4. Fishbone 2 — 9% of claims rejected at first submission

*Workshop rank 2.*

```mermaid
flowchart LR
    PEOPLE2["PEOPLE"] --> SPINE2
    PROCESS2["PROCESS"] --> SPINE2
    INFO2["INFORMATION<br/>AND DATA"] --> SPINE2
    TECH2["TECHNOLOGY"] --> SPINE2
    POLICY2["POLICY AND<br/>GOVERNANCE"] --> SPINE2
    EXT2["EXTERNAL"] --> SPINE2

    A1["One person holds all<br/>14 rules — FND-07"] --> PEOPLE2
    A2["Rules learned orally in 2020,<br/>modified by trial and error"] --> PEOPLE2
    A3["Manual rule application at<br/>48,000 claims per year"] --> PEOPLE2

    B1["23 steps, 14 of them<br/>undocumented — FND-06"] --> PROCESS2
    B2["7 systems and artefacts<br/>touched per batch — FND-10"] --> PROCESS2
    B3["4 manual re-keying<br/>events per batch"] --> PROCESS2
    B4["Validation happens after<br/>submission, not before"] --> PROCESS2

    C1["Plan status held in Outlook,<br/>renewals arrive by email<br/>R01 — 24.0%"] --> INFO2
    C2["Name translation list for 23<br/>participants, hand-maintained<br/>R02 — 20.6%"] --> INFO2
    C3["94 participants have conflicting<br/>plan end dates — FND-13"] --> INFO2
    C4["Roster unreliable as the source<br/>of what was delivered — FND-11"] --> INFO2

    D1["Silent truncation at 500 lines,<br/>no detection — FND-09"] --> TECH2
    D2["Rate card is a PDF,<br/>applied by eye"] --> TECH2
    D3["Tally of cancellation caps kept<br/>in a private workbook — TR-06"] --> TECH2

    E1["No control requires the 14 rules<br/>to be documented"] --> POLICY2
    E2["No reconciliation of lines<br/>submitted against acknowledged"] --> POLICY2
    E3["5 control artefacts outside<br/>backup and access control<br/>RSK-16"] --> POLICY2

    F1["Funding body may change<br/>format or rules — RSK-03"] --> EXT2
    F2["Participant spelling differs<br/>between RCS and funder"] --> EXT2

    SPINE2(["EFFECT<br/>9.0% of claims rejected at first submission<br/>4,320 claims per year<br/>AUD 179,888 rework and write-off<br/>DSO 41 days against a 30-day norm"])

    classDef cat fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef cause fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef effect fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class PEOPLE2,PROCESS2,INFO2,TECH2,POLICY2,EXT2 cat
    class A1,A2,A3,B1,B2,B3,B4,C1,C2,C3,C4,D1,D2,D3,E1,E2,E3,F1,F2 cause
    class SPINE2 effect
```

---

## 5. 5 Whys — Chain B, from the Information branch

**Starting point:** C1 — plan status held in Outlook. This branch is chosen because R01 is the single largest rejection category at 24.0%.

| # | Question | Answer | Evidence |
|---|---|---|---|
| **Why 1** | Why are 24.0% of rejections for a participant or plan not being active at the service date? | Because the plan status used at claim time was wrong or out of date | R01, 1,037 claims |
| **Why 2** | Why was the plan status wrong? | Because plan dates live in an Outlook folder and in three other stores that disagree — 94 participants have conflicting plan end dates | FND-13 |
| **Why 3** | Why do four stores hold the same field with different values? | Because each store was created to solve a local problem, and no store was ever designated as authoritative over the others | FND-13, ST-12: *"four systems that each think they're the master"* |
| **Why 4** | Why was none designated authoritative? | Because designating one requires deciding which is correct when they disagree — and the rule for deciding that has never existed. It is resolved case by case by whoever notices | FND-13, `02-03` step 7 |
| **Why 5** | Why does no rule exist? | Because the rules governing this process — all 14 of them — are held as individual tacit knowledge rather than as organisational, codified logic | FND-07 |
| **Stop** | Can RCS act on Why 5? | **Yes.** The 14 rules are now documented in `02-03` §4. Codifying and enforcing them is within scope | — |

> **Chain B terminates at: business rules held as tacit human knowledge rather than codified, enforceable logic.**
>
> **Chains A and B converge at Why 4.** Both arrive at the absence of an authoritative source before diverging — A toward the absence of a capture mechanism, B toward the absence of codified rules. This convergence is the strongest structural result of the investigation and it is why RC-01 is ranked first in §6.

---

## 6. Root causes

Four root causes survive. Each is stated as something RCS controls, with the pain points it explains and the capability that addresses it.

| ID | Root cause | Explains | Capability | Evidence |
|---|---|---|---|---|
| **RC-01** | **There is no single authoritative record of what was scheduled, changed and delivered.** Four stores hold overlapping data; none has precedence; disagreements are resolved ad hoc by whoever notices | PP-01, PP-02, PP-04 *(R01, R03)*, PP-06 | **CAP-11** Information Systems and Data Management | FND-11, FND-13, FND-14, Chains A and B |
| **RC-02** | **Recording is structured as a separate act after delivery rather than as part of it.** The medium requires a later transcription step that nothing enforces | PP-03, PP-06 | **CAP-06** Service Delivery and Recording | FND-19, FND-20, FND-22, Chain A |
| **RC-03** | **Business rules governing all revenue are held as tacit individual knowledge, not as codified enforceable logic.** Fourteen rules, five of them maintained in unbacked private workbooks | PP-04 *(R01–R05, 85.1%)*, PP-06 | **CAP-07** Billing and Claims Management | FND-06, FND-07, FND-08, Chain B |
| **RC-04** | **Information is held where the person who needs it cannot see it.** Coordinators read spreadsheets aloud; workers telephone for data RCS already holds; families call for information that exists; managers see budget data 28 days late | PP-01, PP-05, PP-07 | **CAP-11**, **CAP-08**, **CAP-13** | FND-02, FND-12, FND-15, FND-21, FND-30, FND-33 |

### 6.1 Coverage test

Every pain point must be explained by at least one root cause, or the analysis is incomplete.

| Pain point | RC-01 | RC-02 | RC-03 | RC-04 | Covered |
|---|---|---|---|---|---|
| PP-01 Manual rostering burden | ● | | | ● | ✅ |
| PP-02 Fragmented participant data | ● | | | | ✅ |
| PP-03 Paper recording, 3.52-day latency | | ● | | | ✅ |
| PP-04 9% claim rejection | ● | | ● | | ✅ |
| PP-05 No visibility of plan budget | | | | ● | ✅ |
| PP-06 Fragmented audit evidence | ● | ● | ● | | ✅ |
| PP-07 Repeat enquiry calls | | | | ● | ✅ |

**All seven pain points are explained. No root cause is redundant** — removing any one leaves at least one pain point unexplained.

### 6.2 Against the workshop's convergence points

| Workshop convergence point *(`02-08` §6.4)* | Lines | Formal root cause | Verdict |
|---|---|---|---|
| No single source of truth | 7 | **RC-01** | ✅ Confirmed |
| Recording separated in time from delivery | 5 | **RC-02** | ✅ Confirmed |
| Business rules exist only in people's heads | 4 | **RC-03** | ✅ Confirmed |
| Information cannot be seen by the person who needs it | 6 | **RC-04** | ✅ Confirmed |

The room's intuition and the formal analysis agree. That is worth stating, because it means the stakeholders already own the root causes going into gate G1 — they built them on a wall on 7 April.

---

## 7. Root cause dependency

The order in which root causes can be addressed is not a preference. It is fixed by dependency.

```mermaid
flowchart TB
    RC01["RC-01<br/>No single authoritative record<br/>CAP-11"]
    RC02["RC-02<br/>Recording separated<br/>from delivery<br/>CAP-06"]
    RC03["RC-03<br/>Rules held as<br/>tacit knowledge<br/>CAP-07"]
    RC04["RC-04<br/>Information invisible to<br/>the person who needs it<br/>CAP-11 / CAP-08 / CAP-13"]

    PP1["PP-01 Rostering burden"]
    PP2["PP-02 Fragmented data"]
    PP3["PP-03 Record latency"]
    PP4["PP-04 Claim rejection"]
    PP5["PP-05 Budget invisibility"]
    PP6["PP-06 Audit evidence"]
    PP7["PP-07 Repeat calls"]

    RC01 ==>|"nothing to capture into<br/>without this"| RC02
    RC01 ==>|"no field to enforce<br/>a rule against"| RC03
    RC01 ==>|"nothing to surface"| RC04
    RC02 -->|"supplies the<br/>contemporaneous record"| RC03
    RC02 --> PP3
    RC02 --> PP6
    RC01 --> PP2
    RC01 --> PP6
    RC03 --> PP4
    RC04 --> PP1
    RC04 --> PP5
    RC04 --> PP7
    RC01 --> PP1

    classDef rc fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef rcfirst fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef pp fill:#F7E9E9,stroke:#8B2F2F,color:#12202A
    class RC01 rcfirst
    class RC02,RC03,RC04 rc
    class PP1,PP2,PP3,PP4,PP5,PP6,PP7 pp
```

> **RC-01 is prerequisite to all three others.** There is nothing to capture into without an authoritative record, no field to enforce a rule against, and nothing to surface to the people who cannot see it.
>
> This is the same conclusion reached independently at `01-02` F1 (the Business Activity Model, where ACT-E04 feeds three core activities) and at `01-04` §5 (the capability map, where CAP-11 at level 1 caps every core capability at level 2). **Three methods, three phases, one answer.**

---

## 8. What this analysis deliberately did not conclude

| Candidate conclusion | Why it was rejected |
|---|---|
| *"Workers do not prioritise record-keeping"* | Contradicted by FND-19 and FND-22. The structure, not the attitude, produces the delay. A compliance campaign would move latency for about six weeks and then revert |
| *"Coordinators need better spreadsheet skills"* | Contradicted by FND-01. The burden is in re-keying, chasing and reporting — none of which a more skilful spreadsheet reduces |
| *"ST-09 should be more careful"* | Contradicted by FND-08. 85.1% of rejections come from manual application of mechanical rules at 48,000 claims a year. **The error rate is a property of the method, not of the person.** Six years without written procedure and the process still runs at 91% first-pass accuracy is a defence of ST-09, not a criticism |
| *"The funding body's rules are too complex"* | True and outside RCS's control. The chains stop at causes RCS can act on. RSK-03 holds the external exposure |
| *"Regional is the problem"* | Regional is where several problems are worst (FND-03, FND-05, FND-26, FND-27). It is a **severity amplifier**, not a root cause. Treating it as the problem would produce a regional fix for an organisational failure |

---

## 9. Findings register

| ID | Finding | Basis | Confidence |
|---|---|---|---|
| **FND-34** | Four root causes explain all seven pain points, with RC-01 prerequisite to the other three | Two fishbones, two 5 Whys chains, coverage test | **High** |
| **FND-35** | Chains A and B converge independently on the absence of an authoritative record at Why 4, approaching from latency and from claim rejection | 5 Whys, two chains | **High** |
| **FND-36** | The dependency order derived here matches the Business Activity Model finding F1 and the capability map prioritisation independently | `01-02` F1, `01-04` §5, §7 above | **High** — three methods, three phases |
