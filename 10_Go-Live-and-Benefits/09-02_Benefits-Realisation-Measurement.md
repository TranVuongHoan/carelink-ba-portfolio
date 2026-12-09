# 09-02 — BENEFITS REALISATION MEASUREMENT

`Project-CareLink_09-02_Benefits-Realisation-Measurement_v1.0`
**Measurement window:** weeks 1–12 · Monday 1 February – Sunday 25 April 2027 · **Instrument:** `04-11` workbook, **rerun** — seventh use

> `[Applied knowledge: Ch 3.6 Why a CSF must carry a KPI · Ch 26.3 Costs and benefits of a QMS · Ch 26.5 KPIs and their link to quality · Ch 26.6 Registers for measurement and monitoring · Ch 33.9 Structured references and calculated columns · Ch 31.7 NETWORKDAYS · Ch 32.5 SUMIF, AVERAGEIF and COUNTIF]`

---

## 1. Method — and the rule that makes the result believable

`02-02` §9 committed in 2026 to something that was an inconvenience when written: *"In April 2027 somebody will ask whether the benefit was real. The only honest answer requires measuring the same thing the same way."*

| Principle | How it was applied |
|---|---|
| **Rerun, never rebuild** | New rows were appended to `tblShift` and `tblClaim` in the frozen `04-11` workbook. **No formula was edited.** The 78,000 + 48,000 baseline rows are untouched, so the baseline cells still read as they did on 25 June 2026 |
| **Same activity-sampling method** | KPI-01 repeated with the `02-02` protocol: 420 randomised observations, same classification scheme, same coordinators, week 11 |
| **Same matching method** | KPI-13: the 400-record composite-key matching of `02-04` §B.4, with a fresh random draw |
| **Counted vs shown** | A figure is **counted** only if it was measured by the baseline's own method, over a period long enough to mean something, and can be traced to a ledger or log. Everything else is **shown** — reported, never summed |
| **Final batches only** | A claim batch enters KPI-05 only when the funder's line-level result is complete — 15 business days. `FR-075` is degraded by design *(`SP-03`)*, so **a recent batch looks cleaner than it is** |

> **Two known biases, stated before the numbers.** *(1)* Weeks 1–4 had hypercare staffing and buddies; a number measured then is a ceiling, not a steady state. *(2)* Every measurement was taken **while the organisation was watching it** — `ST-02` asked for *"the March numbers, not the February ones,"* and the answer is April.

---

## 2. The result in one table

| KPI | Measure | **Baseline** | **Target** *(when)* | **Week 12 / latest** | **Status** |
|---|---|---|---|---|---|
| **KPI-01** | Net coordinator admin hrs/wk | **11.40** | ≤ 7.70 *(12 mo)* | **8.6** *(week 11 sample)* | 🟡 **On track** — 24.6% of the 30% sought, at 3 months |
| KPI-02 | Admin cost per participant | AUD 8,450 | ≤ 7,800 *(FY2028)* | **Not yet readable** | ⚪ **Too early** — ledger quarter not closed |
| **KPI-03** | Mean latency, delivery → data | **3.54 d** | ≤ 1.0 d *(3 mo)* | **0.27 d** | 🟢 **Met** — since week 2 |
| **KPI-04** | Shifts recorded within 24 h | **15.57%** | ≥ 92% *(6 mo)* | **94.6%** | 🟢 **Met** — since week 5 |
| **KPI-05** | First-submission rejection | **9.00%** | ≤ 2.0% *(6 mo)* | **1.43%** *(last 5 final batches)* · **2.58%** cumulative | 🟢 **Met on trailing five** — formal read Aug 2027 |
| KPI-06 | Days sales outstanding | 41 d | ≤ 30 d *(12 mo)* | 37 d | ⚪ **Too early** — legacy receivables still ageing |
| **KPI-07** | Shifts missed or allocated late | **5.92%** | ≤ 1.5% *(6 mo)* | **4.0%** | 🔴 **Behind** — and the reason is not records *(§6)* |
| KPI-08 | Major non-conformances at audit | 1 | **0** *(Jul 2027)* | Pre-audit review: **0 major, 3 minor** | ⚪ **Not measurable until the audit** |
| KPI-09 | Hours to assemble audit evidence | 68 hrs | ≤ 12 hrs *(Jul 2027)* | **9.5 hrs** *(dry run)* | ⚪ **Leading indicator only** |
| KPI-10 | Voluntary worker turnover, 12-mo rolling | 23.4% | ≤ 18.0% *(18 mo)* | 22.7% | ⚪ **Tracking only** — `DEC-07` |
| KPI-11 | Calls in the six repeat types | 310/mo | ≤ 200/mo *(6 mo)* | Apr: **297** | ⚪ **Deferred to release 2** with the participant channel |
| KPI-12 | "Kept informed" satisfaction | 6.4/10 | ≥ 8.0 *(12 mo)* | **Next survey June 2027** | ⚪ **Not measurable** |
| **KPI-13** | **Cross-store conflict** *(13b)* · within-store duplication · physical stores | **54.5%** · **11.3%** · **13** | ≤ 1.0% · ≤ 1.0% · 7 | **0.75%** · **0.5%** · **7** | 🟢 **Met** *(§5)* |
| **KPI-14** | Adoption — shifts recorded via CareLink | **0%** | ≥ 90% *(3 mo)* | **98.9%** | 🟢 **Met** — since week 2 |

| Status | Count | KPIs |
|---|---|---|
| 🟢 Met | **5** | 03, 04, 05, 13, 14 |
| 🟡 On track | **1** | 01 |
| 🔴 Behind | **1** | 07 |
| ⚪ Cannot yet be read, or deferred | **7** | 02, 06, 08, 09, 10, 11, 12 |

> **Seven of fourteen cannot be read at gate G6 and the pack says so.** `08-08` §9 promised *"the first benefits read at G6"*; for half the KPIs the honest first read is a date — July 2027, June 2027, FY2028 — and `09-05` assigns each one. A closure pack that reported all fourteen as green would be reporting what the project hopes, not what it measured.

---

## 3. The weekly reads — gate G5 condition 2

| Week | **KPI-14** adoption | Exception-entry | **KPI-04** ≤24 h | **KPI-03** mean days | **KPI-07** missed/late |
|---|---|---|---|---|---|
| 1 | 84.2% | 15.8% | 71.4%* | 1.12 | 5.6% |
| 2 | 91.8% | 8.2% | 82.6% | **0.74** | 5.5% |
| 3 | 95.1% | 4.9% | 88.2% | 0.52 | 5.3% |
| 4 | 96.9% | 3.1% | 90.8% | 0.41 | 5.2% |
| 5 | 97.6% | 2.4% | **92.1%** | 0.34 | 4.9% |
| 6 | 98.1% | **1.9%** | 93.0% | 0.31 | 4.7% |
| 7 | 98.4% | **1.6%** | 93.4% | 0.30 | 4.6% |
| 8 | 98.3% | **1.7%** | 93.9% | 0.30 | 4.6% |
| 9 | 98.5% | **1.5%** | 94.2% | 0.29 | 4.4% |
| 10 | 98.6% | 1.4% | 94.4% | 0.28 | 4.2% |
| 11 | 98.7% | 1.3% | 94.5% | 0.28 | 4.2% |
| 12 | **98.9%** | 1.1% | **94.6%** | **0.27** | **4.0%** |

*\* Week 1 as measured by `04-11` — the dashboard showed 64.1% (`DEF-068`, `09-01` §5).*

**The paper condition.** Exception-entry below 2% for four consecutive weeks first held across **weeks 6–9** *(1.9, 1.6, 1.7, 1.5)* — met on Sunday 4 April. The planned withdrawal was Wednesday 31 March; the condition, as written at gate G2, **moved it to Wednesday 7 April.**

Week 12 latency profile: **mean 0.27 d · median 0.08 d · P90 0.42 d**, against baseline mean 3.54 · median 3.11 · P90 6.46.

> KPI-03 reached its three-month target in **week 2** and KPI-04 its six-month target in **week 5**. That is faster than the business case ramp assumed and it should not be extrapolated: *the shifts that were hardest to capture within 24 hours — Regional, offline — are the ones whose rate improved least*, and they are 11% of volume.

---

## 4. KPI-01 — the one the business case is built on

### 4.1 Repeat of the `02-02` activity sample, week 11 (12–16 April)

| Category *(`02-02` scheme)* | Baseline hrs/wk | **Now** | Change |
|---|---|---|---|
| Information transfer *(reading aloud, phoning, re-asking)* | 4.6 | **1.8** | **−61%** |
| Reconciling across stores | 2.4 | 0.6 | −75% |
| Rostering by telephone and spreadsheet | 2.9 | 2.7 | −7% |
| Claim and invoice preparation support | 1.5 | 1.1 | −27% |
| **Subtotal — legacy administration** | **11.40** | **6.2** | **−46%** |
| **New work created by CareLink** | 0 | **2.4** | — |
| *Exception queue 1.3 · merge and data-quality review 0.5 · rule and credential checks 0.6* | | | |
| **Net administrative hours** | **11.40** | **8.6** | **−2.8 hrs · −24.6%** |

> **`05-02` §5 predicted this and the sample confirms it:** *"work that was invisible becomes measurable"* and some of it is new work. A KPI that counted only the 46% fall would claim **5.2 hours**; the **net** definition, fixed in `01-03` §3 before any build, gives **2.8**. The honest number is the lower one, and the target (7.70) was set against the net definition.
>
> **Rostering barely moved (−7%).** Release 1 digitises recording, claims and the participant record; rostering by telephone is still how a coordinator fills a shift at 6 pm. That is the content of `KPI-07` in §6.

### 4.2 Trajectory

At −24.6% at month 3 against −30% at month 12 the trend is on track **if the −7% on rostering is not read as a ceiling.** Without a rostering change it plateaus near −27%. The rostering function is in release 2 scope *(`09-07`)*.

---

## 5. KPI-13 — one code, three measures

`01-03` defined **KPI-13** as the *duplicate participant record rate (14%)*. `02-04` revised it to **within-store duplication 11.3%** and introduced **KPI-13b**, *cross-store conflict, 54.5%*. By Sprint 4 and the G5 pack, "KPI-13" meant **physical data stores, 13 → 7**.

| Measure | Baseline | Target | **Now** | Method |
|---|---|---|---|---|
| **KPI-13a** Within-store duplication | 11.3% | ≤ 1.0% | **0.5%** *(2 of 400)* | Composite-key match, fresh random 400 |
| **KPI-13b** Cross-store conflict | **54.5%** | ≤ 1.0% | **0.75%** *(3 of 400)* | CareLink participant master vs finance ledger, payroll |
| **KPI-13c** Physical data stores | 13 | 7 | **7** | Architecture inventory *(`05-06`)* |

> **`FND-85`.** Three different measures carried one code through three phases, and **every gate pack reported "KPI-13" as met or on track without saying which.** They happen to agree, so nothing is wrong — but a benefits plan that survives its author needs one code per measure. **`09-05` splits it.**
>
> The mother and daughter *(FND-79)* are flagged **do-not-merge** and remain two records. The matching method, not the target, is why 0.5% is believable: **the 53 review decisions and 6 merges at cutover were made by a person looking at both records**, and one proposed merge was refused.

---

## 6. KPI-07 — the benefit CareLink cannot deliver alone

KPI-07 is the weakest result and the most instructive.

| Weeks | Missed or late |
|---|---|
| 1–4 | 5.4% *(baseline 5.92%)* |
| 5–8 | 4.7% |
| 9–12 | **4.2%** *(week 12: 4.0%)* |

For the first time RCS can say **why**. `FR-025` and `FR-026` require a reason for every unfilled or late shift, and weeks 9–12 gave **252** coded cases *(4.2% of about 6,000 shifts)*:

| Reason | Share |
|---|---|
| **No qualified, available worker could be found** | **61%** |
| Worker cancelled inside 24 hours | 24% |
| Late allocation by the coordinator | **15%** |

> **`FND-86`.** Only **15%** of the problem is the thing CareLink was bought to fix — allocation made late because the information was late. **Sixty-one percent is workforce supply**, which was visible only as a vague 6% in 2026 and which no record system creates. The system did the one thing it can do: it made the cause *measurable*, and `CSF-04` — retaining support workers — is the lever, not `CAP-11`.
>
> **Late allocation fell from an estimated 38% of misses at baseline (about 2.25% of all shifts) to 0.63% of shifts. Every other cause was flat — 3.67% of shifts at baseline, 3.57% now.** That is the clean attribution: CareLink removed almost all of the part it could remove, and the total moved less because the rest was never a records problem.
>
> **KPI-07 will not reach 1.5% from this release.** `BO-01` and `PP-01` are partially met. `09-07` §3 funds a discovery of the rostering and supply-matching work, and this pack's benefit line does not count it.

---

## 7. Benefits in money

### 7.1 Run-rate at week 12, annualised

*Method: baseline × recovery measured over the window, in the `04-11` convention. **A run-rate is not a realised annual benefit** — `09-05` has the Board's recognition rule.*

| ID | Benefit | Business-case annual | **Run-rate** | % of plan | **Measured against** | Nature |
|---|---|---|---|---|---|---|
| BEN-01 | Coordinator administrative burden | 23,928 | **18,084** | 75.6% | KPI-01, −24.6% | **Salaried time** |
| BEN-02 | Coordinator information-transfer | 33,219 | **28,948** | 87.1% | KPI-01 sample, −61% | **Salaried time** |
| BEN-03 | Support-worker re-keying | 83,408 | **91,193** | **109.3%** | **Payroll** — paid non-billable hours, −82% | **Cash** |
| BEN-04 | Claim rework and write-off | 125,922 | **124,126** | 98.6% | **Ledger** — rework hours and write-offs | **Cash** |
| BEN-05 | Audit evidence preparation | 6,468 | **not counted** | — | KPI-09, July 2027 audit | *Pending* |
| BEN-06 | Repeat enquiry call handling | *deferred* | — | — | Release 2 | *Non-cash* |
| | **Counted gross** | | **262,351** | | | |
| | Less: double-count adjustment *(ST-02)* | | **−5,880** | | | |
| | **Counted run-rate** | | **256,471** | **98.4%** of AUD 260,597 *(plan excl. BEN-05)* | | |

| Note | |
|---|---|
| BEN-04 | Rejection **rate** is down **71.3%** but rework per rejected line is **+8%** — the lines that remain are the hard ones: subcontractor, funder-side. Value recovered is therefore **69.0%**, not 71.3% |
| BEN-03 | **Above plan**, and the business case used 75%. Re-keying is the most mechanical task removed and the most completely removed. **It should not be extrapolated to the others** |
| BEN-05 | Dry-run of 9.5 hrs against 68 *(−86%)* is **shown, not counted**. A benefit measured by a rehearsal, with the people who built the evidence pack, is not a benefit measured at an audit |

### 7.2 What the business case did not say: three kinds of money

> **`FND-84`.** `03-05` §2.3 listed five benefits as *"baseline × recovery rate"* and summed them. **It did not say which of them appear in a ledger.** They do not all.

| Kind | Benefits | Run-rate | Where it shows up |
|---|---|---|---|
| **Cash — visible in a ledger** | BEN-03 *(payroll)* · BEN-04 *(rework + write-off)* | **215,319** | The finance ledger. **ST-09 confirms the figure** |
| **Salaried time — released, not saved** | BEN-01 · BEN-02 | **47,032** | **Nowhere** — coordinators are salaried; their time is the same cost. Becomes money only when redeployed |
| Pending | BEN-05 | 6,468 plan | July 2027 audit |

**Redeployment register** *(ST-03's, week 11)*: of the **2.8 hrs/week** released per coordinator, **2.1 hrs (75%)** is allocated to named work — regional participant check-ins, unfilled-shift follow-up *(`CR-06`)*, and the rostering supply problem in §6. **0.7 hrs/week is unallocated.**

### 7.3 Does the case still hold?

| Scenario *(same ramp, discount rate and ongoing cost as `03-05` §2.4)* | NPV | BCR | Payback |
|---|---|---|---|
| **Business case as approved** — cost AUD 495,893 | **+332,642** | **1.67** | 2.6 yrs |
| Same benefits, **actual outturn AUD 519,437** *(`09-08` §5)* | **+309,094** | **1.60** | 2.8 yrs |
| **Week-12 run-rate holds** — AUD 262,939 gross incl. BEN-05 at plan | **+293,899** | **1.57** | 2.8 yrs |
| **Run-rate decays 15%** by month 12 *(honeymoon effect)* | **+148,651** | **1.29** | 3.3 yrs |
| Run-rate decays 30% | +3,402 | **1.01** | 4.1 yrs |
| **Cash-visible benefits only** — BEN-03, 04, 05 less double-count | **+120,695** | **1.23** | — |
| **Break-even** | Gross benefit **AUD 183,133** | | **68.6% of plan** |

> **The case survives without a single dollar of salaried time.** On cash-visible benefits alone NPV is **+AUD 120,695**. That is the sentence `ST-02` needed and it is the reason `FND-84` is worth writing down: the benefit with the most analytical weight — the 30% administrative reduction behind `BO-01` — contributes **no** cash, and the investment is justified without it.
>
> **The run-rate would have to fall about 30% before the case failed.** The case at approval *(`03-05` §2.4.1)* survived a 40% benefit shortfall *and failed on adoption*. Adoption is 98.9%, and the one named failure mode has not occurred.

---

## 8. Unplanned benefit, and what got worse

### 8.1 Unplanned: `RULE-15`

`ISS-07` quantified under-claiming under the old threshold at **AUD 106,418/yr** — lines RCS was entitled to claim and never did. This was found *during* the project and was **not in the business case.**

| | |
|---|---|
| Additional lines claimed and **paid**, batches 1–9 | **AUD 17,306** |
| Annualised | **AUD 99,990** — **94%** of the `ISS-07` estimate |
| Counted? | **No.** Nine weeks of a rule-driven effect is not a benefit to bank. **Shown. Counted at month 6** |

### 8.2 What got worse — `05-02` §5, tested

| Predicted to worsen | Measured |
|---|---|
| Work that was invisible becomes measurable | **Yes** — KPI-07's 61% *(§6)*; 54 R06 rejections visible and attributed |
| New coordinator work | **+2.4 hrs/wk** *(§4.1)* |
| Reported exposure rises before it falls | `ISS-04`, `ISS-10` — **AUD 64,980 disclosed**, first quarterly instalment of **AUD 16,245 paid on 31 March** |
| Switchboard calls briefly rise | **Yes** — Feb **338**, Mar 306, Apr **297** against baseline 310. *"What does this message mean?"* |

---

## 9. Rejection analysis — the unfinished half of `BO-02`

Batches 1–9, **8,323 lines**, final results. *(Batch 8 was submitted Tuesday 30 March; Monday was Easter Monday.)*

| Batch | Submitted | Lines | Not accepted | **Rate** |
|---|---|---|---|---|
| 1 | 8 Feb | 912 | 52 | 5.70% |
| 2 | 15 Feb | 931 | 39 | 4.19% |
| 3 | 22 Feb | 921 | 34 | 3.69% |
| 4 | 1 Mar | 945 | 24 | 2.54% |
| 5 | 8 Mar | 918 | 17 | 1.85% |
| 6 | 15 Mar | 927 | 15 | 1.62% |
| 7 | 22 Mar | 906 | 12 | 1.32% |
| 8 | 30 Mar | 934 | 13 | 1.39% |
| 9 | 5 Apr | 929 | 9 | **0.97%** |
| | **Total** | **8,323** | **215** | **2.58%** |
| | **Batches 5–9** | 4,614 | 66 | **1.43%** |

Batches 10 and 11 are **provisional** — count-level only — and are not in any figure in this pack.

| Rejection code | Lines | Baseline rate | **Now** | Note |
|---|---|---|---|---|
| **R01–R05** *(mechanical)* | **133** | **7.66%** | **1.60%** | **−79%**. 14 of the 133 trace to migrated plan dates and funding references |
| **R06** subcontractor | **54** | 0.68% | 0.65% | **Unchanged.** `GAP-13`, release 2. `RSK-13` |
| R07 plan exhausted | 11 | 0.44% | 0.13% | −70% — plan-balance notification at work |
| Other, funder-side | 17 | 0.23% | 0.20% | Unchanged |

> **The target of ≤ 2.0% was met by batch 5 and has held for five consecutive batches.** At the 0.65% R06 floor that CareLink cannot touch in release 1, **the achievable floor for `KPI-05` is about 0.85%**; the 1.43% includes the transition cost of 14 migrated-data rejections that will not recur.
>
> **Value of the R06 floor:** 324 lines a year, **AUD 13,492/yr of rework and write-off** at the baseline per-line cost. `09-07` §4 prices closing it and the result is not what the rejection count suggests.

---

## 10. One thing worth recording

Fourteen KPIs, five met, one on track, one behind, **seven that cannot be read yet.** The result that most changes what the project *is* is not in the green column.

**KPI-07 is red, and 61% of it is not a records problem.** The business case, six months of analysis and AUD 519,437 were built on the diagnosis that RCS could not see its own operation. That diagnosis was correct — and having acted on it, the operation is now visible, and what it shows is that the binding constraint on `CSF-04` and `CSF-06` is **workers**, not records.

> Phase 2 asked *"why is 6% of service missed or late?"* and answered with data latency. The answer was **partly right**: 15% of it. The remaining 85% was not visible until the system recorded a reason.
>
> The honest summary for the Board is not *"the benefits were delivered."* It is: **the cash benefits were delivered, the time benefits were released, the system now shows that the largest remaining problem is one it was never going to fix, and the investment is justified without it.**
