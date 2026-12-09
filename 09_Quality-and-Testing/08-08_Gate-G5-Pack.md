# 08-08 — GATE G5 PACK · GO-LIVE DECISION

`Project-CareLink_08-08_Gate-G5-Pack_v1.0`
**Project Board:** 29 January 2027, 14:00 · **Cutover window:** 29–31 January · **Go-live:** 1 February 2027

> `[Applied knowledge: Ch 20.4 Presenting at a stage gate · Ch 25.1 Business readiness · Ch 27.4 Deciding what goes live unfixed · Ch 1.5 The BA's accountability at a gate]`

---

## 1. The decision being asked for

**Whether to run the cutover this weekend and go live on Monday 1 February.**

| | |
|---|---|
| **Recommendation** | **GO** |
| Recommended by | Lead BA and ST-12, jointly |
| **Last reversible point** | **Sunday 31 January, 12:00** — rollback rehearsed twice, 41 and 44 minutes |
| Decision at that point | **ST-03 Fiona Grady, business owner** |

---

## 2. Readiness across the four dimensions

### 2.1 System

| | |
|---|---|
| Test conditions | **323 of 323 passing** |
| **Negative conditions** | **15 of 15** · **re-run at cutover as a go/no-go input** *(gate G4 condition 2)* |
| Non-functional requirements | **16 pass · 3 conditional or partial · 1 deferred to hypercare** |
| Severity 1 defects open | **0** — 4 raised, 4 fixed, all regression-tested |
| Severity 2 defects open | **4, each with a Board-accepted workaround, a named owner and a date** |
| Interfaces | **8 of 8 tested** · INT-09 release 2 |
| External penetration test | **1 Medium, 4 Low, all remediated · retest clean** |

### 2.2 Data

| | |
|---|---|
| Migration rehearsed | **Twice** — dry run 2–5 Dec, full volume 20 Jan |
| **Reconciliation against `04-11`** | **Exact on every measure** |
| 218 conflicting participants | **164 mechanical · 53 reviewed · 1 correctly refused** *(two people, not one)* |
| Duplicates | **58 rows → 52 participants** |
| **11,007 services with no evidence** | **Visible in the data as specified. Disclosed for the July 2027 audit** |
| Retention classes | **7 of 7 enforced** · `RETENTION_CLASS` **re-signed 20 Jan** after `DEF-038` |
| **Rollback** | **44 minutes under test conditions** |

### 2.3 People

| | |
|---|---|
| Training delivered | **118 support workers · 3 coordinators · 2 finance · 1 compliance · 4 management · 1 administrator** |
| **NFR-15** | **14 of 18 passed unassisted in ≤ 20 min (77.8%)** |
| **`RSK-22`** — the ~26 who need more | **Buddy scheme: 31 workers requested one, 31 matched, all 31 confirmed in writing by their buddy** — §5 |
| Coordinator role conversation | ✅ **Held W38** — gate G2 condition 7 |
| Management briefing on the baseline | ✅ **Held W42, before anyone saw the dashboard** |
| Participant letters | ✅ **400 issued W41**, before the first notification |
| Hypercare | ✅ 4 weeks resourced |

### 2.4 Process

| | |
|---|---|
| 16 business rules | **Configured by ST-08, published, effective 1 Feb** |
| **`ISS-05`** three unverified rules | ✅ **CLOSED — §4.1** |
| **`ISS-10`** six expired credentials | ✅ **CLOSED — §4.2** |
| Paper withdrawal | **31 March 2027**, conditional on the exception rate — gate G2 condition 3 |
| Process owners | PRC-05 → ST-02 · PRC-15 → ST-08 |
| `ISS-04` voluntary disclosure | **Lodged 11 Nov. Funder acknowledged 8 Dec. Repayment schedule agreed — §4.3** |

---

## 3. UAT outcome

| | |
|---|---|
| Scripts | **189 executed · 186 passed (98.4%)** |
| Sign-off | **6 of 6 roles · 3 qualified · ST-03 countersigned** |
| Severity 2 from UAT | **4 — 2 fixed, 2 accepted** |
| **Requirement issues found** | **4** — including **`CR-06`, built before go-live** |

> **The support workers' qualification is in the pack verbatim:** *"We tested this tired, in the evenings. We think it's good. Ask us again in March."*
>
> That is an accurate statement of the evidence and it is carried as a measured hypercare commitment — §5.

---

## 4. The three issues closed since gate G4

### 4.1 `ISS-05` — the three "unverified" rules were misclassified

> Gate G4 condition 1. ST-08 checked all three against funder guidance in week 2 of January.

| Rule | Finding |
|---|---|
| **RULE-11** incident holds the claim line | **No funder rule requires it.** The funder requires incident *reporting*; holding the claim is **RCS's own control** |
| **RULE-12** progress note mandatory | **No funder claim rule requires it.** RCS registration conditions require a record of support provided — **RCS policy, derived from a registration obligation** |
| **RULE-04** 30-day credential flag | Funder requires currency. **The 30-day advance flag is RCS practice**, deliberately stricter |

> **`FND-81`. The catalogue conflated two different things: *"no source was found"* and *"the source is us."***
>
> All three rules are correct, deliberate RCS controls. For four months they carried `source_verified = false` and were reported as a risk, when what they actually needed was a **different authority type.**

| Resolution | |
|---|---|
| `RULE_VERSION.source_authority` | Now distinguishes **`funder_guidance`** · **`rcs_policy`** · **`empirically_derived`** |
| Re-published by ST-08 | **RULE-04 v1.2 · RULE-11 v1.1 · RULE-12 v1.1** — all three as `rcs_policy`, `source_verified = true` |
| **Result** | **16 of 16 rules have a traceable authority.** 13 funder, **3 RCS policy**, 0 unverified |
| **`ISS-05`** | ✅ **Closed** |

> **`05-06` §4.1 called `source_verified` the most consequential boolean in the data model.** It was right about the importance and wrong about the type: **a boolean cannot distinguish *"we don't know"* from *"it's ours."***
>
> Four months of a risk register entry, resolved by replacing one field with three values.

### 4.2 `ISS-10` — six expired credentials

> Gate G4 condition 1. Found at `07-10` §4.1 when credential currency was **recomputed rather than trusted.**

| | |
|---|---|
| Credentials recorded as current but expired | **6, across 4 workers**, by 11 to 94 days |
| Services delivered during those windows | **31** |
| **Of which: renewed but not recorded** — no actual lapse | **2 credentials, 19 services. No exposure** |
| **Of which: genuinely lapsed** | **4 credentials, 12 services** |
| Value of the 12 | **AUD 3,640** |
| Action | **Added to the `ISS-04` voluntary disclosure, 14 January** |
| Prevention | **`FR-019`.** From 1 February, allocation to an expired credential is impossible |
| **`ISS-10`** | ✅ **Closed** |

### 4.3 `ISS-04` — the disclosure

| | |
|---|---|
| Lodged | **11 November 2026** |
| Funder acknowledged | **8 December 2026** |
| **Total disclosed** | **AUD 64,980** — AUD 61,340 *(`RULE-06` short notice)* + AUD 3,640 *(`ISS-10` credentials)* |
| Outcome | **Repayment over four quarters agreed. No sanction. No registration condition imposed** |
| Funder's written response | Noted RCS's **self-identification and the corrected controls** as mitigating |

> `03-05` carried the investment on **registration risk, not return.** This is that argument closing: the analysis that justified the spend found an existing AUD 64,980 exposure, RCS disclosed it voluntarily, and the funder's response cited the corrected controls.
>
> **It would have been found in the July 2027 audit.** ST-02's assessment, recorded in November: *"We'd have found this eventually and it would have cost us far more than sixty-one thousand."*

---

## 5. `RSK-22` reported as a result, not a plan

> Gate G4 condition 3.

| | |
|---|---|
| Measured need | **~26 of 118 workers** need support beyond 20 minutes *(`08-04` §6)* |
| Buddies requested | **31** |
| **Matched** | **31** |
| **Confirmed in writing by the buddy** | **31 of 31** |
| Duration | Week 1, extendable on request |
| Cost | Within **CST-08**, untouched at AUD 34,200 |
| **`RSK-22`** | **9 → 5** |

> `08-04` §6 said measuring on 18 rather than 8 **narrows the risk rather than reduces it.** What reduces it is 31 named pairs with written confirmation — which is a result, and it is why gate G4 condition 3 was worded the way it was.

---

## 6. What the Board must decide knowing

### 6.1 Four Severity 2 defects go live unfixed

| Defect | Workaround | Owner | Fix |
|---|---|---|---|
| **DEF-029** credential override not on KPI-09 until weekly refresh | ST-08 reads the audit log weekly | ST-08 | Hypercare wk 2 |
| **DEF-046** exception list does not show the rule version | On the batch header, one click away | **ST-09** | Hypercare wk 3 |
| **DEF-063** dashboard regional breakdown excludes 41 region-less migrated records | Reported separately | ST-12 | Hypercare wk 2 |
| **DEF-064** plan balance rounds AUD 0.40 to AUD 0 | Coordinator contacts any participant under AUD 50 | ST-03 | Hypercare wk 4 |

> **`DEF-046` is flagged to the Board in the terms `08-07` §3.1 uses:** a control that needs a click to another screen is a control that stops being used in March. It is a deferral with a behavioural consequence, not a cosmetic one.

### 6.2 A Severity 1 reclassification was proposed and refused

On 21 January, with UAT at 94.2% against a 95% exit criterion, it was proposed that **`DEF-038`** — retention deletion orphaning service evidence — be reclassified Severity 2 because no deletion would occur for three years.

> **Refused.** The defect degrades the registration evidence BO-02 exists to protect, and the investment case rests on registration risk.
>
> **It had already been fixed on 19 January**, which is the only reason the refusal cost nothing. Had it not been, the honest answer would have been to move the date. **The Board is told that the proposal was made and refused**, because a gate pack that hides the pressure it was under is not a gate pack.

### 6.3 `RSK-17` is at 7, having been reported at 4

`FR-088` delivered field positions as configuration and **not** structural format changes. `CR-05` would have delivered the rest at AUD 9,800 and was declined against AUD 1,827 of headroom. **Re-scored upward at gate G4 and unchanged here.**

### 6.4 `NFR-07` cannot be verified before go-live

99.5% availability is a measurement over operating time. Restore, failover and monitoring are verified; **availability is measured in February and reported at gate G6.**

### 6.5 The test phase was four weeks, not five

`RSK-23`, raised at `08-01` §7, **held at 12 High** through the phase.

> **It nearly cost the project.** Four Severity 1 defects in a four-week phase with a fixed cutover is the position `03-04` warned about, and the only reason it held is `08-01` §8's decision to **run the negative suite in week 1**, which turned `DEF-004` from a three-day problem into a three-week one.

### 6.6 Headroom is AUD 1,827

> `03-04` concluded in May 2026 that the contingency does not cover the two risks that matter and that no reserve would. **The project goes live with AUD 1,827 and a four-week hypercare commitment.**

---

## 7. Risk position at gate G5

| Risk | G3 | G4 | **G5** | Note |
|---|---|---|---|---|
| **RSK-19** field app slower than paper | 12 | 2 | **2** | 1:48 against paper's 2:20 |
| **RSK-11** sync duplicates | 12 | 4 | **2** | 15 negative conditions; 10,000-record replay |
| **RSK-21** reconciliation | 12 | 4 | **3** | **`DEF-004` found and fixed.** Residual: the funder's own receipt is untestable from RCS's side |
| **RSK-02** migration data quality | 4 | 3 | **2** | Two rehearsals, exact reconciliation |
| **RSK-09** retention and access | 5 | 2 | **2** | `DEF-038` fixed, classification re-signed |
| **RSK-16** key-person dependency | 3 | 2 | **1** | 16 rules owned, authored and versioned by ST-08 |
| **RSK-22** training reach | — | 9 | **5** | **31 buddies matched and confirmed** |
| **RSK-23** compressed test phase | — | — | **4** | Closes at cutover |
| **RSK-17** funder format change | 8 | 7 | **7** | `CR-05` declined. Release 2 at AUD 9,800 |
| **RSK-13** subcontractors | 12 | 12 | **12** | Release 2. Unchanged |
| **RSK-03** contingency inadequate | 12 | 12 | **12** | **AUD 1,827** |

**23 risks · 2 High · 0 Very High.** *(Was 4 High at gate G4, 8 at gate G3.)*

---

## 8. Board decision, 29 January 2027

| | |
|---|---|
| **GATE G5** | ✅ **GO. Cutover authorised for 29–31 January. Go-live 1 February 2027** |
| Four Severity 2 workarounds | **Accepted**, each with its owner and date |
| `DEF-038` reclassification | **Refusal endorsed** |
| `ISS-04` repayment schedule | **Noted** |
| **Conditions** | |
| 1 | **The 15 negative conditions re-run at cutover.** A single failure is a no-go — **ST-03's decision at Sunday 12:00** |
| 2 | **KPI-14 and KPI-04 read weekly for 8 weeks.** The support workers asked to be asked again in March; this is how |
| 3 | All four Severity 2 defects fixed by **28 February** |
| 4 | **Paper withdrawal only on the exception rate < 2% for 4 consecutive weeks** — unchanged |
| 5 | First benefits read at **gate G6**, against `04-11` rerun — not rebuilt |

### 8.1 What the Board said

> *"Twelve months ago you told us we couldn't see our own operation. We've since paid back sixty-five thousand dollars we didn't know we owed, found a hundred and six thousand we never claimed, and nearly merged a mother and her daughter into one person. I'd call that the business case."*
> — **ST-01, Dr Helen Marsden, CEO**

> *"Go. And I want the March numbers, not the February ones."*
> — **ST-02, Raj Patel, CFO**

---

## 9. One thing to carry into Phase 9

Everything in this pack is a statement about what the system **can** do. Phase 9 is the first evidence of what the organisation **does** with it.

| Measure | Baseline | Target | First read |
|---|---|---|---|
| **KPI-01** coordinator admin hrs/wk | **11.40** | ≤ 7.70 | Gate G6 |
| **KPI-03** record latency, mean | **3.54 d** | ≤ 1.0 | **Weekly from wk 1** |
| **KPI-04** recorded within 24 h | **15.57%** | ≥ 92% | **Weekly from wk 1** |
| **KPI-05** rejection rate | **9.00%** | ≤ 2.0% | After the first 4 batches |
| **KPI-13** physical data stores | **13** | **7** | At cutover |
| **KPI-14** capture time vs paper | **2:20** | ≤ 2:20 | **Weekly from wk 1** |

> **KPI-13 is the only one that is true the moment the cutover completes.** Every other number depends on 118 people doing something differently on Monday morning.
>
> `05-02` §5 listed what gets worse, and the last row was: *work that was invisible becomes measurable.* **From 1 February that is no longer a prediction.**
