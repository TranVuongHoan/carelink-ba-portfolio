# 09-05 — BENEFITS REALISATION PLAN (ONGOING)

`Project-CareLink_09-05_Benefits-Realisation-Plan_v1.0`
**Runs:** 30 April 2027 → **18 months after go-live (August 2028)** · **Accountable:** ST-03 · **Validated by:** ST-09 · **Owner of the instrument:** ST-12

> `[Applied knowledge: Ch 3.6 CSF and KPI · Ch 26.5 KPIs and the link to quality · Ch 26.6 Registers for measurement and monitoring · Ch 23.7 Maintenance and SLA · Ch 22.4 RAID log · Ch 29.4 Traceability matrix]`
>
> *Referred to in the project charter as the "`09-06` Benefits Plan" — the charter was written before deliverables were numbered; the plan is this document. `00-01` §gates is amended to read `09-05`.*

---

## 1. Why this plan exists

The project ends on **30 April 2027**. **Seven of fourteen KPIs cannot be read until after it** *(`09-02` §2)*, and the benefits the Board approved — AUD 267,065 a year — are not yet banked: they are a run-rate measured in the most attentive three months the organisation will ever have.

> A benefits plan is what stops "delivered" from being a statement about a project and turns it into a statement about the organisation. **Nobody on the project team will be in the room when KPI-08 is read.**

---

## 2. Principles

| # | Principle | Why |
|---|---|---|
| 1 | **A benefit has an owner who is not the project** | Projects end; owners do not |
| 2 | **One code, one measure, one method** | `FND-85`. KPI-13 and KPI-14 are split — §4 |
| 3 | **Same method as the baseline, or it is not a comparison** | `LL-01` |
| 4 | **The instrument is frozen; it is appended to, never edited** | `04-12` §7. **Every formula change is a decision with a date and a name** |
| 5 | **Cash and time are never summed** | `FND-84`. Reported in separate columns |
| 6 | **A benefit is realised when it is in a ledger or is redeployed to named work — not when it is measured** | §5 |
| 7 | **Nothing is counted from a rehearsal** | BEN-05's 9.5-hr dry run is shown, not counted |

---

## 3. Roles

| Role | Who | Accountable for |
|---|---|---|
| **Benefits owner** | **ST-03** *Fiona Grady* | Every KPI below. Chairs the monthly review; owns the **redeployment register** |
| **Financial validator** | **ST-09** *Colin Baptiste* | Confirms BEN-03 and BEN-04 **against the ledger**, independently of `04-11` *(as he did for `09-03`)* |
| **Executive sponsor** | **ST-01** *Dr Helen Marsden* | Chairs gate G7; receives the quarterly one-pager |
| **Financial approver** | **ST-02** *Raj Patel* | **Recognises** a benefit — §5. Quarterly financial pack |
| **Compliance KPIs** | **ST-08** *Sandra Kovac* | KPI-08, KPI-09 — and the audit evidence plan, §7 |
| **Instrument custodian** | **ST-12** *Michael Chen* | Appends data to `04-11`; **4 hrs/month** — within `CON-07`. Holds the change log |
| **Oversight** | **ST-13** Board | Half-yearly summary; **stop-or-continue at G7** |
| **Participant voice** | **ST-10** Advisory Group | Reviews KPI-11 and KPI-12 results *before* the Board sees them |

---

## 4. The measures — with the code splits `FND-85` required

| Code | Measure | Baseline | Target | Method *(frozen)* | Source | **Owner** |
|---|---|---|---|---|---|---|
| **KPI-01** | Net coordinator admin hrs/wk | 11.40 | ≤ 7.70 | `02-02` activity sampling, n = 420 | Observation | ST-03 |
| **KPI-02** | Admin cost per participant | AUD 8,450 | ≤ 7,800 | Ledger ÷ active participants | Finance ledger | ST-02 |
| **KPI-03** | Mean latency, delivery → data | 3.54 d | ≤ 1.0 d | `04-11` `NETWORKDAYS`, capture clock | System log | ST-03 |
| **KPI-04** | Shifts recorded ≤ 24 h | 15.57% | ≥ 92% | `04-11` `latency_band` | System log | ST-03 |
| **KPI-05** | First-submission rejection | 9.00% | ≤ 2.0% | `04-11` Rejection Pareto, **final batches only** | Payment reconciliation | ST-09 |
| **KPI-06** | DSO | 41 d | ≤ 30 d | Receivables ledger | Ledger | ST-02 |
| **KPI-07** | Shifts missed or late | 5.92% | ≤ 1.5% | `04-11` + **reason code** `FR-025/026` | Scheduling | ST-03 |
| **KPI-08** | Major NCs at audit | 1 | 0 | Audit report | Auditor | ST-08 |
| **KPI-09** | Hrs to assemble evidence | 68 | ≤ 12 | **Comparable request, timed** | Time log | ST-08 |
| **KPI-10** | Voluntary turnover, 12-mo | 23.4% | ≤ 18.0% | HR data | HR | ST-03 |
| **KPI-11** | Repeat calls | 310/mo | ≤ 200/mo | Switchboard log | Switchboard | ST-03 |
| **KPI-12** | "Kept informed" | 6.4/10 | ≥ 8.0 | Existing survey item | Survey | ST-03 |
| **KPI-13a** | Within-store duplication | 11.3% | ≤ 1.0% | 400-record composite-key match | Data | ST-12 |
| **KPI-13b** | Cross-store conflict | 54.5% | ≤ 1.0% | Same 400 | Data | ST-12 |
| **KPI-13c** | Physical data stores | 13 | 7 | Architecture inventory | `05-06` | ST-12 |
| **KPI-14a** | Adoption | 0% | ≥ 90% | App analytics | Analytics | ST-03 |
| **KPI-14b** | Capture time vs paper *(median)* | 2:20 | ≤ 2:20 | Timed capture, sampled | Analytics | ST-03 |

> **KPI-07 gains a mandatory second view.** The headline rate alone *misled the diagnosis* in 2026. From now on it is reported with its **reason split** — `09-02` §6 — so a movement can be attributed.

---

## 5. The recognition rule

*A number on a dashboard is not a benefit. This is the sequence between them — owned by ST-02.*

| Stage | Definition | Who confirms |
|---|---|---|
| **Measured** | Run-rate computed by the baseline's method | ST-12 |
| **Sustained** | **Six consecutive months** within 10% of the run-rate | ST-03 |
| **Validated** | Re-performed **from the ledger or log, not from `04-11`** | **ST-09** |
| **Recognised** | **Counted** in the annual benefit and in the budget baseline | **ST-02** |

| Benefit type | **Earliest recognition** | Additional test |
|---|---|---|
| **Cash** — BEN-03, BEN-04 *(payroll, rework, write-off)* | **Sept 2027** *(6 months of data)* | Appears in the ledger line it came from |
| **Salaried time** — BEN-01, BEN-02 | **Feb 2028** | **Redeployment register ≥ 90% allocated to named work.** At week 11: **75%** |
| **Avoided risk** — BEN-05 | **After the July 2027 audit** | Measured at the audit; **the dry run does not count** |
| **Unplanned** — `RULE-15` under-claim recovery | **Sept 2027** | 6 months paid; **not added to the case** — noted alongside it |

> **A benefit counted twice is the most expensive error a benefits plan can make.** The AUD 5,880 double-count `ST-02` found in `03-05` came from two benefits drawing on the same time. **The recognition rule requires the validator to ask of every new line: *"is any of this already in another line?"***

---

## 6. Calendar

| When | Event | Output |
|---|---|---|
| **Weekly to 25 Jun 2027** | KPI-03, 04, 14a, 07 | One line each, to ST-03 |
| **Monthly from May 2027** | KPI-03, 04, 07, 11, 13a/b, 14a/b | **One-page review** — ST-03 chairs |
| **Quarterly** *(30 Jun · 30 Sep · 31 Dec)* | KPI-02 · 06 · 10 · **cash benefits against ledger** | **Financial pack** — ST-02 |
| **Instalments** *(`ISS-04`)* | **30 Jun · 30 Sep · 31 Dec 2027** — AUD 16,245 each | ST-02 confirms paid; **31 Mar paid** |
| **June 2027** | **Participant survey** — KPI-12 | Reviewed by ST-10 first |
| **July 2027** | **Practice-standards audit** — KPI-08, KPI-09 | See §7 |
| **Aug 2027** | **KPI-01 interim sample** *(month 6)* · KPI-05 formal read | Tests the rostering plateau *(`09-02` §4.2)* |
| **Thu 30 Sep 2027** | **Gate G7 — full post-implementation review** | `09-03` re-issued with all 14 KPIs; **cash benefits recognised** |
| **Thu 3 Feb 2028** | **B12 — twelve-month benefits review** | **KPI-01 formal read** · KPI-06 · **salaried-time recognition** |
| **Aug 2028** | **B18 — close** | KPI-10 *(tracking)* · **plan ends, or is extended by the Board** |

**Frequency steps down only after stability:** weekly → monthly after **4 consecutive weeks inside 10% of target**; monthly → quarterly after **6 months**.

---

## 7. The July 2027 audit — the benefit that matters most and is hardest to claim

`BO-04` is the objective on which the whole case was argued *(`03-05`)*.

| | |
|---|---|
| **Instrument** | `KPI-08` — the audit report. **There is no proxy** |
| **What is ready** | Evidence pack assembled in **9.5 hrs** from a dry run. Pre-audit review 15 March: **0 major, 3 minor** |
| **What cannot be fixed** | **11,007 services delivered before go-live have no recoverable evidence** *(`04-11`)* |
| **Plan** | **Disclose to the auditor before the audit.** State the cause *(paper-based recording; closed by CareLink)*, the date after which evidence is complete **(1 February 2027)**, and the sampling frame — **post go-live services only, with the exception stated** |
| **Owner** | **ST-08**, with the `ISS-04` / `ISS-10` correspondence and the funder's acknowledgement |
| **Risk** | **If the auditor samples a pre-go-live service, a non-conformance is possible.** The mitigation is *disclosure*, not *evidence* |

> `ISS-04` taught the order of operations: **tell first.** Disclosure of AUD 64,980 produced a funder acknowledgement and four quarterly instalments; non-disclosure of the same facts would have produced a finding.

---

## 8. Triggers — what happens when a number moves the wrong way

| Condition | Response | Owner |
|---|---|---|
| Any KPI **> 10% worse than its ramp** for **2 consecutive reads** | **Amber.** Cause analysed within 2 weeks; written to the monthly review | ST-03 |
| **Amber for 2 consecutive months**, or any KPI **worse than baseline** | **Red.** Escalated to ST-01; **decision recorded** — fix, accept, or re-baseline | ST-01 |
| **KPI-14a below 95%** | Reviewed individually — `09-01` §6: *nine people, not 118* | ST-03 |
| **KPI-04 below 90%** for 2 weeks | Treated as a **possible regression** — `DEF-017`/`DEF-068` class — before a behaviour problem | ST-12 |
| **Redeployment register below 70% allocated** | Salaried-time benefit **held** from recognition | ST-02 |
| **Any formula in `04-11` edited** | **Logged, dated, signed.** Baseline cells re-verified against `04-12` | ST-12 |

---

## 9. Decay — the risk that arrives after the project

> **`RSK-24` — Benefits decay once hypercare attention ends.** Likelihood 4 · impact 2 · **score 8 (Medium)**. Owner **ST-03**.

| Where decay will show | Early indicator | Why |
|---|---|---|
| **Adoption** | KPI-14a, exception-entry rate | Paper is withdrawn; the *workarounds* are not |
| **Rule currency** | Rejections coded **R01–R05** rising | The funder's pricing arrangements change each **1 July** *(§10)* |
| **Credential discipline** | `FR-019` overrides *(`DEF-029`)* | Pressure to override rises at the start of busy weeks |
| **Data quality** | KPI-13a, 13b monthly | New duplicates enter through new participants, not migration |
| **The measure itself** | `04-11` formulas edited | **A benefit can be preserved by changing the ruler** |

**Response:** the monthly one-page review is the control. **It must survive the first month nobody wants to attend** — which is why it is 20 minutes, has a fixed agenda, and sits on ST-03's calendar rather than the project's.

---

## 10. The first date the plan will be tested: 1 July 2027

The funder revises its pricing arrangements annually. **Every `RULE` that carries a price, threshold or rate may change on 1 July.**

| | |
|---|---|
| **Owner** | **ST-08** — rule owner — with **ST-09** |
| **Mechanism** | `FR-088` rule configuration · `CR-03` **rule simulation**: run the new rule against the last 8 weeks' shifts before publishing |
| **Lead time** | Review starts **1 June**. **The version is published by 24 June** |
| **Risk it addresses** | `RC-03` reopening: *rules held as tacit individual knowledge* — this time with a system that can version, simulate and show who changed what |

> **`CR-03` was costed at AUD 9,400 as a nice-to-have.** 1 July 2027 is the first time it will be asked to earn that back, and the test of whether RCS can change its rules without a project.

---

## 11. Cost of the plan

| Item | Per month |
|---|---|
| ST-12 — append data, rerun, update change log | **4 hrs** |
| ST-03 — monthly review, 20 minutes plus preparation | 3 hrs |
| ST-09 — quarterly ledger validation | 6 hrs *(per quarter)* |
| ST-08 — audit-evidence upkeep | Within existing compliance workload |
| **Total** | **≈ 0.1 FTE** across four people |

**Funding:** within BAU. **No budget line is requested.** The plan costs less than the AUD 1,264 hypercare drew — and is the only thing that would tell the Board if it had stopped working.
