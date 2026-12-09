# 01-03 — CSF AND KPI MATRIX

`Project-CareLink_01-03_CSF-KPI-Matrix_v1.0`

> `[Applied knowledge: Ch 3.2 Defining CSFs and CSF analysis · Ch 3.3 The three scopes of CSF analysis · Ch 3.4 The CSF analysis process · Ch 3.5 Detailed treatment of a single CSF · Ch 3.6 Why a CSF must always carry KPIs · Ch 26.5 KPIs and their relationship to a QMS]`

---

## 1. Method

A CSF answers: *"There are a small number of things that, if done badly, cause RCS to fail — regardless of how well everything else is done. What are they?"*

Identification ran in three steps: **(1)** draw candidate CSFs from the RCS strategy statement, from the financial analysis in `01-01` and from the SWOT matrix; **(2)** filter using the **inversion test** — *if this factor were at its worst possible level, would RCS still exist?*; **(3)** confirm with ST-01 and ST-03 in a 90-minute working session on 4 March 2026.

Of 14 initial candidates, six survived the inversion test.

---

## 2. The three scopes of CSF analysis

| Scope | Guiding question | CSFs in this scope |
|---|---|---|
| **Industry scope** | What must **every** community services provider do well simply to exist? | CSF-01, CSF-03, CSF-04 |
| **Organisational scope** | What is specific to RCS's position, strategy and weaknesses? | CSF-02, CSF-06 |
| **Functional / managerial scope** | What determines the success of the department or manager most directly affected? | CSF-05 |

---

## 3. CSF register

| ID | Critical Success Factor | Scope | Why it is critical *(inversion test)* | Objective | SWOT source | Owner |
|---|---|---|---|---|---|---|
| **CSF-01** | **Maintain continuous audit readiness** against practice standards | Industry | A major non-conformance can suspend practice registration. Without registration there is no revenue — the whole organisation stops | BO-04 | W3, T1 | ST-08 |
| **CSF-02** | **Control administrative cost as scale grows** — administration must grow more slowly than revenue | Organisational | Surplus margin is 1.5% and pricing is externally set. If administration keeps growing 36.8% every two years, RCS is in deficit within 18 months | BO-01 | W1, W2, T3 | ST-02 |
| **CSF-03** | **Collect accurately and promptly** from the funding body | Industry | All revenue flows through a single payment channel. A high rejection rate both loses money and lengthens DSO, constraining cash flow | BO-02 | W7, T2 | ST-09 |
| **CSF-04** | **Retain support workers** in a tight labour market | Industry | No support workers, no service. Replacement cost is roughly AUD 6,800 per person and seven weeks to recruit | BO-01, BO-03 | S4, T4 | ST-03 |
| **CSF-05** | **Provide timely, reliable service data** as the basis for operational decisions | Functional | Every coordinator and SDM decision rests on data that is 3.4 days old. A decision made at the wrong time is a wrong decision | BO-03, BO-01 | W3, O5 | ST-03 |
| **CSF-06** | **Maintain trust and transparency** with participants and families | Organisational | Participants choose their provider. Losing trust means losing participants, and reputation travels quickly in this sector | BO-05 | S4, O4 | ST-03 |

---

## 4. CSF to KPI matrix

> `[Applied knowledge: Ch 3.6 — a CSF without a KPI is a slogan; a KPI without a CSF is a meaningless number. Every KPI below satisfies SMART.]`

| KPI | Measure | CSF | Baseline *(FY2026)* | Target | By when | Data source | Frequency | Owner |
|---|---|---|---|---|---|---|---|---|
| **KPI-01** | Net administrative hours per week per coordinator | CSF-02 | **11.0 hrs** | ≤ 7.7 hrs *(−30%)* | 12 months post go-live | Repeat activity sampling | Quarterly | ST-03 |
| **KPI-02** | Administration cost per participant | CSF-02 | **AUD 8,450** | ≤ AUD 7,800 | FY2028 | Financial ledger | Quarterly | ST-02 |
| **KPI-03** | Mean latency from service delivery to data availability | CSF-05 | **3.4 days** | ≤ 1.0 day | 3 months post go-live | System logs | Weekly | ST-03 |
| **KPI-04** | Proportion of shifts recorded within 24 hours | CSF-05 | **18%** *(estimated)* | ≥ 92% | 6 months post go-live | System logs | Weekly | ST-03 |
| **KPI-05** | First-submission claim rejection rate | CSF-03 | **9.0%** | ≤ 2.0% | 6 months post go-live | Payment reconciliation | Monthly | ST-09 |
| **KPI-06** | Days sales outstanding | CSF-03 | **41 days** | ≤ 30 days | 12 months post go-live | Receivables ledger | Monthly | ST-02 |
| **KPI-07** | Proportion of shifts missed or allocated late | CSF-04, CSF-06 | **6.0%** | ≤ 1.5% | 6 months post go-live | Scheduling report | Weekly | ST-03 |
| **KPI-08** | Major non-conformances at audit | CSF-01 | **1** *(June 2025)* | **0** | July 2027 audit | Audit report | Per audit cycle | ST-08 |
| **KPI-09** | Hours to prepare audit evidence | CSF-01 | **68 hrs** | ≤ 12 hrs | July 2027 audit | Compliance staff time log | Per audit cycle | ST-08 |
| **KPI-10** | Voluntary support worker turnover, 12-month rolling | CSF-04 | **23.4%** | ≤ 18.0% | 18 months post go-live | HR data | Quarterly | ST-03 |
| **KPI-11** | Switchboard calls falling in the six repeat question types | CSF-06 | **310/month** | ≤ 200/month *(−35%)* | 6 months post go-live | Switchboard log plus self-service channel analytics | Monthly | ST-03 |
| **KPI-12** | Participant and family satisfaction with being kept informed | CSF-06 | **6.4/10** | ≥ 8.0/10 | 12 months post go-live | Half-yearly participant survey | Half-yearly | ST-03 |
| **KPI-13** | Duplicate participant record rate | CSF-01, CSF-05 | **14%** | ≤ 1.0% | At go-live | Data quality report | Monthly | ST-12 |
| **KPI-14** | Support worker adoption *(shifts recorded via CareLink)* | CSF-04, CSF-05 | **0%** *(no system)* | ≥ 90% | 3 months post go-live | Application analytics | Weekly | ST-03 |

---

## 5. SMART quality check

| KPI | **S**pecific | **M**easurable | **A**chievable | **R**elevant | **T**ime-bound | Pass |
|---|---|---|---|---|---|---|
| KPI-01 | Net administrative hours, defined by the activity-sampling classification scheme | Measured by repeating the exact method that produced the baseline | 30% reduction matches the expected level of automation | Directly to CSF-02 and BO-01 | 12 months post go-live | ✅ |
| KPI-05 | First-submission rejection rate, excluding resubmissions | Monthly payment reconciliation | Sector norm with clean data is 1–3% | Directly to CSF-03 and BO-02 | 6 months post go-live | ✅ |
| KPI-08 | Major non-conformance as defined by the audit body | Counted from the formal audit report | Zero NC is achieved by many comparable providers | Directly to CSF-01 and BO-04 | July 2027 audit | ✅ |
| KPI-10 | **Voluntary** turnover, excluding contract expiry | HR data | A 5.4-point reduction over 18 months is conservative | Indirect — CareLink is one of several drivers | 18 months post go-live | ⚠️ See note |
| KPI-12 | The "kept informed" item in the existing survey | Existing half-yearly survey | +1.6 points is a large improvement but has precedent | Directly to CSF-06 and BO-05 | 12 months post go-live | ✅ |

> ⚠️ **Caution on KPI-10 — stated plainly to the sponsor.** Turnover is driven by pay, workload, line-management quality and labour market conditions. CareLink affects **one** of these. I recommend keeping KPI-10 in the matrix because CSF-04 is real, **but not carrying it into the Business Case as a monetised benefit.** If the Board converts a 5.4-point turnover reduction into savings and attributes it to CareLink, the project will be judged a failure for reasons outside its control.
>
> **This is a tracking KPI, not a committed KPI** — a distinction I propose be formalised as a convention in `09-06` Benefits Realisation Plan.

---

## 6. Traceability map: Pain Point → Objective → CSF → KPI

```mermaid
flowchart LR
    subgraph PPS["PAIN POINTS"]
        PP1["PP-01<br/>Manual rostering"]
        PP2["PP-02<br/>Fragmented data"]
        PP3["PP-03<br/>Paper records,<br/>3.4-day latency"]
        PP4["PP-04<br/>9% claim<br/>rejection"]
        PP5["PP-05<br/>No view of participant<br/>budget"]
        PP6["PP-06<br/>Fragmented audit<br/>evidence"]
        PP7["PP-07<br/>Repeat calls"]
    end

    subgraph BOS["BUSINESS OBJECTIVES"]
        BO1["BO-01<br/>−30% admin<br/>hours"]
        BO2["BO-02<br/>Rejection<br/>&lt; 2%"]
        BO3["BO-03<br/>Data latency<br/>&lt; 24 hrs"]
        BO4["BO-04<br/>Zero major NC"]
        BO5["BO-05<br/>−35% repeat<br/>calls"]
    end

    subgraph CSFS["CRITICAL SUCCESS FACTORS"]
        C1["CSF-01<br/>Audit<br/>readiness"]
        C2["CSF-02<br/>Administrative<br/>cost control"]
        C3["CSF-03<br/>Accurate<br/>collection"]
        C4["CSF-04<br/>Workforce<br/>retention"]
        C5["CSF-05<br/>Timely reliable<br/>data"]
        C6["CSF-06<br/>Trust and<br/>transparency"]
    end

    subgraph KPIS["KPIs"]
        K12["KPI-01, 02"]
        K34["KPI-03, 04, 14"]
        K56["KPI-05, 06"]
        K7["KPI-07"]
        K89["KPI-08, 09, 13"]
        K10["KPI-10 (tracking only)"]
        K1112["KPI-11, 12"]
    end

    PP1 --> BO1
    PP3 --> BO1
    PP2 --> BO2
    PP4 --> BO2
    PP3 --> BO3
    PP5 --> BO3
    PP6 --> BO4
    PP2 --> BO4
    PP7 --> BO5

    BO1 --> C2
    BO1 --> C4
    BO2 --> C3
    BO3 --> C5
    BO4 --> C1
    BO5 --> C6

    C1 --> K89
    C2 --> K12
    C3 --> K56
    C4 --> K7
    C4 --> K10
    C5 --> K34
    C6 --> K1112

    classDef pp fill:#F7E9E9,stroke:#8B2F2F,color:#12202A
    classDef bo fill:#E7EDF4,stroke:#3C5370,color:#12202A
    classDef csf fill:#E2EFEF,stroke:#0B5D63,stroke-width:2px,color:#12202A
    classDef kpi fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    class PP1,PP2,PP3,PP4,PP5,PP6,PP7 pp
    class BO1,BO2,BO3,BO4,BO5 bo
    class C1,C2,C3,C4,C5,C6 csf
    class K12,K34,K56,K7,K89,K10,K1112 kpi
```

---

## 7. Worked example — CSF-03 in full

> `[Applied knowledge: Ch 3.5 — detailed treatment of a single CSF]`
> CSF-03 is used as the worked example because it carries the largest monetary leakage (AUD 180k per year) and the clearest evidence base.

| Element | Content |
|---|---|
| **CSF** | Collect accurately and promptly from the funding body |
| **Why critical** | 100% of revenue flows through a single payment channel. At a 9% rejection rate RCS loses AUD 180k per year and DSO is pushed to 41 days, squeezing the cash flow of an organisation operating on a 1.5% surplus margin |
| **Current state** | Entirely manual. ST-09 consolidates data from the rostering spreadsheet, support workers' paper records and the participant list held in Outlook; cross-checks visually; and formats manually to the funding body's template |
| **Hypothesised root causes** *(to be tested by RCA at Phase 2)* | (a) Source data disagrees across three stores *(PP-02)*<br/>(b) Shift data arrives 3.4 days late and cannot be reconciled against the original schedule *(PP-03)*<br/>(c) The funding body's validity rules are not codified anywhere; they exist only in ST-09's memory *(ISS-01)* |
| **Capability required** | CAP-07 Billing and Claims Management, raised from maturity 2 to 4 |
| **Related activities** | ACT-D05 *(primary)*, ACT-D04 *(input)*, ACT-C02 *(control)* |
| **Primary KPI** | KPI-05 First-submission rejection rate: 9.0% → ≤ 2.0% |
| **Secondary KPIs** | KPI-06 DSO: 41 → ≤ 30 days · KPI-13 Duplicate records: 14% → ≤ 1% |
| **Alert thresholds** | Above 4.0% for two consecutive months triggers a review; above 6.0% escalates to the Steering Committee |
| **Anticipated intervention** *(not committed; settled at Phase 5)* | A single source of truth; recording the shift at the point of delivery; codifying validity rules as automated pre-submission checks |
| **Owner** | ST-09 Colin Baptiste *(operational)* · ST-02 Raj Patel *(financial outcome)* |
| **Risks to this CSF** | RSK-03 *(funding body format change)* · RSK-02 *(source data quality)* |
