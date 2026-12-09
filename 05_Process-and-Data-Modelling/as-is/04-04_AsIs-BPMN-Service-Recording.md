# 04-04 — AS-IS BPMN: SERVICE RECORDING (PRC-04)

`Project-CareLink_04-04_AsIs-BPMN-Service-Recording_v1.0`
**Date:** 12 June 2026 · **Validated by:** ST-07 Daniel Moss, FG-2, FG-5, ST-08 · **Maturity:** 1

> `[Applied knowledge: Ch 12.4 BPMN — the six element groups · Ch 5.3 Storytelling sessions · Ch 11.4 The five components of a process · Ch 12.6 Business process improvement]`

---

## 1. Why this process matters more than its cost

PRC-04's direct cost is AUD 111,211 a year of support worker re-keying — not the largest line. It is modelled second by priority for a different reason.

`01-02` finding **F6** identified it as the only core activity that produces no data directly. The service is delivered; the evidence appears 3.54 days later, written from memory. **Every downstream process inherits that gap**: claims cannot reconcile, budgets cannot be monitored, and audit evidence does not exist.

It is also the process carrying the project's registration exposure. 15% of delivered services have no signed record at all.

---

## 2. The model

```mermaid
flowchart TB
    subgraph FIELD["SUPPORT WORKER — in the field"]
        F0(["Shift begins"])
        F1["Work from printed<br/>run sheet<br/>printed Wednesday"]
        F2{"Information<br/>correct?"}
        F3["Telephone the office<br/>65.4% receive stale info"]
        F4["Deliver the service"]
        F5{"Incident<br/>occurred?"}
        F6["Complete incident<br/>report, paper"]
        F7["Complete timesheet<br/>at end of shift<br/>or later"]
        F8["Obtain participant<br/>signature"]
        F9(["Shift ends<br/>paper in the car"])
    end

    subgraph LATER["SUPPORT WORKER — later, unpaid"]
        L0(["Sunday<br/>or whenever there is time"])
        L1["Write progress notes<br/>for the week<br/>from memory"]
        L2{"Remember<br/>the detail?"}
        L3["Write something<br/>that covers it"]
        L4["Return paper to<br/>the regional office"]
        L5(("Paper submitted<br/>or not"))
    end

    subgraph ADMIN["REGIONAL OFFICE ADMIN"]
        D0(["Paper received"])
        D1["Transcribe into<br/>the spreadsheet"]
        D2{"Legible and<br/>complete?"}
        D3["Telephone the worker<br/>to clarify"]
        D4(("Record exists<br/>mean 3.54 days after delivery"))
    end

    subgraph GAP["WHAT NEVER ARRIVES"]
        X(("11,007 delivered services<br/>with no paper record<br/>15% of all deliveries"))
    end

    F0 --> F1 --> F2
    F2 -->|No| F3 --> F4
    F2 -->|Yes| F4 --> F5
    F5 -->|Yes| F6 --> F7
    F5 -->|No| F7 --> F8 --> F9
    F9 --> L0 --> L1 --> L2
    L2 -->|No| L3 --> L4
    L2 -->|Yes| L4 --> L5
    L5 --> D0 --> D1 --> D2
    D2 -->|No| D3 --> D1
    D2 -->|Yes| D4

    F9 -.->|"paper lost, worker leaves,<br/>shift was cancelled then delivered"| X
    L5 -.-> X

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class F0,F9,L0,L5,D0,D4 ev
    class F1,F3,F4,F6,F7,F8,L1,L3,L4,D1,D3 task
    class F2,F5,L2,D2 gate
    class X bad
```

---

## 3. The structural defect

The process contains **three separate custody transfers of a piece of paper** between the moment a service is delivered and the moment a record exists:

| Transfer | From | To | Failure rate |
|---|---|---|---|
| 1 | The shift | The worker's bag or car | Low |
| 2 | The worker | The regional office | **15% never completes** |
| 3 | Paper | Spreadsheet | 775 transcription errors a year |

> **Recording is structured as a separate act, performed later, elsewhere, by a different person, in an unpaid moment.** That is RC-02 stated as a process property rather than a behaviour.
>
> Daniel Moss put it more precisely than any process model does: *"You finish at eight at night. The sheet's in the car. You've got another four shifts the next day. You do them on Sunday when you do the lot. By Sunday the Tuesday one is a bit fuzzy, so you write something that covers it."*

### 3.1 Why this is not a compliance problem

The obvious reading of a 3.54-day latency is that workers are not prioritising paperwork. The evidence does not support it.

| Observation | What it rules out |
|---|---|
| 67.3% record next day or in bulk — **not a minority behaviour** | Individual non-compliance |
| The most experienced focus group participant **defended paper on its merits** — faster than a screen, no battery, no signal, writable standing up *(FND-22)* | A training or attitude gap |
| 11,007 missing records concentrate in Regional and changed shifts, not in particular workers | A performance management issue |
| Workers are **uncertain whether they were paid** for shifts recorded outside the process *(FND-17)* | That the current process serves the worker |

> A compliance campaign would move the latency for about six weeks and then revert, because the structure that produces it would be unchanged. `02-09` §8 recorded this as a conclusion the analysis explicitly rejected.

---

## 4. The information gate at F2

65.4% of workers receive information that is out of date at least sometimes. The run sheet was printed on Wednesday from a roster that degrades from Thursday *(FND-11, FND-44)*.

| Branch | Consequence |
|---|---|
| Information correct | Proceed |
| Information wrong or missing | **Telephone the office** — this is the receiving end of Mode 3 in PRC-02, and it is where the 20,976 annual contacts originate |

> The two processes generate each other's work. PRC-02 prints a stale run sheet; PRC-04 telephones to correct it; PRC-02 absorbs the call. **1,448 coordinator hours a year circulate between two processes without producing anything.**

Daniel's forty minutes outside a locked door with a wrong key-safe code is this gateway failing with a safety dimension attached *(FND-18)*.

---

## 5. Process metrics

| Measure | Value | Source |
|---|---|---|
| Delivered services, FY2026 | 73,383 | `fact_shift` |
| **Mean record latency** | **3.54 days** | FND-04 |
| Median | 3.11 days | |
| 90th percentile | **6.46 days** | Corrected from the published 5.8 — `RECONCILIATION.md` item 2 |
| Maximum | 14 days | |
| **Recorded within 24 hours** | **15.57%** | KPI-04 baseline |
| Workers recording next day or in bulk | 67.3% | FND-20 |
| Worker time spent re-keying | 31.4 min/week | FND-29 |
| **Delivered services with no paper record** | **11,007 (15.0%)** | Raw profiling |
| Transcription errors per year | 775 | Raw profiling |
| Duplicate transcriptions per year | 1,121 | Raw profiling |

### 5.1 Where the long tail comes from

| Attribute | Share of records over 5 days | Share of all delivered | Over-representation |
|---|---|---|---|
| Regional | 68.9% | 25.8% | **2.67×** |
| Changed after allocation | 32.2% | 11.0% | **2.92×** |

> Both point at the same mechanism: when the paper trail is interrupted or the worker is unreachable, the record is reconstructed later from weaker memory. **A record written from memory five days after the event is poor audit evidence whether or not it is accurate** — which is the compliance dimension of what looks like an efficiency problem.

---

## 6. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-45** | The process contains three custody transfers of paper between delivery and record. The second fails 15% of the time | §3 |
| **FND-46** | PRC-02 and PRC-04 generate each other's work. 1,448 coordinator hours a year circulate between them producing nothing | §4 |
| **FND-47** | Progress notes are written from degraded memory — *"something that covers it"* — making them weak evidence regardless of accuracy | FND-19, §3 |
| **FND-48** | The 11,007 missing records are **not recoverable and must not be imputed.** They are a disclosure item for the July 2027 audit | `03-03` IMP-I07 |

---

## 7. What the To-Be must change

1. **Capture must happen inside the shift**, not after it. Any design preserving *"deliver, then write up later"* reproduces the latency regardless of medium.
2. **It must be faster than a pen at the moment of use** — FND-22, and this is a performance requirement, not a usability aspiration.
3. **It must work without signal and sync without the worker remembering** — FND-24, FND-27.
4. **The paper must be withdrawn, not run alongside.** 22 of 96 survey respondents predicted the dual-running failure. This is RSK-19 and gate G2 condition 3.
5. **The worker must be able to see that the record arrived** — 34.6% currently have no confidence their reports register.
