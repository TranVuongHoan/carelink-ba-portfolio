# 09-01 — HYPERCARE REPORT

`Project-CareLink_09-01_Hypercare-Report_v1.0`
**Period:** Monday 1 February – Friday 26 February 2027 · **Prepared by:** BA, with ST-12 and the implementation partner · **Reported to:** ST-03, ST-01

> `[Applied knowledge: Ch 29.2 Go-live plan and the BA's role · Ch 29.3 The go-live day · Ch 23.7 Maintenance and SLA · Ch 28.4 Test reporting and closure criteria · Ch 22.4 RAID log]`

---

## 1. Exit criteria — set at gate G5, read at week 4

| # | Exit criterion | Result | Status |
|---|---|---|---|
| 1 | **No Severity 1 or 2 defect open** | 0 Sev 1 raised · 6 Sev 2 raised or inherited, **6 fixed** — last on 26 Feb | ✅ |
| 2 | Service-desk calls **below 30 a week** in the final hypercare week | **25** *(118 → 63 → 41 → 25)* | ✅ |
| 3 | First three claim batches reconcile with **no unexplained variance** | **3 of 3** — batch 3 raised a count alert, explained within the day | ✅ |
| 4 | **NFR-07** availability ≥ 99.5% of business hours, measured over February | **99.65%** | ✅ |
| 5 | **NFR-10** restore test: RPO 15 min, RTO 4 hrs | **RPO 11 min · RTO 2 h 05 min** — restore test run 24 Feb | ✅ |
| 6 | **KPI-14** adoption ≥ 90% by week 4 | **96.9%** *(week 4)* | ✅ |
| 7 | Handover accepted by **ST-12** and **ST-08** | Signed **26 Feb** | ✅ |

> `08-04` §5 recorded NFR-07 as **deferred rather than passed** because a correctly configured monitoring dashboard is not an availability measurement. February is the measurement, and it is the first time that line of the test report had evidence behind it.

### 1.1 What the 99.65% contains

One unplanned outage: **Wednesday 17 Feb, 10:12–10:50, 38 minutes** — a platform certificate rotation by the partner overran its window and was not on the change calendar. Business hours in February: 20 days × 9 hrs = 10,800 minutes. 38 ÷ 10,800 = 0.35% lost.

| | |
|---|---|
| Cause | **A change made by the partner outside the change process** — not a defect |
| Effect | Capture continued through the **offline store** *(`CR-02`)*; 61 shifts held on devices for up to 38 min and synced with **no duplicates** |
| Consequence | Partner agreed to post platform changes to the RCS change calendar; **ST-12** owns the calendar from handover |

> The outage landed on the exact scenario `CR-02` was written for. **FR-054** (idempotent sync) was the control that made it a non-event, and it is the requirement `CR-02` promoted from important to critical in November.

---

## 2. Support load

| Week | Calls and tickets | Notes |
|---|---|---|
| 1 | **118** | Go-live week. Buddies active; BA and partner on site daily |
| 2 | 63 | Regional connectivity calls peak *(§3.2)* |
| 3 | 41 | BA on site two days |
| 4 | **25** | Under the 30 threshold |
| **Total** | **247** | |

| Category | Calls | Share |
|---|---|---|
| **"Where is…?" — navigation** | 94 | **38%** |
| Credentials and login | 52 | 21% |
| "How do I…?" — process | 44 | 18% |
| Regional connectivity / offline | 30 | 12% |
| **Genuine defects** | **27** | **11%** |

> **Eighty-nine percent of support demand was not a defect.** That is the same ratio `08-07` §5 found in UAT, where four of 23 logged calls were navigation. Two-thirds of the work in hypercare was explaining where a function already was.
>
> The temptation was to redesign `SCR-01` in week 1. It was not done: `08-04` §6 measured 14 of 18 workers learning capture in under ten minutes, and **by week 4 navigation calls had fallen from 61 to 7 a week with no build change.** Training and buddies did it.

First-contact resolution: **83%** *(205 of 247)*. Mean time to resolve: 41 minutes.

---

## 3. What happened — six events worth recording

### 3.1 Monday 1 Feb, 07:00–09:00 — the system said no, correctly

**Nine** workers could not start a shift. Seven were blocked by the **`FR-019` credential-expiry rule** — a Worker Screening or first-aid certificate had lapsed and nobody had noticed. Two were genuine login faults.

| | |
|---|---|
| Reported to the desk as | *"The system's broken"* |
| What it was | **The system doing exactly what `FR-019` specifies** — the control `ISS-10` found missing |
| Action | ST-03 renewed seven credentials within the day; **no shift was delivered by an uncredentialled worker** |

> The paper process would have sent all seven out. **A control working on day one reads, to the person it stops, as a defect.** `07-12` had briefed coordinators on this; the workers were briefed after the first morning, and the training pack now carries a *"why am I blocked"* card.

### 3.2 Tuesday 9 Feb — the Regional offline backlog

141 shifts in the Regional area were held on devices for **between 4 and 31 hours** because of coverage gaps. All synced on reconnection. **Zero duplicates, zero lost records.**

| | |
|---|---|
| Field test, `08-04` | Capture 1:48 against paper 2:20 |
| Production, week 2 | Median **1:44** in the Regional area |
| Thirty calls in the month | Almost all *"it hasn't synced"* — the app was waiting for signal, not broken |

> **A sync indicator showing *"3 shifts saved on this phone, waiting for signal"* would have prevented most of the thirty.** It is logged as an enhancement *(not a defect — the requirement was met)* and sits in the release 2 backlog at 2 points.

### 3.3 Monday 8 and 22 Feb — the first claim batches

| Batch | Lines sent | Accepted | Not accepted | Reconciliation |
|---|---|---|---|---|
| **1** — 8 Feb | 912 | 860 | 52 | **Exact** — 500 + 412 split, both halves counted |
| 2 — 15 Feb | 931 | 892 | 39 | Exact |
| **3** — 22 Feb | 921 | 887 | 34 | Count alert raised **the same afternoon** |

**ST-09 was shadowed through batch 1** *(`07-12` §7)*. Both halves of the split batch reconciled — the path `DEF-004` had been silently passing since Sprint 3 was now exercised in production for the first time, **and held.**

Batch 3 is the first use of the **degraded control** specified at `SP-03`: the funder receipt returns a *count* only, so `FR-075` raises an immediate count alert and identifies the individual lines within 15 business days. Alert same day; lines identified on **business day 9**.

### 3.4 Week 3 — the click-through that fell

`08-07` §3.1 predicted that `DEF-046` — the exception list not showing which rule version applied — would be used until it became a nuisance. Production logging measured it.

| Day after go-live | ST-09 clicks through to the batch header to confirm rule version |
|---|---|
| 1–3 | **100%** of exception lines reviewed |
| 8–10 | 78% |
| **14** | **61%** |

> **`FND-83`.** The prediction was written in January as a *"control that stops being used"*; the data arrived in February. The fix was pulled forward from week 3 to **Friday 19 Feb** — rule version now shown on the exception line — and click-through stopped being a question. **A control one click away decays on a curve, and the curve was measurable in 14 days.**

### 3.5 Week 4 — one defect, three places

`DEF-064` — a plan balance of AUD 0.40 displaying as **AUD 0** — was fixed on 24 Feb. Following `Phase 8` §6 item 2 (*"found once, fixed once, not generalised"*), the question asked was not *"is it fixed?"* but ***"which other display rounds money?"***

| Place | Result |
|---|---|
| Plan-balance notification | `DEF-064` — fixed |
| **Claim preview** — rounds each line to the dollar before summing | **`DEF-070`** — total could differ from the batch by up to AUD 9 |
| **Plan-burn chart** — rounds the remaining balance | **`DEF-072`** — fixed |
| Eleven other money displays | Checked — correct |

> **Three defects from one sweep, found in an afternoon, none yet seen by a user.** The generalisation question cost less than any of the three would have cost in a Sev 2 triage.

### 3.6 Wednesday 24 Feb — the access fix that was too tight

`DEF-061`'s fix *(region scoping enforced at the API, 20 Jan)* was correct and complete — and over-applied. A Regional coordinator covering a Metro colleague's leave could no longer see the shifts she was covering. **`DEF-074`, Severity 2.**

| | |
|---|---|
| Specification | `FR-010a` *(regional cover delegation)* **already specified** time-boxed, ST-03-approved cover |
| What was built | The `DEF-061` fix applied scoping without reading the delegation record |
| Workaround | ST-03 assigned the shifts to the coordinator directly *(one day, three shifts)* |
| Fix | Scoping now evaluates **active delegations**, expiry enforced; **role matrix re-signed by ST-08, 26 Feb** |

> **A regression of a Severity 1 fix, caught in week 4.** The relationship-defect pattern again — *the access rule* and *the cover rule*, each correct and not placed beside each other. The `DEF-061` regression pack had one negative condition for it; it needed a positive one.

---

## 4. Defects raised in hypercare

| Severity | Inherited from G5 | Raised | Fixed | **Open at exit** |
|---|---|---|---|---|
| 1 — Critical | 0 | 0 | — | **0** |
| **2 — Major** | **4** | **2** | **6** | **0** |
| 3 — Minor | 10 | 12 | 16 | **6** |
| 4 — Cosmetic | 9 | 7 | 5 | **11** |
| | 23 | **21** *(`DEF-067`–`DEF-087`)* | **27** | **17** |

Running total across the project: **87 defects raised, 70 fixed, 17 open** — all Severity 3 or 4, owned by ST-12, in the BAU backlog.

### 4.1 The four inherited Severity 2 defects — gate G5 condition 3

| ID | Fixed | Date promised | Result |
|---|---|---|---|
| `DEF-029` credential override on KPI-09 | **12 Feb** | Wk 2 | ✅ |
| `DEF-063` 41 region-less records excluded from dashboard | **12 Feb** | Wk 2 | ✅ — records corrected at source |
| `DEF-046` rule version not on exception list | **19 Feb** | Wk 3 | ✅ — **pulled forward by `FND-83`** |
| `DEF-064` AUD 0.40 shown as AUD 0 | **24 Feb** | Wk 4 | ✅ — plus `DEF-070`, `DEF-072` |

**All four fixed by 26 February against a condition of 28 February.**

### 4.2 The two new Severity 2 defects

| ID | Defect | How found |
|---|---|---|
| **`DEF-068`** | **KPI-04 dashboard read 64.1% in the first weekly read; the `04-11` rerun said 71.4%.** Offline-captured shifts were measured from *sync* time, not *capture* time | **Two measurement methods disagreeing** — *§5* |
| **`DEF-074`** | Access fix over-applied — *§3.6* | ST-03 reporting an inability to see shifts |

### 4.3 Where defects were found

| Source | Count |
|---|---|
| Users, through the service desk | 14 |
| Monitoring and logging | 3 |
| **BA — rerun of `04-11` against the dashboard** | **2** |
| ST-08 *(audit-log review)* | 1 |
| Implementation partner | 1 |

---

## 5. A measurement defect, found by the instrument

> **`FND-82`.** The first weekly KPI-04 read in week 1 showed **64.1%** on the dashboard. The BA reran the `04-11` workbook formulas against the same week's extract and got **71.4%**. **Seven percentage points was not noise** — it was 107 shifts.

| | |
|---|---|
| Dashboard | Measured *"recorded within 24 hours"* from **when the record synced** |
| `04-11` | Measured from **when the record was captured** — the baseline's method |
| The 107 shifts | Offline-captured, Regional — recorded on the phone within hours, synced next day |

This is `DEF-017` — **the capture clock and the sync clock** — in a different component. The Sev 1 fix corrected `service_date` on the shift record; **nobody had asked whether the KPI report used the same clock.**

> The dashboard understated the benefit, which is the safe direction to be wrong in. It was nevertheless a Severity 2: *`08-01` §5 — a KPI is unmeasurable.*
>
> **The reason it was found is that `04-11` was rerun rather than rebuilt.** A rebuilt measure would have been built from today's dashboard definitions and agreed with them. The instrument was frozen in June 2026 *(`04-12` §7)*, and so it disagreed.

---

## 6. Adoption and the paper decision

Weekly KPI-14 and KPI-04 reads — **gate G5 condition 2** — are tabulated in `09-02` §3. For hypercare purposes:

| Week | **KPI-14** adoption | Exception-entry rate |
|---|---|---|
| 1 | 84.2% | 15.8% |
| 2 | 91.8% | 8.2% |
| 3 | 95.1% | 4.9% |
| 4 | **96.9%** | **3.1%** |

> `07-12` §7: *paper timesheets withdrawn only when the exception-entry rate is below 2% for four consecutive weeks.* **At the end of hypercare the rate was 3.1%, so the condition was not met and paper stayed.** Withdrawal is decided in `09-08`.

The exceptions were not evenly spread:

| Where the paper entries came from, weeks 3–4 | Share |
|---|---|
| **9 workers**, 7 of them in two Regional services | **61%** |
| Workers with a phone that could not run the application *(ASM-03's 15%)* | 24% |
| Everything else | 15% |

> **Nine people, not 118.** The remainder of the adoption gap was individual and addressable, which is why the plan was a conversation with each of the nine *(`09-06` §7)* rather than a deadline.

---

## 7. Hypercare cost

| | |
|---|---|
| Headroom entering hypercare | AUD 1,827 *(`08-08` §7)* |
| **Drawn** | **AUD 1,264** — additional regional training backfill, 8 hrs for 9 workers |
| Remaining | **AUD 563** |

The partner's 12-month support agreement *(CST-10, AUD 18,000)* absorbed all defect fixes. **`RSK-03`** — *contingency inadequate* — went into hypercare at score 12; **it did not materialise**, but it ended with AUD 563 of margin against a four-week exposure — which is luck rather than evidence of sound estimating, and `09-08` §4 says so.

---

## 8. One thing worth recording

Four weeks, 21 new defects, **no Severity 1, and the two Severity 2s were both found by *relating* two things rather than by testing one.**

| Defect | The two things |
|---|---|
| `DEF-068` | The **dashboard's** clock and the **baseline's** clock |
| `DEF-074` | The **access rule** and the **cover rule** |

> The Phase 8 conclusion was that the most serious defects live *"in what the requirements did not say."* Hypercare confirms it from the other side: **after 66 defects found by testing, the first two Severity 2s found by operating were the same shape.**
>
> The practical consequence is in `09-04` and `09-06`: **the relationship check is not a project activity. It is a standing agenda item for the first change control meeting after every release.**
