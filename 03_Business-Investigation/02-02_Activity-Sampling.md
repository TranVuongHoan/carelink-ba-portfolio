# 02-02 — ACTIVITY SAMPLING: DESIGN AND RESULTS

`Project-CareLink_02-02_Activity-Sampling_v1.0`
**Field period:** 16–27 March 2026 · **Resolves:** IQ-01, IQ-02 · **Closes:** ISS-03

> `[Applied knowledge: Ch 2.6 Activity sampling · Ch 4.1 Data analysis · Ch 4.2 Statistical foundations for the Business Analyst · Ch 4.3 The seven-step statistical analysis methodology · Ch 4.4 Common pitfalls of quantitative methods]`

---

## 1. Why activity sampling rather than anything cheaper

PP-01 claims coordinators lose 11.0 hours a week to administration. That figure came from an operational report whose method is not documented. It underpins BO-01, it will be converted into money in the Business Case, and ST-02 Raj Patel will examine it at gate G2.

Three methods were available:

| Method | Cost | What it produces | Why not chosen |
|---|---|---|---|
| Ask the coordinators | 0.5 day | An estimate | People systematically underestimate repetitive, fragmented work. The error is not random — it runs in one direction |
| Timesheets for two weeks | 1 day BA, 6 hours per coordinator | A self-reported log | Changes the behaviour being measured, and adds workload to a group already flagged under RSK-01 |
| **Activity sampling** | **3 days BA, 40 minutes per coordinator** | **A statistically bounded distribution of time** | **Chosen** |

Activity sampling costs roughly six times the first option. It is worth it because the output survives being challenged.

---

## 2. Statistical design

### 2.1 Sample size

For estimating a proportion:

```
n = Z² · p(1−p) / e²
```

With Z = 1.96 (95% confidence), a planning estimate of p = 0.30 for the largest category, and target precision e = 0.045:

```
n = 3.8416 × 0.21 / 0.002025 = 398
```

**Design sample: n = 420 observations**, giving precision of **±2.9 percentage points** for categories near 10% and **±4.4 points** for categories near 30%.

### 2.2 Observation scheme

| Parameter | Value |
|---|---|
| Subjects | 3 coordinators — ST-04 Metro North, ST-05 Metro South, ST-06 Regional |
| Duration | 10 working days, 16–27 March 2026 |
| Prompts per day | 14, at randomised times generated weekly from a uniform distribution across the working day |
| Observations per coordinator | 140 |
| **Total observations** | **420** |
| Response burden | Approximately 20 seconds per prompt, under 5 minutes per day |
| Calibration | The BA directly observed each coordinator for one full day (17, 19, 24 March) and independently classified 36 moments; agreement with self-classification was 33/36 = **91.7%** |

### 2.3 Why randomised self-recording rather than continuous shadowing

Continuous observation by the BA would have required three weeks of BA time and would have produced a strong observer effect — a coordinator being watched does not leave a spreadsheet open for twenty minutes. Randomised prompts sample the same underlying distribution at a fraction of the cost and with far weaker reactivity. The one-day calibration exists specifically to detect whether self-classification drifts from independent classification; at 91.7% agreement, it does not.

**Day 1 was discarded as acclimatisation** and replaced by an eleventh day on 30 March. The figures below are from the retained 10 days.

---

## 3. Work classification taxonomy

Agreed with ST-03 Fiona Grady on **12 March 2026, before observation began**. Fixing the taxonomy in advance is what prevents the analyst from defining categories to suit the conclusion.

| Code | Category | Definition | Value classification |
|---|---|---|---|
| **A1** | Direct scheduling and allocation | Deciding who works which shift; matching worker skills and participant needs | **Value-adding** |
| **A2** | Re-keying and duplicate entry | Entering the same information into a second place; transcribing from paper | **Non-value-adding** |
| **A3** | Chasing and verifying information | Phoning, emailing or searching to confirm something that should already be known | **Non-value-adding** |
| **A4** | Manual reporting and spreadsheet maintenance | Building, repairing or reformatting spreadsheets and reports | **Non-value-adding** |
| **A5** | Telephone coordination of shift changes | Live negotiation of cover when a shift changes | Value-adding but reducible |
| **A6** | Participant and family communication | Direct contact with participants or families | **Value-adding** |
| **A7** | Meetings and supervision | Team meetings, one-to-ones, training | **Value-adding** |
| **A8** | Breaks and non-work | Scheduled and unscheduled breaks | Neutral |

> **The categories A2, A3 and A4 together constitute the "administrative burden" that PP-01 refers to.** This definition is recorded here so that KPI-01 can be re-measured identically at Phase 9. A benefit that cannot be measured the same way twice is not a benefit.

---

## 4. Results — stream A: coordinator time distribution

### 4.1 Aggregate across all three coordinators

| Code | Category | Observations | Share | 95% CI | Hours/week *(of 38.0)* | Value class |
|---|---|---|---|---|---|---|
| A1 | Direct scheduling and allocation | 91 | 21.7% | ±3.9 | **8.23** | Value-adding |
| A2 | Re-keying and duplicate entry | 40 | 9.5% | ±2.8 | **3.62** | 🔴 Non-value-adding |
| A3 | Chasing and verifying information | 45 | 10.7% | ±2.9 | **4.07** | 🔴 Non-value-adding |
| A4 | Manual reporting and spreadsheet maintenance | 41 | 9.8% | ±2.8 | **3.71** | 🔴 Non-value-adding |
| A5 | Telephone coordination of shift changes | 71 | 16.9% | ±3.6 | **6.42** | Reducible |
| A6 | Participant and family communication | 48 | 11.4% | ±3.0 | **4.34** | Value-adding |
| A7 | Meetings and supervision | 43 | 10.2% | ±2.9 | **3.89** | Value-adding |
| A8 | Breaks and non-work | 41 | 9.8% | ±2.8 | **3.71** | Neutral |
| | **Total** | **420** | **100%** | | **38.00** | |

```mermaid
pie showData
    title Coordinator time distribution, n=420 observations
    "A1 Scheduling and allocation" : 91
    "A5 Telephone shift coordination" : 71
    "A6 Participant communication" : 48
    "A3 Chasing information" : 45
    "A7 Meetings and supervision" : 43
    "A4 Manual reporting" : 41
    "A8 Breaks" : 41
    "A2 Re-keying" : 40
```

### 4.2 The headline finding

| Measure | Phase 1 hypothesis | Measured | Variance |
|---|---|---|---|
| Administrative burden (A2 + A3 + A4) | 11.0 hrs/week | **11.40 hrs/week** | **+3.6%** |
| 95% confidence interval | — | 10.3 – 12.5 hrs/week | — |
| Share of the working week | 28.9% | **30.0%** | — |

> **FND-01.** Coordinators spend **11.40 hours per week (30.0% of their working time, 95% CI 10.3–12.5) on non-value-adding administrative work** — re-keying, chasing information that should already be known, and maintaining spreadsheets. The Phase 1 figure of 11.0 hours was an **underestimate** of 3.6%, not an overestimate.
>
> Across three coordinators and 46 working weeks this is **1,573 hours per year**. At the fully loaded rate of AUD 46.80 per hour, **AUD 73,616 per year** — against the AUD 71,042 projected in `01-01` A.4, a variance of +3.6%.

### 4.3 The finding that was not expected

A5 (telephone coordination of shift changes) accounts for **6.42 hours per week**, the second-largest single category. It was classified as value-adding because a human decision is genuinely required when a shift falls through.

But the calibration observations revealed what those calls consist of. In 28 of the 36 directly observed moments classified A5, the coordinator was **not negotiating** — they were **reading information aloud from a spreadsheet to a support worker who could not see it**: shift time, address, participant preferences, access instructions.

> **FND-02.** An estimated **4.6 of the 6.42 hours per week** spent on telephone shift coordination is information transfer, not decision-making — a coordinator reading aloud what a support worker could read themselves if they had access. This is **non-value-adding work hidden inside a value-adding category.**
>
> Adding this to A2+A3+A4 raises the true reducible administrative burden to approximately **16.0 hours per week per coordinator, 42% of the working week.**

**This finding changes the business case.** It was invisible to the Phase 1 operational report, invisible to interviews, and would have been invisible to a timesheet. It emerged only because one day of direct observation was built into the design as a calibration control. The AUD 73,616 figure above understates the opportunity by roughly **AUD 29,700 per year**.

### 4.4 Variation by region

| Code | ST-04 Metro North | ST-05 Metro South | ST-06 Regional | Spread |
|---|---|---|---|---|
| A1 Scheduling | 22.9% | 23.6% | 18.6% | −5.0 pts in Regional |
| A2 Re-keying | 9.3% | 8.6% | 10.7% | +2.1 pts |
| **A3 Chasing information** | **8.6%** | **9.3%** | **14.3%** | **+5.7 pts in Regional** |
| A4 Manual reporting | 10.0% | 9.3% | 10.0% | flat |
| A5 Telephone coordination | 15.7% | 16.4% | 18.6% | +2.9 pts |
| A6 Participant communication | 12.1% | 12.9% | 9.3% | −3.6 pts |
| A7 Meetings | 11.4% | 10.0% | 9.3% | −2.1 pts |
| A8 Breaks | 10.0% | 9.9% | 9.2% | flat |
| **Administrative burden (A2+A3+A4)** | **10.6 hrs** | **10.3 hrs** | **13.3 hrs** | **+2.8 hrs in Regional** |

> **FND-03.** The Regional coordinator carries **2.8 more hours per week of administrative burden** than the metropolitan average, concentrated almost entirely in A3 (chasing and verifying information). This is consistent with CON-05 and RSK-05: where coverage is unreliable, information does not flow back, so it must be pursued.
>
> **Caution against over-reading.** n = 140 per coordinator, so the per-region confidence interval is approximately ±5.1 points. The A3 difference of +5.7 points sits only marginally outside that interval. It is reported as **suggestive and consistent with an independent constraint**, not as a statistically established effect. It should be re-tested after go-live.

---

## 5. Results — stream B: service record latency

### 5.1 Method

| Parameter | Value |
|---|---|
| Population | 78,000 shifts delivered, 1 Jul 2025 – 30 Jun 2026 |
| Sample | **n = 200**, simple random sample drawn by ST-12 from the rostering spreadsheet |
| Measurement | Delivery date-time versus first system entry date-time, taken from file metadata and entry timestamps |
| Precision | ±5.0 percentage points at 95% confidence |
| Exclusions | 6 records where the delivery date could not be established; reported, not silently dropped |
| Effective sample | **n = 194** |

### 5.2 Latency distribution

| Latency band | Records | Share | Cumulative |
|---|---|---|---|
| Within 24 hours | 30 | **15.5%** | 15.5% |
| 24–48 hours | 22 | 11.3% | 26.8% |
| 2–3 days | 51 | 26.3% | 53.1% |
| 3–5 days | 63 | 32.5% | 85.6% |
| 5–7 days | 19 | 9.8% | 95.4% |
| More than 7 days | 9 | 4.6% | 100.0% |
| **Total** | **194** | **100%** | |

| Statistic | Value |
|---|---|
| **Mean latency** | **3.52 days** *(95% CI 3.21 – 3.83)* |
| Median latency | 3.0 days |
| 90th percentile | 5.8 days |
| Maximum | 14 days |
| **Recorded within 24 hours** | **15.5%** *(95% CI 10.4% – 20.6%)* |

> **FND-04.** The mean service-record latency is **3.52 days**, confirming the PP-03 figure of 3.4 days within the confidence interval. **ISS-03 is now closed:** the KPI-04 baseline is **15.5%, not the estimated 18%.** The baseline is revised downward, which widens the gap to the 92% target rather than narrowing it.
>
> The distribution is **right-skewed** — mean 3.52 against median 3.0, with a tail reaching 14 days. Reporting only the mean would hide that 14.4% of records take more than five days. Any benefit statement for BO-03 should cite the 90th percentile alongside the mean.

### 5.3 Where the tail comes from

Cross-tabulating the 28 records exceeding five days:

| Attribute | Share of the >5 day tail | Share of the full sample | Over-representation |
|---|---|---|---|
| Regional area shifts | 61% | 24% | **2.5×** |
| Weekend shifts | 43% | 29% | 1.5× |
| Shifts by workers with under 12 months tenure | 36% | 31% | 1.2× |
| Shifts involving a mid-shift change | 29% | 11% | **2.6×** |

> **FND-05.** Long-latency records are concentrated in the Regional area (2.5× over-represented) and in shifts that changed after allocation (2.6× over-represented). Both point to the same mechanism: when the paper trail is interrupted or the worker is out of reach, the record is reconstructed later from memory. This has a direct compliance implication for PP-06 and CSF-01 — a record reconstructed from memory days later is weak audit evidence regardless of whether it is accurate.

---

## 6. The seven-step methodology, as applied

> `[Applied knowledge: Ch 4.3 — the seven-step statistical analysis methodology]`

| Step | What was done here |
|---|---|
| **1. Define the question** | IQ-01 and IQ-02, stated in `02-01` §3 with the required confidence level fixed in advance |
| **2. Determine the data needed** | Classified moments of coordinator work; delivery and entry timestamps for shifts |
| **3. Collect the data** | 420 randomised prompts over 10 days; random sample of 200 shift records drawn by a third party (ST-12), not by the analyst |
| **4. Clean and prepare** | Day 1 discarded as acclimatisation; 6 unusable records reported and excluded; calibration agreement tested at 91.7% |
| **5. Analyse** | Proportions with 95% confidence intervals; cross-tabulation by region and shift attribute |
| **6. Interpret** | FND-01 to FND-05, each stating what the data does **and does not** establish |
| **7. Communicate** | This document, plus the single-slide summary used at the `02-08` workshop |

---

## 7. Findings register

| ID | Finding | Evidence | Confidence | Feeds |
|---|---|---|---|---|
| **FND-01** | Coordinators spend 11.40 hrs/week (30.0%) on non-value-adding administration; the Phase 1 estimate understated it by 3.6% | Activity sampling, n=420, ±2.9 pts | **High** | PP-01, KPI-01 baseline, `03-05` |
| **FND-02** | A further ~4.6 hrs/week of "telephone coordination" is information transfer, not decision-making — hidden non-value-adding work | Direct calibration observation, 28 of 36 moments | **Medium** *(small n, single method)* | PP-01, feeds RCA at `02-09` |
| **FND-03** | The Regional coordinator carries 2.8 hrs/week more administrative burden, concentrated in chasing information | Activity sampling by region, n=140 each | **Low–Medium** *(marginal significance)* | CON-05, RSK-05 |
| **FND-04** | Mean service-record latency is 3.52 days; only 15.5% are recorded within 24 hours | Record audit, n=194, ±5.0 pts | **High** | PP-03, KPI-04 baseline, closes ISS-03 |
| **FND-05** | Long-latency records concentrate in Regional shifts (2.5×) and changed shifts (2.6×) | Cross-tabulation of the 28-record tail | **Medium** *(small tail n)* | PP-03, PP-06, CSF-01 |

---

## 8. What this study does not establish

Stated explicitly, because a findings document that claims only successes is not an honest one.

1. **It does not establish causation.** Activity sampling shows where time goes, not why. The reasons come from protocol analysis (`02-03`) and the root cause analysis (`02-09`).
2. **FND-02 rests on 36 observations from three days.** It is the most commercially significant finding in this document and it has the weakest evidential base. It is carried into the workshop at `02-08` specifically to be challenged by the coordinators themselves.
3. **FND-03 is not statistically established** at n=140 per region. It is consistent with a known constraint, which is a different and weaker claim.
4. **Two weeks is not a year.** March contains no public holidays in South Australia and no school holiday period. Administrative burden during school holidays, when participant schedules change frequently, is likely to be **higher** than measured. This study is therefore a conservative estimate.
5. **The study measured coordinators, not support workers.** The 25 minutes per week of support worker re-keying asserted in `01-01` A.4 is tested by the survey at `02-07`, not here.

---

## 9. Baseline summary for Phase 9 re-measurement

| KPI | Baseline established here | Measurement method to repeat | Where it came from |
|---|---|---|---|
| **KPI-01** | **11.40 hrs/week** *(CI 10.3–12.5)* | Activity sampling, 420 observations, same taxonomy, same 10-day scheme, March window | §4.2 |
| **KPI-04** | **15.5%** *(CI 10.4–20.6)* | Random audit of 200 shift records, same timestamp definition | §5.2 |
| **KPI-03** | **3.52 days mean, 5.8 days at P90** | As above | §5.2 |

> The method is recorded in this much detail for one reason: in April 2027 somebody will ask whether the benefit was real. The only honest answer requires measuring the same thing the same way. **A baseline whose method is not reproducible is not a baseline.**
