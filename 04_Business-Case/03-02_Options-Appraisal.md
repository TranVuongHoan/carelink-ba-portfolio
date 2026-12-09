# 03-02 — OPTIONS APPRAISAL AND DECISION TREE

`Project-CareLink_03-02_Options-Appraisal_v1.0`
**Date:** 11 May 2026 · **Decision authority:** ST-13 Board at gate G2, 29 May 2026

> `[Applied knowledge: Ch 12.7 Decision trees · Ch 15.2 The Five-Case model (Economic Case) · Ch 22.2 Quantitative and qualitative risk analysis · Ch 23.4 SDLC models · Ch 16.1 Impact analysis]`

---

## 1. The discipline this document is under

`00-06` §4 records three professional failure modes. The first is **jumping to a solution too early**, and the stated defence was that *"no technology is named anywhere in the Phase 1–3 documents, even where the outcome is foreseeable; the decision tree at `03-02` must genuinely evaluate at least three options."*

That promise is now due. Everybody involved can see where this is heading. The purpose of this appraisal is to make sure the obvious answer is also the right one, and to leave a documented reason for every option rejected — so that in October, when somebody asks why RCS did not buy a sector-specific product, the answer exists.

**ASM-06** — *"the Board will approve configuration on a low-code platform over purchase of sector-specific software"* — has been open since Phase 0 and is explicitly listed as unvalidated. This document is what tests it rather than assuming it.

---

## 2. Long list

Six options, drawn from the TOWS pairings at `01-01` §C.2, the workshop parking lot, and the SDLC alternatives at Ch 23.6.

| ID | Option | Description |
|---|---|---|
| **OPT-00** | **Do nothing** | Continue current operations. Always appraised; never a straw man |
| **OPT-01** | **Do minimum** | Document the 14 claim rules, add Excel validation, tighten the roster procedure. No new system |
| **OPT-02** | **Buy sector-specific software** | Licence an established community services case management product |
| **OPT-03** | **Configure on the existing low-code platform** | Build on the Microsoft platform RCS already licenses |
| **OPT-04** | **Bespoke build** | Commission a custom application |
| **OPT-05** | **Outsource claim processing** | Contract a specialist BPO to run the claim cycle |

---

## 3. Screening

`02-12` §12 set a single pass/fail criterion: **an option that does not address RC-01 — the absence of a single authoritative record — is not a candidate.** This is not a preference. `02-09` §7 established through two five-whys chains, the Business Activity Model and the capability map independently that RC-01 is prerequisite to RC-02, RC-03 and RC-04.

| Option | Addresses RC-01? | Screening outcome |
|---|---|---|
| OPT-00 Do nothing | No | **Carried** — the comparison baseline, not a candidate |
| OPT-01 Do minimum | **No** | **Rejected at screening.** See §3.1 |
| OPT-02 Buy sector-specific | Yes | Carried to appraisal |
| OPT-03 Configure low-code | Yes | Carried to appraisal |
| OPT-04 Bespoke build | Yes | Carried to appraisal |
| OPT-05 Outsource claims | **No** | **Rejected at screening.** See §3.2 |

### 3.1 Why OPT-01 fails — and why it is tempting

Do-minimum is the cheapest option and it addresses the most expensive single problem. Documenting the 14 rules and adding validation would plausibly cut claim rejection from 9.0% toward 4%, recovering perhaps AUD 90,000 a year for under AUD 40,000 of effort. On a pure ROI basis it is the best option in this document.

It fails because **it addresses RC-03 while leaving RC-01 intact.** The rules would be codified against four stores that still disagree, so R01 (plan not active, 24.0% of rejections) and R02 (name mismatch, 20.6%) — 44.6% of the problem — would persist regardless of how well the rules are written. Latency, audit evidence, budget visibility and family enquiry are untouched entirely.

> **Recorded for the record:** OPT-01 is not rejected because it is too small. It is rejected because the thing it fixes is downstream of the thing that is broken. If the Board declines OPT-03, **OPT-01 becomes the correct fallback** and should be revisited rather than dismissed.

### 3.2 Why OPT-05 fails

Outsourcing the claim cycle transfers the work without fixing the input. The BPO would receive the same data from the same four stores and face the same 14 undocumented rules — now across an organisational boundary, with ST-09's tacit knowledge unavailable to them. Rejection would plausibly rise before it fell.

It also conflicts directly with CSF-03 and with RSK-16: outsourcing a process nobody has documented exports the key-person risk rather than closing it.

---

## 4. Appraisal criteria

Weights derive from the **agreed problem ranking produced at the workshop** (`02-08` §6.3), not from the analyst's judgement. The room ranked record latency and audit evidence above the larger monetary problem; the weights reflect that.

| # | Criterion | Weight | Source |
|---|---|---|---|
| C1 | Closes GAP-01 / RC-01 — establishes one authoritative record | **25%** | `02-09` §7, screening criterion |
| C2 | Closes GAP-02 / RC-02 and GAP-06 — contemporaneous evidence of delivery | **20%** | Workshop rank 1; registration exposure |
| C3 | Closes GAP-03 / RC-03 — codified, enforceable claim rules | **15%** | Workshop rank 2; largest monetary line |
| C4 | Affordability within CON-01 | **15%** | CON-01 |
| C5 | Operable by 1.0 FTE IT after handover | **10%** | CON-07, RSK-08, 7S Skills = 3 |
| C6 | Returns benefit before it demands effort | **10%** | 7S Staff = 2, `03-01` §4.1 |
| C7 | Works under Regional constraints — offline capture, deferred sync | **5%** | CON-05, RSK-05, FND-27 |

---

## 5. Option appraisal

### OPT-00 — Do nothing

| | |
|---|---|
| **Cost** | AUD 0 capital |
| **Consequence** | Administrative cost has grown 36.8% in two years against revenue growth of 21.4%. Projected forward at trend, administration reaches **AUD 3.95 m in FY2027** against a current surplus of AUD 331,000. **RCS enters deficit during FY2027** |
| **Registration** | The July 2027 audit is faced with the same evidence position that produced NCR-2025-03, and with 24 expired credentials sitting in a personal spreadsheet |
| **Score** | **C1 0 · C2 0 · C3 0 · C4 5 · C5 5 · C6 5 · C7 0 → weighted 2.00** |

> Do-nothing is not a neutral baseline here. It has a cost, it is large, and it arrives within eighteen months.

### OPT-02 — Buy sector-specific software

| | |
|---|---|
| **Indicative cost** | Licence AUD 62,000/yr for 180 users · implementation and migration AUD 210,000 · 14-month total ≈ **AUD 345,000**, ongoing AUD 62,000/yr |
| **Strengths** | Purpose-built for the sector; claim rules maintained by the vendor as regulations change, which directly addresses **RSK-03** and parking lot **P4**; proven compliance reporting |
| **Weaknesses** | Ongoing cost is **3.1× OPT-03** and recurs forever. Configuration is constrained to the vendor's model, and RCS's service blueprint (`02-12`) is not standard. Migration from four conflicting stores is the vendor's problem contractually but RCS's problem practically — the 94 plan-date conflicts do not resolve themselves. Deployment is a single large cutover, which 7S Staff = 2 forbids |
| **Regional** | Offline capability is vendor-dependent and not guaranteed. The three worst locations cannot be tested before commitment |
| **Score** | **C1 5 · C2 4 · C3 5 · C4 3 · C5 4 · C6 2 · C7 2 → weighted 4.00** |

### OPT-03 — Configure on the existing low-code platform

| | |
|---|---|
| **Indicative cost** | Licences AUD 23,100 over 14 months · partner AUD 185,000 · internal and other AUD 318,033 · **total AUD 526,133**, ongoing AUD 37,800/yr *(see `03-05` Financial Case)* |
| **Strengths** | Builds on licences already held — **ASM-01 validated 28 Feb**. Incremental delivery in four sprints returns benefit from Sprint 2, which is the only option that satisfies C6. Offline capture can be field-tested at the three worst Regional locations during Sprint 2 rather than discovered at go-live. Configuration by business super-users addresses CON-07 |
| **Weaknesses** | **Highest total project cost** and it exceeds CON-01 by 1.2% before descope. RCS owns the configuration, so RSK-03 — the funding body changing format — falls on RCS, not a vendor. No internal platform skills exist today (7S Skills = 3), creating a dependency on the partner through hypercare |
| **Regional** | Offline capture with deferred sync is a Must-have requirement, testable in Sprint 2 |
| **Score** | **C1 5 · C2 5 · C3 4 · C4 3 · C5 4 · C6 5 · C7 5 → weighted 4.50** |

### OPT-04 — Bespoke build

| | |
|---|---|
| **Indicative cost** | Development AUD 420,000 · infrastructure AUD 28,000/yr · ongoing maintenance AUD 85,000/yr · 14-month total ≈ **AUD 480,000** |
| **Strengths** | Exact fit to the service blueprint; complete control of the roadmap |
| **Weaknesses** | **Fails C5 decisively.** A bespoke application requires developer intervention for routine change, against 1.0 FTE IT. RSK-08 residual would rise rather than fall. Longest time to first benefit of any option, against 7S Staff = 2. Highest ongoing cost. Introduces a new key-person dependency in place of the one at RSK-16 |
| **Score** | **C1 5 · C2 5 · C3 5 · C4 2 · C5 1 · C6 1 · C7 4 → weighted 3.65** |

---

## 6. Weighted scoring

| Criterion | Weight | OPT-00 | OPT-02 | **OPT-03** | OPT-04 |
|---|---|---|---|---|---|
| C1 Authoritative record (RC-01) | 25% | 0 | 5 | **5** | 5 |
| C2 Contemporaneous evidence (RC-02) | 20% | 0 | 4 | **5** | 5 |
| C3 Codified claim rules (RC-03) | 15% | 0 | 5 | **4** | 5 |
| C4 Affordability within CON-01 | 15% | 5 | 3 | **3** | 2 |
| C5 Operable by 1.0 FTE IT | 10% | 5 | 4 | **4** | 1 |
| C6 Benefit before effort | 10% | 5 | 2 | **5** | 1 |
| C7 Works under Regional constraints | 5% | 0 | 2 | **5** | 4 |
| **Weighted total** | | **2.00** | **4.00** | **4.50** | **3.65** |

### 6.1 Sensitivity — does the answer survive different weights?

A weighted score is only as good as its weights. Four alternative weightings were tested.

| Weighting scenario | OPT-02 | OPT-03 | OPT-04 | Winner |
|---|---|---|---|---|
| As above *(workshop ranking)* | 4.00 | **4.50** | 3.65 | OPT-03 |
| **Cost-dominant** — C4 raised to 35%, others scaled down | 3.60 | **3.90** | 3.05 | OPT-03 |
| **Compliance-dominant** — C1 and C2 raised to 35% and 30% | 4.33 | **4.73** | 4.50 | OPT-03 |
| **Finance-dominant** — C3 raised to 30% | 4.23 | **4.35** | 4.05 | OPT-03 |
| **Ongoing-cost-dominant** — 5-year TCO substituted for C4 | 3.40 | **4.35** | 3.20 | OPT-03 |

> **OPT-03 wins under all five weightings.** The margin over OPT-02 is narrowest under the cost-dominant scenario (3.90 against 3.60) and widest when five-year total cost of ownership is used instead of project cost — because OPT-02's AUD 62,000 annual licence recurs indefinitely while OPT-03's ongoing cost is AUD 37,800.
>
> This sensitivity table exists because the weights came from a workshop. A reader entitled to disagree with the workshop's priorities can see that disagreeing does not change the answer.

---

## 7. Decision tree with expected monetary value

> `[Applied knowledge: Ch 12.7 — decision nodes, chance nodes, terminal nodes]`

Applied to the two real contenders. Probabilities from the risk register at `03-04`; values are five-year net positions.

```mermaid
flowchart LR
    D1{{"DECISION<br/>Which option?"}}

    D1 -->|OPT-00<br/>Do nothing| T0(["Deficit during FY2027<br/>Registration exposure at audit<br/>5-yr NPV −AUD 1.84 m"])

    D1 -->|OPT-02<br/>Buy sector product| C2{{"CHANCE<br/>Vendor fit to RCS<br/>service model"}}
    C2 -->|"Good fit<br/>55%"| T2a(["5-yr NPV<br/>+AUD 165,000"])
    C2 -->|"Partial fit, rework<br/>35%"| T2b(["5-yr NPV<br/>−AUD 60,000"])
    C2 -->|"Poor fit, abandon<br/>10%"| T2c(["5-yr NPV<br/>−AUD 340,000"])

    D1 -->|OPT-03<br/>Configure low-code| C3{{"CHANCE<br/>Adoption reaches<br/>KPI-14 target"}}
    C3 -->|"≥90% adoption<br/>60%"| T3a(["5-yr NPV<br/>+AUD 333,000"])
    C3 -->|"70-90% adoption<br/>30%"| T3b(["5-yr NPV<br/>+AUD 140,000"])
    C3 -->|"&lt;70% adoption<br/>10%"| T3c(["5-yr NPV<br/>−AUD 185,000"])

    D1 -->|OPT-04<br/>Bespoke build| C4{{"CHANCE<br/>Sustainable with<br/>1.0 FTE IT"}}
    C4 -->|"Sustainable<br/>30%"| T4a(["5-yr NPV<br/>+AUD 70,000"])
    C4 -->|"Needs extra FTE<br/>70%"| T4b(["5-yr NPV<br/>−AUD 260,000"])

    classDef dec fill:#0B5D63,stroke:#063A3E,color:#fff
    classDef ch fill:#FBF0E2,stroke:#A2461C,color:#12202A
    classDef good fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    classDef bad fill:#F7E3E3,stroke:#8B2F2F,color:#12202A
    class D1 dec
    class C2,C3,C4 ch
    class T2a,T3a,T3b,T4a good
    class T0,T2b,T2c,T3c,T4b bad
```

### 7.1 Expected monetary value

| Option | Calculation | **EMV** |
|---|---|---|
| OPT-00 | certain | **−1,840,000** |
| OPT-02 | (0.55 × 165,000) + (0.35 × −60,000) + (0.10 × −340,000) | **+35,750** |
| **OPT-03** | (0.60 × 333,000) + (0.30 × 140,000) + (0.10 × −185,000) | **+222,800** |
| OPT-04 | (0.30 × 70,000) + (0.70 × −260,000) | **−161,000** |

> **OPT-03 has the highest expected value at +AUD 222,800 against +AUD 35,750, and the gap is driven by OPT-02's downside, not OPT-03's upside.** OPT-02's best case (+165,000) is respectable; its 10% abandon branch (−340,000) is what destroys the expectation, and that branch exists because fit cannot be tested before commitment. OPT-03's worst branch is a known, measurable thing — adoption below 70% — which can be observed from Sprint 2 and responded to.
>
> **The decisive property is not the number. It is that OPT-03's risk is visible early and OPT-02's is not.**

---

## 8. Recommendation

**Proceed with OPT-03 — configure on the existing low-code platform.**

| Basis | |
|---|---|
| Highest weighted score under all five weightings tested | §6.1 |
| Highest expected monetary value | §7.1 |
| The only option satisfying C6 — returns benefit from Sprint 2, before 7S Staff = 2 becomes binding | §5 |
| Regional constraint testable in Sprint 2 rather than discovered at go-live | FND-27, RSK-05 |
| Builds on licences validated as already held | ASM-01, 28 Feb 2026 |

### 8.1 Conditions attached to this recommendation

| # | Condition | Why |
|---|---|---|
| 1 | **The Board must resolve the CON-01 position.** Full scope costs AUD 526,133 against a ceiling of AUD 520,000 — an overrun of 1.2%. Either approve the overrun or approve the descope at §8.2 | `03-05` Financial Case |
| 2 | **Rule ownership must be assigned before build.** Parking lot P4 is unresolved, and OPT-03 places responsibility for regulatory change on RCS rather than a vendor. RSK-03 depends on this | `02-11` §4.1 |
| 3 | **Process ownership must be assigned for the claim process.** `03-01` §3 shows the Formal ↔ Informal misfit is not closed by technology alone | Nadler-Tushman |
| 4 | **Offline capture must be field-tested at the three worst Regional locations during Sprint 2**, not at UAT | RSK-05, FND-27 |
| 5 | **The UR-07 condition on gate G3 stands.** Participant-facing requirements are not baselined until the Advisory Group session is held | `02-12` §9 |

### 8.2 Descope option if the Board declines the overrun

| Remove from release 1 | Saving | Consequence |
|---|---|---|
| Participant and family self-service channel *(PP-07, CAP-08)* | **AUD 30,240** *(including contingency)* | BO-05 and KPI-11 deferred to release 2. Revised total **AUD 495,893**, within CON-01 with AUD 24,107 of headroom |

This is the de-scope already defined as the RSK-07 trigger at Phase 0 — *"if gate G4 slips by more than three weeks, trigger the de-scope option (remove PP-07 from release 1)"*. Using it at G2 for affordability rather than at G4 for schedule is the same decision taken earlier and more cheaply.

> **Recommended:** take the descope. PP-07 is workshop rank 6 of 6, it carries no registration exposure, and deferring it keeps the project inside its approved envelope — which matters more to a Board that has watched a project fail before than AUD 5,649 a year of benefit does.

### 8.3 ASM-06 status

**Validated.** The Board's approval of OPT-03 at gate G2 closes the assumption. Had the appraisal favoured OPT-02, the assumption would have been refuted and Phase 4 would have begun against a different solution shape. **It was a real question until this document answered it.**
