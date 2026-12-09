# 04-03 — AS-IS BPMN: ROSTERING AND ALLOCATION (PRC-02)

`Project-CareLink_04-03_AsIs-BPMN-Rostering_v1.0`
**Date:** 11 June 2026 · **Validated by:** ST-04, ST-05, ST-06 · **Maturity:** 1

> `[Applied knowledge: Ch 12.4 BPMN — the six element groups · Ch 12.3 Flow charts and their limits · Ch 11.4 The five components of a process · Ch 2.6 Activity sampling]`

---

## 1. Why this process is modelled first by priority

PRC-02 carries the largest labour-hour leakage in the organisation: **11.40 hours per week per coordinator of non-value-adding work**, plus approximately **1,014 hours a year** across the three of them spent reading information aloud to workers who cannot see it.

It is also the process that produces the artefact everything else depends on — and FND-11 established that artefact is **authoritative only on the Wednesday it is built.**

---

## 2. The model

The process has two distinct modes. Modelling only the first would miss where the time actually goes.

```mermaid
flowchart TB
    subgraph BUILD["MODE 1 — WEDNESDAY ROSTER BUILD"]
        W0(["Wednesday 09:00<br/>build cycle starts"])
        W1["Open last week's sheet<br/>copy forward"]
        W2["Check worker<br/>availability<br/>email, text, memory"]
        W3["Check credential currency<br/>separate spreadsheet"]
        W4["Match worker to<br/>participant"]
        W5{"All shifts<br/>covered?"}
        W6["Telephone workers<br/>to fill gaps"]
        W7["Publish sheet<br/>email attachment"]
        W8["Print run sheets<br/>per worker"]
        W9(("Roster published<br/>Wednesday 16:00"))
        W0 --> W1 --> W2 --> W3 --> W4 --> W5
        W5 -->|No| W6 --> W5
        W5 -->|Yes| W7 --> W8 --> W9
    end

    subgraph CHANGE["MODE 2 — THURSDAY TO TUESDAY: THE DEGRADATION"]
        C0(["Shift falls through<br/>worker sick, participant cancels,<br/>time changes"])
        C1["Worker or participant<br/>telephones coordinator"]
        C2["Coordinator agrees<br/>change verbally"]
        C3{"Replacement<br/>found?"}
        C4["Telephone workers<br/>in turn"]
        C5["Leave shift<br/>unfilled"]
        C6{"Spreadsheet<br/>updated?"}
        C7["Update sheet<br/>when there is a gap"]
        C8["Note on paper<br/>or not at all"]
        C9(("Change effected<br/>record uncertain"))
        C0 --> C1 --> C2 --> C3
        C3 -->|No| C4 --> C3
        C3 -->|"No, exhausted"| C5
        C3 -->|Yes| C6
        C5 --> C6
        C6 -->|"Yes, ~38%"| C7 --> C9
        C6 -->|"No, ~62%"| C8 --> C9
    end

    subgraph INFO["MODE 3 — THE INVISIBLE WORK"]
        I0(["Worker telephones:<br/>where is it, what time,<br/>what does the participant need"])
        I1["Coordinator opens<br/>the spreadsheet"]
        I2["Reads the row aloud"]
        I3(("Information transferred<br/>20,976 times a year"))
        I0 --> I1 --> I2 --> I3
    end

    W9 -.->|"authoritative<br/>Wednesday only"| C0
    C9 -.->|"roster and reality<br/>now diverge"| I0
    I3 -.->|"4.9 min each<br/>1,448 hrs/year"| COST(["11.40 hrs/week<br/>non-value-adding<br/>per coordinator"])
    C8 -.-> COST

    classDef ev fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef task fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef gate fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class W0,W9,C0,C9,I0,I3 ev
    class W1,W2,W3,W4,W6,W7,W8,C1,C2,C4,C5,C7,C8,I1,I2 task
    class W5,C3,C6 gate
    class COST bad
```

---

## 3. Why three modes and not one flow

> `[Applied knowledge: Ch 12.3 — flow charts and their limits]`

A single sequential flow would have shown Mode 1 and stopped. Mode 1 takes roughly **4 hours a week** and is competently performed. Modes 2 and 3 consume the rest.

| Mode | Trigger | Time per coordinator per week | Where it appears in activity sampling |
|---|---|---|---|
| **1 — Build** | Scheduled, Wednesday | ~4.0 hrs | A1 Direct scheduling |
| **2 — Change** | Event-driven, continuous | ~6.4 hrs | A5 Telephone coordination + A2 Re-keying |
| **3 — Information transfer** | Worker-initiated | ~4.6 hrs *(within A5)* | A5, and A3 Chasing |

> **Mode 3 is invisible in every account of this process.** No coordinator described it when asked what they do; ST-04 described it only when asked what the telephone calls consist of. It was found by one day of direct observation built into the activity sampling as a calibration control, and then **confirmed and revised upward by all three coordinators at the workshop** *(FND-33)*.
>
> A BPMN model that omits Mode 3 omits AUD 47,455 a year.

---

## 4. The Mode 2 decision that defines the process

Gateway **C6** — *"spreadsheet updated?"* — is where PRC-02 fails.

| Branch | Share | Consequence |
|---|---|---|
| Updated now | ~38% | Roster stays accurate |
| Noted on paper, entered later, or not at all | **~62%** | Roster and reality diverge |

The 62% figure is derived from `fact_shift`: **8,580 shifts (11.0%) changed after allocation**, of which the `Changed?` flag captured roughly half — the remainder appear only as free text in the Notes column *(FND-11, confirmed in raw profiling at 5,355 rows)*.

> **The gateway has no forcing function.** Nothing in the process requires the update before the next action. The coordinator is mid-call, three more calls are waiting, and the spreadsheet is a second window. **The process makes telephoning easier than recording**, and people do the easier thing.
>
> This is the single most important sentence in the As-Is analysis, because it tells Phase 5 what to design: not a better spreadsheet, but a flow in which recording the change *is* making the change.

---

## 5. Step inventory

| # | Step | Mode | Lane | Time | Classification |
|---|---|---|---|---|---|
| 1 | Open and copy forward last week's sheet | 1 | Coordinator | 15 min | A4 Non-value-adding |
| 2 | Check worker availability | 1 | Coordinator | 50 min | A1 Value-adding |
| 3 | Check credential currency in a separate spreadsheet | 1 | Coordinator | 20 min | **A3 Non-value-adding** |
| 4 | Match worker to participant | 1 | Coordinator | 95 min | A1 Value-adding |
| 5 | Telephone to fill gaps | 1 | Coordinator | 45 min | A5 Reducible |
| 6 | Publish by email attachment | 1 | Coordinator | 10 min | A4 Non-value-adding |
| 7 | Print run sheets | 1 | Coordinator | 15 min | A4 Non-value-adding |
| 8 | Receive change by telephone | 2 | Coordinator | 3.8/week × 120 workers | A5 |
| 9 | Agree change verbally | 2 | Coordinator | — | A1 Value-adding |
| 10 | Telephone replacements in turn | 2 | Coordinator | ~2.1 hrs/week | A5 Reducible |
| 11 | Update spreadsheet *(38% of the time)* | 2 | Coordinator | ~1.1 hrs/week | A2 Non-value-adding |
| 12 | **Read spreadsheet row aloud to worker** | 3 | Coordinator | **~4.6 hrs/week** | **A5, hidden** |
| 13 | Chase missing information from workers | 2 | Coordinator | ~1.9 hrs/week | A3 Non-value-adding |

---

## 6. Process metrics

| Measure | All | Metro North | Metro South | **Regional** |
|---|---|---|---|---|
| Non-value-adding hrs/week | **11.40** | 10.59 | 10.31 | **13.30** |
| A3 chasing information, share of week | 10.7% | 8.6% | 9.3% | **14.3%** |
| Shifts missed or allocated late | **5.92%** | 5.85% | 5.92% | 6.00% |
| Shifts changed after allocation | **11.0%** | 10.1% | 10.3% | **14.0%** |
| Worker-initiated contacts per year | **20,976** | — | — | — |
| Coordinator time consumed by those contacts | **1,448 hrs** | — | — | — |

> The Regional coordinator carries 2.8 more hours a week, concentrated almost entirely in chasing information. ST-06 gave the mechanism: *"Out there I can't rely on a text getting through, so I ring. And if I can't get them I ring the participant's family to check whether anyone turned up. That's most of my Monday."*

---

## 7. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-41** | PRC-02 operates in three modes. Mode 1 is competent and takes 4 hrs/week; Modes 2 and 3 consume 11 hrs and appear in no description of the process | §3 |
| **FND-42** | Gateway C6 has **no forcing function**. 62% of changes are not recorded at the time because the process makes telephoning easier than recording | §4 |
| **FND-43** | Credential currency is checked at step 3 against a spreadsheet on one laptop containing **24 already-expired credentials** | Raw profiling, NCR-2025-03 |
| **FND-44** | The printed run sheet at step 7 is the **only** information a worker has in the field, and it is a snapshot of a roster that degrades from Thursday | FND-18, FND-39 |

---

## 8. What the To-Be must change

1. **Recording the change must *be* making the change** — one action, not two. This is the FND-42 forcing function.
2. **Workers see their own shift information**, removing Mode 3 entirely. This is where BEN-02's AUD 33,219 comes from.
3. **Credential currency checked by the system**, not against a personal spreadsheet.
4. **Run sheet information is live**, not printed.
5. **Regional behaviour must work without reliable signal** — the mechanism behind the 2.8-hour Regional differential is unreachability, not workload.
