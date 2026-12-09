# 05-03 — CONTEXT DIAGRAM AND SYSTEM BOUNDARY

`Project-CareLink_05-03_Context-Diagram_v1.0`
**Date:** 11 July 2026 · **Approved:** ST-12 Michael Chen, ST-03 Fiona Grady

> `[Applied knowledge: Ch 13.4 Data flow diagrams — the context level · Ch 10.3 Modelling the system boundary · Ch 15.2 Defining solution scope]`

---

## 1. Why the boundary is drawn before requirements

A requirement outside the boundary is a requirement nobody will build and nobody will admit to having rejected. Drawing the line first makes every later *"can it also…"* a change request rather than an argument.

The boundary below is the scope statement that `06-01` requirements are written inside.

---

## 2. Context diagram

```mermaid
flowchart TB
    PART(["PARTICIPANT / FAMILY<br/>ST-10"])
    REF(["REFERRER<br/>NDIS coordinator, GP, hospital"])
    WORK(["SUPPORT WORKER<br/>UR-01 Metro · UR-02 Regional"])
    COORD(["COORDINATOR<br/>UR-03 · ST-04/05/06"])
    FIN(["FINANCE<br/>UR-05 · ST-09, ST-02"])
    QUAL(["QUALITY &amp; COMPLIANCE<br/>UR-06 · ST-08"])
    MGMT(["MANAGEMENT<br/>UR-04 · ST-03, ST-01"])
    FUNDER(["FUNDER / NDIA<br/>ST-11"])
    PAY["PAYROLL SYSTEM<br/>retained, interfaced"]
    GL["ACCOUNTING — MYOB<br/>retained, interfaced"]
    SUB(["SUBCONTRACTOR<br/>ST-14 · release 2"])

    SYS[["**CARELINK**<br/>intake · rostering · service recording<br/>claims · reporting · notification"]]

    REF -->|"referral"| SYS
    SYS -->|"acknowledgement, outcome"| REF
    PART -->|"consent, plan document,<br/>change request"| SYS
    SYS ==>|"**service confirmation<br/>plan balance<br/>plan expiry warning**<br/>CR-01"| PART
    WORK -->|"arrival, completion,<br/>progress note, incident,<br/>shift change"| SYS
    SYS -->|"my shifts, participant<br/>support information,<br/>record confirmation"| WORK
    COORD -->|"roster, allocation,<br/>reallocation"| SYS
    SYS -->|"coverage, credential alerts,<br/>unfilled shifts"| COORD
    FIN -->|"rule maintenance,<br/>exception resolution"| SYS
    SYS -->|"claim batch, exception list,<br/>reconciliation report"| FIN
    QUAL -->|"rule authoring,<br/>retention classification"| SYS
    SYS -->|"incident register,<br/>audit evidence, credentials"| QUAL
    SYS -->|"KPI dashboard"| MGMT
    SYS <-->|"claim submission /<br/>acknowledgement, remittance"| FUNDER
    SYS -->|"shift hours"| PAY
    SYS -->|"revenue, receivables"| GL
    GL -->|"payments received"| SYS
    SUB -.->|"service record<br/>**release 2**"| SYS

    classDef ext fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef sys fill:#E2EFEF,stroke:#0B5D63,stroke-width:3px,color:#12202A
    classDef iface fill:#EDEAE0,stroke:#6B7280,color:#12202A
    classDef future fill:#FBF0E2,stroke:#A2461C,stroke-dasharray:4 3,color:#12202A
    class PART,REF,WORK,COORD,FIN,QUAL,MGMT,FUNDER ext
    class SYS sys
    class PAY,GL iface
    class SUB future
```

---

## 3. What is inside the boundary

| # | Capability inside scope | Gap closed | Replaces |
|---|---|---|---|
| 1 | Referral capture and intake | GAP-01 | 4 parallel manual records |
| 2 | Participant and plan master record | GAP-01, GAP-06 | 4 stores |
| 3 | Rostering and allocation | GAP-03, GAP-07 | Rostering tool + spreadsheet + telephone |
| 4 | Field service recording, offline capable | GAP-02, GAP-09 | Paper timesheets |
| 5 | Business rule engine, versioned | GAP-04, GAP-12 | 2 spreadsheets + 1 person's memory |
| 6 | Claim preparation, validation, reconciliation | GAP-04, GAP-05 | 23-step manual process |
| 7 | Operational reporting and KPI dashboard | GAP-10 | Manual spreadsheet assembly |
| 8 | Audit evidence retrieval | GAP-08 | 68-hour manual search |
| 9 | Retention, access and deletion control | GAP-14 | Nothing |
| 10 | **Outbound participant notification** | GAP-11 | **CR-01** |

---

## 4. What is outside the boundary

> This list exists so that *"obviously CareLink would also…"* has a documented answer.

| Outside | Why | Interfaced? |
|---|---|---|
| **Payroll calculation** | Separate statutory domain; the existing system works and no finding touches it | ✅ Outbound shift hours |
| **General ledger and accounts payable** | MYOB retained. Replacing finance was never in scope | ✅ Bidirectional |
| **Clinical records and care planning** | Allied health clinical content. Regulated separately; no gap identified | ❌ Out |
| **HR, recruitment, leave** | No gap. Credential *currency* is in scope; credential *management* is not | ❌ Out |
| **Participant self-service portal** | **Descoped to release 2 — DEC-05.** CR-01 delivers notification, not a portal | Release 2 |
| **Subcontractor service capture** | **Release 2 — RSK-13.** Data model ready, process not | Release 2 |
| **Funder portal replacement** | Not RCS's to replace | ✅ Submission interface |
| **Rostering optimisation / auto-allocation** | Deliberately excluded. UR-03 matching judgement is a capability, not an inefficiency — `02-11` | ❌ Out |

> **The last row is a design decision, not an omission.** Coordinators match workers to participants on relationship, continuity and unwritten knowledge of what works. `02-02` found the *administrative* work around that judgement is what costs 11.40 hrs/week — not the judgement itself. Automating the match would remove the capability and keep the cost.

---

## 5. Interfaces

| ID | Interface | Direction | Mode | Owner |
|---|---|---|---|---|
| **INT-01** | Funder claim submission | Out | Batch, ≤ 500 lines, **reconciled** | ST-09 |
| **INT-02** | Funder acknowledgement and rejection | In | Batch | ST-09 |
| **INT-03** | Remittance | In | Batch | ST-02 |
| **INT-04** | Payroll — shift hours | Out | Weekly batch | ST-02 |
| **INT-05** | MYOB — revenue and receivables | Out | Weekly batch | ST-02 |
| **INT-06** | MYOB — payments received | In | Weekly batch | ST-02 |
| **INT-07** | **Notification gateway — SMS and email** | Out | Event-driven | ST-03 |
| **INT-08** | Identity and access | Bi | Real time | ST-12 |
| **INT-09** | Subcontractor service record | In | **Release 2** | ST-03 |

> **INT-01 and INT-02 carry 100% of revenue.** They are the interfaces where FND-51 — silent truncation at 500 lines with no detection — occurred. The reconciliation at `05-01` §5 is their acceptance criterion, and it is the only interface requirement that cannot be descoped.

---

## 6. Boundary decisions worth recording

| Decision | Rationale |
|---|---|
| **MYOB retained, not replaced** | OPT-03's scope. Replacing finance would have added AUD 180k to an investment that already fails on ROI and carries on registration risk |
| **Rostering judgement not automated** | §4, last row |
| **Notification in release 1, portal in release 2** | CR-01. What participants ranked highest needs no portal |
| **`SUBCONTRACTOR` modelled, not built** | Constraint 8. A boundary that excludes a known future need should still be shaped to accept it |
| **Credential currency in, credential management out** | The gap is *allocating to an expired credential* — FND-43. That needs the expiry date visible at allocation, not an HR system |
