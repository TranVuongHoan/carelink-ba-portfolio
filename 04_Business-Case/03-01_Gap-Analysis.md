# 03-01 — GAP ANALYSIS

`Project-CareLink_03-01_Gap-Analysis_v1.0`
**Date:** 4 May 2026 · **Inputs:** `01-04` Capability Map, `02-09` Root Cause Analysis, `02-12` Problem Statement

> `[Applied knowledge: Ch 15.3 Gap Analysis — from As-Is to To-Be · Ch 15.4 The Nadler-Tushman Congruence Model · Ch 15.5 The McKinsey 7S framework · Ch 15.6 Capability assessment and capability mapping · Ch 12.6 Business Process Improvement]`

---

## 1. Why the two diagnostic frameworks were held back

`01-04` established the capability gaps at Phase 1. Nadler-Tushman and McKinsey 7S were deliberately **not** applied then, and the Phase 2 completion check recorded why: without investigation evidence they are an academic exercise. A consultant can fill in seven S's about any organisation in an afternoon and learn nothing.

With 36 findings behind them they do real work. Nadler-Tushman explains **why the organisation is misaligned**; 7S explains **whether it can absorb the change**. Both answers go into the Business Case, and neither was available in March.

---

## 2. Capability gap register

Maturity scale from `01-04` §2. Each gap now carries the Phase 2 evidence that sizes it.

| ID | Capability | As-Is | To-Be | Gap | Evidence from Phase 2 | Root cause | Priority |
|---|---|---|---|---|---|---|---|
| **GAP-01** | CAP-11 Information Systems and Data Management | 1 | 4 | **3** | 4 stores, none authoritative; 54.5% of participants have a conflicting field; 94 conflicting plan end dates *(FND-13)* | **RC-01** | **1** |
| **GAP-02** | CAP-06 Service Delivery and Recording | 1 | 4 | **3** | Mean latency 3.54 days; only 15.57% within 24 hrs; 67.3% record in bulk; 11,007 timesheets never returned *(FND-04, FND-20)* | **RC-02** | **2** |
| **GAP-03** | CAP-07 Billing and Claims Management | 2 | 4 | **2** | 23 steps, 14 undocumented rules, 85.1% of rejections mechanical, AUD 2.0 m rejected annually *(FND-06, FND-08)* | **RC-03** | **3** |
| **GAP-04** | CAP-05 Rostering and Allocation | 1 | 4 | **3** | 11.40 hrs/week non-value-adding; roster unreliable after Wednesday *(FND-01, FND-11)* | RC-01, RC-04 | **4** |
| **GAP-05** | CAP-13 Performance Monitoring and Reporting | 1 | 4 | **3** | Plan budget reaches the decision maker 30.6 days late; 197 participants exceeded plan *(FND-12)* | RC-04 | 5 |
| **GAP-06** | CAP-12 Quality and Compliance Management | 2 | 4 | **2** | 68 hrs across 6 locations for one evidence request; delivery evidence reconstructable only from an unreliable spreadsheet *(FND-14)* | RC-01, RC-02 | 6 |
| **GAP-07** | CAP-04 Referral and Intake Management | 2 | 4 | **2** | No standard process; 11.3% of participants carry a within-store duplicate *(FND-13)* | RC-01 | 7 |
| **GAP-08** | CAP-08 Participant and Family Engagement | 2 | 4 | **2** | 40.6% of calls are six repeat types, four of them visibility failures *(FND-15)* | RC-04 | 8 |
| **GAP-09** | CAP-03 Service Demand and Capacity Planning | 2 | 4 | **2** | Capacity planned on data a quarter old; M02→P02 loop runs quarterly *(`01-02` F3)* | RC-04 | 9 |
| **GAP-10** | CAP-10 Training and Credential Management | 2 | 3 | **1** | 24 credentials already expired inside a personal spreadsheet; NCR-2025-03 was raised against exactly this | RC-01 | 10 |
| GAP-11 | CAP-01 Strategic Planning | 3 | 3 | 0 | At target | — | — |
| GAP-12 | CAP-02 Financial Management | 4 | 4 | 0 | At target — the organisation's strongest capability | — | — |
| GAP-13 | CAP-09 Workforce Management | 3 | 3 | 0 | Out of scope per Charter §5.2 | — | — |
| GAP-14 | CAP-14 Risk and Incident Management | 3 | 3 | 0 | Functioning CAPA process already exists | — | — |

**Ten gaps requiring closure. Total 23 maturity levels.** Average maturity 2.00 → 3.64.

### 2.1 What changed from the Phase 1 assessment

| Change | Reason |
|---|---|
| **GAP-10 added** to the actionable list | `01-04` scored CAP-10 as medium priority on a maturity gap of 1. The raw credential tracker contains **24 already-expired credentials**, and NCR-2025-03 was raised against credential currency. A gap of 1 with a live non-conformance behind it is not medium priority |
| GAP-05 priority raised from 7 to 5 | FND-12 quantified the latency at 30.6 days, with 197 participants over plan. Phase 1 knew the loop was broken; Phase 2 sized it |
| No gap removed or reduced | Every Phase 1 gap survived investigation |

---

## 3. Nadler-Tushman Congruence Model

> `[Applied knowledge: Ch 15.4]`
> The model holds that performance depends on the **fit** between four internal components. Misfit, not deficiency in any one component, produces poor outcomes. The diagnosis is therefore about pairs, not parts.

### 3.1 The four components at RCS

| Component | Current state | Evidence |
|---|---|---|
| **Work** | Delivering support services across three regions, administered through four disconnected stores and a paper trail | `02-12` §4 |
| **People** | 120 support workers with low self-reported digital confidence but observed capability of 83.3%; 3 coordinators absorbing 11.40 hrs/week of non-value-adding work; one finance officer holding 14 undocumented rules | FND-01, FND-07, FND-28 |
| **Formal organisation** | Three regional offices; governance defined; **no process ownership for the claim process, and no control requiring the 14 rules to be documented** | `02-03` §8, `01-02` |
| **Informal organisation** | Oral transmission of process; private workbooks as de facto systems; workarounds normalised; high psychological safety but 2.3/5 confidence in past change | FND-07, `01-01` §B.3 |

### 3.2 Congruence assessment — the six pairs

| Pair | Fit | Diagnosis |
|---|---|---|
| **Work ↔ People** | 🔴 **Poor** | The work requires contemporaneous recording in the field. The people have no means to do it, so they do it later from memory. The misfit is in the means, not the motivation *(FND-19)* |
| **Work ↔ Formal organisation** | 🔴 **Poor** | 100% of revenue flows through a process that no policy requires to be documented and no control monitors. The formal organisation does not acknowledge the work that actually produces income *(FND-07)* |
| **Work ↔ Informal organisation** | 🟠 **Compensating** | The informal organisation is **holding the work together** — private workbooks, oral transmission, trial-and-error rules. This is why the organisation still functions at 91% claim accuracy. It is also why it is one resignation from a crisis *(RSK-16)* |
| **People ↔ Formal organisation** | 🟠 **Strained** | Leadership commitment scores 4.1/5 but communication reaches support workers at 2.5/5. The formal structure has goodwill at the top that does not reach the bottom |
| **People ↔ Informal organisation** | 🟢 **Strong** | Psychological safety 3.7/5; workers speak candidly; the focus group produced dissent. This is an asset the project should use, not disturb |
| **Formal ↔ Informal organisation** | 🔴 **Poor** | The formal organisation believes the claim process has 9 steps. It has 23. The gap between what is documented and what happens is the organisation's single largest unmanaged exposure |

### 3.3 The congruence finding

```mermaid
flowchart TB
    W["WORK<br/>Service delivery through<br/>four disconnected stores<br/>and a paper trail"]
    P["PEOPLE<br/>Capable, mission-committed,<br/>absorbing the gap manually"]
    F["FORMAL ORGANISATION<br/>Governance defined,<br/>process ownership absent,<br/>no documentation control"]
    I["INFORMAL ORGANISATION<br/>Oral transmission,<br/>private workbooks,<br/>normalised workarounds"]

    W ---|"POOR<br/>no means to record<br/>at point of delivery"| P
    W ---|"POOR<br/>revenue process<br/>unacknowledged"| F
    W ---|"COMPENSATING<br/>informal holds it together"| I
    P ---|"STRAINED<br/>commitment does not<br/>reach the field"| F
    P ---|"STRONG<br/>candour, safety"| I
    F ---|"POOR<br/>9 documented steps<br/>vs 23 actual"| I

    OUT(["OUTPUT<br/>Margin 3.4% to 1.5%<br/>AUD 427,797 annual leakage<br/>Registration exposure at the July 2027 audit"])

    W --> OUT
    P --> OUT
    F --> OUT
    I --> OUT

    classDef c fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef o fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class W,P,F,I c
    class OUT o
```

> **The diagnosis.** Four of the six pairs are in poor or strained fit, and the one pair that is strong — People ↔ Informal — is **strong in the wrong direction**. The informal organisation is compensating for the formal one. That compensation is what keeps RCS running and what makes it fragile.
>
> **The implication for the solution.** A change that improves only the Work component — a better system — addresses one node of four. The congruence model says the Formal ↔ Informal misfit must close too: process ownership assigned, the 14 rules codified and governed, and documentation made a control rather than an aspiration. **A technology project that does not do this will restore the same misfit around a newer system**, which is precisely what happened to the 2023 CRM.

---

## 4. McKinsey 7S — readiness to absorb the change

> `[Applied knowledge: Ch 15.5]`
> Nadler-Tushman asks what is wrong. 7S asks whether the organisation can change it. Three hard S's and four soft ones, scored 1–5 for readiness.

| S | Current state | Readiness | Evidence |
|---|---|---|---|
| **Strategy** | Growth has been the strategy; margin erosion was not a stated target until this project. CEO now frames it as viability: *"If we add a hundred participants with the way we work now, we just lose money faster"* | **4** | Interview I-07 |
| **Structure** | Three regional offices; governance tiers defined at `00-02`; **no process owner for the claim process** | **2** | `02-03` §8 |
| **Systems** | Four stores, none authoritative. One FTE IT. Five control artefacts outside backup | **1** | FND-13, RSK-16, CON-07 |
| **Shared values** | Genuinely mission-led. 41 of 96 responses referenced wanting to focus on care rather than paperwork | **4** | `01-01` §B.4 |
| **Skills** | Observed digital capability 83.3%, well above self-report. Deep domain knowledge. **No internal platform skills** | **3** | FND-28, CON-07 |
| **Staff** | 180 people, 23.4% voluntary turnover, workload headroom 2.0/5 | **2** | `01-01` §B.3 |
| **Style** | Leadership committed at 4.1/5; communication to the field at 2.5/5; past change experience 2.3/5 | **3** | `01-01` §B.3 |
| | | **Mean 2.71** | |

### 4.1 What 7S says that the capability map does not

| Finding | Implication |
|---|---|
| **Shared values (4) and Strategy (4) are the strongest S's** | The *why* is not the problem. No effort is needed to convince anyone that this matters. Effort belongs elsewhere |
| **Systems (1) and Structure (2) are the weakest** | The two hard S's most directly addressed by this project. That alignment is favourable |
| **Staff (2) is the binding constraint** | Workload headroom of 2.0/5 and 23.4% turnover mean the organisation cannot absorb a change that **adds** work during transition, even temporarily. This constrains the deployment strategy at Phase 9 and it rules out parallel running |
| **Skills (3) with no internal platform capability** | Either buy the skills or limit the solution's complexity. RSK-08 and CON-07 already force the second. 7S confirms it independently |
| **Style (3) — commitment that does not reach the field** | The change approach must bypass the middle, not rely on it. `09-03` already carries this from `01-01` §B.5 |

> **The readiness verdict: 2.71 out of 5 — "capable but constrained".** RCS has the will and the reason to change and lacks the slack and the systems. The recommended approach must therefore be one that **removes work early** rather than one that asks for investment of effort before returning any. That is a design constraint on the option appraisal, and it is why a long build with a single large cutover scores badly in `03-02`.

---

## 5. As-Is to To-Be summary

| Dimension | As-Is | To-Be | Measured by |
|---|---|---|---|
| Source of truth | Four stores, none authoritative | One authoritative record | KPI-13: 54.5% → ≤ 1.0% conflict |
| Service recording | Paper, written later from memory | Captured at the point of delivery | KPI-04: 15.57% → ≥ 92% within 24 hrs |
| Record latency | Mean 3.54 days, P90 6.46 | Mean under 1 day | KPI-03: 3.54 → ≤ 1.0 |
| Business rules | 14 rules in one person's memory | Codified, configurable, enforced before submission | KPI-05: 9.00% → ≤ 2.0% rejection |
| Coordinator work | 11.40 hrs/week non-value-adding | 7.70 hrs/week | KPI-01: −32.5% |
| Budget visibility | 30.6 days after the service | Threshold alerting in near real time | FND-12 closed |
| Audit evidence | 68 hrs across 6 locations, 4 on paper | Produced as a by-product of normal work | KPI-09: 68 → ≤ 12 hrs |
| Family enquiry | 312 repeat-type calls a month | Self-service lookup with a human always reachable | KPI-11: 312 → ≤ 200 |

---

## 6. What the gap analysis constrains

Carried into `03-02` as screening and scoring criteria.

1. **Any option must close GAP-01 (RC-01).** Nothing else is reachable without it — established three ways at `02-09` §7.
2. **Any option must close the Formal ↔ Informal misfit**, not only the Work component. Process ownership and rule governance are in scope, not optional extras.
3. **Any option must remove work before it asks for work.** Staff readiness of 2 forbids a long build with a single cutover.
4. **Any option must be operable by 1.0 FTE IT** — CON-07, RSK-08, and now Skills scored at 3 with no platform capability.
5. **Any option must be affordable within AUD 520,000** — CON-01.
