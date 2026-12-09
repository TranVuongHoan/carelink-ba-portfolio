# 09-08 — GATE G6 PACK: BENEFITS CONFIRMED AND PROJECT CLOSURE

`Project-CareLink_09-08_Gate-G6-Pack_v1.0`
**Gate:** G6 · **Date:** Friday 30 April 2027 · **Decision-makers:** ST-01, ST-13 · **Financial pack:** ST-02 · **Presented by:** the BA

> `[Applied knowledge: Ch 29.2 Go-live plan and the BA's role · Ch 28.4 Test reporting and closure criteria · Ch 20.3 Project governance · Ch 22.4 RAID log · Ch 26.6 Registers for measurement and monitoring · Ch 18.4 Change register]`

---

## 1. The decision requested

| | |
|---|---|
| **Decision** | **Close Project CareLink** and transfer ownership of benefits to the business |
| **Charter criteria for G6** *(`00-01`)* | *"Hypercare complete; benefits plan in operation."* **Both met** |
| **Also requested** | Approve release 2 **Wave A**, **AUD 13,213**, within delegation *(`09-07`)* · **Note** `RSK-13` response · **Note** the disclosures in §6 |
| **Recommendation** | **Close. With three conditions** — §9 |

**One thing to read first:** the cash benefits are real; **the investment is justified without the time benefits**; **seven of fourteen KPIs cannot yet be read**; and the **largest remaining loss — AUD 572,253 of revenue a year — is a supply problem the system now measures and cannot fix.**

| | |
|---|---|
| Release-1 functional requirements | **109 of 113** · 4 descoped |
| Non-functional requirements | **20 of 20** · NFR-07 **99.65%** · NFR-10 **RPO 11 min, RTO 2 h 05** |
| Business rules | **16 of 16** · all sourced |
| Defects | **87 raised · 70 fixed · 17 open, all Severity 3–4** · **0 Severity 1 since 20 Jan** |
| Go-live | **1 February 2027** — on plan |
| **Cost** | **AUD 519,437** against AUD 520,000 ceiling |
| **KPIs** | **5 met · 1 on track · 1 behind · 7 not yet readable** |
| **Cash benefit run-rate** | **AUD 215,319** *(BEN-03, BEN-04)* |
| **NPV on cash-visible benefits alone** | **+AUD 120,695** |
| **Adoption** | **98.9%**; paper withdrawn **7 April** |

---

## 2. Gate G5 conditions — all five closed

| # | Condition | Result |
|---|---|---|
| 1 | **15 negative conditions re-run at cutover** | ✅ **15 of 15**, Sunday 31 Jan |
| 2 | **KPI-14 and KPI-04 weekly for 8 weeks** | ✅ **Twelve weeks** *(`09-02` §3)*. The support workers asked to be asked again in March; **they were asked weekly, and the answer is in the table** |
| 3 | **Four Severity 2 defects fixed by 28 Feb** | ✅ **12 Feb · 12 Feb · 19 Feb · 24 Feb** *(`09-01` §4.1)* |
| 4 | **Paper withdrawal conditional on exception rate < 2% for 4 weeks** | ✅ Met **4 April** — §3 |
| 5 | **First benefits read at G6, against `04-11` rerun** | ✅ `09-02` — **rerun, not rebuilt** |

> `08-08` §9 predicted: *"Phase 9 is the first evidence of what the organisation **does** with the system."* The evidence is in `09-02`, and it is in the direction the sentence hoped and one place it did not.

---

## 3. Paper withdrawal — `DEC-08`

| | |
|---|---|
| **Condition** *(gate G2, restated at G5)* | Exception-entry rate **< 2%** for **4 consecutive weeks** |
| **Planned date** | Wednesday **31 March** |
| **Weekly rate** | Weeks 6–9: **1.9% · 1.6% · 1.7% · 1.5%** — met Sunday **4 April** |
| **Decision** | **ST-03, Tuesday 6 April:** withdraw paper timesheets **Wednesday 7 April** |
| **Slip** | **Seven days against the plan. The condition worked as written** — the date moved and the condition did not |
| **After withdrawal** *(weeks 10–12)* | **1.4% · 1.3% · 1.1%** — **no rise** |
| **Exception route now** | A coordinator keys a phone call or a photograph; **logged and counted in KPI-14a** |

> **`RSK-19` — paper not withdrawn — is the risk that was the single failure mode of the Business Case** *(`03-05` §2.4.1: adoption below 70% gives NPV −AUD 185,000)*. **It did not occur.** The nine workers who generated 61% of the exceptions are the subject of `09-06` §7.

---

## 4. Risk position

| | G2 | G3 | G4 | G5 | **G6** |
|---|---|---|---|---|---|
| Total risks | 20 | 21 | 22 | 23 | **24** |
| **High** | 8 | 8 | 4 | 2 | **1** |
| Very High | 0 | 0 | 0 | 0 | **0** |
| **Closed** | — | — | — | — | **18** |
| **Transferred** to operational register | — | — | — | — | **6** |
| Remaining on the project register | | | | | **0** |

### 4.1 `RSK-03` — contingency — closes, **by luck**

| | |
|---|---|
| Score at G5 | **12 — High** |
| What happened | Hypercare drew **AUD 1,264** of the AUD 1,827; **AUD 563** remains |
| **Closure basis** | **The project is over and the exposure has ended.** *Not* because the contingency was adequate |
| **Honest statement** | `03-04` concluded in May 2026 that **no reserve would cover the two risks that matter.** The project ran four weeks of hypercare on 0.35% of its budget, and **a single Severity 1 in that window would have broken the ceiling** |

> **The risk closing is not evidence that the estimate was sound.** It is evidence that no Severity 1 happened in hypercare. `LL-09` is the corrective: *ring-fence what gets raided.*

### 4.2 `RSK-13` — subcontractor records — **the one High risk that remains**

Risk plan rule 3 *(`00-04`)*: **no gate is approved while a High risk lacks an approved response.**

| | |
|---|---|
| **Score** | **12** *(unchanged)* |
| **Residual exposure** | 324 R06 rejections a year · **AUD 13,492** rework · **subcontractor records not held to RCS's standard** · July 2027 audit |
| **Response approved at G6** | **(1)** Manual pre-submission control **from 3 May** — ST-09, measured as R06 per batch against **6.0**. **(2)** **Decision on `R2-01` at G7**, 30 Sept, with the audit result. **(3)** Disclosure of the gap to the auditor before the audit *(`09-05` §7)* |
| **Owner** | ST-09 *(control)* · ST-03 *(decision)* |

### 4.3 The six risks transferred to the operational register

| Risk | Description | Residual score | Owner |
|---|---|---|---|
| **`RSK-13`** | Subcontractor records | **12 — High** | ST-09 / ST-03 |
| `RSK-18` | Partner dependency; support ends **31 Jan 2028** | 8 | ST-12 |
| **`RSK-24`** | **Benefits decay after hypercare** *(new)* | 8 | ST-03 |
| `RSK-17` | Funder interface rigidity — `CR-05` | 7 | ST-12 |
| `RSK-04` | Monitoring resistance | 6 | ST-03 |
| `RSK-05` | Regional connectivity | 6 | ST-12 |

*The other 18 closed on delivery, including `RSK-01` delivery capacity, `RSK-16` key-person claim knowledge, `RSK-19` adoption and `RSK-23` compressed test phase.*

---

## 5. Financial close-out

| | AUD |
|---|---|
| Approved at gate G2 | 495,893 |
| `CR-01` notification into release 1 | +11,400 |
| `CR-03` rule simulation | +9,400 |
| `CR-04` power banks | +1,480 |
| **Authorised after change control** | **518,173** |
| Hypercare drawn from headroom | +1,264 |
| **Outturn** | **519,437** |
| `CON-01` ceiling | 520,000 |
| **Unspent** | **563** |
| Overrun against the original approval | **+23,544 · 4.7%** |

### 5.1 Re-appraisal

| Scenario | NPV | BCR | Payback |
|---|---|---|---|
| As approved *(AUD 495,893)* | +332,642 | 1.67 | 2.6 yrs |
| **Same benefits, outturn cost** | **+309,094** | **1.60** | 2.8 yrs |
| Week-12 run-rate holds | +293,899 | 1.57 | 2.8 yrs |
| Run-rate decays 15% | +148,651 | 1.29 | 3.3 yrs |
| Run-rate decays 30% | +3,402 | 1.01 | 4.1 yrs |
| **Cash-visible only** *(BEN-03, 04, 05 − double-count)* | **+120,695** | **1.23** | — |
| **Break-even** | Gross benefit **AUD 183,133** — **68.6% of plan** | | |

> `ISS-04` + `ISS-10`: **AUD 64,980** disclosed; **AUD 16,245** paid 31 March; three instalments remain *(30 Jun · 30 Sep · 31 Dec)*. It is **not** in the project cost — it is the repayment of money RCS had been over-claiming under `RULE-06` — and **not in the benefit case either**.

### 5.2 Ongoing cost

The case assumes **AUD 37,800 a year**. Actual BAU effort *(`09-05` §11; `09-06` §4.1)* is **0.3 FTE of IT plus 0.1 FTE of benefits administration**; partner support is within the AUD 18,000 agreement to **31 January 2028**. **No variance yet; first quarterly read 30 September.**

---

## 6. Disclosures to the Board

*The Board is entitled to hear these from the BA before the CFO finds any of them.*

### 6.1 About the benefits

| # | Disclosure | Reference |
|---|---|---|
| 1 | **The Business Case did not say which benefits would appear in a ledger.** About a fifth of the counted run-rate *(AUD 47,032)* is **released time**, not saved cost | `FND-84` |
| 2 | **The Phase 2 diagnosis of missed shifts was wrong in proportion.** Late data explains **15%**; **61% is supply** | `FND-86` |
| 3 | **KPI-13 was reported at three gates as a single measure that was three.** They agree. It was not stated | `FND-85` |
| 4 | **A benefit is *run-rate at week 12*, not realised.** Recognition is at **G7** for cash and **B12** for time | `09-05` §5 |
| 5 | **Seven KPIs are unreadable today.** This pack does not report them as met | `09-02` §2 |

### 6.2 About the BA's own errors

| # | Error | Status |
|---|---|---|
| 6 | `RULE-03`/`RULE-07` reused for new meanings — collision with the catalogue | Corrected Phase 6 |
| 7 | FR ranges and MoSCoW epic counts disagreed with their catalogues | Corrected Phase 6 |
| 8 | `RSK-17` scored 4 on the wrong evidence | Re-scored 7 at G4; recorded |
| 9 | **`DEF-004` passed for the wrong reason for five months** | Found by a coverage count, fixed 7 Jan |
| 10 | **The KPI-04 dashboard and the baseline used different clocks** — understated the benefit | `DEF-068`, fixed week 1 |

### 6.3 About what the pack does not claim

| Not claimed | Because |
|---|---|
| That `BO-04` is met | The audit is in **July** |
| That `PP-05`'s AUD 47,000 is avoided | Two overruns a year cannot be distinguished from a quiet quarter in 12 weeks |
| That the rule-correction recovery *(`RULE-15`, AUD 99,990 annualised)* is a benefit | Nine weeks of a rule effect. **Counted at month 6** |
| That OPT-03 beat OPT-02 | The counterfactual cannot be observed |
| That 11,007 pre-go-live services can be evidenced | **They cannot** |
| That no Severity 1 will occur in release 2 | **87 defects, four of them Severity 1, in a project that tested well** |

> **`LL-08`: defer in the open, and say it at the gate.** This section is the form that lesson takes. The next pack should lose no section but this one *grow*.

---

## 7. Closure checklist

| # | Item | Status |
|---|---|---|
| 1 | All gate G5 conditions closed | ✅ §2 |
| 2 | Hypercare exit criteria met | ✅ `09-01` §1 |
| 3 | **Benefits plan in operation** | ✅ `09-05` — first monthly review held **28 April** |
| 4 | Handover accepted — 14 items | ✅ `09-06` §2 |
| 5 | Risks closed or transferred; **no High without a response** | ✅ §4 |
| 6 | Change register closed — 6 CRs, 1 declined and priced | ✅ |
| 7 | Defect backlog transferred | ✅ 17 open |
| 8 | **Traceability matrix** — final, with test, defect and CR links | ✅ `06-09` **v2.0** |
| 9 | Financial close-out | ✅ §5 |
| 10 | Lessons learned *(13)* | ✅ `09-04` |
| 11 | **Documents archived** — 99 files, controlled library | ✅ HO-03, HO-05 |
| 12 | Team released | 🟡 BA until **31 May — questions only** |
| 13 | **Disclosure of 11,007-service gap to the auditor** | ⏳ **By 31 May — ST-08. Condition 2** |
| 14 | `ISS-04` instalment plan confirmed | ✅ ST-02 |

---

## 8. Decisions

| ID | Decision | Date | Made by |
|---|---|---|---|
| **`DEC-08`** | Withdraw paper timesheets 7 April, on the 4-week condition | 6 Apr 2027 | ST-03 |
| **`DEC-09`** | Adopt the **recognition rule** *(`09-05` §5)*; **cash recognised at G7, time at B12**; KPI-13 and KPI-14 **split** | 30 Apr 2027 | ST-02, ST-03 |
| **`DEC-10`** | **Release 2 Wave A**, AUD 13,213; Wave B to **G7**; **`CR-05` held at AUD 9,800 with triggers** | 30 Apr 2027 | ST-01 |

---

## 9. Conditions of approval

| # | Condition | Owner | By |
|---|---|---|---|
| 1 | **Monthly benefits review continues** — 20 minutes, fixed agenda, first Tuesday | ST-03 | From **4 May** |
| 2 | **The 11,007-service evidence gap is disclosed to the auditor before the audit** | **ST-08** | **31 May** |
| 3 | **`R2-03` discovery reports to ST-01** with the contribution margin per shift and a sample re-coding of 150 reason codes | ST-03, ST-02 | **25 June** |

---

## 10. What was said

> *"Fourteen indicators and I'm told seven of them can't be read. That's the first benefits report I've seen that says so."*
> — **ST-02, Raj Patel, CFO**
>
> *"I asked for the March numbers. I got April's, and I got the page that says what they don't prove."*
> — **ST-02**
>
> *"Three weeks of paper left after we said it was over. It's a long time to have trusted a condition. It held."*
> — **ST-03, Fiona Grady** *(on paper withdrawal)*
>
> *"Sixty-one per cent. I'd have guessed the system. It turns out I should have asked who we were short of."*
> — **ST-01, Dr Helen Marsden, CEO** *(on `FND-86`)*

**Resolved: the Board closes the project, notes the disclosures, and approves Wave A.**

---

## 11. Sign-off

| Role | Name | Decision |
|---|---|---|
| Executive sponsor | **ST-01** Dr Helen Marsden | ✅ **Close** |
| Financial approver | **ST-02** Raj Patel | ✅ Financials and recognition rule |
| Business owner | **ST-03** Fiona Grady | ✅ Accepts benefits ownership |
| Quality and compliance | **ST-08** Sandra Kovac | ✅ Accepts rule ownership; **condition 2** |
| Finance | **ST-09** Colin Baptiste | ✅ Cash validation; `RSK-13` control |
| IT | **ST-12** Michael Chen | ✅ Accepts production service |
| **Board** | **ST-13** | ✅ **Closure noted** |

---

## 12. One thing worth recording

Nine phases ended with a gate pack that carries a section listing what it does not claim.

| | |
|---|---|
| **The project was commissioned to answer** | *"Why can't we see our own operation?"* |
| **It now sees** | **Latency in hours, not days; one participant, not four; every claim line with its rule version; why every shift is missed** |
| **What it saw** | That **15%** of the missed shifts were the thing it was bought for, **61%** were not a system problem at all, and **AUD 64,980** had been over-claimed for years and could be repaid. **None of the three was in the Business Case. All three are the reason the Business Case was right.** |

> `ST-01` said at gate G5: *"I'd call that the business case."* The benefits plan is what makes it one: **it is the first time the project's value is stated in a form that can be checked after the person who wrote it has left.**
>
> Phase 9's measure of success is **not** that the numbers are green. It is that **the next person to read them — in September 2027, with no BA in the room — will see the same thing the BA would, and know what is not yet known.**
