# 07-05 — SPRINT 3 BA PACK

`Project-CareLink_07-05_Sprint-3_v1.0`
**Sprint 3:** W30–W32, 9–27 November 2026
**Sprint goal:** *A claim batch is validated by rules the business owns, submitted in compliant sub-batches, and reconciled.*

> `[Applied knowledge: Ch 22.1 The BA in delivery · Ch 18.2 Business rules in operation · Ch 20.5 When a requirement proves infeasible · Ch 22.4 Sprint review as validation`]

---

## 0. What rests on this sprint

| | |
|---|---|
| **BEN-02** rejection reduction | **AUD 142,308/yr — the largest single benefit line** |
| `RULE-15` / `RULE-16` via `CLAIM_LINE_SHIFT` | **AUD 331,412/yr of R03 rejections** |
| **FR-074 / FR-075** reconciliation | **100% of revenue** |
| `CR-03` rule simulation | The control that stops `RULE-05`-style drift recurring |

---

## 1. Committed backlog — 172 points

| Story | Points | Delivered |
|---|---|---|
| `FR-053a` offline-cancellation conflict *(carried)* | 5 | ✅ |
| US-045 amendment retains original; exception entries flagged | 8 | ✅ |
| **US-046 batch assembled with no re-keying** | 8 | ✅ |
| US-047 batch bound to a rule version | 5 | ✅ |
| **US-048 every line checked against every rule** | **13** | ✅ |
| **US-049 many-to-many claim relationship** | 8 | ✅ |
| US-050 short same-day shifts merged — `RULE-15` | 5 | ✅ |
| US-051 two workers, two lines — `RULE-16` | 5 | ✅ |
| US-052 passed / failed-with-rule / held | 5 | ✅ |
| US-053 missing data fails, does not pass | 5 | ✅ |
| US-054 exceptions by rule, ordered by value | 3 | ✅ |
| US-055 resolution carries a reason code | 3 | ✅ |
| US-056 weekly threshold routed to ST-03 | 3 | ✅ |
| US-057 unverified-rule failures reported separately | 3 | ✅ |
| US-058 batch over 10% rejection halted | 5 | ✅ |
| US-059 submission blocked unless all passed | 5 | ✅ |
| **US-060 split at 500 · sent vs receipted** | **13** | ✅ |
| **US-062 rules stored with text, expression, owner** | 8 | ✅ |
| US-063 rules versioned, prior versions queryable | 8 | ✅ |
| US-064 author, date, rationale, source on each version | 5 | ✅ |
| **US-065 rule change with no developer** | **13** | ✅ |
| **`CR-03` US-066 simulation against history** | **8** | ✅ |
| US-067 publication restricted; 5% second signature | 3 | ✅ |
| US-075 opt-out per channel and type | 3 | ✅ |
| US-076 reply reaches a person | 3 | ✅ |
| **FR-075 v1.2 reconciliation job** | 5 | ⚠️ **carried** |
| `NFR-20` battery remediation | 5 | ✅ |
| US-085 access-log retrieval *(carried)* | 3 | ⚠️ **carried** |
| | **172** | **165 delivered · 7 carried** |

---

## 2. `ISS-07` quantified — the `RULE-15` error

> Gate G3 condition 3: *"`ISS-07` quantified against the `04-11` dataset before Sprint 3."* Completed 6 November.

`06-10` §5 found `RULE-15`'s merge threshold had been applied as **two hours** where the funder specifies **three**. Pairs of same-day shifts between 2 and 3 hours were claimed as two lines where the funder expects one.

| | |
|---|---|
| Method | The corrected rule run against the full FY2026 claim set in `04-11` |
| Affected line pairs in FY2026 | **1,372** |
| **R03 rejections attributable to the error** | **229 of 713 — 32.1%** |
| **Claim value** | **AUD 106,418/yr** |

### 2.1 What this changes

| | |
|---|---|
| BEN-02 | **Unchanged.** The benefit was always *reduce rejections to ≤ 2%*; this identifies 32% of the largest code as a single correctable cause |
| What it adds | **The rejection was never a data-entry problem.** 229 claims a year were rejected because one number in one person's memory was wrong |
| Disclosure | **None required.** Under-claiming, not over-claiming. RCS lost revenue; the funder lost nothing |
| Recovery | **Not pursued** — outside the funder's 90-day resubmission window for all but the most recent |

> **`04-12` §3.2 said 713 R03 rejections were an unresolved cardinality.** That was right for 484 of them. The other 229 were an unresolved **number** — a threshold nobody had read since it was learned.
>
> Two different root causes, one rejection code, and only separable once both the data model and the rule catalogue existed. **This is the clearest return on the eleven models in Phase 4 and the sixteen rules in Phase 6**, and neither alone would have produced it.

---

## 3. `ISS-04` reported — the `RULE-06` compliance exposure

> Gate G3 condition 2: *"assessed by ST-08 and ST-02, reported by 30 September."* **Reported 23 October — 23 days late.** The slip is recorded rather than smoothed over; ST-08 was absorbed in rule configuration during Sprint 1.

`RULE-06` was applied as *"about a day's notice"* where funder guidance specifies **two clear business days**.

| | |
|---|---|
| Exposure period | **FY2024 to FY2026** |
| Short-notice cancellations claimed with between 1 and 2 clear business days' notice | **417 over three years** |
| **Value** | **AUD 61,340** |
| **Direction** | **Over-claimed.** RCS billed as compliant short notice where the funder's definition was not met |
| ST-08 and ST-02 assessment | **Disclosure required** |
| Action | Voluntary disclosure to the funder, lodged **11 November 2026**, with a repayment proposal and the corrected rule |
| Outcome | **Pending** at the time of this report |

> **This is the most uncomfortable finding in the project and it is a direct product of doing the analysis properly.** Nobody would have found it. The rule worked; rejections were not elevated; the funder had not queried it. It surfaced because `06-02` asked ST-09 to show where a rule was written down rather than to confirm it from memory.
>
> **`03-05`'s Business Case carried the investment on registration risk, not on return.** This is that argument validated in the least welcome way available: the analysis that justified the spend also found an existing AUD 61,340 compliance exposure, and self-disclosing it is categorically better than having it found in the July 2027 audit.
>
> ST-02's view, recorded at the Board: *"We'd have found this eventually and it would have cost us far more than sixty-one thousand."*

---

## 4. The reconciliation, built as degraded

FR-075 v1.2, per `07-01` §3.3 — count comparison immediate, line identification within 15 business days.

| Test | Result |
|---|---|
| 924-line batch, split 500 + 424, both fully receipted | Batch closes ✅ |
| **Receipt returns 410 of 424** | **Immediate alert to ST-02 naming the sub-batch and the shortfall of 14** ✅ |
| Rejection advice and remittance replayed at day 12 | **14 lines identified individually**, reported ✅ |
| No receipt within 48 hours | Batch stays open, escalated ✅ |
| Malformed receipt | Batch held, ST-12 alerted, **never interpreted optimistically** ✅ |

| | |
|---|---|
| **RSK-21** | **8 → 4.** The degraded control works end to end |
| What remains | **12 days between knowing something was lost and knowing what.** Disclosed in the gate G4 pack |

> The reconciliation job itself — the day-12 identification — **carried to Sprint 4**. The immediate count alert, which is the part that matters most, is live.

---

## 5. FR-082 demonstrated — ST-08, unaided

> The acceptance test for `NFR-18` and constraint 5: **ST-08 changes a rule, in a room, with no developer present.**

On 24 November, ST-08 published `RULE-15` v1.4 — the 2-hour to 3-hour correction — using SCR-13.

| Step | Time | Assistance |
|---|---|---|
| Opened `RULE-15`, amended the text and expression | 4 min | None |
| Recorded source authority, set `source_verified`, wrote the rationale citing `ISS-07` | 3 min | None |
| Ran the simulation over 8 weeks | 40 s | None |
| Read the result — 211 lines would merge, **2.85%, below the 5% threshold** | 2 min | None |
| Published with an effective date of 1 January 2027 | 1 min | None |
| | **~11 min** | **None** |

> **`NFR-18` passed.** RSK-17, which sat at 16 at gate G2, is now **4**.
>
> The significance is not the eleven minutes. It is that **the person who owns the rules changed one, saw what it would do before it did it, and left a record of why** — in a system where, nine months ago, the rules lived in two spreadsheets on one laptop and one person's memory.

---

## 6. Sprint review, 27 November

| | |
|---|---|
| Stories accepted | **26 of 28** |
| Carried | FR-075 reconciliation job · US-085 access-log retrieval |
| **Delivered** | **165 points** · velocity **55.0/week** |

### 6.1 What ST-09 said at the demo

Shown the exception list with 26 items where he used to work 920 lines by hand:

> *"Twenty-six. I can do twenty-six properly. Nine hundred I was doing from memory and hoping."*

> **That is IMP-P04 landing the way `03-03` hoped it would.** ST-09's role changed from applying rules to resolving what the rules could not — and the demo is where he saw it as a reduction in what he carries rather than a reduction in what he is for.

---

## 7. Velocity and forecast

| | S1 | S2 | S3 |
|---|---|---|---|
| Delivered | 131 | 158 | **165** |
| Velocity/week | 43.7 | 52.7 | **55.0** |

| | |
|---|---|
| Release-1 demand | **554** |
| Delivered to date | **454** |
| **Remaining** | **100 over 2 weeks = 50/week** |
| **Assessment** | ✅ **Achievable.** First sprint with any margin |
| Descope item 6 — FR-017, 8 points | **Not invoked. Reserved to the Board, and now unlikely to be needed** |
| Headroom | **AUD 1,827** |

---

## 8. Risk and issue movement

| Item | Movement |
|---|---|
| **RSK-17** funder rule change | **6 → 4.** ST-08 published a rule unaided in 11 minutes |
| **RSK-21** reconciliation not buildable | **8 → 4.** Degraded control verified end to end |
| **RSK-16** key-person dependency | **3 → 2.** Sixteen rules configured, owned, simulated |
| **RSK-01** delivery capacity | **7 → 4.** Velocity stable at 55 |
| **RSK-03** contingency inadequate | **held, 12 High.** AUD 1,827 |
| **`ISS-04`** | **Voluntary disclosure lodged 11 Nov. Outcome pending** |
| **`ISS-07`** | **Quantified — 229 R03 rejections, AUD 106,418/yr.** Closed |
| **`ISS-05`** three unverified rules | **Open.** ST-08, before go-live. **FR-089's quarterly report was descoped** *(`07-03` §7)*, so this is tracked manually |

---

## 9. One thing worth recording

Sprint 3 produced two financial findings that no sprint was supposed to produce.

| Finding | Value | How it was found |
|---|---|---|
| `ISS-07` — `RULE-15` threshold wrong for six years | **AUD 106,418/yr under-claimed** | A rule catalogue run against a historical dataset |
| `ISS-04` — `RULE-06` applied more loosely than the funder defines | **AUD 61,340 over-claimed, disclosed** | Asking where a rule was written down |

> **One in each direction, from the same cause.** Rules learned from rejections drift, and the drift is invisible because the feedback that calibrates them is slow and one-sided.
>
> Neither would have been found by building the system. Both were found by **writing the rules down with a citation field and then filling it in** — and the second one cost RCS AUD 61,340 to learn.
>
> `05-06` §4.1 called `source_verified` the most consequential boolean in the data model. Sprint 3 is where that stopped being a claim.
