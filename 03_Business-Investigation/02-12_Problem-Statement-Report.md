# 02-12 — PROBLEM STATEMENT REPORT

`Project-CareLink_02-12_Problem-Statement-Report_v1.0`
**Date:** 9 April 2026 · **Gate:** G1 — Problem validated, 10 April 2026
**Accountable:** Lead Business Analyst · **Approvers:** ST-01 Dr Helen Marsden, ST-03 Fiona Grady

> `[Applied knowledge: Ch 4.3 The seven-step statistical methodology · Ch 2.5 Root cause analysis · Ch 15.1 What a business case is (this report is its evidence base) · Ch 17.6 Why and how requirements must be documented · Ch 9.1 Why Business Analysts need visualisation]`

---

## EXECUTIVE SUMMARY

Riverbend Care Services grew revenue 21.4% over two years and lost 56% of its surplus margin doing it. The cause is not pricing, which is externally set, and it is not demand, which is growing. It is that **the organisation cannot see what it is doing.**

Over five weeks, eight investigation methods produced 36 findings from 420 work observations, 104 survey responses, 194 audited service records, 4,320 analysed claim rejections, 400 matched participant records, 300 coded telephone calls, 11 interviews and one facilitated workshop.

**All seven pain points carried into Phase 2 are confirmed, and every one of them traces to four root causes:**

| | Root cause | Capability |
|---|---|---|
| **RC-01** | There is no single authoritative record of what was scheduled, changed and delivered | CAP-11 |
| **RC-02** | Recording is structured as a separate act after delivery rather than part of it | CAP-06 |
| **RC-03** | Business rules governing all revenue are held as tacit individual knowledge | CAP-07 |
| **RC-04** | Information is held where the person who needs it cannot see it | CAP-11, CAP-08, CAP-13 |

**RC-01 is prerequisite to the other three.** Three independent methods across three phases reached that conclusion separately.

**Measured value leakage is AUD 427,797 per year, verified.** A further AUD 165,200 is mechanistically confirmed but not independently quantified. The Phase 1 estimate of AUD 528,707 was **conservative on every line it covered** and omitted AUD 47,455 of coordinator time entirely.

**The larger exposure is not financial.** RCS cannot currently produce contemporaneous, tamper-evident evidence of who delivered which service. The only available proof is reconstructed from saved copies of a spreadsheet that is unreliable after Wednesday. At the July 2027 practice-standards audit this is a direct threat to registration — and registration is 100% of revenue.

**Recommendation: proceed to Phase 3.** The problem is validated, quantified and root-caused. One scope gap is declared openly in §9 and carries a condition on gate G3.

---

## 1. Purpose and status

This report is the gate G1 artefact. It establishes **what is wrong and why**, to the evidentiary standard set in `02-01` §10. It does not propose a solution, name a technology, or state a cost of change — those belong to Phase 3 and Phase 5.

| Item | Status |
|---|---|
| Investigation questions answered | 12 of 12 |
| Pain points confirmed | 7 of 7 |
| Pain points meeting the two-source standard | **7 of 7** |
| Findings produced | 36 *(`FND-01` to `FND-36`)* |
| Root causes identified | 4, covering all seven pain points |
| Assumptions resolved | 4 of 7 |
| Risks added, re-scored or re-scoped | 6 |
| Scope gaps declared | 1 *(§9)* |

---

## 2. What was done

| Method | Scale | Deliverable | Answers |
|---|---|---|---|
| Activity sampling | 420 randomised observations, 3 coordinators, 10 days | `02-02` | IQ-01 |
| Service record audit | 194 records from a random sample of 200 | `02-02` | IQ-02 |
| Protocol analysis | 3 × 90 min think-aloud on live claim batches | `02-03` | IQ-03 |
| Claim rejection analysis | Full population, 4,320 rejections | `02-03` | IQ-04 |
| Semi-structured interviews | 8 | `02-04` | IQ-04, IQ-10, IQ-11 |
| Storytelling session | 2 long-tenure support workers | `02-04` | IQ-06 |
| Record matching | 400 participant records across 4 stores | `02-04` | IQ-05 |
| Call log coding | 300 calls | `02-04` | IQ-09 |
| Focus group | 6 support workers, no management present | `02-05` | IQ-06 |
| Census survey | 104 of 120 support workers, 86.7% | `02-06`, `02-07` | IQ-07, IQ-08 |
| Field observation | 12 support workers | `02-07` | IQ-08 |
| Facilitated workshop | 16 attendees, half day | `02-08` | Validation and prioritisation |
| Root cause analysis | 2 fishbones, 2 five-whys chains | `02-09` | Causal layer |
| User role analysis | 9 roles | `02-11` | IQ-12 |

**Effort allocation:** 38.6% of investigation effort went to support workers and participants, against the 35% floor committed in `00-06`.

---

## 3. Evidence standard — the gate G1 test

> `02-01` §10 set the standard: **every pain point requires at least two independent sources, at least one quantitative.** A pain point failing this is reported as unproven, not quietly retained.

| Pain point | Quantitative source | Independent second source | Third | Verdict |
|---|---|---|---|---|
| **PP-01** Manual rostering burden | Activity sampling, n=420 *(FND-01)* | Coordinator interviews I-01, I-02 *(FND-11)* | Survey contact volume, n=104 *(FND-30)* | ✅ **Confirmed** |
| **PP-02** Fragmented participant data | Record matching, 400 records *(FND-13)* | IT interview I-05 | Protocol analysis steps 6–8 *(FND-10)* | ✅ **Confirmed** |
| **PP-03** Paper recording and latency | Record audit, n=194 *(FND-04)* | Survey B1, n=104 *(FND-20)* | Focus group 6 of 6, storytelling *(FND-19)* | ✅ **Confirmed** |
| **PP-04** Claim rejection | Full population, 4,320 claims *(FND-08)* | Protocol analysis *(FND-06, FND-07)* | CFO interview I-06 | ✅ **Confirmed** |
| **PP-05** No plan budget visibility | Latency measurement, 28-day mean *(FND-12)* | FY2026 incident log, AUD 47,000 | R07 rejections, 4.9% | ✅ **Confirmed** |
| **PP-06** Fragmented audit evidence | NCR-2025-03 document trace, 68 hrs *(FND-14)* | Compliance interview I-04 | Record audit tail analysis *(FND-05)* | ✅ **Confirmed** |
| **PP-07** Repeat enquiry calls | Call log coding, n=300 *(FND-15)* | Advisory Group interview I-08 *(FND-16)* | Switchboard volume data | ✅ **Confirmed** |

**7 of 7 pass. No pain point is reported as unproven.**

---

## 4. The seven problems, restated with measured figures

### PP-01 — Coordinators spend nearly a third of their week on work that adds nothing

| Measure | Phase 1 estimate | **Measured** | Change |
|---|---|---|---|
| Non-value-adding administration | 11.0 hrs/week | **11.40 hrs/week** *(CI 10.3–12.5)* | **+3.6%** |
| Share of the working week | 28.9% | **30.0%** | — |
| Annual cost, 3 coordinators | AUD 71,042 | **AUD 73,616** | +AUD 2,574 |
| **Hidden telephone information transfer** | **not identified** | **~1,014 hrs/year = AUD 47,455** | **+AUD 47,455** |
| Regional coordinator differential | not identified | +2.8 hrs/week | — |

A finding Phase 1 did not contain: **coordinators spend approximately 1,014 hours a year reading information aloud to support workers who cannot see it.** It surfaced from one day of calibration observation, was corroborated by two interviews and a 104-person survey, and was then **confirmed and revised upward by the three coordinators themselves at the workshop.**
*FND-01, FND-02, FND-03, FND-30, FND-33*

### PP-02 — Four systems each believe they are the master

| Measure | Phase 1 estimate | **Measured** |
|---|---|---|
| Within-store duplicate records | 14% | **11.3%** |
| **Participants with conflicting fields across stores** | not measured | **54.5%** |
| Conflicting plan end dates | not measured | **94 participants** |
| Conflicting funding references | not measured | 38 participants |

The Phase 1 figure was approximately right but measured the wrong thing. Duplication is the smaller problem; **cross-store disagreement is the larger one**, and the 94 conflicting plan end dates are the single largest driver of claim rejection.
*FND-13 — restated after ST-12's correction at the workshop*

### PP-03 — Records are written days later, from memory

| Measure | Phase 1 estimate | **Measured** |
|---|---|---|
| Mean latency | 3.4 days | **3.52 days** *(CI 3.21–3.83)* |
| 90th percentile | not measured | **5.8 days** |
| Recorded within 24 hours | 18% *(estimate)* | **15.5%** *(CI 10.4–20.6)* |
| Workers recording next day or in bulk | not measured | **67.3%** |
| Worker re-keying time | 25 min/week | **31.4 min/week** |
| Annual cost of re-keying | AUD 88,550 | **AUD 111,211** |

The KPI-04 baseline is **revised downward from 18% to 15.5%**, widening the gap to target rather than narrowing it. And the mechanism matters more than the number: *"By Sunday the Tuesday one is a bit fuzzy, so you write something that covers it."*
*FND-04, FND-05, FND-19, FND-20, FND-29*

### PP-04 — Nine per cent of claims fail because fourteen rules live in one person's head

| Measure | Phase 1 estimate | **Measured** |
|---|---|---|
| First-submission rejection rate | 9.0% | **9.0% confirmed** |
| Annual rework and write-off | AUD 180,000 | **AUD 179,888** |
| Process steps | 9 *(as understood)* | **23 actual, 14 undocumented** |
| Undocumented business rules | 0 known | **14** |
| Rules held in unbacked private workbooks | not known | **5** |
| **Rejections caused by manual rule application** | not known | **85.1%** |
| Systems touched per batch | not known | **7** |

**85.1% of rejections are the predictable failure rate of a human applying mechanical rules 48,000 times a year.** They are not judgement failures. Running at 91% first-pass accuracy for six years with no written procedure is a defence of the officer concerned, not a criticism of him.

A separate defect was found that appears in no data: **batches over 500 lines truncate silently, with no detection control.** Claims lost this way were never submitted, so they are not in the 9%.
*FND-06, FND-07, FND-08, FND-09, FND-10*

### PP-05 — Budget overruns are discovered after they are unrecoverable

| Measure | **Measured** |
|---|---|
| Mean latency, service to decision maker | **28 days** |
| Maximum | **42 days** |
| FY2026 unrecoverable overrun | AUD 47,000 |
| Claims rejected for exceeding remaining budget | 212, 4.9% of rejections |

A participant can exhaust an eight-week allocation before anyone with authority to intervene can see it happening. The 212 rejected claims under R07 were for services RCS had already delivered and already paid staff to deliver.
*FND-12 — "By the time I can see it, I'm not managing it. I'm writing it off."*

### PP-06 — RCS cannot prove who delivered which service

| Measure | **Measured** |
|---|---|
| Evidence locations for one audit request | **6, four of them paper** |
| Staff hours to assemble | **68** |
| Evidence of service delivery | **Reconstructable only from saved weekly copies of the rostering spreadsheet** |

The spreadsheet used as the sole proof of delivery is the same artefact FND-11 establishes to be unreliable after Wednesday. **This is the finding the workshop escalated from a cost problem to a registration-risk problem**, and it is why the room ranked it above the larger monetary problem.
*FND-14, FND-11, FND-05*

### PP-07 — Forty per cent of calls ask for information RCS already holds

| Measure | Phase 1 estimate | **Measured** |
|---|---|---|
| Share of calls in six repeat types | 40% | **40.3%** *(CI 34.8–45.8)* |
| Volume | 310/month | **310/month confirmed** |
| **Repeat types that are visibility failures** | not identified | **4 of 6** |

Four of the six most common questions — who is coming, who is replacing them, how much budget is left, did the service happen — are requests for data RCS holds and cannot show. They are not service failures.

Families support a self-service channel **conditionally**: *"if it means I can't get a person when something's actually wrong, absolutely not."*
*FND-15, FND-16*

---

## 5. Root causes

> Established formally at `02-09`; independently anticipated by the workshop's four convergence points on 7 April.

| ID | Root cause | Explains | Capability | Prerequisite |
|---|---|---|---|---|
| **RC-01** | No single authoritative record of what was scheduled, changed and delivered | PP-01, PP-02, PP-04, PP-06 | CAP-11 *(maturity 1)* | **None — all others depend on it** |
| **RC-02** | Recording is a separate act after delivery, not part of it | PP-03, PP-06 | CAP-06 *(maturity 1)* | RC-01 |
| **RC-03** | Business rules held as tacit individual knowledge | PP-04, PP-06 | CAP-07 *(maturity 2)* | RC-01 |
| **RC-04** | Information held where the person who needs it cannot see it | PP-01, PP-05, PP-07 | CAP-11, CAP-08, CAP-13 | RC-01 |

**The convergence that matters.** Two five-whys chains — one starting from record latency, one from claim rejection — arrived independently at the absence of an authoritative record. The Business Activity Model at `01-02` reached the same place through ACT-E04. The capability map at `01-04` reached it through CAP-11 capping every core capability at level 2. **Three methods, three phases, one answer.**

---

## 6. Revised value leakage

| Source | Pain point | Phase 1 estimate | **Phase 2 measured** | Change | Status |
|---|---|---|---|---|---|
| Coordinator administrative burden | PP-01 | 71,042 | **73,616** | +2,574 | ✅ Measured |
| **Coordinator information-transfer time** | PP-01 | **not identified** | **47,455** | **+47,455** | ✅ Measured |
| Support worker re-keying | PP-03 | 88,550 | **111,211** | +22,661 | ⚠️ Self-reported |
| Claim rework and write-off | PP-04 | 179,888 | **179,888** | — | ✅ Measured |
| Audit evidence preparation | PP-06 | 7,888 | **7,888** | — | ✅ Measured |
| Repeat enquiry call handling | PP-07 | 16,139 | **16,139** | — | ✅ Measured |
| **Less: double-count between admin burden and claim rework** | — | not identified | **−8,400** | −8,400 | ✅ ST-02 correction |
| **VERIFIED SUBTOTAL** | | | **427,797** | | |
| Unbilled delivered shifts | PP-01, PP-03 | 165,200 | **165,200** | — | ⚠️ **Mechanism confirmed, quantity not independently measured** |
| **TOTAL INCLUDING UNVERIFIED LINE** | | **528,707** | **592,997** | **+12.2%** | |

### Two things the Business Case must do with this table

1. **Use AUD 427,797 as the defensible figure.** The unbilled-shift line is real as a mechanism — FND-17 documents a service delivered against a cancelled shift that entered no system, and the worker did not know whether she was paid — but Phase 2 did not measure its frequency. Claiming AUD 592,997 at gate G2 invites a challenge that would discredit the verified lines along with it.
2. **State that Phase 1 was conservative.** Every line Phase 1 covered was understated, and the largest single component was missing entirely. The organisation was not exaggerating its problem. That is worth saying to a Board that has seen a failed project before.

> **What is still not in this table.** The AUD 47,000 FY2026 budget overrun (non-recurring), the cost of staff lost to administrative overload, and the registration exposure at PP-06 — which is not a cost, but the condition on which all revenue depends.

---

## 7. What changed from Phase 1

> A Phase 2 that confirms every Phase 1 hypothesis unchanged has not tested anything.

| Change | Detail |
|---|---|
| **Revised upward** | Coordinator burden 11.0 → 11.40 hrs/week · worker re-keying 25 → 31.4 min/week · total leakage +12.2% |
| **Revised downward** | KPI-04 baseline 18% → **15.5%** · within-store duplication 14% → **11.3%** |
| **Found, not previously known** | 1,014 hrs/year of coordinator information transfer · 14 undocumented business rules · 23-step claim process · silent truncation at 500 lines · 54.5% cross-store field conflict · 28-day budget latency · the AUD 8,400 double-count |
| **Assumption validated** | **ASM-03** device capability — 88.5% organisation-wide, **above the 85% threshold** |
| **Assumption validated with a failure inside it** | **ASM-03 fails in the Regional area at 70.8%.** A single organisation-wide figure would have hidden this |
| **Assumption refuted** | **ASM-07** — self-reported digital confidence **understates** observed capability. The barrier is consequence anxiety, not capability. RSK-15 downgraded 16 → 8 |
| **Risk added and acted on inside Phase 2** | **RSK-16** key-person dependency. Private workbooks moved to controlled storage within ten days; second officer to be shadow-trained by 30 Jun 2026 |
| **Risk re-scoped** | **RSK-10** from organisation-wide to Regional-only, with ~7 funded devices to be costed |
| **Risk clarified** | **RSK-05** — the requirement is reliable deferred synchronisation, not permanent offline operation |
| **Risk messaging changed** | **RSK-04** — 31.7% see timestamping as protective against 26.9% who see it as a concern. Lead with the protective framing |
| **Risk confidence raised** | **RSK-11** — in unprompted responses, change scepticism outnumbers monitoring fear more than 3 to 1. The dominant workforce risk is disbelief that the change will last |
| **Finding corrected by its subjects** | FND-02 was presented as an estimate, challenged by the three coordinators at the workshop, and **revised upward** by AUD 17,755 because they identified an omission in the measurement |
| **Finding amended on evidence** | Cross-store conflict restated 57.8% → **54.5%** after ST-12 identified a February data clean-up predating the matching run |

---

## 8. Assumption and risk position entering Phase 3

| ID | Status | Note |
|---|---|---|
| ASM-01 M365 licences held | ✅ **Validated** 28 Feb | RSK-06 residual lowered |
| ASM-02 Claim format stable 18 months | ✅ **Validated** 14 Mar | Written confirmation obtained; RSK-03 response unchanged |
| **ASM-03** Device capability ≥ 85% | ✅ **Validated 88.5%** / 🔴 **Fails Regional 70.8%** | ~7 devices to be costed in the Business Case |
| ASM-04 Excel data migratable | 🟡 **Still open** | Due 30 Apr via Phase 4 profiling. FND-13 suggests it will be harder than assumed |
| ASM-05 Coordinator availability | ✅ **Validated** | 4 hrs/week sustained through Phase 2 with 0.4 FTE cover |
| ASM-06 Board approves low-code approach | 🔴 **Still open** | Gate G2 decision, 30 May |
| **ASM-07** Self-report reflects capability | ❌ **Refuted, favourably** | RSK-15 downgraded 16 → 8 |

| Risk | Movement |
|---|---|
| RSK-05 Regional connectivity | Held at **20**, requirement clarified |
| RSK-02 Source data quality | Held at **16**, FND-13 raises concern |
| RSK-04 Monitoring resistance | Held at **16**, messaging changed |
| **RSK-16 Key-person dependency** | **New, 15.** Interim mitigation complete |
| RSK-15 Digital capability gap | **16 → 8** |
| RSK-10 Device capability | **8**, re-scoped to Regional |

---

## 9. Declared scope gap

> Stated here, in the gate document, rather than discovered at Phase 6.

**Participants and families were consulted about how their enquiries are handled. They were never asked what they want to be able to see about their own support.**

The UR-07 profile in `02-11` rests on one Advisory Group representative and 300 coded calls. There is no measure of device capability, digital access or language needs across 400 households.

This was **raised by ST-10 at the workshop**, in the open slot deliberately scheduled for what the agenda had missed. The analyst did not find it.

| Action | Owner | By | Condition |
|---|---|---|---|
| Advisory Group session on participant-facing visibility | BA with ST-10 | Before Phase 5 | — |
| Participant access and capability profile | BA with ST-03 | Before Phase 5 | — |
| **UR-07 requirements must not be baselined** | — | — | **Condition attached to gate G3** |

The gap does not block gate G1. No root cause and no pain point depends on it, and the participant-facing scope is the smallest and last-sequenced part of the programme. It blocks gate G3.

---

## 10. What this investigation did not establish

| Not established | Consequence |
|---|---|
| **The frequency of unbilled delivered shifts** | AUD 165,200 excluded from the verified figure in §6 |
| **Participant-side digital capability** | §9 |
| **Causation for the Regional differential** | FND-03 is suggestive at n=140 per coordinator and consistent with CON-05, but not statistically established. Re-test at Phase 9 |
| **How long the silent truncation defect has been operating** | FND-09 has no log evidence. Historical losses are unknowable |
| **Whether workers were paid for unrecorded shifts** | FND-17. Referred to HR as parking lot P6 — **referred, not dropped**; outside project scope |
| **Any coordinator effect during school holidays** | The March measurement window contained no holiday period, so the burden figure is likely conservative |
| **Anything about subcontractors** | UR-09 defined from RCS's side only. Adequate as a data-model constraint, not as a requirements basis |

---

## 11. The problem statement

> **Riverbend Care Services has outgrown the tools it manages itself with.**
>
> Four disconnected stores hold overlapping records of participants, schedules and services, and none has authority over the others. As a result, **no one in the organisation can state with confidence what was scheduled, what changed, or what was actually delivered.**
>
> This single absence produces every problem the organisation experiences. Coordinators spend 11.4 hours a week re-keying, chasing and rebuilding information, and a further 1,014 hours a year between them reading that information aloud to workers who cannot see it. Support workers record services an average of 3.5 days after delivering them, from memory, because recording is a separate act the current method forces to happen later and elsewhere. Nine per cent of claims are rejected because fourteen rules governing every dollar of revenue exist only in one employee's knowledge. Managers see a participant's budget consumption 28 days after the money is spent. Families telephone 310 times a month to ask six questions the organisation can already answer.
>
> **Together these consume AUD 427,797 a year in verified, measurable loss,** against a net surplus of AUD 331,000.
>
> **The greater exposure is not financial.** RCS cannot produce contemporaneous, tamper-evident evidence of who delivered which service. The only available proof is reconstructed from saved copies of a spreadsheet that is unreliable within two days of being written. At the practice-standards audit in July 2027, that is a threat to registration — and registration is the condition on which all revenue depends.
>
> **The organisation does not have a cost problem that better effort would fix. It has a visibility problem that only structure will fix,** and it has approximately eighteen months of financial headroom in which to fix it.

---

## 12. Recommendation

**Proceed to Phase 3 — Business Case and Feasibility.**

| Recommendation | Basis |
|---|---|
| Carry **AUD 427,797** as the verified benefit pool; disclose the AUD 165,200 unverified line separately | §6 |
| Argue the Business Case on **viability and registration risk**, not on efficiency | §11, FND-14, `01-01` A.5 |
| Require every option in the appraisal to address **RC-01 first**; an option that does not is not a candidate | §5, `02-09` §7 |
| Cost **Regional device provision** (~7 units) as a line item, not a contingency | FND-26 |
| Carry **offline capture with automatic deferred sync** into the appraisal as a non-negotiable constraint | FND-24, FND-27, RSK-05 |
| Keep **RSK-16** visible at Steering until the second billing officer is trained | `02-03` §8 |
| Attach the **UR-07 condition to gate G3** | §9 |

---

## 13. Approval

| Role | ID | Name | Position | Date |
|---|---|---|---|---|
| Project Sponsor | ST-01 | Dr Helen Marsden | ☐ Approve / ☐ Approve with conditions / ☐ Reject | |
| Business Owner | ST-03 | Fiona Grady | ☐ Approve / ☐ Approve with conditions / ☐ Reject | |
| Quality and Compliance Lead | ST-08 | Sandra Kovac | ☐ Noted — PP-06 escalation accepted | |
| Chief Financial Officer | ST-02 | Raj Patel | ☐ Noted — §6 figures accepted as the Business Case basis | |

---

## Appendix A — Findings index

| Range | Source | Subject |
|---|---|---|
| FND-01 to FND-05 | `02-02` | Coordinator time, hidden telephone work, regional differential, record latency, latency tail |
| FND-06 to FND-10 | `02-03` | 23-step process, 14 tacit rules, 85.1% mechanical rejections, silent truncation, seven systems |
| FND-11 to FND-19 | `02-04` | Roster degradation, budget latency, data conflict, audit trace, enquiry types, conditional self-service, unbilled shifts, stale field information, late recording mechanism |
| FND-20 to FND-25 | `02-05` | Bulk recording, office contact, paper's real advantages, protective timestamping, deferred sync, device reluctance |
| FND-26 to FND-32 | `02-07` | ASM-03 validated and regionally failed, connectivity, ASM-07 refuted, bulk recording at scale, re-keying revised, triangulation discrepancy, information quality, timestamping attitudes |
| FND-33 | `02-08` | FND-02 confirmed and revised upward by its subjects |
| FND-34 to FND-36 | `02-09` | Four root causes with full coverage, independent chain convergence, three-method agreement |

## Appendix B — Supporting deliverables

`02-01` Investigation Plan · `02-02` Activity Sampling · `02-03` Protocol Analysis · `02-04` Interviews and Storytelling · `02-05` Focus Group Report · `02-06` Survey Instrument · `02-07` Survey Results · `02-08` Workshop Pack · `02-09` Root Cause Analysis · `02-10` Findings Mind Map · `02-11` User Role Analysis
