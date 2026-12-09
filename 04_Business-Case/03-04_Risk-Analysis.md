# 03-04 — RISK ANALYSIS FOR THE PREFERRED OPTION

`Project-CareLink_03-04_Risk-Analysis_v1.0`
**Date:** 18 May 2026 · **Applies to:** OPT-03 · **Accountable:** ST-08 Sandra Kovac

> `[Applied knowledge: Ch 22.1 What risk is and where it comes from · Ch 22.2 Quantitative and qualitative risk analysis · Ch 22.3 The four risk response strategies · Ch 22.4 The RAID log · Ch 21.4 The five components of a Risk Management Plan · Ch 16.2 Risk analysis]`

---

## 1. What this document does

`00-04` scored 16 risks against the project in the abstract. The option is now chosen, so every risk is re-scored against **OPT-03 specifically**, four option-specific risks are added, and the contingency reserve is tested against the residual exposure.

Scales are unchanged from `00-04` §3. Appetite is unchanged: **no tolerance for compliance risk scoring ≥ 12**; conditional tolerance for schedule risk ≤ 12.

---

## 2. Re-scored register

Movement is shown because the direction matters as much as the level. Six risks moved on Phase 2 and Phase 3 evidence.

| ID | Risk | Phase 0 | **Now** | Move | Why it moved |
|---|---|---|---|---|---|
| **RSK-05** | Regional connectivity makes field capture unusable | 20 | **16** | ↓ | FND-27 clarified the requirement: 54.2% lose signal **intermittently**, only 20.8% near-constantly. Deferred sync, not permanent offline. Testable in Sprint 2 under `03-02` condition 4 |
| **RSK-02** | Source data quality worse than assumed | 16 | **8** | ↓↓ | **ASM-04 closed.** Remediation specified and funded at AUD 21,400 *(`03-03` §5.1)*. A costed line item is not a risk |
| **RSK-04** | Resistance over perceived monitoring | 16 | **16** | → | Held. 26.9% concerned against 31.7% who see it as protective. Messaging changed, exposure unchanged |
| **RSK-07** | Go-live missed before the July 2027 audit | 15 | **12** | ↓ | Go-live target March 2027 gives a four-month buffer; the descope trigger is now defined and pre-approved at gate G2 |
| **RSK-09** | Seven-year retention and access rights not met | 15 | **10** | ↓ | IMP-I04 makes it a Phase 4 design input with ST-08 signing before G3, rather than a retrofit |
| **RSK-16** | Key-person dependency on ST-09 | 15 | **9** | ↓ | Interim mitigation complete — artefacts in controlled storage, second officer scheduled by 30 Jun. Permanent closure at Sprint 1 |
| **RSK-11** | Training cut when the budget tightens | 12 | **8** | ↓ | CST-08 ring-fenced at AUD 38,000 as a non-transferable line; 90% completion is a gate G5 condition |
| **RSK-06** | Licence cost overrun | 12 | **4** | ↓↓ | ASM-01 validated 28 Feb; quotation held with six-month validity |
| **RSK-12** | Scope creep during build | 12 | **12** | → | Held. DEC-03 and the G3 baseline are in place, but Phase 7 has not started |
| **RSK-01** | Coordinator availability | 12 | **6** | ↓ | Validated through Phase 2 at 4 hrs/week sustained with 0.4 FTE cover |
| **RSK-08** | 1.0 FTE IT insufficient post-handover | 12 | **12** | → | Held. Super-users and partner support are planned, not yet proven. The workshop question — *"who do I ring then?"* — is still open as parking lot P3 |
| **RSK-03** | Funder changes claim format | 12 | **12** | → | Held, and **OPT-03 places this on RCS rather than a vendor.** Configurable mapping is the response; rule ownership under IMP-O02 is the control |
| **RSK-15** | Digital capability gap | 16 | **8** | ↓↓ | FND-28 refuted ASM-07. The issue is consequence anxiety, answered by design |
| **RSK-10** | Device capability | 8 | **6** | ↓ | Re-scoped to Regional; 7 devices funded at CST-07 |
| **RSK-13** | Subcontractor non-compliance | 9 | **9** | → | Held. Release 2 scope, monthly monitoring |
| **RSK-14** | Negative reaction to the self-service channel | 9 | **6** | ↓ | FND-16 gave the design constraint — a human reachable at every step — and the descope at `03-02` §8.2 defers the channel entirely |

### 2.1 New risks specific to OPT-03

| ID | Risk | Category | P | I | Score | Strategy | Response | Owner |
|---|---|---|---|---|---|---|---|---|
| **RSK-17** | RCS owns the response when the funder changes rules, with no vendor to absorb it | External | 4 | 4 | **16** | **Mitigate** | Rules held as configuration, not code. Rule ownership assigned to ST-08 under IMP-O02 — **a condition of gate G2 approval**. Annual review scheduled against funder bulletins | ST-08 |
| **RSK-18** | Partner dependency through hypercare; no internal platform skills exist | Operational | 4 | 3 | **12** | **Mitigate + Transfer** | 12-month partner support, CST-10. Two super-users trained during Sprint 3, not after go-live. Knowledge transfer is a partner contract deliverable, not a courtesy | ST-12 |
| **RSK-19** | Paper is not withdrawn, dual running emerges, adoption collapses | People | 3 | 5 | **15** | **Avoid** | Paper withdrawal is a **dated, owned go-live step with a named owner**, not a gradual fade. KPI-14 adoption ≥ 90% at 3 months is a gate G6 condition. 22 of 96 survey respondents predicted this exact failure | ST-03 |
| **RSK-20** | Coordinators resist losing 30% of their current workload | People | 3 | 4 | **12** | **Mitigate** | Role redefinition conversation **before** go-live (IMP-P03). Freed capacity directed to CAP-03 capacity planning, currently run on quarter-old data. ST-03 holds the conversation personally | ST-03 |

---

## 3. Risk profile

| Rating | Phase 0 | **Now** |
|---|---|---|
| Very high (17–25) | 1 | **0** |
| High (12–16) | 10 | **8** |
| Medium (6–11) | 5 | **11** |
| Low (1–5) | 0 | **1** |
| **Total** | **16** | **20** |

```mermaid
flowchart LR
    subgraph HIGH["HIGH — 12 to 16 · eight risks"]
        R04["RSK-04 16<br/>Monitoring resistance"]
        R05["RSK-05 16<br/>Regional connectivity"]
        R17["RSK-17 16<br/>RCS owns rule change"]
        R19["RSK-19 15<br/>Paper not withdrawn"]
        R03["RSK-03 12<br/>Funder format change"]
        R07["RSK-07 12<br/>Audit deadline"]
        R08["RSK-08 12<br/>1.0 FTE IT"]
        R12["RSK-12 12<br/>Scope creep"]
        R18["RSK-18 12<br/>Partner dependency"]
        R20["RSK-20 12<br/>Coordinator resistance"]
    end

    subgraph MED["MEDIUM — 6 to 11"]
        M["RSK-09 10 · RSK-13 9 · RSK-16 9<br/>RSK-02 8 · RSK-11 8 · RSK-15 8<br/>RSK-01 6 · RSK-10 6 · RSK-14 6"]
    end

    subgraph LOW["LOW"]
        L["RSK-06 4"]
    end

    classDef h fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    classDef m fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef l fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    class R04,R05,R17,R19,R03,R07,R08,R12,R18,R20 h
    class M m
    class L l
```

> **The profile improved in level and worsened in count.** Nothing sits at Very high any more — the Phase 2 evidence resolved what was unknown about Regional connectivity. But choosing an option created four new risks, three of them High. **That is what choosing looks like.** An appraisal that reduces every risk has not chosen anything.

### 3.1 The pattern in the High risks

Six of the eight remaining High risks are **People or Organisation**, not Technology: RSK-04, RSK-19, RSK-20 directly, and RSK-08, RSK-17, RSK-18 through ownership and capability rather than through the platform.

This matches the Nadler-Tushman diagnosis at `03-01` §3.3 and the POPIT distribution at `03-03` §7, where People, Organisation and Process carry 8 of the 14 High impacts. **Three independent frameworks agree that the technology is the easy part.**

---

## 4. Quantitative analysis — residual exposure after response

> `[Applied knowledge: Ch 22.2 — expected monetary value]`

| ID | Probability | Impact (AUD) | EMV before | Response cost | EMV after | Net |
|---|---|---|---|---|---|---|
| RSK-04 | 60% | 68,000 | 40,800 | 7,200 | 13,600 | +20,000 |
| RSK-05 | 55% | 72,000 | 39,600 | 9,500 | 11,900 | +18,200 |
| **RSK-17** | 60% | 54,000 | **32,400** | 6,000 | 10,800 | +15,600 |
| **RSK-19** | 40% | 96,000 | **38,400** | 4,500 | 9,600 | +24,300 |
| RSK-07 | 35% | 85,000 | 29,750 | 0 | 10,200 | +19,550 |
| RSK-08 | 50% | 31,000 | 15,500 | 18,000 | 6,200 | −8,700 |
| **RSK-18** | 50% | 44,000 | **22,000** | included in CST-10 | 8,800 | +13,200 |
| RSK-03 | 40% | 54,000 | 21,600 | 3,500 | 8,100 | +10,000 |
| RSK-12 | 55% | 35,000 | 19,250 | 0 | 8,400 | +10,850 |
| **RSK-20** | 35% | 38,000 | **13,300** | 1,200 | 5,300 | +6,800 |
| RSK-09 | 30% | 110,000 | 33,000 | 5,000 | 7,700 | +20,300 |
| RSK-16 | 25% | 95,000 | 23,750 | 3,000 | 6,800 | +13,950 |
| RSK-02 | 40% | 42,000 | 16,800 | in CST-06 | 6,700 | +10,100 |
| RSK-13 | 35% | 26,000 | 9,100 | 0 | 9,100 | 0 |
| RSK-11 | 30% | 62,000 | 18,600 | 0 | 5,600 | +13,000 |
| RSK-15 | 30% | 28,000 | 8,400 | 2,000 | 3,400 | +3,000 |
| RSK-01, 06, 10, 14 | — | — | 21,400 | 14,000 | 8,100 | −700 |
| | | **Total** | **403,650** | **73,900** | **150,300** | **+179,450** |

### 4.1 Contingency adequacy

| | AUD |
|---|---|
| Residual exposure after planned responses | **150,300** |
| Contingency reserve, 8% of delivery cost *(CST-11)* | **38,973** |
| **Shortfall** | **111,327** |

> **The contingency does not cover the residual exposure, and it is not meant to.** Residual EMV is a probability-weighted expectation across 20 risks; the contingency covers the realistic concurrent subset.
>
> The honest test is **the worst credible combination**, not the sum. If the three largest High risks materialise together — RSK-19 paper not withdrawn, RSK-04 resistance, RSK-05 Regional connectivity — the combined impact is AUD 236,000, well beyond contingency. Mitigation for all three is preventive and scheduled before go-live, not reactive.
>
> **Recommendation to the Board:** approve the 8% contingency as sufficient for ordinary variance, and note explicitly that **RSK-19 and RSK-04 are not contingency-managed risks — they are managed by doing IMP-PR03 and IMP-P05 properly or not at all.** No reserve substitutes for withdrawing the paper on a named date.

---

## 5. Four response strategies — how they were used

> `[Applied knowledge: Ch 22.3]`

| Strategy | Risks | Note |
|---|---|---|
| **Avoid** | RSK-09, RSK-11, **RSK-19** | Change the plan so the risk cannot occur: design retention in, ring-fence training, make paper withdrawal a dated step |
| **Mitigate** | RSK-01, 02, 04, 05, 10, 12, 15, 17, 20 | The majority. Reduce probability or impact |
| **Transfer** | RSK-08, RSK-18 *(partial)* | Partner support contract. **Note what is not transferred** — accountability stays with ST-12 |
| **Accept** | RSK-13 | Subcontractor non-compliance, with monthly monitoring. Score unchanged at 9 before and after, which is what acceptance means |

> RSK-13 is the only accepted risk, and its EMV line shows no improvement. **That is correct and should not be tidied away.** An accepted risk that appears to improve has not been accepted.

---

## 6. Risk-related conditions on gate G2

| # | Condition | Risk |
|---|---|---|
| 1 | Rule ownership assigned to ST-08 before build begins | **RSK-17** |
| 2 | Process ownership for the claim process assigned to ST-02 | RSK-16, Nadler-Tushman |
| 3 | Paper withdrawal date set and owned before Sprint 2 ends | **RSK-19** |
| 4 | Offline capture field-tested at the three worst Regional locations in Sprint 2 | **RSK-05** |
| 5 | Training budget CST-08 confirmed non-transferable | RSK-11 |
| 6 | Knowledge transfer written into the partner contract as a deliverable | **RSK-18** |
| 7 | Coordinator role conversation held before go-live | **RSK-20** |

**All seven cost under AUD 20,000 combined. Six of the seven cost nothing but attention.**
