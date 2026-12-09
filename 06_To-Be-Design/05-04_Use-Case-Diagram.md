# 05-04 — USE CASE DIAGRAM

`Project-CareLink_05-04_Use-Case-Diagram_v1.0`
**Date:** 14 July 2026 · **Notation:** UML 2.5

> `[Applied knowledge: Ch 14.4 Use case modelling · Ch 14.5 Include, extend and generalization · Ch 8.1 User role analysis · Ch 10.6 Choosing the right model]`

---

## 1. Actors

Actors are derived from the nine user roles at `02-11`, not invented here. A use case model whose actors do not match the role analysis has lost its evidence base.

| Actor | User role | Count | Environment constraint carried forward |
|---|---|---|---|
| **Support Worker** *(abstract)* | UR-01 / UR-02 | 118 | — |
| ↳ **Metro Worker** | UR-01 | 81 | Connected; shared devices at some sites |
| ↳ **Regional Worker** | UR-02 | 37 | **Loses signal 54.2% of shifts.** Offline mandatory |
| **Coordinator** | UR-03 | 3 | High interruption; 11.40 hrs/wk admin |
| **Service Delivery Manager** | UR-04 | 1 | ST-03 |
| **Finance Officer** | UR-05 | 2 | ST-09, ST-02. Authored the rules |
| **Quality & Compliance Officer** | UR-06 | 1 | ST-08. Owns PRC-15 and `BUSINESS_RULE` |
| **Participant / Family** | UR-07 | 400 | **Receives only. No login in release 1** |
| **System Administrator** | UR-08 | 1 | ST-12 |
| **Referrer** | UR-09 | ~40/mo | External; no account |
| **Funder System** ⚙ | — | — | External system actor. INT-01/02/03 |
| **Payroll / MYOB** ⚙ | — | — | External system actors. INT-04/05/06 |
| **Notification Gateway** ⚙ | — | — | External system actor. INT-07 |

> **UR-07 is a receiving actor, not an interacting one.** That is the whole of CR-01: participants are in the model because the system sends to them, and they have no account, no login and no screen. Modelling them as a primary actor would have implied the portal that DEC-05 descoped.

---

## 2. Use case diagram — core

```mermaid
flowchart LR
    SW(["Support Worker<br/>«abstract»"])
    MW(["Metro Worker<br/>UR-01"])
    RW(["Regional Worker<br/>UR-02"])
    CO(["Coordinator<br/>UR-03"])
    FO(["Finance Officer<br/>UR-05"])
    QC(["Quality &amp; Compliance<br/>UR-06"])
    SDM(["Service Delivery Mgr<br/>UR-04"])
    PA(["Participant<br/>UR-07"])
    RF(["Referrer<br/>UR-09"])
    SA(["Sys Admin<br/>UR-08"])
    FS["⚙ Funder System"]
    NG["⚙ Notification Gateway"]

    subgraph CARELINK["CARELINK"]
        U1(["UC-01 Register<br/>participant"])
        U2(["UC-02 Maintain plan<br/>and funding"])
        U3(["UC-03 Build<br/>weekly roster"])
        U4(["UC-04 Reallocate<br/>shift"])
        U5(["UC-05 View<br/>my shifts"])
        U6(["UC-06 View participant<br/>support information"])
        U7(["UC-07 Record<br/>service delivery"])
        U8(["UC-08 Record<br/>progress note"])
        U9(["UC-09 Record<br/>incident"])
        U10(["UC-10 Report<br/>shift change"])
        U11(["UC-11 Monitor<br/>plan budget"])
        U12(["UC-12 Notify<br/>participant"])
        U13(["UC-13 Prepare<br/>claim batch"])
        U14(["UC-14 Validate<br/>claim batch"])
        U15(["UC-15 Submit and<br/>reconcile batch"])
        U16(["UC-16 Process<br/>rejection"])
        U17(["UC-17 Maintain<br/>business rule"])
        U18(["UC-18 Retrieve<br/>audit evidence"])
        U19(["UC-19 Check credential<br/>currency"])
        U20(["UC-20 Administer<br/>users and access"])
        U21(["UC-21 View KPI<br/>dashboard"])
    end

    MW -.->|"generalization"| SW
    RW -.->|"generalization"| SW

    RF --> U1
    CO --> U1 & U2 & U3 & U4 & U11
    SW --> U5 & U6 & U7 & U10
    FO --> U13 & U16 & U11
    QC --> U17 & U18 & U19 & U9
    SDM --> U21 & U4
    SA --> U20
    U12 --> NG
    NG --> PA
    U15 <--> FS
    U16 <-.- FS

    U7 -.->|"«include»"| U8
    U9 -.->|"«extend»"| U7
    U13 -.->|"«include»"| U14
    U14 -.->|"«include»"| U15
    U3 -.->|"«include»"| U19
    U4 -.->|"«include»"| U19
    U4 -.->|"«include»"| U12
    U7 -.->|"«include»"| U12
    U11 -.->|"«include»"| U12
    U2 -.->|"«include»"| U11
    U10 -.->|"«extend»"| U4
    U18 -.->|"reads"| U7

    classDef actor fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef sysactor fill:#EDEAE0,stroke:#6B7280,color:#12202A
    classDef uc fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef key fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class SW,MW,RW,CO,FO,QC,SDM,PA,RF,SA actor
    class FS,NG sysactor
    class U1,U2,U3,U5,U6,U8,U9,U10,U11,U13,U16,U17,U18,U19,U20,U21 uc
    class U4,U7,U12,U14,U15 key
```

*(The five highlighted use cases are the ones a benefit line depends on directly. If any of them is descoped, a Business Case figure changes.)*

---

## 3. The relationships, and why each is what it is

> `[Applied knowledge: Ch 14.5]`
> Include and extend are routinely used interchangeably, and the difference matters: **include is unconditional and always runs; extend is conditional and the base use case does not know about it.** Getting it wrong produces a model that reads correctly and specifies the wrong thing.

### 3.1 «include» — always, unconditionally

| Base | Includes | Why it is include and not extend |
|---|---|---|
| UC-07 Record service | **UC-08 Record progress note** | Every delivered service carries a note. There is no completion path without one — it is a registration condition, not an option |
| UC-13 Prepare batch | **UC-14 Validate batch** | An unvalidated batch cannot be submitted. The whole of GAP-04 |
| UC-14 Validate batch | **UC-15 Submit and reconcile** | Validation that does not lead to submission has no purpose; submission without reconciliation is FND-51 |
| UC-03 Build roster | **UC-19 Check credential currency** | Checked on every allocation, not when someone remembers. FND-43 |
| UC-04 Reallocate shift | **UC-19, UC-12** | Reallocation always re-checks credentials and always tells the participant who is coming instead |
| UC-07 Record service | **UC-12 Notify participant** | CR-01. Service confirmation was 9 of 9 essential |
| UC-02 Maintain plan | **UC-11 Monitor plan budget** | A plan change always recomputes the budget position. Otherwise GAP-06 reopens on every amendment |

### 3.2 «extend» — conditional, at a defined extension point

| Extension | Base | Extension point | Condition |
|---|---|---|---|
| **UC-09 Record incident** | UC-07 | *after service delivery, before completion* | An incident occurred. Most shifts have none |
| **UC-10 Report shift change** | UC-04 | *at shift status change* | The worker or participant initiates, rather than the coordinator |

> **UC-09 is the one most often modelled wrongly.** Making it an include would require an incident record on every shift; making it a separate standalone use case would let it be recorded hours later from a different screen — which is exactly the As-Is, where safety-relevant information existed only on paper (FND-71).
>
> As an extension at a defined point inside UC-07, it is recorded **in the shift, by the person who was there**, and only when there is something to record.

### 3.3 Generalization

| Type | Parent | Children | Why |
|---|---|---|---|
| **Actor** | Support Worker | Metro Worker (UR-01), Regional Worker (UR-02) | Both perform UC-05/06/07/10 identically. **Only the Regional specialisation carries the offline constraint** — and `02-11` split the role precisely because averaging them hid it |
| **Use case** | UC-12 Notify participant | UC-12.1 Service confirmation · UC-12.2 Plan balance · UC-12.3 Plan expiry warning | Same actor, same channel, same failure handling. Three triggers, three contents |
| **Use case** | UC-16 Process rejection | UC-16.1 Mechanical *(R01–R05, auto-mapped)* · UC-16.2 Discretionary *(R06–R08, human judgement)* | **85.1% / 14.9%.** The split is the measured rejection profile, and it is why UC-16.1 can be automated and UC-16.2 cannot |

> **UC-16's generalization is a finding expressed in UML.** `02-03` established that 85.1% of rejections are mechanical. Specialising the use case on that boundary means the automation target is visible in the model rather than buried in a requirement.

---

## 4. Use case inventory

| ID | Use case | Primary actor | Gap | Release |
|---|---|---|---|---|
| UC-01 | Register participant from referral | Coordinator | GAP-01 | 1 |
| UC-02 | Maintain plan and funding record | Coordinator | GAP-01, 06 | 1 |
| UC-03 | Build weekly roster | Coordinator | GAP-03 | 1 |
| **UC-04** | **Reallocate shift** | Coordinator | GAP-03 | 1 |
| UC-05 | View my shifts | Support Worker | GAP-03 | 1 |
| UC-06 | View participant support information | Support Worker | GAP-02 | 1 |
| **UC-07** | **Record service delivery** | Support Worker | GAP-02 | 1 |
| UC-08 | Record progress note | Support Worker | GAP-02 | 1 |
| UC-09 | Record incident | Support Worker | GAP-09 | 1 |
| UC-10 | Report shift change | Support Worker | GAP-03 | 1 |
| UC-11 | Monitor plan budget | Coordinator, Finance | GAP-06 | 1 |
| **UC-12** | **Notify participant** | *(system-initiated)* | GAP-11 | 1 — CR-01 |
| UC-13 | Prepare claim batch | Finance Officer | GAP-04 | 1 |
| **UC-14** | **Validate claim batch** | *(system-initiated)* | GAP-04 | 1 |
| **UC-15** | **Submit and reconcile batch** | Finance Officer | GAP-05 | 1 |
| UC-16 | Process rejection | Finance Officer | GAP-04 | 1 |
| UC-17 | Maintain business rule | Quality & Compliance | GAP-12 | 1 |
| UC-18 | Retrieve audit evidence | Quality & Compliance | GAP-08 | 1 |
| UC-19 | Check credential currency | Quality & Compliance | GAP-07 | 1 |
| UC-20 | Administer users and access | System Administrator | GAP-14 | 1 |
| UC-21 | View KPI dashboard | SDM, Management | GAP-10 | 1 |
| UC-22 | Capture subcontractor service record | Subcontractor | GAP-13 | **2** |
| UC-23 | View my service history | Participant | GAP-11 | **2** |
| UC-24 | Request booking change | Participant | GAP-11 | **2** |

**21 use cases in release 1. 3 in release 2.**

---

## 5. What the diagram deliberately does not contain

| Not modelled | Why |
|---|---|
| **Automatic worker-to-participant matching** | `05-03` §4. The judgement is a capability; the administration around it is the cost |
| **Participant login** | Release 1 has no participant account. CR-01 is outbound only |
| **CRUD use cases for reference data** *(service types, regions, rates)* | Maintained under UC-17 and UC-20. Separate use cases for each table produce a 60-use-case model that documents the database, not the business |
| **"Login"** | Not a use case. It is NFR-01 and NFR-02 — a precondition on every use case, not a goal anyone has |

> The last row is the most common defect in use case models. **A use case states a goal an actor wants to achieve.** Nobody's goal is to log in.
