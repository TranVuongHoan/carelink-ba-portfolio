# 01-04 — CAPABILITY MAP AND MATURITY ASSESSMENT

`Project-CareLink_01-04_Capability-Map_v1.0`

> `[Applied knowledge: Ch 15.6 Capability assessment and capability mapping · Ch 15.7 Building a capability map end-to-end · Ch 15.3 Gap analysis, preparing the input for Phase 3]`

---

## 1. Capability is not process

A **capability** is *what the organisation is able to do* — it is stable across years. A **process** is *how the organisation does it today* — it changes constantly. RCS will always need a "Rostering and Allocation" capability; the process delivering it may be a spreadsheet today and an application next year.

The distinction matters for two reasons. It stops the capability map going stale after every process improvement, and it allows a fair before-and-after comparison at Phase 9.

---

## 2. Maturity scale

| Level | Name | Description |
|---|---|---|
| **1** | Ad hoc | No defined process. Outcomes depend on specific individuals |
| **2** | Repeatable | A familiar way of working exists but is undocumented. Depends on memory |
| **3** | Defined | The process is documented and consistently followed. Largely manual |
| **4** | Managed | The process is measured, system-supported, and carries automated controls |
| **5** | Optimised | The process is continuously improved from data and supports forecasting |

---

## 3. Capability maturity assessment

| ID | Capability | Tier | Current | Target | Gap | Urgency | Related CSF | Evidence for the current score |
|---|---|---|---|---|---|---|---|---|
| **CAP-01** | Strategic Planning and Growth | Strategic | 3 | 3 | 0 | ⚪ None | — | A three-year strategic plan exists and is reviewed annually |
| **CAP-02** | Financial Management | Strategic | 4 | 4 | 0 | ⚪ None | CSF-02 | Financial reporting is timely and independently audited |
| **CAP-03** | Service Demand and Capacity Planning | Strategic | **2** | 4 | **2** | 🟠 Medium | CSF-02, CSF-04 | Capacity planned by intuition; data is a quarter out of date |
| **CAP-04** | Referral and Intake Management | Core | **2** | 4 | **2** | 🔴 **High** | CSF-01, CSF-05 | No standard process; 14% duplicate records *(PP-02)* |
| **CAP-05** | Rostering and Allocation | Core | **1** | 4 | **3** | 🔴 **Very high** | CSF-02, CSF-04 | Spreadsheet and telephone; 6% of shifts missed; wholly dependent on each individual coordinator *(PP-01)* |
| **CAP-06** | Service Delivery and Recording | Core | **1** | 4 | **3** | 🔴 **Very high** | CSF-05, CSF-01 | Paper records re-keyed after 2–5 days *(PP-03)* |
| **CAP-07** | Billing and Claims Management | Core | **2** | 4 | **2** | 🔴 **Very high** | CSF-03 | Manual; 9% rejection; rules held only in one person's memory *(PP-04, ISS-01)* |
| **CAP-08** | Participant and Family Engagement | Core | **2** | 4 | **2** | 🟠 Medium | CSF-06 | Reactive to inbound calls; no proactive channel *(PP-07)* |
| **CAP-09** | Workforce Management and Retention | Enabling | 3 | 3 | 0 | ⚪ None | CSF-04 | Defined HR processes exist; 23.4% turnover is around the sector median |
| **CAP-10** | Training and Credential Management | Enabling | **2** | 3 | **1** | 🟠 Medium | CSF-01 | Credentials tracked in a separate spreadsheet; expiry dates easily missed |
| **CAP-11** | Information Systems and Data Management | Enabling | **1** | 4 | **3** | 🔴 **Very high** | CSF-05, CSF-01 | No single source of truth; four disconnected stores *(PP-02)* |
| **CAP-12** | Quality and Compliance Management | Control | **2** | 4 | **2** | 🔴 **High** | CSF-01 | Policies exist but evidence must be reconstructed manually; one NC *(PP-06)* |
| **CAP-13** | Performance Monitoring and Reporting | Control | **1** | 4 | **3** | 🔴 **High** | CSF-02, CSF-05 | Quarterly manual reporting; no real-time view *(PP-05)* |
| **CAP-14** | Risk and Incident Management | Control | 3 | 3 | 0 | ⚪ None | CSF-01 | An incident register and corrective-action process are defined and in use |

**Average maturity:** currently **2.00** → target **3.64**. Total gap of **23 levels** across 14 capabilities.

---

## 4. Capability map

```mermaid
flowchart TB
    subgraph STRAT["STRATEGIC TIER"]
        direction LR
        C01["CAP-01<br/>Strategic Planning<br/>━━━━━<br/>3 → 3 OK"]
        C02["CAP-02<br/>Financial Mgmt<br/>━━━━━<br/>4 → 4 OK"]
        C03["CAP-03<br/>Demand and Capacity<br/>━━━━━<br/>2 → 4 MEDIUM"]
    end

    subgraph CORE["CORE TIER — THE VALUE CHAIN"]
        direction LR
        C04["CAP-04<br/>Referral and Intake<br/>━━━━━<br/>2 → 4 HIGH"]
        C05["CAP-05<br/>Rostering and<br/>Allocation<br/>━━━━━<br/>1 → 4 VERY HIGH"]
        C06["CAP-06<br/>Service Delivery<br/>and Recording<br/>━━━━━<br/>1 → 4 VERY HIGH"]
        C07["CAP-07<br/>Billing and Claims<br/>━━━━━<br/>2 → 4 VERY HIGH"]
        C08["CAP-08<br/>Participant<br/>Engagement<br/>━━━━━<br/>2 → 4 MEDIUM"]
    end

    subgraph ENAB["ENABLING TIER"]
        direction LR
        C09["CAP-09<br/>Workforce Mgmt<br/>━━━━━<br/>3 → 3 OK"]
        C10["CAP-10<br/>Training and<br/>Credentials<br/>━━━━━<br/>2 → 3 MEDIUM"]
        C11["CAP-11<br/>Information Systems<br/>and Data Mgmt<br/>━━━━━<br/>1 → 4 VERY HIGH"]
    end

    subgraph CTRLC["CONTROL TIER"]
        direction LR
        C12["CAP-12<br/>Quality and<br/>Compliance<br/>━━━━━<br/>2 → 4 HIGH"]
        C13["CAP-13<br/>Performance<br/>Monitoring<br/>━━━━━<br/>1 → 4 HIGH"]
        C14["CAP-14<br/>Risk and Incident<br/>━━━━━<br/>3 → 3 OK"]
    end

    C04 --> C05 --> C06 --> C07
    C03 -.informs.-> C05
    C08 -.-> C06
    C11 ==>|"foundation for<br/>the whole chain"| CORE
    C09 --> C05
    C10 --> C06
    CORE --> C12
    CORE --> C13
    C12 --> C14
    C13 --> C03

    classDef ok fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef med fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef high fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    classDef crit fill:#EFC9C9,stroke:#6B1F1F,stroke-width:3px,color:#12202A

    class C01,C02,C09,C14 ok
    class C03,C08,C10 med
    class C04,C12,C13 high
    class C05,C06,C07,C11 crit
```

**Legend:** OK — at target · MEDIUM — gap of 1–2 levels · HIGH — gap of 2 or more levels · VERY HIGH — gap of 2 or more levels in a core or foundational capability

---

## 5. The four highest-priority capabilities

| Rank | Capability | Gap | Why it ranks here |
|---|---|---|---|
| **1** | **CAP-11** Information Systems and Data Management | 1 → 4 | **The foundational capability.** No core capability can exceed level 2 while CAP-11 sits at level 1. This is finding **F1** of the BAM restated in capability language. Every roadmap must start here |
| **2** | **CAP-06** Service Delivery and Recording | 1 → 4 | The **F6 leverage point** from the BAM: the only activity producing no data directly. Raising CAP-06 immediately improves CAP-07 *(cleaner claim data)* and CAP-12 *(audit evidence available by default)* with no separate intervention |
| **3** | **CAP-07** Billing and Claims Management | 2 → 4 | The **largest monetary leakage** (AUD 180k per year) and the only capability affecting cash flow directly through DSO. Also the most dangerous concentration of undocumented knowledge *(ISS-01)* |
| **4** | **CAP-05** Rostering and Allocation | 1 → 4 | The **largest labour-hour leakage**, and the capability coordinators feel most directly every day — making it the fastest route to the visible early win needed to counter RSK-11 |

> **Recommended build sequence for Phase 7.** `CAP-11` *(Sprint 1 — data foundation)* → `CAP-06` *(Sprint 2 — field application)* → `CAP-05` plus `CAP-04` *(Sprint 3 — back office)* → `CAP-13`, `CAP-07` and `CAP-08` *(Sprint 4 — reporting and self-service)*.
>
> This order is not a preference. It is dictated by the dependency chain in the map above: a field application cannot be built before the data model exists, and nothing can be reported before it has been recorded.

---

## 6. The four capabilities deliberately left alone

| Capability | Level | Reason for no change |
|---|---|---|
| CAP-01 Strategic Planning | 3 | Appropriate to the organisation's scale. Reaching level 4 would require a strategic analysis function that a 180-person organisation neither needs nor can sustain |
| CAP-02 Financial Management | 4 | Already RCS's strongest capability. The project should **exploit** it *(S2 in the SWOT)*, not disturb it |
| CAP-09 Workforce Management | 3 | Out of scope per Charter section 5.2. Level 3 is the sector norm |
| CAP-14 Risk and Incident Management | 3 | A functioning corrective-action process already exists. Raising it would require deep integration with CAP-12, which belongs in release 2 |

> **Why this section matters.** A capability map that marks every cell red will be rejected by the Steering Committee immediately — it signals that the BA has catalogued rather than prioritised. Explicitly declaring that **4 of 14 capabilities need no intervention** is what makes the four prioritised capabilities credible.
