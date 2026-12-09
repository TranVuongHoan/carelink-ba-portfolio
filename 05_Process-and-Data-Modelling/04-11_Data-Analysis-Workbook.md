# 04-11 — DATA ANALYSIS WORKBOOK

`Project-CareLink_04-11_Data-Analysis-Workbook.xlsx` · **14 MB · 12 sheets · 126,000 rows of operational data**
**Date:** 25 June 2026 · **Period analysed:** 1 July 2025 – 30 June 2026

> `[Applied knowledge: Ch 30 Excel for the BA — entry, navigation and formulas · Ch 31 Date and time handling · Ch 32 Logical and conditional functions · Ch 33 Excel Tables · Ch 34 PivotTables and aggregate analysis · Ch 4.1 Data analysis · Ch 4.3 The seven-step methodology]`

---

## 1. Why this workbook exists

The Phase 2 Problem Statement asserts roughly 180 figures. In a written report those are claims. This workbook makes every operational one **recomputable**, so that a CFO, an auditor, or a successor analyst can check them rather than trust them.

**No figure in this workbook is typed.** Every cell on every analysis sheet is a formula reading the raw data in the same file. If somebody disputes the 9.0% rejection rate, they can change the filter and watch the number move.

> This also closes something `02-02` §9 committed to: *"in April 2027 somebody will ask whether the benefit was real. The only honest answer requires measuring the same thing the same way."* The formulas are the measurement method, preserved.

---

## 2. Structure

| Sheet | Rows | Content |
|---|---|---|
| **README** | — | Purpose, reconciliation targets |
| **KPI Baselines** | 10 | Every baseline as a live formula, with target and gap |
| **Shift Data** | **78,000** | `tblShift` — raw facts plus three calculated columns |
| Holidays | 10 | SA public holidays, feeding `NETWORKDAYS` |
| **Latency Analysis** | 17 | Band × region with `COUNTIFS`, plus tail composition and chart |
| **Claim Data** | **48,000** | `tblClaim` |
| **Rejection Pareto** | 17 | Volume, value, cumulative % by code, with chart |
| **Coordinator Time** | 17 | Activity sampling by category and coordinator, with chart |
| Activity Raw | 420 | `tblActivity` |
| **Data Quality** | 13 | Cross-store conflict, the KPI-13 baseline |
| Store Records | 1,251 | `tblStore` |
| **Function Reference** | 18 | Every function used, where, and why — plus two deliberately avoided |

---

## 3. The three calculated columns

> `[Applied knowledge: Ch 32 and Ch 33 — logical functions over structured references]`

Added to `tblShift` as **calculated columns**, so they propagate automatically when rows are added — the Excel Table behaviour that makes this workbook maintainable rather than a snapshot.

### `latency_band` — IFS, not nested IF

```excel
=IF(N2="","Not delivered",
   IFS(O2<=1,"1 Within 24h",
       O2<=2,"2 One to two days",
       O2<=3,"3 Two to three days",
       O2<=5,"4 Three to five days",
       O2<=7,"5 Five to seven days",
       TRUE,"6 Over seven days"))
```

Six bands would require five levels of nested `IF`. `IFS` reads top to bottom in the order the business states the thresholds, and an auditor can check it line by line. The outer `IF` handles the 4,617 shifts that were never delivered — **blank is not zero**, and treating it as zero would pull the mean latency down by 6%.

### `business_day_latency` — NETWORKDAYS with the real holiday list

```excel
=IF(N2="","",NETWORKDAYS(B2,INT(N2),Holidays!$A$2:$A$11))
```

> `[Applied knowledge: Ch 31.7]`
> Calendar latency overstates the problem for a Friday or Saturday shift. Business-day latency is the fairer measure of worker behaviour; calendar latency is the honest measure of **evidence age**, which is what the auditor cares about.
>
> **Both are computed, and the workbook does not choose.** KPI-03 uses calendar days because the compliance exposure is calendar-based. The business-day column exists so that the choice is visible and defensible rather than assumed.

### `high_risk` — AND across three conditions

```excel
=IF(AND(H2="R3",K2=1,O2>5),1,0)
```

Regional **and** changed after allocation **and** over five days — the intersection of the two over-represented tail attributes from FND-05. **2,227 records.** These are the services most likely to be queried at audit and least likely to have usable evidence behind them.

---

## 4. The analysis sheets

### 4.1 KPI Baselines

Ten rows, every one a formula. Example:

```excel
KPI-04 =ROUND(COUNTIFS(tblShift[record_latency_days],"<=1")
              /COUNT(tblShift[record_latency_days]),4)
```

`COUNT` rather than `COUNTA` in the denominator is deliberate: it counts numeric entries only, excluding the never-delivered blanks. Using `COUNTA` would include them and understate KPI-04 by about 6 percentage points.

> That one function choice is the difference between a baseline of 15.57% and one of 14.6%. At Phase 9 the project would be measured against the wrong number and nobody would know why.

### 4.2 Latency Analysis

`COUNTIFS` with two criteria, filled across four region columns using a locked criteria reference:

```excel
=COUNTIFS(tblShift[latency_band],$A5,tblShift[region_id],"R3")
```

The `$A5` mixed reference is what allows one formula to fill both down and across. The tail composition block beneath computes the over-representation ratios — **2.67× Regional, 2.92× changed** — directly, rather than quoting them from the Phase 2 report.

### 4.3 Rejection Pareto

`COUNTIFS` for volume, `SUMIFS` for value, a running total for cumulative share:

```excel
Count      =COUNTIFS(tblClaim[rejection_code],$A5)
Value      =ROUND(SUMIFS(tblClaim[claim_amount_aud],tblClaim[rejection_code],$A5),0)
Cumulative =SUM($E$5:E5)
```

The expanding-range pattern `$E$5:E5` is what produces a cumulative column that fills down correctly.

**The mechanical-rejection block beneath is the FND-08 finding, computed rather than asserted:** `=SUM(E5:E9)` gives **85.1%**, and `=SUM(D5:D9)` gives the value at stake.

### 4.4 Coordinator Time

The KPI-01 baseline, built from 420 raw observations:

```excel
Share     =C5/SUM($C$5:$C$12)
Hrs/week  =ROUND(D5*38,2)
Per coord =ROUND(COUNTIFS(tblActivity[activity_code],$A5,
                          tblActivity[coordinator_id],"C03")/140*38,2)
```

The administrative burden row sums the three non-value-adding categories — **11.40 hrs/week** — and the row beneath converts it to an annual cost:

```excel
=ROUND(E14*3*46*46.8,0)
```

Three coordinators, 46 working weeks, AUD 46.80 fully loaded. **AUD 73,626** — the BEN-01 baseline in the Business Case, derived in one visible cell.

### 4.5 Data Quality

The KPI-13 baseline. Cross-store conflict at **54.5%**, with the 94 plan-date conflicts and 38 funding-reference conflicts broken out, and the 11,007 missing service records flagged in red as **not recoverable**.

---

## 5. What the workbook shows that the report does not

| Finding | Only visible here |
|---|---|
| **2,227 high-risk records** | The intersection of Regional, changed and late. No Phase 2 deliverable computed it because it requires three-way filtering |
| **Business-day latency against calendar latency** | The gap between the fair measure of behaviour and the honest measure of evidence age |
| **Rejection value, not just volume** | `SUMIFS` shows R01 is 24.0% of rejections by count and **AUD 486,023** by value. Pareto by count and by value do not rank identically |
| **Per-coordinator variance as hours, not percentages** | C03 Regional carries 13.30 hrs/week against 10.31 and 10.59. The percentage view hides that it is nearly three extra hours |

---

## 6. Two functions deliberately not used

> `[Applied knowledge: Ch 31.8, Ch 32.3]`

| Avoided | Why |
|---|---|
| **DATEDIF** | Undocumented in Excel's own function list, a legacy survivor, and it behaves unexpectedly across month boundaries. `NETWORKDAYS` and plain date arithmetic do the same work and are supported. **A portfolio workbook should not model a habit that will be inherited** |
| **Nested IF beyond two levels** | Six latency bands as nested `IF` is unreadable and unauditable. `IFS` states the thresholds in the order the business states them |

---

## 7. Reconciliation

Open the workbook and check these first. If they match, the model is sound.

| Measure | Expected | Cell |
|---|---|---|
| Shifts | 78,000 | `tblShift` row count |
| Mean record latency | **3.54** | `KPI Baselines` C5 |
| Within 24 hours | **15.57%** | `KPI Baselines` C6 |
| Latency P90 | **6.46** | `KPI Baselines` C11 |
| Claim rejection rate | **9.00%** | `KPI Baselines` C7 |
| Revenue | **AUD 22,064,755** | `KPI Baselines` C9 |
| Rejected value | **AUD 2,004,708** | `KPI Baselines` C10 |
| Mechanical rejections | **85.1%** | `Rejection Pareto` B16 |
| Admin burden | **11.40 hrs/week** | `Coordinator Time` E14 |
| Annual admin cost | **AUD 73,626** | `Coordinator Time` E15 |
| High-risk records | **2,227** | `KPI Baselines` C13 |
| Cross-store conflict | **54.5%** | `Data Quality` C8 |

> **The P90 figure is 6.46, not the 5.8 published at `02-02` §5.2.** That is not an error in this workbook — it is the error this workbook found. `RECONCILIATION.md` item 2 explains it, and the Phase 9 benefit review must use 6.46 or it will measure the project against a baseline that was never real.

---

## 8. Findings

| ID | Finding | Evidence |
|---|---|---|
| **FND-72** | 2,227 service records are Regional **and** changed after allocation **and** over five days late — the intersection of both tail attributes, and the records least likely to survive audit scrutiny | §3 |
| **FND-73** | Rejection Pareto by **value** does not rank identically to Pareto by **count**. R01 leads on both, but the value view changes the priority of R06 and R07 | §5 |
| **FND-74** | Using `COUNTA` instead of `COUNT` in the KPI-04 denominator would understate the baseline by ~6 percentage points, because 4,617 undelivered shifts carry blank latency | §4.1 |
