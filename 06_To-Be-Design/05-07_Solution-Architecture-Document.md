# 05-07 — SOLUTION ARCHITECTURE DOCUMENT

`Project-CareLink_05-07_Solution-Architecture-Document_v1.0`
**Date:** 22 July 2026 · **Accountable:** ST-12 Michael Chen (IT Manager) · **Authored:** Lead BA with ST-12 · **AI-assisted — see `05-08`**

> `[Applied knowledge: Ch 15.3 Solution architecture and the BA's role · Ch 16.1 Non-functional requirements · Ch 16.4 Security and protection by design · Ch 37.2 Using AI in analysis work · Ch 38.1 Responsible AI]`

---

## 0. Scope of this document, and the BA's standing to write it

This is **logical** architecture: components, their responsibilities, the boundaries between them, and the non-functional envelope. It is not a technical design. The BA owns the mapping from requirements to components and the non-functional envelope; **ST-12 owns the technology selection and is accountable for this document.**

> That split matters. A BA who writes a technology-selecting architecture document has taken an accountability they cannot discharge. A BA who refuses to describe architecture at all leaves the non-functional requirements to be discovered during build, which is where they get dropped.

A draft of §3 and §5 was produced with AI assistance. **What was verified, what was corrected and what was rejected is logged in `05-08`.** Nothing in this document is here because a model generated it.

---

## 1. Architecture principles

| # | Principle | Traces to |
|---|---|---|
| **AP-01** | **One record, one home.** Every entity has exactly one authoritative store | Constraint 1 · RC-01 |
| **AP-02** | **The action is the record.** No component accepts a state change without persisting it | Constraint 2 · RC-02 |
| **AP-03** | **Offline is a first-class state**, not a failure mode | Constraint 3 · UR-02 |
| **AP-04** | **Rules are configuration, owned by the business** | Constraint 5 · RC-03 |
| **AP-05** | **Every external exchange is reconciled** | Constraint 6 · FND-51 |
| **AP-06** | **Retention and access are enforced by the platform**, not by convention | Constraint 7 · RSK-09 |
| **AP-07** | **Buy the platform, configure the process.** OPT-03 | `03-02` |
| **AP-08** | **Interfaces are contracts.** Format changes are absorbed by configuration | RSK-17 |

---

## 2. Logical component architecture

```mermaid
flowchart TB
    subgraph CLIENT["PRESENTATION"]
        C1["Field app<br/>UR-01, UR-02<br/>**offline-capable**"]
        C2["Coordinator workspace<br/>UR-03"]
        C3["Finance workspace<br/>UR-05"]
        C4["Compliance workspace<br/>UR-06"]
        C5["Management dashboard<br/>UR-04"]
    end

    subgraph APP["APPLICATION SERVICES"]
        A1["Intake and<br/>participant service"]
        A2["Roster and<br/>allocation service"]
        A3["Service record<br/>service"]
        A4["Claim service"]
        A5["**Rules engine**"]
        A6["Notification<br/>service"]
        A7["Reporting and<br/>KPI service"]
        A8["Identity, access,<br/>audit"]
    end

    subgraph SYNC["SYNC LAYER"]
        Y1["Offline store<br/>on device"]
        Y2["Sync broker<br/>idempotent, conflict-aware"]
    end

    subgraph DATA["DATA — 7 stores"]
        D1[("D1 Participant<br/>and plan")]
        D2[("D2 Workforce")]
        D3[("D3 Roster<br/>and service")]
        D4[("D4 Claims")]
        D5[("D5 Rules")]
        D6[("D6 Notification")]
        D7[("D7 Access<br/>and audit")]
    end

    subgraph INT["INTEGRATION"]
        I1["INT-01/02/03<br/>Funder"]
        I2["INT-04 Payroll"]
        I3["INT-05/06 MYOB"]
        I4["INT-07 SMS<br/>and email"]
        I5["INT-09 Subcontractor<br/>**release 2**"]
    end

    C1 --> Y1 --> Y2 --> A3
    C2 --> A1 & A2
    C3 --> A4
    C4 --> A5 & A8
    C5 --> A7
    A1 --> D1
    A2 --> D3 & D2
    A3 --> D3
    A4 --> D4
    A4 -.->|"reads version"| A5
    A5 --> D5
    A6 --> D6
    A7 --> D1 & D3 & D4
    A8 --> D7
    A1 & A2 & A3 --> A6
    A4 <--> I1
    A2 --> I2
    A4 <--> I3
    A6 --> I4
    I5 -.-> A3

    classDef cl fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef ap fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef sy fill:#FBF0E2,stroke:#A2461C,stroke-width:2px,color:#12202A
    classDef da fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef it fill:#EDEAE0,stroke:#6B7280,color:#12202A
    class C1,C2,C3,C4,C5 cl
    class A1,A2,A3,A4,A5,A6,A7,A8 ap
    class Y1,Y2 sy
    class D1,D2,D3,D4,D5,D6,D7 da
    class I1,I2,I3,I4,I5 it
```

---

## 3. Component responsibilities

| Component | Responsibility | Use cases | Build risk |
|---|---|---|---|
| **Field app** | Shift list, participant information, two-tap capture, progress note, incident. **Full function with no connectivity** | UC-05–10 | **High** — RSK-19. If it is slower than a pen, BEN-03 fails |
| **Sync broker** | Idempotent upload, conflict detection, automatic retry, visible state | UC-07 A1 | **High** — the only novel engineering in the solution |
| **Intake and participant service** | Single-record creation, duplicate detection, referral timer | UC-01, 02 | Medium |
| **Roster and allocation service** | `SHIFT_ALLOCATION` lifecycle. **No API that changes a shift without persisting it** | UC-03, 04, 19 | Medium — AP-02 is enforced here or nowhere |
| **Service record service** | `SERVICE_RECORD`, mandatory note, amendment with history | UC-07, 08, 09 | Medium |
| **Claim service** | Batch assembly, 500-line split, submission, **reconciliation** | UC-13, 15, 16 | **High** — 100% of revenue |
| **Rules engine** | Versioned rule execution, simulation, batch-version binding | UC-14, 17 | **High** — carries BEN-02 |
| **Notification service** | Event-triggered outbound, delivery outcome, opt-out, **inbound reply routed to a person** | UC-12 | Low — CR-01 |
| **Reporting and KPI service** | All 14 KPIs from the authoritative stores | UC-21 | Low |
| **Identity, access, audit** | Role-based access, append-only audit, retention enforcement | UC-18, 20 | Medium |

---

## 4. The sync design — AP-03

The only genuinely novel part of the solution. UR-02 loses signal on **54.2%** of shifts, so offline is the main path for a third of the workforce.

| Property | Decision | Why |
|---|---|---|
| **Capture availability** | Full, offline, for the whole shift | Constraint 3 |
| **Reference data** | Today's roster and participant information cached at last connection | UC-05, UC-06 offline-readable |
| **Upload** | **Idempotent**, keyed on a client-generated record id | A retry must not create a second record — the mechanism that would recreate RC-01 inside the new system |
| **Conflict** | A service record is written by exactly one worker, so write-write conflict is structurally rare. Where it occurs, **both versions are retained and a human resolves** | Never silently discarded |
| **Visible state** | *Captured* → *Not yet sent* → *Sent* → *Confirmed*. The worker sees which | FND-31 — 34.6% had no confidence a report registered |
| **Retry** | Automatic, exponential backoff, **no user action** | A worker chasing a sync failure is the paper process with extra steps |
| **Escalation** | Unsynced over 48 hours → coordinator **and** ST-12 | UC-07 E2 |
| **Device loss** | Unsynced records are the exposure. **Encrypted at rest; retention window on the device limited to 7 days** | RSK-09 |

> **The idempotency key is the one line in this document a reviewer should check hardest.** A non-idempotent retry under poor connectivity produces duplicate service records, duplicate claim lines, and R03 rejections — reconstructing the exact defect the project exists to remove, inside the new system, in its most expensive form.

---

## 5. Non-functional envelope

Derived from the measured baseline in `04-11`, not from a template. These become `NFR-01` to `NFR-18` in Phase 6.

| Area | Requirement | Derived from |
|---|---|---|
| **Performance** | Field capture: arrival or completion confirmed in **≤ 1.5 s** on a 4-year-old mid-range phone | FND-22, KPI-14 |
| | Roster screen loads in ≤ 3 s with 400 participants and 1,500 weekly shifts | UR-03 interruption profile |
| | Claim batch validation of 920 lines in **≤ 5 min** | 4h 50m → ~55 min target |
| **Capacity** | **78,000 shifts, 48,000 claim lines, 400 participants, 180 staff per year.** Sized for 3× growth | `04-11` actuals; 21.4% two-year growth |
| **Availability** | Core 99.5% in business hours. **Field capture 100% — it must not depend on availability at all** | Constraint 3 |
| **Offline** | A full shift offline; 7 days of cached reference data | UR-02, 54.2% |
| **Security** | Role-based access; encryption in transit and at rest; **append-only audit, not deletable by any role** | Constraint 7, RSK-09 |
| **Privacy** | Retention enforced per `RETENTION_CLASS`; access to a participant record logged | IMP-I04 |
| **Usability** | A support worker completes a first unassisted capture after **≤ 20 minutes** training | CST-08; IMP-P01 |
| **Accessibility** | WCAG 2.2 AA on all interfaces | UR-07 §7; two Advisory Group members use large print |
| **Integrity** | **No batch closes without `lines_sent = lines_acknowledged`** | Constraint 6 |
| **Configurability** | A funder rule change takes effect with **no code deployment** | AP-04, RSK-17 |
| **Recoverability** | RPO 15 min, RTO 4 hours for core; **field capture survives total back-end loss** | — |
| **Auditability** | A named participant's 12-month evidence retrievable in **< 4 hours** | KPI-07, from 68 |

### 5.1 The two that will be argued about

| Requirement | Why it will be challenged | Why it stays |
|---|---|---|
| **Field capture 100% available** | "Nothing is 100%" | It is not an uptime claim. It is a statement that **capture must not depend on the back end at all** — which is a design constraint, and achievable |
| **≤ 1.5 s confirmation on a 4-year-old phone** | Expensive to meet; easy to quietly relax | FND-22. **Paper is faster at the moment of use.** Relax this and workers go back to paper, and BEN-03 (AUD 38,502) and the registration exposure both return. It is cheaper to meet than to lose |

---

## 6. Deployment and environments

| Environment | Purpose | Data |
|---|---|---|
| **Development** | Partner build | Synthetic |
| **Test** | Functional and integration; **negative reconciliation tests** | Synthetic + masked |
| **UAT** | Phase 8, business-run | **Masked production copy** — real volumes, no identifiable participants |
| **Production** | — | Live |

> **UAT uses masked data at real volume.** The two most important behaviours — 920-line batches and the 500-line split — only appear at volume, and the As-Is defect was invisible precisely because nobody tested at the boundary.

---

## 7. Architectural risks

| Risk | Score | Architectural response |
|---|---|---|
| **RSK-19** Field app slower than paper | **High** | Two-tap common case; KPI-14 as an acceptance gate, not a post-go-live metric |
| **RSK-11** Sync defect causing duplicates | **High** | Idempotency key; negative tests mandatory before Sprint 2 closes |
| **RSK-17** Funder format change | **High** | Interface format as configuration; INT-01/02 parsing isolated behind a contract |
| **RSK-13** Subcontractor records | High | `SUBCONTRACTOR` and INT-09 shaped now. **Release 2 costs no rework** — constraint 8 |
| **RSK-02** Migration data quality | Medium | Precedence rule signed before migration; 218 conflicts resolved with recorded reasons |
| **RSK-09** Retention and access | **Reduced 10 → 5** | `RETENTION_CLASS` enforced by the platform; audit append-only |

---

## 8. What this architecture does not decide

| Open | Owner | When |
|---|---|---|
| Platform product selection within the OPT-03 scope | **ST-12** | Sprint 0 |
| Hosting region and data residency | ST-12 with ST-08 | Sprint 0 |
| Notification gateway vendor | ST-12 | Sprint 1 |
| Index and volumetric physical design | ST-12 | Sprint 0 |
| **Controlled paper exception path** | BA with ST-08 | **Phase 6** — `05-01` §7, UC-07 E1 |

> These are open because they are ST-12's to decide, not because they were overlooked. **A BA-authored architecture document that silently makes the technology choice is how a project acquires an architecture nobody owns.**
