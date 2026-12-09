# 07-13 — GATE G4 PACK · BUILD COMPLETE

`Project-CareLink_07-13_Gate-G4-Pack_v1.0`
**Project Board:** 18 December 2026 · **Gate G4 — build complete**

> `[Applied knowledge: Ch 20.4 Presenting at a stage gate · Ch 22.6 Preparing for handover · Ch 1.5 The BA's accountability at a gate]`

---

## 1. What the Board is being asked

**One thing:** that release 1 is built, and that Phase 8 — system test, integration test and UAT — may begin.

| | |
|---|---|
| Release-1 functional requirements | **109 of 113 delivered** · 4 descoped |
| Non-functional requirements | **20 of 20 delivered** *(incl. `NFR-20`)* |
| Business rules configured | **16 of 16** · 3 at `source_verified = false` |
| Interfaces | **8 of 8 built** · INT-09 shape only, release 2 |
| Story points | **549 of 554** |
| **Negative tests passing** | **12 of 12** — §4 |
| Schedule | **On plan. Go-live 1 February 2027** |
| Investment | **AUD 518,173** of AUD 520,000 authorised |
| **Headroom** | **AUD 1,827** |

---

## 2. Delivery summary

| Sprint | Weeks | Committed | Delivered | Velocity |
|---|---|---|---|---|
| **0** | W22–23 | 4 spikes | 4 answered | — |
| **1** | W24–26 | 139 | 131 | 43.7/wk |
| **2** | W27–29 | 166 | **158** | 52.7/wk |
| **3** | W30–32 | 172 | **165** | 55.0/wk |
| **4** | W33–34 | 95 | **95** | 47.5/wk |
| | | | **549** | |

**103 stories demonstrated, 97 accepted at review, 1 rejected and rebuilt, 5 split or carried.**

---

## 3. The eight design constraints — delivered and verified

| # | Constraint | Verified by | Result |
|---|---|---|---|
| 1 | One record, created once | Negative test | ✅ |
| 2 | **Recording the change *is* making the change** | **Negative test + a coordinator trying four routes to break it** | ✅ |
| 3 | Capture in-shift, offline, faster than a pen | **Regional field test — 1:48 against paper's 2:20** | ✅ |
| 4 | `SHIFT_ALLOCATION`, `CLAIM_LINE_SHIFT` | Test against the `04-11` dataset | ✅ |
| 5 | `BUSINESS_RULE` first-class, versioned, owned | **ST-08 published a rule unaided in 11 minutes** | ✅ |
| 6 | `lines_sent = lines_acknowledged` | Negative test | ⚠️ **Degraded — §5.1** |
| 7 | Retention, access, deletion designed in | Negative test incl. ST-12's own account | ✅ |
| 8 | `SUBCONTRACTOR` modelled, unpopulated | Inspection | ✅ |

> **Seven delivered as specified, one degraded and disclosed.** Eight constraints declared in Phase 4, carried through five phases as named acceptance criteria, and none quietly dropped. `06-09` §4 is why.

---

## 4. The twelve negative tests

> `06-07` §8: *"All 12 negative tests passing" is the release gate that matters.* They are the only evidence for the absences the project depends on.

| # | What it proves cannot happen | Requirement | Result |
|---|---|---|---|
| 1 | A second participant store is written | FR-003 | ✅ |
| 2 | A partial participant record is committed | FR-004 | ✅ |
| 3 | A shift is allocated to an expired credential | FR-019 | ✅ |
| 4 | **An allocation is released without the shift becoming unfilled** | **FR-031** | ✅ |
| 5 | **Any interface path changes a shift without persisting it** | **FR-032** | ✅ |
| 6 | A service record completes with no progress note | FR-043 | ✅ |
| 7 | **A retry creates a duplicate service record** | **FR-054** | ✅ *(10,000-record replay, 0 duplicates)* |
| 8 | A line with missing data passes validation | FR-065 | ✅ |
| 9 | A batch is submitted with any line not passed | FR-071 | ✅ |
| 10 | **A batch closes without the count reconciling** | **FR-074** | ✅ |
| 11 | A conflicting rule is published | FR-087 | ✅ |
| 12 | **An audit row is deleted — by anyone, including the administrator** | **FR-106** | ✅ |

**12 of 12 passing.**

---

## 5. What the Board must decide knowing

### 5.1 `RSK-21` — the reconciliation is weaker than specified

| | |
|---|---|
| Specified | FR-075 — *alert naming the specific unacknowledged lines* |
| **Reality** | **The funder's submission receipt returns a count only. No line identifiers at any point** |
| Built | **Immediate alert on a count mismatch.** Specific lines identified by reconciliation within **15 business days** |
| **What is lost** | **12 days between knowing something was lost and knowing what** |
| What is gained | **Truncation becomes detectable at all.** The As-Is had none, which is why FND-51's history is unrecoverable |
| Score | **12 → 4** |

### 5.2 `RSK-17` — re-scored **upward** after a finding about itself

| | |
|---|---|
| Reported at the Sprint 3 review | **6 → 4**, on `NFR-18`'s demonstration |
| **Correction** | `07-09` §7.1 found `FR-088` only partially delivered. **Field positions and the line limit are configuration; a structural format change still needs the partner** |
| Why the earlier score was wrong | `NFR-18`'s demonstration was about a **business rule**, not an **interface format**. The two were bundled in `FR-088` and only one is genuinely configurable |
| **Re-scored** | **4 → 7** |
| `CR-05` | **Declined 11 Dec** — AUD 9,800 against AUD 1,827 of headroom. **Carried to release 2 with a price on it** |

> **A risk score that improved on the strength of a related but different capability is the kind of thing a project reports to itself and nobody notices.** It is corrected here, at the gate, rather than left flattering.

### 5.3 `ISS-04` — AUD 61,340 voluntarily disclosed

`RULE-06` was applied as *"about a day's notice"* where funder guidance specifies two clear business days. **417 cancellations over three years, AUD 61,340, over-claimed.** Voluntary disclosure lodged 11 November. **Funder response pending.**

> ST-02's assessment, recorded: *"We'd have found this eventually and it would have cost us far more than sixty-one thousand."*

### 5.4 `ISS-10` — six expired credentials, live until migration

Credential currency was recomputed rather than trusted. **Six credentials recorded as current had expired, by 11 to 94 days.** ST-08 is checking what services were delivered against them.

> **This is the registration exposure the credential control exists to close, sitting in the live data four weeks before cutover.** From go-live, `FR-019` makes it impossible.

### 5.5 `RSK-22` — a quarter of the workforce needs more than 20 minutes

**NFR-15 measured 6 of 8 passing.** Extrapolated, ~30 of 118 workers will need support beyond CST-08's assumption. ST-03's buddy scheme is funded and is **a plan, not a result**.

### 5.6 `RSK-03` — AUD 1,827 into a five-week test phase

> `03-04` concluded in May that the contingency does not cover the two risks that matter and that no reserve would. **That is now a number: AUD 1,827.** Item 6 of the descope order — FR-017, 8 points — is the only remaining lever before the Business Case changes.

---

## 6. Risk position at gate G4

| Risk | G2 | G3 | **G4** | Note |
|---|---|---|---|---|
| **RSK-19** field app slower than paper | 12 | 12 | **2** | **1:48 against paper's 2:20** |
| **RSK-11** sync duplicates | — | 12 | **4** | 4 negative tests, 10,000-record replay |
| **RSK-21** reconciliation not buildable | — | 12 | **4** | Degraded control, verified |
| **RSK-16** key-person dependency | 9 | 3 | **2** | 16 rules owned by ST-08 |
| **RSK-02** migration data quality | 8 | 4 | **3** | Dry run clean, rollback 41 min |
| **RSK-09** retention and access | 10 | 5 | **2** | 7 of 7 classes; audit append-only |
| **RSK-01** delivery capacity | 6 | 6 | **2** | Full commitment delivered in Sprint 4 |
| **RSK-17** funder format change | 16 | 8 | **7** | **Re-scored up — §5.2** |
| **RSK-22** training reach | — | — | **9** | **NEW.** ~30 workers need more support |
| **RSK-13** subcontractors | 12 | 12 | **12** | Release 2. Unchanged |
| **RSK-03** contingency inadequate | 9 | 12 | **12** | **AUD 1,827** |

**22 risks · 4 High · 0 Very High.** *(Was 8 High at gate G3.)*

---

## 7. Gate G2 and G3 conditions

| Condition | Status |
|---|---|
| G2-3 Paper withdrawal date set and owned | ✅ **31 March 2027, ST-03**, conditional on exception rate < 2% for 4 weeks |
| G2-4 Offline capture field-tested in Regional | ✅ **47 shifts, 3 days, 0 records lost, 23% faster than paper** |
| G2-6 Knowledge transfer in the partner contract | ✅ Signed |
| G2-7 Coordinator role conversation | ⏳ **Booked W38, before go-live** |
| G3-1 SP-01 and SP-03 reported in writing | ✅ 28 Sep |
| G3-2 `ISS-04` assessed and reported | ✅ **23 Oct — 23 days late.** Disclosure lodged |
| G3-3 `ISS-07` quantified | ✅ **AUD 106,418/yr.** Closed |
| G3-4 `ISS-05` three unverified rules closed | ⏳ **Open. ST-08, before go-live** |
| G3-5 FR-075 built to what SP-03 allows, degradation reported | ✅ §5.1 |
| G3-6 G2 conditions reported at G4 | ✅ This table |

---

## 8. Board decision, 18 December 2026

| | |
|---|---|
| **Gate G4** | ✅ **APPROVED. Phase 8 may begin** |
| `RSK-17` re-score to 7 | **Noted** |
| `CR-05` | **Decline confirmed.** Carried to release 2 at AUD 9,800 |
| FR-075 degradation | **Accepted**, with the 12-day identification latency on the register |
| **New conditions** | |
| 1 | **`ISS-05` and `ISS-10` closed before the gate G5 go-live decision** |
| 2 | **The 12 negative tests re-run at cutover**, Sunday 31 January, as a go/no-go input |
| 3 | **`RSK-22`'s buddy scheme reported as a result, not a plan, at gate G5** |
| 4 | Headroom reported at every Board meeting *(standing from 28 Sep)* |

### 8.1 What the Board said

> *"Nine months ago you told us this was a viability project, not an efficiency project, and we approved it on that basis. Since then you've found sixty-one thousand dollars we owe, a hundred and six thousand we didn't claim, six expired credentials, and two people at the same address we nearly merged into one. None of that was in the business case."*
> — **ST-13, Board representative**

> **The reply, recorded:** none of it was in the Business Case because none of it was known. The Business Case said RCS could not see its own operation — **that was the problem, and these are what was behind it.** The four findings above are not overruns; they are the thing the investment was for, arriving earlier than the benefits.

---

## 9. One thing to carry into Phase 8

Phase 7 delivered 549 of 554 points, held the schedule, and met seven of eight design constraints as specified.

It also produced **five findings that no amount of analysis would have produced**, all from putting something in front of somebody:

| Finding | Found by |
|---|---|
| **FND-78** — the phones go flat on an 11-hour Regional round | **Three days of fieldwork** |
| **FND-79** — two people at one address, nearly merged into one | **A merge-reason field nobody could fill in** |
| **`ISS-10`** — six expired credentials, live | **Refusing to trust one data source** |
| **US-074** — a correct implementation of a wrong requirement | **A coordinator looking at a working screen** |
| **NFR-01 unachievable as written** | **A three-day spike** |

> **Analysis asks what people do. Delivery finds out what happens.**
>
> Phase 8 is the last phase in which finding something is cheaper than living with it.
