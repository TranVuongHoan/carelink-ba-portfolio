# 00-02 — GOVERNANCE STRUCTURE AND STAKEHOLDER REGISTER

`Project-CareLink_00-02_Governance-Structure_v1.0`

> `[Applied knowledge: Ch 20.3 Project Governance · Ch 1.3 Scope of BA work · Ch 11.6 Process ownership and accountability]`

---

## 1. Stakeholder register

| ID | Name | Organisational role | Project role | Influence | Interest | Engagement strategy |
|---|---|---|---|---|---|---|
| **ST-01** | Dr Helen Marsden | Chief Executive Officer | Project Sponsor | High | High | **Manage closely** — fortnightly one-to-one, exception reporting |
| **ST-02** | Raj Patel | Chief Financial Officer | Financial approver | High | Medium | **Keep satisfied** — financial pack at G2, G5, G6 |
| **ST-03** | Fiona Grady | Service Delivery Manager | Business Owner | High | High | **Manage closely** — weekly meeting, co-signs every baseline |
| **ST-04** | Tomas Nilsen | Rostering Coordinator — Metro North | Lead SME, super-user | Medium | High | **Keep informed** — involved in Phases 2, 6, 8 |
| **ST-05** | Amara Okafor | Rostering Coordinator — Metro South | SME, change champion | Medium | High | **Keep informed** — change champion at Phase 9 |
| **ST-06** | Jenny Whitlock | Rostering Coordinator — Regional | SME, regional constraint owner | Medium | High | **Keep informed** — critical to CON-05 |
| **ST-07** | Daniel Moss *(representing 120 support workers)* | Senior Support Worker | End-user representative | Low | High | **Keep informed** — focus group, UAT, training |
| **ST-08** | Sandra Kovac | Quality and Compliance Lead | Quality gatekeeper | High | High | **Manage closely** — co-signs `08-01` and `08-08` |
| **ST-09** | Colin Baptiste | Finance Officer (Billing) | Claim process SME | Low | High | **Keep informed** — critical to PP-04 |
| **ST-10** | Participant Advisory Group | Participant and family representatives | Customer voice | Low | High | **Keep informed** — consulted at Phases 2 and 8 |
| **ST-11** | Funding body (NDIA) | External | Imposes format and regulation | High | Low | **Keep satisfied** — monitor regulatory change, no direct engagement |
| **ST-12** | Michael Chen | IT Manager | Platform implementer and administrator | Medium | High | **Manage closely** — co-designs security, receives handover |
| **ST-13** | Board of Directors | Governing body | Investment approver | High | Low | **Keep satisfied** — engaged only at gates G0, G2, G6 |
| **ST-14** | Allied health subcontractors (4 firms) | External | Outsourced service providers | Low | Medium | **Monitor** — notified only when processes change |

---

## 2. Governance structure

```mermaid
flowchart TB
    subgraph T1["TIER 1 — DIRECTION AND INVESTMENT"]
        BOARD["Board of Directors<br/>ST-13<br/>Meets: at gates G0 / G2 / G6<br/>Authority: approve budget, stop the project"]
    end

    subgraph T2["TIER 2 — PROJECT DIRECTION"]
        SC["Steering Committee<br/>Chair: ST-01 Helen Marsden<br/>Members: ST-02, ST-03, ST-08, ST-12<br/>Meets: monthly and at every gate<br/>Authority: changes &gt; 25k AUD or &gt; 4 weeks"]
    end

    subgraph T3["TIER 3 — DELIVERY MANAGEMENT"]
        PB["Project Board<br/>Chair: Project Manager<br/>Members: BA, ST-03, ST-12<br/>Meets: fortnightly<br/>Authority: changes &le; 25k AUD"]
    end

    subgraph T4["TIER 4 — EXECUTION"]
        BA["Lead Business Analyst<br/>Owns: requirements, models, RTM, UAT"]
        PM["Project Manager<br/>Owns: schedule, budget, RAID"]
        DEV["Delivery Team<br/>2x Platform Developer<br/>1x Data Analyst"]
    end

    subgraph T5["ADVISORY"]
        SME["SME Working Group<br/>ST-04, ST-05, ST-06, ST-07, ST-09<br/>Meets: weekly in Phases 2, 6, 8"]
        PAG["Participant Advisory Group<br/>ST-10<br/>Meets: at G1 and G5"]
    end

    BOARD --> SC
    SC --> PB
    PB --> BA
    PB --> PM
    BA --> DEV
    PM --> DEV
    SME -.consulted.-> BA
    PAG -.consulted.-> BA
    BA -.exception report.-> SC

    classDef t1 fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef t2 fill:#0E7C84,stroke:#0B5D63,color:#fff
    classDef t3 fill:#3C5370,stroke:#2A3B50,color:#fff
    classDef t4 fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef t5 fill:#F2F0E8,stroke:#A2461C,color:#12202A
    class BOARD t1
    class SC t2
    class PB t3
    class BA,PM,DEV t4
    class SME,PAG t5
```

---

## 3. Decision rights

| Decision type | Project Board | Steering Committee | Board |
|---|---|---|---|
| Requirement change with no schedule or cost impact | **Decides** | Informed | — |
| Cost change ≤ AUD 25,000 | **Decides** | Informed | — |
| Cost change AUD 25,001 – 75,000 | Recommends | **Decides** | Informed |
| Cost change > AUD 75,000 or breaching CON-01 | Recommends | Recommends | **Decides** |
| Schedule change > 4 weeks | Recommends | **Decides** | Informed |
| Accepting a High risk (score ≥ 15) | Recommends | **Decides** | Informed |
| Go / No-Go decision at G5 | Recommends | **Decides** | Informed |
| Stopping or cancelling the project | — | Recommends | **Decides** |

---

## 4. Meeting and reporting cadence

| Event | Frequency | Attendees | Output |
|---|---|---|---|
| Analysis stand-up | Twice weekly, 15 min *(Phases 2–6)* | BA, PM | RAID update |
| SME Working Group | Weekly, 60 min *(Phases 2, 6, 8)* | BA plus ST-04..07, ST-09 | Minutes and actions |
| Project Board | Fortnightly, 60 min | PM, BA, ST-03, ST-12 | Progress report and decisions |
| Steering Committee | Monthly, 90 min | ST-01, ST-02, ST-03, ST-08, ST-12 | Senior decisions, escalated risks |
| Board report | At each gate | ST-13 | Gate approval pack |
| Exception report | Within 24 hours of occurrence | ST-01 plus Steering | Triggered by risk ≥ 15 or budget variance > 10% |

---

## 5. Escalation path

| Level | Triggered by | Escalates to | Committed response time |
|---|---|---|---|
| L1 | An obstacle within a single analysis task | BA to SME directly | 1 working day |
| L2 | Disagreement between SMEs, or an SME unable to commit time | ST-03 Fiona Grady | 2 working days |
| L3 | Schedule slip > 2 weeks, or a risk scoring ≥ 12 | Project Board | 5 working days |
| L4 | Budget overrun, risk scoring ≥ 15, or inter-departmental conflict | Steering Committee | Next scheduled meeting, or extraordinary meeting within 5 days |
| L5 | Risk of failing BO-04 (compliance) or breaching CON-01 | Board of Directors | Extraordinary meeting within 10 days |
