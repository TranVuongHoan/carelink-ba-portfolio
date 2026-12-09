# 09-03 — POST-IMPLEMENTATION REVIEW (INTERIM, WEEK 12)

`Project-CareLink_09-03_Post-Implementation-Review_v1.0`
**Question under review:** *Did the solution solve the problem the Business Case stated?* · **Evidence:** `09-01`, `09-02`, `08-08`, `07-13`

> `[Applied knowledge: Ch 29.4 Traceability matrix in use · Ch 26.3 Costs and benefits of a QMS · Ch 26.6 Registers for measurement and monitoring · Ch 18.4 Change register and change log · Ch 20.1 The five project phases and the BA's role · Ch 3.6 CSF and KPI]`

---

## 1. Scope and honesty of this review

| | |
|---|---|
| **What this is** | An **interim** review at **week 12**, produced for gate G6 |
| **What it is not** | The full review. **Seven of 14 KPIs cannot be read yet** *(`09-02` §2)*. A review that pronounced on `BO-04` before the July 2027 audit would be reviewing its own optimism |
| **Full review** | **Thursday 30 September 2027** — after the audit, the June survey and six months of claims. It is **gate G7**, owned by ST-01 *(`09-05`)* |
| **Independence** | The BA wrote this review of the BA's work. **That is a conflict of interest and it is declared.** Every verdict below carries an evidence grade, and **ST-09 *(Colin Baptiste)* re-performed the KPI-05 and BEN-04 calculations from the ledger without using `04-11`** — the two numbers on which the cash case rests. They agreed to within AUD 310 |

| Evidence grade | Meaning |
|---|---|
| **A** | Measured by the baseline's own method over ≥ 8 weeks, traceable to a log or ledger |
| **B** | Measured, but over a short period, a single sample, or a method that differs from the baseline |
| **C** | Inferred, rehearsed, or reported by the people who built it |

---

## 2. The seven problems *(`PP-01` – `PP-07`)*

| ID | Problem as stated in 2026 | Where it stands | Verdict | Grade |
|---|---|---|---|---|
| **PP-01** | Manual rostering. **11.0 hrs/wk** coordinator admin; **6.0%** of shifts missed or late | Admin **8.6** hrs/wk net. Missed/late **4.0%**. **Rostering by phone barely moved (−7%)** | 🟡 **Partly solved** | A |
| **PP-02** | Participant data in four stores. 14% duplicates *(revised 11.3% · 54.5%)* | **0.5% · 0.75% · 7 stores** | 🟢 **Solved** | A |
| **PP-03** | Paper recording; re-keyed 2–5 days later. Latency **3.4 d** | Mean **0.27 d**. **94.6%** within 24 h. Adoption **98.9%** | 🟢 **Solved** | A |
| **PP-04** | Manual, format-sensitive claims. **9.0%** rejected; AUD 180,000/yr rework | **1.43%** on the last five final batches. **R06 floor remains** | 🟢 **Substantially solved** | A |
| **PP-05** | No view of plan consumption. **Two overruns, AUD 47,000** unrecoverable | Balance visible daily; notification at threshold; R07 rejections **−70%**. **No overrun in 12 weeks** | 🟡 **Capability delivered; outcome unproven** | **B** |
| **PP-06** | Audit evidence fragmented. **68 hrs** to assemble; one NC | Dry run **9.5 hrs**. **11,007 services pre-go-live have no evidence — unrecoverable** | ⚪ **Cannot be judged before July** | **C** |
| **PP-07** | Families ring repeatedly. **~310 calls/mo** | **297**. No participant channel in release 1 | 🔴 **Not addressed** — by decision | A |

> **PP-05's grade is B, not A, deliberately.** The baseline was two overruns per financial year, so the *expected* number in a 12-week window is **0.46**. *Zero* is the right result and it is **not evidence**: a window that small cannot distinguish a working control from a quiet quarter. The mechanism *(`R07` rejections −70%, a notification fired on 23 plans)* is real; the AUD 47,000 claim is not yet supported and is not in `09-02`.

**Tally:** two solved, one substantially solved, two partly or provisionally solved, one unjudgeable, one not addressed.

---

## 3. The four root causes *(`RC-01` – `RC-04`)*

`02-09` argued that the seven problems were symptoms of four causes, and that **fixing symptoms without the causes would not hold.** That is the stronger test.

| ID | Root cause | Closed? | Evidence |
|---|---|---|---|
| **RC-01** | No single authoritative record | ✅ **Closed** | One participant master; **13 → 7 stores**; cross-store conflict **54.5% → 0.75%** |
| **RC-02** | Recording is a separate act after delivery | ✅ **Closed** | **98.9%** recorded via CareLink; **capture 1:44 median in the Regional area against 2:20 on paper**; offline store held 141 shifts and lost none |
| **RC-03** | Revenue rules are tacit individual knowledge | ✅ **Closed** — one caveat | **16 of 16** rules codified, versioned, owned; **16/16 now carry a traceable source** *(FND-81)*. **Caveat:** 3 are RCS-owned — one policy, two empirically derived — not funder rules. Owning them is a business decision, not a system fact |
| **RC-04** | Information is where the person who needs it cannot see it | 🟡 **Closed for staff; open for families** | Coordinators see allocation, plan balance and shift status. **Families still telephone** — release 2 |

> **Three of four root causes closed is a better result than three of seven problems solved, and the difference is the reason `02-09` was written.** `PP-01` and `PP-07` remain open *because `RC-04` is*; the problems that depended on `RC-01`–`RC-03` fell together.

---

## 4. The five business objectives *(`BO-01` – `BO-05`)*

| ID | Objective | Status at week 12 | Date of the real read |
|---|---|---|---|
| **BO-01** | Reduce coordinator admin by 30% in 12 months | **−24.6% net at month 3.** On track *only if rostering changes* | Jan 2028 |
| **BO-02** | Reduce claim rejection below 2.0% | **Met on five consecutive batches** | Formal Aug 2027 |
| **BO-03** | Service-record latency below 24 hours | **Met.** 94.6% within 24 h, mean 0.27 d | Sustained since week 5 |
| **BO-04** | Zero major non-conformances at the next audit | Pre-audit review: **0 major, 3 minor** | **July 2027** |
| **BO-05** | Reduce repeat calls by 35% | **Not attempted in release 1** | Release 2 |

> **Two met, one on track, one pending, one deferred.** `BO-04` is the one that matters most and the one this review can say least about. `03-05` argued the whole investment rested on registration risk rather than return; **the only evidence on registration risk will arrive in July**, and `09-05` sets the instrument for reading it.

---

## 5. The six critical success factors

| CSF | Factor | Status |
|---|---|---|
| **CSF-01** | Continuous audit readiness | 🟡 Capability built — **evidence pack in 9.5 hrs**, 3 minor observations. **11,007 services remain unevidenced** and cannot be fixed. Unproven until July |
| **CSF-02** | Control administrative cost as scale grows | 🟡 **Time released, cost not yet reduced** *(`FND-84`)* — coordinators are salaried |
| **CSF-03** | Collect accurately and promptly | 🟢 **Accuracy met.** *Promptly* — DSO 37 vs 41 — **too early** |
| **CSF-04** | Retain support workers | ⚪ **Tracking only.** Turnover 22.7%. `FND-86`: **61% of missed shifts are a supply problem** — this CSF is where the largest remaining loss sits |
| **CSF-05** | Timely, reliable data | 🟢 **Met** |
| **CSF-06** | Trust and transparency with participants and families | 🔴 **Not addressed beyond three notification types** *(`CR-01`, `CR-06`)* |

---

## 6. Delivery against plan

| | **Approved** | **Delivered** | |
|---|---|---|---|
| **Scope** — release-1 functional requirements | 113 | **109** | 4 descoped at gate G4 *(descope order, `07-13`)* → release 2 backlog |
| **Non-functional** | 20 | **20** | NFR-07 measured 99.65% *(`09-01` §1)* |
| **Business rules** | 16 | **16** | |
| **Interfaces** | 8 + 1 *(shape only)* | **8 + 1** | `INT-09` shape, release 2 |
| **Story points** | 554 | **549** | 99.1% |
| **Design constraints** | 8 | **7 as specified · 1 degraded** | `SP-03` — funder receipt returns a count only |
| **Schedule** — go-live | 1 Feb 2027 | **1 Feb 2027** | **On plan.** Paper withdrawal +7 days *(designed in)* |
| **Cost** | AUD 495,893 *(G2)* | **AUD 519,437** | **+AUD 23,544 · +4.7%** · AUD 563 under the AUD 520,000 ceiling |

| Cost movement | AUD |
|---|---|
| Approved at gate G2 | 495,893 |
| `CR-01` notification into release 1 | +11,400 |
| `CR-03` rule simulation | +9,400 |
| `CR-04` power banks *(`FND-78`)* | +1,480 |
| Hypercare drawn from headroom | +1,264 |
| **Outturn** | **519,437** |

### 6.1 Change control — what the machinery did

| CR | Outcome | Cost |
|---|---|---|
| `CR-01` | Accepted | +11,400 |
| `CR-02` — offline store as primary write path | Accepted | nil |
| `CR-03` | Accepted | +9,400 |
| `CR-04` | Accepted | +1,480 |
| **`CR-05`** — structural interface configurability | **Declined, priced AUD 9,800** | — |
| `CR-06` — unfilled-shift notification | Accepted — built pre-go-live | nil |

**Five accepted, one declined. Every one decided within the AUD 25,000 / four-week delegation**, none escalated to the Board, and every one traced to its requirements in under a day using `06-09`. **`CR-05` was declined by a price rather than by an opinion**, and that price is what makes release 2 a decision and not a debate.

> The four numbers that look like overruns — `CR-01`, `CR-03`, `CR-04`, hypercare — are **AUD 23,544 of a project with AUD 1,827 of headroom at gate G4.** `CST-08` was made non-transferable at G2 *(`07-12` §8)* and that is the only reason training did not pay for any of them.

---

## 7. Assumptions and constraints — final disposition

| | Disposition |
|---|---|
| **ASM-01** to **ASM-07** | **Five held.** `ASM-03` *(85% of workers have a capable smartphone)* held organisation-wide and **failed in the Regional area**: the 15% without a capable phone are **24% of paper exceptions** in weeks 3–4. `ASM-07` was **refuted** in Phase 2 *(`02-07`)* and designed around |
| **CON-01** AUD 520,000 | ✅ **AUD 519,437** |
| **CON-02** No participant-facing interruption > 2 hrs | ✅ **Cutover ran on paper; rollback proven at 44 min** |
| **CON-03** Australian data jurisdiction | ✅ |
| **CON-04** BYOD only | ✅ — **plus AUD 12,240 for 7 devices for the 15%**, and `CR-04` |
| **CON-05** 23% of Regional locations with poor coverage | ✅ **Became the offline store**; held on 17 Feb *(`09-01` §1.1)* |
| **CON-06** Audit July 2027 | ✅ **Five months of stable running** before the audit |
| **CON-07** 1.0 FTE internal IT | ⚠️ **Held, narrowly.** BAU support after handover **11 hrs/week (0.3 FTE)** — which is why `09-06` caps what a coordinator may change without IT |

---

## 8. Was `OPT-03` the right decision?

`03-02` chose *configure on the existing platform* over *buy sector software* and *bespoke build*, with a weighted score of **4.50** and an expected monetary value of **+AUD 217,300** against **+AUD 35,750** for `OPT-02`.

| Prediction in `03-02` | What happened |
|---|---|
| **"OPT-03's worst case is adoption below 70% — observable from Sprint 2"** | **Adoption 98.9%.** The failure mode did not occur — **and was observable**. Sprint 2's offline test is where `CR-02` came from |
| *"OPT-02's EMV is destroyed by a 10% branch where the product does not fit RCS's service model — which cannot be tested before commitment"* | **Unknowable now.** The branch was never taken. What the project *did* find — a mother and daughter nearly merged, 14 tacit rules, credentials unmonitored — were **RCS-specific problems that no purchased model would have contained** |
| Builds on licences already held | ✅ `ASM-01` held |

> **The decision was right for the stated reason.** *The option whose risk is visible early* is a criterion, not a prediction, and it was met: the one serious risk to `OPT-03` — the offline requirement — was found in Sprint 2 for AUD nil.
>
> **What the evidence cannot say** is whether `OPT-02` would have been better. A post-implementation review that claimed it could would be doing the thing `03-05` §2.3.1 refused to do: *claiming a benefit the evidence does not support.*

---

## 9. What worked, plainly

| | Evidence |
|---|---|
| **Baselines fixed before any build** | Every KPI was measured against a number written in 2026. **No one argued about the baseline in April** |
| **The workbook as instrument** | `04-11` rerun *found `DEF-068`* — a defect in the measuring system — by disagreeing with it |
| **Descoping by pre-agreed order** | Four requirements dropped without a debate at gate G4 |
| **Disclosing early** | `ISS-04` + `ISS-10`: **AUD 64,980** reported voluntarily. First instalment paid 31 March. **No sanction** |
| **Refusing the severity downgrade** *(`08-07` §6.1)* | `DEF-038` fixed; the Board was told it had been proposed |
| **The ring-fenced training budget** | AUD 34,200 untouched; **89% of hypercare calls were not defects** |

## 10. What did not work, plainly

| | Evidence |
|---|---|
| **Business case did not separate cash from time** | `FND-84`. About a fifth of the counted run-rate *(BEN-01, BEN-02: AUD 47,032 of 262,351)* never reaches the ledger |
| **KPI-13 meant three things** | `FND-85`. Reported as one measure across three gates |
| **The diagnosis of KPI-07** | `FND-86`. **15% of the problem was records.** Phase 2 attributed it to latency |
| **`source_verified` was a boolean** | `FND-81`. Three correct rules carried as a risk at four gates |
| **The scripts were written by the analyst** | `FND-80`. *"Nobody is coming"* was missed by six phases and found by a coordinator doing real work in UAT. The Advisory Group *(ST-10)* tested the participant scripts — **ten of eleven passed** — but **the scripts could only test what the analyst had thought to script** |
| **Contingency of AUD 1,827** | `RSK-03` did not materialise. **That is luck:** hypercare consumed 69% of it |

---

## 11. The verdict

| Question | Answer |
|---|---|
| Did CareLink solve **the problem the Business Case stated** — that RCS *could not see its own operation*? | **Yes.** `RC-01`, `RC-02`, `RC-03` closed; latency, duplication, rejection and adoption at or beyond target; evidence **A** |
| Did it deliver **the benefits the Business Case counted**? | **Cash: yes** — AUD 215,319 run-rate. **Salaried time: released, not yet saved** — AUD 47,032 |
| Is the investment **justified?** | **Yes, without the time benefits.** NPV **+AUD 120,695** on cash-visible benefits alone |
| Did it solve **what the organisation needed?** | **Partly.** The largest remaining loss — **61% of missed shifts** — is a supply problem the system now *measures* and cannot *fix* |
| What is **not known** | `BO-04`, the objective the case rests on. **July** |

> **A project can solve the problem it was commissioned for and still not solve the problem the client has.** CareLink did the first. What it produced as a by-product — a measured, coded reason for every missed shift — is how that was found. Release 2's most valuable item is probably not on the list `03-05` wrote.
