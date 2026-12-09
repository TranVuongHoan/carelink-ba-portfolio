# 01-02 — BUSINESS ACTIVITY MODEL

`Project-CareLink_01-02_Business-Activity-Model_v1.0`

> `[Applied knowledge: Ch 11.1 The five types of business activity · Ch 11.2 Building a Business Activity Model · Ch 10.2 The Business Activity Model · Ch 10.6 Choosing the right model]`

---

## 1. Scope and purpose of this model

The BAM answers **"what does RCS do"** at organisational level — not "how does RCS do it", which is the job of BPMN at Phase 4. I build the BAM at Phase 1 for three reasons: it gives the Steering Committee a shared picture for agreeing scope, it exposes inter-departmental dependencies that an organisation chart cannot show, and it provides the frame against which critical success factors are attached in the next deliverable.

---

## 2. Activity register

| ID | Activity | Type | Owner | In CareLink scope | Related pain point |
|---|---|---|---|---|---|
| **ACT-P01** | Strategic planning and growth forecasting | Planning | ST-01 CEO | No *(consumes CareLink data only)* | — |
| **ACT-P02** | Service demand and workforce capacity planning | Planning | ST-03 SDM | ⚪ Partial *(fed by CareLink data)* | PP-05 |
| **ACT-P03** | Budgeting and financial planning | Planning | ST-02 CFO | No | — |
| **ACT-E01** | Support worker recruitment and onboarding | Enabling | HR | No | — |
| **ACT-E02** | Staff training and practice credential maintenance | Enabling | ST-08 QCL | ⚪ Partial *(CareLink holds credential status)* | PP-06 |
| **ACT-E03** | Developing and maintaining policies and procedures | Enabling | ST-08 QCL | ⚪ Partial | PP-06 |
| **ACT-E04** | Providing and administering information systems | Enabling | ST-12 IT | ✅ Yes | PP-02 |
| **ACT-E05** | Managing subcontractor agreements | Enabling | ST-03 SDM | No *(release 2)* | — |
| **ACT-D01** | Receiving referrals and screening eligibility | Doing — Core | ST-03 SDM | ✅ Yes | PP-02 |
| **ACT-D02** | Scheduling and allocating support workers | Doing — Core | ST-04/05/06 | ✅ Yes | **PP-01** |
| **ACT-D03** | Delivering support services in the field | Doing — Core | ST-07 Support workers | ✅ Yes | **PP-03** |
| **ACT-D04** | Recording shifts and progress notes | Doing — Core | ST-07 Support workers | ✅ Yes | **PP-03, PP-06** |
| **ACT-D05** | Preparing and submitting payment claims | Doing — Core | ST-09 Finance | ✅ Yes | **PP-04** |
| **ACT-D06** | Supporting and communicating with participants and families | Doing — Core | ST-03 SDM | ✅ Yes | **PP-07** |
| **ACT-M01** | Monitoring participant plan budget consumption | Monitoring | ST-03 SDM | ✅ Yes | **PP-05** |
| **ACT-M02** | Monitoring operational performance and service quality | Monitoring | ST-03 SDM | ✅ Yes | PP-01, PP-05 |
| **ACT-M03** | Monitoring compliance and preparing audit evidence | Monitoring | ST-08 QCL | ✅ Yes | **PP-06** |
| **ACT-M04** | Monitoring financial results | Monitoring | ST-02 CFO | ⚪ Partial | — |
| **ACT-C01** | Managing incidents, complaints and corrective action | Control | ST-08 QCL | ⚪ Partial *(release 2)* | PP-06 |
| **ACT-C02** | Enforcing policy and approval controls | Control | ST-08 QCL | ✅ Yes | PP-02, PP-06 |
| **ACT-C03** | Data governance and access control | Control | ST-12 IT | ✅ Yes | PP-02 |

**Scope statistics:** 11 of 21 activities fully in scope · 5 partial · 5 out of scope. **All six Core (Doing) activities are in scope** — confirmation that the project targets where value is created rather than peripheral activity.

---

## 3. The model

```mermaid
flowchart TB
    subgraph PLAN["PLANNING — Setting direction"]
        P01["ACT-P01<br/>Strategic planning<br/>and growth forecasting"]
        P02["ACT-P02<br/>Service demand and<br/>capacity planning"]
        P03["ACT-P03<br/>Budgeting and<br/>financial planning"]
    end

    subgraph ENABLE["ENABLING — Creating the means"]
        E01["ACT-E01<br/>Recruitment and<br/>onboarding"]
        E02["ACT-E02<br/>Training and practice<br/>credentials"]
        E03["ACT-E03<br/>Policies and<br/>procedures"]
        E04["ACT-E04<br/>Information systems<br/>provision"]
        E05["ACT-E05<br/>Subcontractor<br/>agreements"]
    end

    subgraph DO["DOING — The core value chain"]
        direction LR
        D01["ACT-D01<br/>Referral intake<br/>and screening"] --> D02["ACT-D02<br/>Scheduling and<br/>allocation"]
        D02 --> D03["ACT-D03<br/>Field service<br/>delivery"]
        D03 --> D04["ACT-D04<br/>Shift recording and<br/>progress notes"]
        D04 --> D05["ACT-D05<br/>Claim preparation<br/>and submission"]
        D06["ACT-D06<br/>Participant and family<br/>communication"]
    end

    subgraph MON["MONITORING — Measuring"]
        M01["ACT-M01<br/>Participant plan<br/>budget monitoring"]
        M02["ACT-M02<br/>Operational performance<br/>and quality"]
        M03["ACT-M03<br/>Compliance and<br/>audit evidence"]
        M04["ACT-M04<br/>Financial results"]
    end

    subgraph CTRL["CONTROL — Correcting and preventing"]
        C01["ACT-C01<br/>Incidents, complaints<br/>and corrective action"]
        C02["ACT-C02<br/>Policy and approval<br/>controls"]
        C03["ACT-C03<br/>Data governance and<br/>access control"]
    end

    P01 --> P02
    P01 --> P03
    P02 --> E01
    P02 --> D02
    P03 --> E04

    E01 --> D03
    E02 --> D03
    E03 --> C02
    E04 --> D02
    E04 --> D04
    E04 --> D05
    E05 --> D03

    D04 --> M01
    D04 --> M03
    D05 --> M04
    D02 --> M02
    D03 --> M02
    D06 --> M02

    M01 --> C01
    M02 --> P02
    M03 --> C01
    M04 --> P03

    C01 --> E03
    C02 --> D01
    C02 --> D05
    C03 --> E04

    classDef plan fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef enable fill:#F2F0E8,stroke:#A2461C,color:#12202A
    classDef core fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef mon fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef ctrl fill:#F7E9E9,stroke:#8B2F2F,color:#12202A

    class P01,P02,P03 plan
    class E01,E02,E03,E04,E05 enable
    class D01,D02,D03,D04,D05,D06 core
    class M01,M02,M03,M04 mon
    class C01,C02,C03 ctrl
```

---

## 4. Findings from the model

| # | Finding | Evidence in the model | Consequence |
|---|---|---|---|
| **F1** | **ACT-E04 is the bottleneck of the entire value chain** | Information systems feed three core activities directly: D02, D04 and D05. A weak system weakens all three | Reinforces the argument that CareLink is an operational project, not an IT project |
| **F2** | **The M01 → C01 feedback loop is broken** | Participant budget monitoring should trigger corrective action. In practice M01 runs on manual spreadsheets, so the signal arrives too late | Directly explains PP-05 and the AUD 47,000 loss in FY2026 |
| **F3** | **The M02 → P02 loop runs quarterly rather than continuously** | Performance data arrives too late to adjust capacity planning | The deeper cause of PP-01 — coordinators firefight instead of planning |
| **F4** | **ACT-D06 sits outside the main chain** | There is no data flow from D02 or D04 into D06 | Explains PP-07: families telephone because no channel tells them what is happening |
| **F5** | **ACT-C02 controls both the input (D01) and the output (D05) but does so manually** | The two most important control points both depend on a person remembering the rules | The origin of the 9% claim rejection rate (PP-04) and of inconsistent records (PP-06) |
| **F6** | **ACT-D03 is the only activity that produces no data directly** | The service is delivered, but evidence of it appears only at D04, two to five days later | The highest-leverage intervention point: move recording to the moment of service delivery |

> **Recommendation carried into Phase 4.** Four activities require detailed As-Is BPMN modelling, in this priority order: **ACT-D02** *(drives PP-01, the largest labour-hour leakage)*, **ACT-D04** *(drives PP-03 and PP-06, and is the F6 leverage point)*, **ACT-D05** *(drives PP-04, the largest monetary leakage)*, **ACT-D01** *(drives PP-02, the origin of dirty data)*.
