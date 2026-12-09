# 03-05 — BUSINESS CASE

`Project-CareLink_03-05_Business-Case_v1.0`
**Date:** 22 May 2026 · **For:** ST-13 Board of Directors, gate G2, 29 May 2026
**Accountable:** ST-01 Dr Helen Marsden · **Author:** Lead Business Analyst

> `[Applied knowledge: Ch 15.1 What a business case is · Ch 15.2 The Five-Case model · Ch 15.3 Gap analysis · Ch 15.8 The business case document · Ch 3.6 CSFs and KPIs · Ch 22.2 Quantitative risk analysis]`

---

## EXECUTIVE SUMMARY

Riverbend Care Services grew revenue 21.4% over two years and lost 56% of its surplus margin doing it. Administrative headcount rose 50% while revenue rose 21.4%. The organisation is not short of demand; it is short of the ability to see what it is doing.

Five weeks of investigation across eight methods confirmed all seven pain points and traced every one of them to four root causes, the first of which is prerequisite to the others: **there is no single authoritative record of what was scheduled, changed and delivered.**

| | |
|---|---|
| **Verified annual value leakage** | **AUD 427,797** against a net surplus of AUD 331,000 |
| **Recommended option** | OPT-03 — configure on the Microsoft platform RCS already licenses |
| **Investment** | **AUD 495,893** with the recommended descope · AUD 526,133 at full scope |
| **Annual benefit at run rate** | **AUD 267,065** |
| **5-year NPV** | **+AUD 288,000** · BCR 1.55 · payback 2.9 years from go-live |
| **Do nothing** | Administrative growth at trend exhausts the surplus during FY2027 |

**The financial case is positive but not decisive.** A benefit-cost ratio of 1.55 over five years would not, on its own, compel this investment.

**The case is made by registration risk.** RCS cannot currently produce contemporaneous, tamper-evident evidence of who delivered which service. The only proof available is reconstructed from saved copies of a spreadsheet that is unreliable within two days of being written, and 15% of delivered services have no signed record at all. The practice-standards audit falls in July 2027. Registration is the condition on which 100% of revenue depends.

**Recommendation: approve OPT-03 with the descope at §4.4 and the seven conditions at §6.5.**

---

# 1. STRATEGIC CASE — why anything must change

## 1.1 Strategic context

RCS's strategy has been growth. It has worked: 320 participants to 400 in two years, revenue from AUD 18.2 m to AUD 22.1 m. The CEO's own framing, offered unprompted in interview:

> *"We're not trying to grow our way out of this. If we add a hundred participants with the way we work now, we just lose money faster."*
> — ST-01, 31 March 2026

The financial analysis supports that exactly. Growth is amplifying a structural problem rather than diluting it.

| | FY2024 | FY2025 | FY2026 |
|---|---|---|---|
| Revenue | 18,200,000 | 20,400,000 | 22,100,000 |
| Administration cost | 2,470,000 | 2,920,000 | **3,380,000** |
| Administrative headcount | 22 | 27 | **33 (+50.0%)** |
| Administration per participant | 7,719 | 8,000 | **8,450 (+9.5%)** |
| **Net surplus** | **612,000** | **489,000** | **331,000** |
| **Surplus margin** | **3.4%** | **2.4%** | **1.5%** |

Service pricing is set externally. RCS cannot offset rising cost by raising rates. **The only available route back to a sustainable margin is reducing the administrative cost of delivering the same service.**

## 1.2 The problem, stated

> Four disconnected stores hold overlapping records of participants, schedules and services, and none has authority over the others. No one in the organisation can state with confidence what was scheduled, what changed, or what was actually delivered.
>
> Coordinators spend 11.40 hours a week re-keying, chasing and rebuilding information, and a further 1,014 hours a year between them reading that information aloud to workers who cannot see it. Support workers record services an average of 3.5 days after delivering them, from memory. Nine per cent of claims are rejected because fourteen rules governing every dollar of revenue exist only in one employee's knowledge. Managers see budget consumption 30.6 days after the money is spent. Families telephone 312 times a month to ask six questions the organisation can already answer.

## 1.3 Strategic fit — critical success factors at risk

| CSF | Current position | Exposure |
|---|---|---|
| **CSF-01** Continuous audit readiness | 68 hours across 6 locations for one evidence request; 24 expired credentials in a personal spreadsheet; no contemporaneous proof of delivery | **Registration** |
| **CSF-02** Administrative cost control at scale | Administration +36.8% against revenue +21.4% | **Viability** |
| **CSF-03** Accurate and prompt collection | 9.0% rejection, AUD 2.0 m returned annually, DSO 35.8 days | **Cash flow** |
| **CSF-04** Workforce retention | 23.4% voluntary turnover; 41 of 96 workers cite paperwork as the thing they want removed | **Capacity** |
| **CSF-05** Timely reliable service data | Every operational decision made on data 3.5 days old | **Decision quality** |
| **CSF-06** Participant and family trust | 40.6% of calls are questions RCS can answer but cannot show | **Reputation** |

## 1.4 The consequence of doing nothing

Administrative cost has grown at approximately 17% a year. Held at that rate against flat pricing:

| | FY2026 | FY2027 | FY2028 |
|---|---|---|---|
| Administration cost | 3,380,000 | **3,955,000** | **4,627,000** |
| Growth over FY2026 | — | **+575,000** | **+1,247,000** |
| Surplus available | 331,000 | **−244,000** | **−916,000** |

> **The FY2026 surplus of AUD 331,000 is exhausted by one year of administrative growth.** RCS enters deficit during FY2027 on current trend. This is before any consideration of the July 2027 audit.
>
> Do-nothing is not the safe option. It is the option with a known cost arriving within eighteen months.

## 1.5 Scope

**In:** referral and intake · rostering and allocation · field service recording · claim preparation · operational reporting · *(descoped: participant self-service — see §4.4)*

**Out, with reasons:** accounting system replacement · payroll · clinical content · network infrastructure · public website · two-way funder API integration. Each exclusion and its reason is recorded at `00-01` §5.2.

---

# 2. ECONOMIC CASE — why this option

## 2.1 Options considered

Six options were long-listed. Two were rejected at screening against a single criterion: **an option that does not address RC-01 is not a candidate**, because `02-09` established through two independent five-whys chains, the Business Activity Model and the capability map that RC-01 is prerequisite to the other three root causes.

| Option | Outcome |
|---|---|
| OPT-00 Do nothing | Carried as the baseline. §1.4 |
| OPT-01 Do minimum — document the rules, add Excel validation | **Rejected at screening.** Addresses RC-03 while leaving RC-01 intact, so R01 and R02 rejections — 44.6% of the problem — persist. **Correct fallback if OPT-03 is declined** |
| OPT-02 Buy sector-specific software | Appraised. Weighted score 4.00 |
| **OPT-03 Configure on the existing platform** | **Recommended. Weighted score 4.50** |
| OPT-04 Bespoke build | Appraised. Weighted score 3.65 |
| OPT-05 Outsource claim processing | **Rejected at screening.** Exports the key-person risk rather than closing it |

## 2.2 Why OPT-03

| | |
|---|---|
| **Highest weighted score under all five weightings tested**, including cost-dominant and five-year TCO | `03-02` §6.1 |
| **Highest expected monetary value**, +AUD 217,300 against +AUD 35,750 for OPT-02 | `03-02` §7.1 |
| The **only** option that returns benefit before it demands effort — decisive given workforce headroom scored 2 of 5 | 7S, `03-01` §4 |
| Regional offline capability **testable in Sprint 2** rather than discovered at go-live | RSK-05 |
| Builds on licences validated as already held | ASM-01 |

> **On the comparison with OPT-02.** The decisive difference is not the score. OPT-02's expected value is destroyed by a 10% branch where the product does not fit RCS's service model and the investment is abandoned — a branch that **cannot be tested before commitment**. OPT-03's worst case is adoption below 70%, which is observable from Sprint 2 and can be responded to. The recommendation is for the option whose risk is visible early.

## 2.3 Benefits

Each benefit is a measured Phase 2 baseline multiplied by a stated recovery rate. **Recovery rates are deliberately conservative and none is 100%.**

| ID | Benefit | Measured baseline | Recovery | **Annual** | KPI |
|---|---|---|---|---|---|
| **BEN-01** | Coordinator administrative burden | 73,626 | 32.5% | **23,928** | KPI-01 |
| **BEN-02** | Coordinator information-transfer time | 47,455 | 70% | **33,219** | KPI-01 |
| **BEN-03** | Support worker re-keying | 111,211 | 75% | **83,408** | KPI-03 |
| **BEN-04** | Claim rework and write-off | 179,888 | 70% | **125,922** | KPI-05 |
| **BEN-05** | Audit evidence preparation | 7,888 | 82% | **6,468** | KPI-09 |
| ~~BEN-06~~ | ~~Repeat enquiry call handling~~ | ~~16,139~~ | ~~35%~~ | ~~5,649~~ | *deferred — §4.4* |
| | Less: double-count adjustment identified by ST-02 | | | **−5,880** | |
| | **TOTAL ANNUAL BENEFIT (descoped)** | | | **267,065** | |
| | *Total at full scope* | | | *272,714* | |

### 2.3.1 Benefits deliberately excluded

| Excluded | Value | Why |
|---|---|---|
| Unbilled delivered shifts | AUD 165,200 | Mechanism confirmed by FND-17, **frequency never independently measured in Phase 2.** Claiming it would invite a challenge that discredits the verified lines |
| Reduced voluntary turnover | not quantified | KPI-10 is a **tracking KPI, not a committed one.** Turnover is driven by pay, workload and line management; CareLink affects one of several. Claiming it would make the project appear to fail for reasons outside its control |
| DSO improvement | not quantified | Real cash-flow benefit, but a timing gain rather than a cost saving. Noted, not counted |
| Registration risk avoided | not quantifiable | §1.3 and §3.4 |

> **AUD 165,200 of plausible benefit has been left out of this case on purpose.** The Board is asked to approve against AUD 267,065, not against the larger number the organisation could have presented.

## 2.4 Economic appraisal

Five years from go-live, March 2027. Discount rate 7%.

| Year | Benefit realisation | Gross benefit | Ongoing cost | Net | PV @ 7% |
|---|---|---|---|---|---|
| 0 | — | — | **(495,893)** | **(495,893)** | (495,893) |
| 1 | 60% ramp | 160,239 | (37,800) | 122,439 | 114,429 |
| 2 | 95% | 253,712 | (37,800) | 215,912 | 188,587 |
| 3 | 100% | 267,065 | (37,800) | 229,265 | 187,150 |
| 4 | 100% | 267,065 | (37,800) | 229,265 | 174,906 |
| 5 | 100% | 267,065 | (37,800) | 229,265 | 163,463 |
| | | | **PV of benefits** | | **828,535** |

| Measure | Result |
|---|---|
| **Net present value** | **+AUD 332,642** |
| **Benefit–cost ratio** | **1.67** |
| **Payback from go-live** | **2.6 years** |
| **Internal rate of return** | **~28%** |

### 2.4.1 Sensitivity

| Scenario | NPV | BCR | Verdict |
|---|---|---|---|
| Base case | +332,642 | 1.67 | Approve |
| Benefits 25% below plan | +125,500 | 1.25 | Still positive |
| Costs 15% over, benefits 15% under | +41,300 | 1.07 | **Marginal** |
| Benefits 40% below plan | −3,400 | 0.99 | Break-even |
| Adoption below 70% *(RSK-19 materialises)* | −185,000 | 0.63 | **Fails** |

> **The case survives a 40% benefits shortfall and fails if adoption fails.** That is a single, identifiable, observable failure mode — and it is why RSK-19 (paper not withdrawn) and RSK-04 (monitoring resistance) are the two risks this Board should ask about, not the technology.

---

# 3. COMMERCIAL CASE — how it will be bought

## 3.1 Procurement approach

| Element | Approach | Value |
|---|---|---|
| Platform licences | Existing enterprise agreement; incremental per-user and per-app licences | AUD 23,100 over 14 months |
| Implementation partner | Competitive quotation from three accredited local partners; fixed-price by sprint | AUD 185,000 |
| Devices | Standard procurement, 7 units plus data plans | AUD 12,240 |
| Training delivery | Internal, ST-05 leading; external content design only | AUD 38,000 |
| Support | 12-month partner support agreement, co-terminus with hypercare | AUD 18,000 |

## 3.2 Contract terms sought

| Term | Why |
|---|---|
| **Fixed price per sprint**, with the option to stop after any sprint | Workshop rank and the descope option both depend on being able to stop |
| **Knowledge transfer as a contract deliverable**, not a courtesy | **RSK-18.** Two super-users certified before go-live, not after |
| **Funder format updates supported for 12 months** | **RSK-03 and RSK-17.** RCS owns configuration; the partner carries the first year of regulatory change |
| **Configuration documented and handed over** in a form ST-12 can maintain | CON-07, RSK-08 |
| **Data remediation scoped separately** and jointly resourced | CST-06; RCS staff must learn the data, not outsource understanding it |

## 3.3 Commercial risk

The main commercial exposure is **RSK-18, partner dependency**. RCS has no internal platform skill today. The response is contractual — knowledge transfer as a deliverable — plus two named super-users trained during Sprint 3 rather than after go-live.

> **What is not transferred by the support contract is accountability.** ST-12 remains accountable for the platform. A support agreement reduces the probability of RSK-08, not RCS's responsibility for it.

---

# 4. FINANCIAL CASE — can RCS afford it

## 4.1 Cost breakdown

| ID | Cost line | Full scope | **Recommended (descoped)** |
|---|---|---|---|
| CST-01 | Platform licences, 14 months | 23,100 | 23,100 |
| CST-02 | Implementation partner | 185,000 | **161,000** |
| CST-03 | Internal BA effort, 141 days | 87,420 | 87,420 |
| CST-04 | Internal PM effort, 0.5 FTE × 14 months | 78,000 | 78,000 |
| CST-05 | SME backfill, 0.4 FTE × 6 weeks | 12,000 | 12,000 |
| CST-06 | **Data remediation, 35 person-days** | 21,400 | 21,400 |
| CST-07 | Regional devices and data plans | 12,240 | 12,240 |
| CST-08 | **Training — ring-fenced, non-transferable** | 38,000 | 38,000 |
| CST-09 | Change management and communications | 12,000 | **10,000** |
| CST-10 | Hypercare and 12-month partner support | 18,000 | **16,000** |
| | **Delivery subtotal** | **487,160** | **459,160** |
| CST-11 | Contingency, 8% | 38,973 | **36,733** |
| | **TOTAL** | **526,133** | **495,893** |
| | Against CON-01 ceiling of AUD 520,000 | **over by 6,133** | **under by 24,107** |

## 4.2 Ongoing cost from FY2028

| Line | Annual |
|---|---|
| Platform licences | 19,800 |
| Partner support | 18,000 |
| **Total** | **37,800** |

> For comparison, OPT-02's ongoing licence cost was quoted at **AUD 62,000 a year** — 1.6× higher, recurring indefinitely. Over five years the difference is AUD 121,000, which is why OPT-03 widens its lead when five-year TCO replaces project cost in the appraisal.

## 4.3 Affordability

| | AUD |
|---|---|
| Unrestricted reserves at FY2026 | 1,240,000 |
| Project cost, recommended scope | 495,893 |
| Reserves after investment | **744,107** |
| Cash reserve days after investment | **~39 days** *(from 54)* |
| Current ratio after investment | **1.41** *(from 1.68, threshold 1.50)* |

> **RCS can fund this without borrowing, and it is not comfortable.** Cash reserve days fall below the 45-day sector guideline and the current ratio falls below 1.50 for the duration of the spend. ST-02 has confirmed both recover by FY2028 as benefits arrive.
>
> **The Board should understand this as a real constraint.** It is also the argument against delay: the reserves that make this affordable are being consumed at AUD 575,000 a year by administrative growth. **The capacity to fund this is itself depreciating.**

## 4.4 The descope — and why it is recommended

Full scope exceeds CON-01 by AUD 6,133, which is 1.2%. The Board can approve the overrun or approve the descope.

**Recommended: defer the participant and family self-service channel to release 2.**

| | |
|---|---|
| Saving | AUD 30,240 including contingency |
| Benefit deferred | BEN-06, AUD 5,649 a year |
| Workshop rank of the problem addressed | **6 of 6** |
| Registration exposure | None |
| Revised total | **AUD 495,893, within CON-01 with AUD 24,107 of headroom** |

This is the descope already defined as the RSK-07 trigger at Phase 0. Using it now for affordability rather than later for schedule is the same decision taken earlier and more cheaply.

> **The reason to take it is not the money.** This Board has watched a project fail. Approving an envelope and staying inside it buys more credibility with the organisation than AUD 5,649 a year of benefit does — and RSK-11 says credibility, not resistance, is the dominant workforce risk.

---

# 5. MANAGEMENT CASE — how it will be delivered

## 5.1 Delivery approach

Hybrid, per DEC-01: linear analysis and design through Phase 6, sprint-based build in Phase 7.

| Sprint | Capability | Weeks | Why this order |
|---|---|---|---|
| **1** | CAP-11 — data foundation | 22–25 | **RC-01 is prerequisite to everything.** Nothing can be built against four disagreeing stores |
| **2** | CAP-06 — field capture | 26–29 | The F6 leverage point. **Offline capability field-tested here**, and the first visible win against RSK-11 |
| **3** | CAP-05, CAP-04 — back office | 30–33 | Depends on both the data model and the field records |
| **4** | CAP-13, CAP-07 — reporting and claims | 34–37 | Nothing can be reported until it has been recorded |

The order is not a preference. It is fixed by the dependency chain at `01-04` §5 and `02-09` §7.

## 5.2 Governance

Unchanged from `00-02`. Board at gates, Steering monthly, Project Board fortnightly. Delegation: Project Board ≤ AUD 25,000, Steering to AUD 75,000, Board above.

## 5.3 Remaining stage gates

| Gate | Date | Exit condition |
|---|---|---|
| **G2** | 29 May 2026 | This business case approved |
| G3 | 24 Jul 2026 | Requirements baselined; RTM initiated; **UR-07 condition met** |
| G4 | 18 Dec 2026 | Four sprints complete |
| G5 | 26 Feb 2027 | UAT passed; **90% training completion**; Go/No-Go |
| G6 | 30 Apr 2027 | Hypercare complete; **KPI-14 adoption ≥ 90%**; benefits plan operating |

## 5.4 Benefits realisation

Every benefit has a named owner, a measurement method and a re-measurement date. Baselines were measured in Phase 2 using methods documented so they can be repeated identically.

| Benefit | KPI | Baseline | Target | Measured by | Owner | When |
|---|---|---|---|---|---|---|
| BEN-01, BEN-02 | KPI-01 | 11.40 hrs/wk | ≤ 7.70 | Repeat activity sampling, same taxonomy | ST-03 | +12 months |
| BEN-03 | KPI-03 / KPI-04 | 3.54 days / 15.57% | ≤ 1.0 / ≥ 92% | Random audit, n=200 | ST-03 | +6 months |
| BEN-04 | KPI-05 | 9.00% | ≤ 2.0% | Payment reconciliation | ST-09 | +6 months |
| BEN-05 | KPI-09 | 68 hrs | ≤ 12 hrs | Document trace, comparable request | ST-08 | July 2027 audit |
| — | KPI-13 | 54.5% conflict | ≤ 1.0% | Composite-key matching | ST-12 | At go-live |
| — | KPI-14 | 0% | ≥ 90% | Application analytics | ST-03 | +3 months |

> **A benefit whose baseline cannot be re-measured the same way is not a benefit.** The Phase 2 methods are documented for exactly this reason.

## 5.5 Assurance

| Mechanism | Owner |
|---|---|
| Requirements traceability matrix — every requirement traced to a `BO-xx` | BA |
| Independent review of the quality framework and test exit criteria | ST-08 |
| Gate G5 Go/No-Go requires a Test Execution Report recommendation | ST-08 |
| Post-implementation review at G6 against this case | ST-01 |

---

# 6. RECOMMENDATION

## 6.1 The decision requested

**Approve OPT-03 at AUD 495,893 with the descope at §4.4, subject to the conditions at §6.5.**

## 6.2 The case in one paragraph

RCS is losing AUD 427,797 a year it can measure, holds AUD 331,000 of surplus, and will enter deficit during FY2027 on current administrative trend. The investment returns AUD 267,065 a year, pays back in 2.6 years and survives a 40% benefits shortfall. **But the financial case is not why this should be approved.** RCS cannot prove who delivered which service, 15% of delivered services have no signed record, and the practice-standards audit is in July 2027. Registration is 100% of revenue.

## 6.3 What the Board should press on

Not the technology. Three things:

1. **RSK-19 — will the paper actually be withdrawn?** The economic case fails only if adoption fails, and adoption fails if workers end up doing both. 22 of 96 survey respondents predicted exactly this.
2. **IMP-O01 and IMP-O02 — will process and rule ownership actually be assigned?** They cost nothing, appear in no technology plan, and are the difference between this and the 2023 CRM.
3. **§4.3 — is the Board comfortable at 39 cash days?** Affordable is not the same as comfortable.

## 6.4 What the Board is being asked to accept

| | |
|---|---|
| A project that **fails if adoption fails**, with that risk named and owned | RSK-19 |
| A platform RCS has never operated, supported by 1.0 FTE | RSK-08, RSK-18 |
| **Responsibility for regulatory change that a vendor would otherwise carry** | RSK-17 |
| Cash reserves below sector guideline for the duration | §4.3 |
| A benefit case that excludes AUD 165,200 of plausible but unverified value | §2.3.1 |

## 6.5 Conditions of approval

| # | Condition | Before | Risk |
|---|---|---|---|
| 1 | Rule ownership assigned to ST-08 | Build start | RSK-17 |
| 2 | Process ownership for claims assigned to ST-02 | Build start | RSK-16 |
| 3 | Paper withdrawal date set and owned | End of Sprint 2 | **RSK-19** |
| 4 | Offline capture field-tested at the three worst Regional locations | End of Sprint 2 | RSK-05 |
| 5 | CST-08 training budget confirmed non-transferable | Gate G2 | RSK-11 |
| 6 | Knowledge transfer written into the partner contract | Contract signature | RSK-18 |
| 7 | Coordinator role conversation held | Before go-live | RSK-20 |
| 8 | **UR-07 participant consultation held before requirements are baselined** | Gate G3 | `02-12` §9 |

---

## 7. Approval

| Role | ID | Name | Decision | Date |
|---|---|---|---|---|
| Board Chair | ST-13 | *(on behalf of the Board)* | ☐ Approve · ☐ Approve with conditions · ☐ Defer · ☐ Reject | |
| Project Sponsor | ST-01 | Dr Helen Marsden | ☐ Recommended | |
| Chief Financial Officer | ST-02 | Raj Patel | ☐ Financial case verified | |
| Quality and Compliance Lead | ST-08 | Sandra Kovac | ☐ Registration exposure verified | |

---

## Appendix — supporting deliverables

`03-01` Gap Analysis including Nadler-Tushman and McKinsey 7S · `03-02` Options Appraisal and Decision Tree · `03-03` Impact Analysis POPIT · `03-04` Risk Analysis · `02-12` Problem Statement Report · `01-03` CSF and KPI Matrix · `01-04` Capability Map
