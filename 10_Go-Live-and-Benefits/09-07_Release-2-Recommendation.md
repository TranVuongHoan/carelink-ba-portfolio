# 09-07 — RELEASE 2 RECOMMENDATION

`Project-CareLink_09-07_Release-2-Recommendation_v1.0`
**Prepared for:** gate G6 · **Decision owner:** ST-01 · **Financial review:** ST-02 · **Business owner:** ST-03

> `[Applied knowledge: Ch 19.6 Product backlog · Ch 19.5 Epic · Ch 22.2 Quantitative and qualitative risk analysis · Ch 18.4 Change register · Ch 24.6 Controlling requirement change in Agile · Ch 3.6 CSF and KPI]`

---

## 1. What this document recommends, in one paragraph

**Spend AUD 13,213 now, within ST-01's delegation, on three things: a six-week discovery into the shift-supply problem the data surfaced, the four requirements descoped at gate G4, and a two-point sync indicator. Decide the two larger items — subcontractor records and the participant channel — at gate G7 on 30 September 2027, after the July audit and the June survey have produced the evidence each case lacks. Hold `CR-05` as a triggered item at AUD 9,800.** Total identified ask, including contingency and discovery, **AUD 90,004** — against a recurring cash run-rate of **AUD 215,319** *(`09-02` §7.2)*.

> **The item that most deserves funding was not on any list written before 1 February.** It is §3.

---

## 2. The inventory — everything release 1 left behind

| ID | Item | Origin | Price | Status |
|---|---|---|---|---|
| **R2-01** | **Subcontractor records and verified supply** | `GAP-13` · `RSK-13` · `ST-14` | **AUD 38,400** *(±25%)* | Decide at **G7** |
| **R2-02** | **Participant and family channel** | `BO-05` · `PP-07` · `FR-114`–`FR-118` · `INT-09` *(shape built)* | **AUD 27,460** | Decide at **G7** |
| **R2-03** | **Shift supply and rostering** | **`FND-86`** · `KPI-07` · `PP-01` | **Discovery AUD 6,200**; build *unpriced* | **Discovery now** |
| **R2-04** | **Four requirements descoped at G4** | `07-13`; `FR-017` first | **AUD 6,345** *(19 pts)* | **Now** |
| **R2-05** | **Sync indicator** — *"3 shifts saved, waiting for signal"* | `09-01` §3.2 | **AUD 668** *(2 pts)* | **Now** |
| **R2-06** | **Interface structural configurability** | **`CR-05`** · `RSK-17` · `FR-088` partial | **AUD 9,800** | **Triggered** — §6 |
| — | 17 open Sev 3–4 defects | `09-01` §4 | Within the partner agreement | BAU |

*Prices: partner fixed-price per point, **AUD 334** *(AUD 185,000 ÷ 554 points)*, except `R2-02`, re-estimated from `03-02`, and `R2-01`, estimated by the partner. **Contingency 15%** is added to the build items only.*

| Build items `R2-01`, `R2-02`, `R2-04`, `R2-05` | AUD |
|---|---|
| Sum | 72,873 |
| Contingency 15% | 10,931 |
| **Subtotal** | **83,804** |
| Discovery `R2-03` | 6,200 |
| **Total identified** | **90,004** |

`CR-05` is **not** in the total. It is held at AUD 9,800 until a trigger fires.

---

## 3. R2-03 — the item that was not on the list

`09-02` §6 found that **61% of missed shifts** — week 9–12, 252 coded cases — *"no qualified, available worker could be found."* That is a rate that, for the first time, can be priced.

| | |
|---|---|
| Shifts a year at the current **4.0%** missed | **3,120** |
| **No qualified, available worker** — 61% | **1,903 shifts** |
| Revenue per delivered shift | **AUD 301** *(AUD 22,064,755 ÷ 73,383)* |
| **Revenue not earned from supply gaps** | **AUD 572,253 a year** |
| **For scale: annual surplus** at 1.5% margin | **AUD 330,971** |

> **The revenue lost to one reason code is 1.7× the organisation's annual surplus and 2.7× the cash benefits CareLink has produced.**
>
> It is a **revenue** figure, not margin. A missed shift also saves a wage, and **ST-02 has not yet supplied the contribution margin per shift.** That is the first question for the discovery. At a 10% recovery of the 1,903 — **190 shifts** — the revenue is **AUD 57,225**, which on any plausible margin repays AUD 6,200 of discovery on the first quarter's gain.

### 3.1 What the discovery would answer

| Question | Method | Why |
|---|---|---|
| **What is the contribution margin per shift?** | ST-02 and ST-09, from the ledger | Turns a revenue figure into a benefit |
| **Of the 1,903, how many are *recoverable*?** | Re-code a sample of 150 against *qualification mismatch · availability not known · genuine shortage · participant refusal of the available worker* | A shortage cannot be rostered away; a mismatch **can** |
| **Is `CSF-04` — retention — the real lever?** | Cross-check against the 22.7% turnover and the leavers' region | `PP-01`'s remaining 85% |
| **What would "supply matching" be?** | A qualification-and-availability view over the data **CareLink now holds** — credentials *(`FR-019`)*, shifts *(`FR-025`)*, rejection reasons | Probably configuration of existing entities, not a new build |

**Duration:** six weeks from **Monday 17 May 2027** · **Cost:** AUD 6,200 *(~18.5 points of partner time)* · **Deliverable:** a priced option, **ready for G7**.

> **A caution recorded against the BA's own enthusiasm.** The finding is based on **252 shifts coded by coordinators under time pressure**, in a three-month window, **by a field that did not exist six months ago.** The reason code is a *first* measurement. The discovery's first task is to test whether *"no qualified worker found"* is what it appears to be — or is where a coordinator puts a case they could not be bothered to investigate.

---

## 4. R2-01 — subcontractor records

| | |
|---|---|
| **Problem** | `GAP-13`: subcontractor delivery is recorded outside CareLink. **R06 rejections persist: 54 lines in 8,323 (0.65%) — unchanged from baseline** |
| **Annual lines** | **324** *(baseline)* |
| **Cash benefit** | **AUD 13,492/yr** rework and write-off × 70% recovery = **AUD 9,444** |
| **Cost** | **AUD 38,400** |
| **Cash payback** | **4.1 years** |
| **The real case** | **`RSK-13`, score 12 — the last High risk.** Subcontractor records in `SUBCONTRACTOR` are *"modelled, unpopulated"* *(`07-13` constraint 8)*. Their credentials, incidents and evidence are not held to the standard of RCS's own staff |
| **Audit exposure** | A subcontractor service with no evidence is a candidate non-conformance. **July 2027 audit** |

**This must not be argued on the cash case.** AUD 9,444 against AUD 38,400 is a poor investment, and the Board should be told so *(the same discipline as the AUD 165,200 excluded from `03-05`)*. It is a **risk** investment: it reduces `RSK-13` from 12 to **4**.

### 4.1 The interim control — from now, cost nil

| | |
|---|---|
| **What** | ST-09 pre-submission check of subcontractor lines against the `SUBCONTRACTOR` register *(manual, ~1.5 hrs per batch)* |
| **Owner** | ST-09, from the **3 May 2027** batch |
| **Measure** | **R06 count per batch**, against the batches 1–9 average of **6.0** |
| **Why this is the honest response to a High risk** | Risk plan rule 3 *(`00-04`)*: **no gate is approved while a High risk lacks an approved response.** `09-08` §4 records this as the approved response |

### 4.2 Recommendation

**Decide at G7.** The evidence the case needs — the audit result and six months of R06 counts under the manual control — **arrives before 30 September**. If the manual control cuts R06 by half, the cash case halves too and the decision becomes *purely* about audit exposure.

---

## 5. R2-02 — the participant and family channel

| | |
|---|---|
| **Problem** | `PP-07`: ~310 calls/month; `KPI-11` 310 → **297**. `KPI-12` 6.4. `CSF-06` **not addressed beyond three notification types** |
| **Scope** | `FR-114`–`FR-118` — five stories, deferred at G2 to hold the budget within `CON-01`; `INT-09` shape built |
| **Price** | **AUD 27,460** *(`03-02`: AUD 30,240)* — **AUD 2,780 lower, because `CR-01` built the notification service the channel would otherwise have needed** |
| **Benefit** | `BEN-06` — AUD 5,649 a year, **non-cash** |
| **Payback on `BEN-06` alone** | **4.9 years** |
| **The real case** | `CSF-06` — trust. Families choosing providers; **`KPI-12`: 6.4 → 8.0** |

> **`CR-01` reduced the cost of release 2 by AUD 2,780 and nobody planned it.** That is the other side of the AUD 11,400: a change to release 1 is also a change to the cost of what follows.

### 5.1 Recommendation

**Decide at G7, on the June survey.** If `KPI-12` has *risen* on its own through notifications, the channel's case weakens; if it has not, **the Advisory Group's 11 participant scripts *(`08-06`)* — ten passed — are the specification, already tested.** `ST-10` reviews the survey result *before* the Board does.

---

## 6. R2-06 — `CR-05`, and what turns it on

`CR-05` — *interface structural configurability* — was declined at **AUD 9,800** because release 1 had AUD 1,827 of headroom. **The decline was by a price; so is the reinstatement.**

| Trigger | Action |
|---|---|
| **Funder announces a schema or format change** to the claim or receipt interface | Reinstate **immediately**, within ST-01's delegation |
| **A run of rejections sharing a *new* reason code** — five or more in a batch | **ST-12 and ST-09 investigate within 5 days**; reinstate if interface-related |
| `RSK-17` re-scored upward at any quarterly review | Re-priced and presented |

> **Not built pre-emptively**, because *field positions are configurable* — which was measured, not assumed *(`FR-088` partial)* — and because a pre-emptive AUD 9,800 against a risk scored **7** is a purchase the evidence does not support. **It is not forgotten: it has a price and a trigger.** `LL-10`.

---

## 7. R2-04 and R2-05 — the small ones

| ID | Content | Why now |
|---|---|---|
| **R2-04** | **Four descoped requirements** *(19 pts · AUD 6,345)* | `FR-017` is the **8-point** item that was the last lever before the Business Case changed. Returned to the backlog, **not abandoned** |
| **R2-05** | **Sync indicator** *(2 pts · AUD 668)* | **Thirty calls in February**, nearly all *"it hasn't synced."* Cheapest call-reduction in the project |

---

## 8. Sequence and money

| When | What | AUD | Approver |
|---|---|---|---|
| **May 2027** | `R2-03` discovery *(17 May – 25 Jun)* | 6,200 | ST-01 |
| **May–June 2027** | `R2-04` · `R2-05` | 7,013 | ST-01 |
| | **Wave A — approved at G6** | **13,213** | **Within the AUD 25,000 delegation** |
| **June 2027** | Participant survey *(KPI-12)* | — | — |
| **July 2027** | **Practice-standards audit** *(KPI-08)* | — | — |
| **Thu 30 Sep 2027** | **Gate G7** — `R2-01`, `R2-02`, build of `R2-03` | **Up to 75,739** *(`R2-01` + `R2-02` + 15%)* **+ `R2-03` build** | **Board** *(above delegation)* |
| **Oct 2027 – Jan 2028** | Release 2 build — **within the partner agreement, which ends 31 Jan 2028** | | |
| **Triggered** | `R2-06` | 9,800 | ST-01 |

> **The partner's support agreement ends on 31 January 2028.** A release 2 that slips beyond it *(`RSK-18`)* is built by someone who did not build release 1, with 1.0 FTE of internal IT. **The sequence is arranged so that the build lands inside the contract.**

### 8.1 Funding

| | AUD |
|---|---|
| Wave A | 13,213 |
| Wave B — maximum, if `R2-01` and `R2-02` are approved | 75,739 *(+ build of `R2-03`, unpriced)* |
| Contingency on Wave A items, held centrally | 1,052 |
| **Total identified** | **90,004** |
| **Recurring cash run-rate, `09-02`** | **215,319** |
| Wave A as a share of one month's cash run-rate | **74%** |

Release 2 is **outside `CON-01`** — that ceiling closes with release 1. It requires a new authorisation, and `ST-02` should treat it as such: a **separate business case at G7**, each item carrying its own *cash · salaried time · avoided risk* classification *(`LL-03`)*.

---

## 9. What is *not* recommended

| Item | Why not |
|---|---|
| **A broader "phase 2" of everything** | Four of the six items have different evidence dates. A single release would be approved on the earliest evidence and delivered against the latest |
| **Building the rostering fix before the discovery** | `FND-86` is a first measurement. Building on it is how `KPI-13` came to mean three things |
| **`CR-05` pre-emptively** | §6 |
| **A BEN-06 cash claim for the participant channel** | **Call-handling time is not cash** — the same distinction as `FND-84` |

---

## 10. One thing worth recording

Every item on the release 2 list is **priced, owned, and attached to a date at which its case will be tested** — except the one that matters most, which is deliberately given only a discovery.

> A release 2 recommendation written in February would have led with the participant channel, because the Business Case deferred it and it had a number attached. **It is the item with the best-documented case and the smallest cash return** — 4.9 years against a 5-year horizon. The largest opportunity in the portfolio arrived as a *reason code* in week 9.
>
> The discipline the pack tries to show: **fund the discovery that tells you which problem is real, before the build that assumes you know.**
