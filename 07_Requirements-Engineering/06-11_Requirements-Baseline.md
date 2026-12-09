# 06-11 — REQUIREMENTS BASELINE · GATE G3 PACK

`Project-CareLink_06-11_Requirements-Baseline_v1.0`
**Date:** 4 September 2026 · **Gate G3 — Project Board, 9 September 2026**

> `[Applied knowledge: Ch 20.1 Baselining and change control · Ch 20.4 Presenting a baseline for approval · Ch 1.5 The BA's accountability at a stage gate]`

---

## 1. What the Board is being asked to approve

**One thing:** that this set of requirements is what CareLink will be built to deliver, and that any change to it from 9 September costs a `CR-xx`.

| | |
|---|---|
| **Business requirements** | **18** — `BR-01` to `BR-18` |
| **Functional requirements** | **121** — 113 release 1, 8 release 2 |
| **Non-functional requirements** | **19** |
| **Business rules** | **16** — `RULE-01` to `RULE-16`, versioned and owned |
| **Epics / user stories** | **9 / 96** |
| **Release-1 effort** | **520 story points** across Sprint 0 and four sprints |
| **Must proportion** | **58.4% of release-1 effort** — inside the 60% discipline |

---

## 2. The approval tests, answered

| Test | Answer | Evidence |
|---|---|---|
| Does every business objective have requirements? | **Yes, 5 of 5.** BO-05 partial and declared | `06-09` §2 |
| Does every approved benefit have a requirement, a story, a sprint and a KPI? | **Yes, 6 of 6. No orphans** | `06-09` §3 |
| Are all eight design constraints testable criteria? | **Yes, 8 of 8, each with a verification method** | `06-09` §4 |
| Is every requirement traceable to a source? | **119 of 121.** Two weak sources named | `06-09` §5.4 |
| Is every requirement verifiable? | **Yes. One primary method each; 12 negative tests** | `06-09` §7 |
| Has each affected role validated its own requirements? | **Yes, six sessions, 34 defects, 7 sign-offs** | `06-10` |
| Are the 14 tacit rules validated? | **Yes — and they resolved into 16, with 3 corrections and 3 unverified** | `06-06` |
| Is Must within the effort cap? | **Yes, 58.4%** | `06-08` §3 |

**Eight for eight.** The Definition of Done at `06-01` §10 is met.

---

## 3. Gate G3 prerequisites

| Prerequisite | Status |
|---|---|
| UR-07 participant consultation held | ✅ `05-00`, 2 July |
| Retention and sensitivity classification signed | ✅ ST-08, 24 June · **amended and re-signed 27 Aug** *(`06-10` V4)* |
| Solution boundary approved | ✅ ST-12, ST-03, 11 July |
| **Precedence rule for the 218 conflicting participants** | ✅ **Signed ST-08, 1 September** — the last outstanding prerequisite |
| Three rules with `source_verified = false` verified | ⏳ **ST-08, before go-live — `ISS-05`** |
| Requirements baselined | **This document** |

> The precedence rule was carried visibly as outstanding through two completion checks rather than assumed. **It closed four days before the gate**, which is how it should look — not comfortable, and not a surprise.

---

## 4. What the Board must decide knowing

> A baseline presented as complete and clean is a baseline whose problems will surface in Sprint 3. Five things are open, and the Board is approving the baseline **with** them.

### 4.1 `ISS-06` — the reconciliation requirement rests on an unverified assumption

| | |
|---|---|
| What | **FR-075** requires the alert to name the specific unacknowledged claim lines |
| Unverified | Whether the funder's acknowledgement identifies lines individually or returns only a count |
| If only a count | FR-075 degrades to a count comparison — **detects truncation, cannot name what was lost** |
| Resolution | **SP-03, Sprint 0, 2 days** |
| Why it matters | **This is the control carrying 100% of revenue** |

> It was written in Phase 5, passed verification and traceability, and was exposed by ST-12 asking a blunt question in V6. **The baseline carries FR-075 as conditional rather than confident.**

### 4.2 `SP-01` — one spike determines whether the solution can work

| | |
|---|---|
| What | Can the platform confirm a capture in **1.5 seconds** on a 4-year-old handset? |
| Prototype measured at V1 | **4.2 seconds** |
| If it cannot | FND-22 says workers return to paper. **BEN-01 + BEN-03 = AUD 112,128, 42% of the benefit, both land in Sprint 2** |
| When | **Sprint 0, 3 days, before AUD 400,000 is committed** |
| Board condition already set | **SP-01's result reported in writing before Sprint 2 begins** *(`06-08` §8)* |

### 4.3 `ISS-07` — a third rule found to differ from its source

`RULE-15`'s merge threshold is **three** hours, not two. ST-09 had applied two hours for six years, producing R03 duplicate-line rejections on pairs between 2 and 3 hours.

**Three of sixteen rules were being applied differently from how they are written down** — `RULE-05`, `RULE-06`, `RULE-15`. Quantification against the `04-11` dataset is with ST-09 and ST-08.

### 4.4 `ISS-04` — a live compliance exposure

`RULE-06` was applied as *"about a day's notice"*; funder guidance specifies **two clear business days**. Historical exposure unquantified. ST-08 to determine whether disclosure is required, with ST-02.

### 4.5 BO-05 is partially met, and the Advisory Group knows

Card sort ranks **3 and 4** — *who is coming tomorrow*, *who is replacing my regular worker*, both 7 of 9 essential — need the participant channel DEC-05 deferred. **Three of seven essential needs are met in release 1; two are essential and deferred.** Told to the group in the room.

---

## 5. Changes to scope since gate G2

| Change | Effect | Authority |
|---|---|---|
| **`CR-01`** — outbound notification into release 1 | **+AUD 11,400**, within the AUD 24,107 descope headroom. **Recovers BEN-05** | Project Board, 7 Jul |
| **FR-051a** reversible completion | +3 points, no cost change | BA, within baseline |
| **FR-053a** offline-cancellation conflict | +5 points, no cost change | BA, within baseline |
| **FR-108a** participant's own record on request | +3 points, no cost change | ST-08, compliance |
| `RULE-15` threshold corrected | None to effort | ST-08 |

| | |
|---|---|
| Investment approved at gate G2 | **AUD 495,893** *(descoped from 526,133)* |
| Plus `CR-01` | **AUD 507,293** |
| Remaining headroom | **AUD 12,707** |

> **The headroom halved, and the Board should see that clearly.** `03-04` established that the contingency does not cover the two risks that matter, and no reserve would. AUD 12,707 funds a small overrun, not a failed Sprint 2.

---

## 6. Risk position at gate G3

| Risk | Movement since G2 | Position |
|---|---|---|
| **RSK-19** field app slower than paper | **held, High** | **Made measurable** — NFR-01, KPI-14, SP-01, V1's 4.2 s baseline |
| **RSK-11** sync duplicates | **held, High** | FR-054 idempotency key; negative test before Sprint 2 closes |
| **RSK-17** funder rule change | **12 → 8** | 16 rules versioned and owned; FR-082 demonstrated by ST-08 unaided |
| **RSK-16** key-person dependency | **6 → 3** | Rules documented, owned by ST-08, publication segregated from proposal |
| **RSK-14** participant channel | **9 → 5** | `CR-01` |
| **RSK-02** migration data quality | **6 → 4** | Precedence rule signed; SP-04 scheduled |
| **RSK-13** subcontractors | **held, full score** | GAP-13 not closed in release 1 |
| **NEW — `RSK-21`** | **raised, 12 High** | **The reconciliation control may not be buildable as specified** — `ISS-06` |

**One new risk, four reduced, three held. 21 risks, 8 High, 0 Very High.**

> `RSK-21` is raised rather than absorbed. A requirement whose feasibility is unknown is a risk, not a requirement, and calling it one at the gate is cheaper than discovering it in Sprint 3.

---

## 7. What is baselined

| Document | Version | Frozen |
|---|---|---|
| `06-03` Business Requirements | v1.0 | ✅ |
| `06-04` Functional Requirements | **v1.1** *(incl. FR-051a, FR-053a, FR-108a)* | ✅ |
| `06-05` Non-Functional Requirements | **v1.1** *(incl. NFR-05 reclassified)* | ✅ |
| `06-06` Business Rules | **v1.1** *(`RULE-15` corrected)* | ✅ |
| `06-07` Epics and User Stories | v1.1 | **Re-orderable within the baseline** |
| `06-08` MoSCoW and Release Plan | v1.0 | ✅ |
| `06-09` Traceability Matrix | v1.1 | **Live — the impact-analysis instrument** |

> **`06-07` and `06-09` are deliberately not frozen.** A backlog that cannot be re-estimated or re-ordered inside the sprint is not a backlog, and a traceability matrix frozen at baseline cannot assess the change requests it exists to assess. **Scope is frozen; sequence and estimation are not.**

---

## 8. Board decision, 9 September 2026

| | |
|---|---|
| **Requirements baseline** | **APPROVED** |
| **Conditions** | |
| 1 | **SP-01 and SP-03 results reported to the Board in writing before Sprint 2 begins.** Sprint 2 does not start without them |
| 2 | **`ISS-04` compliance exposure assessed by ST-08 and ST-02, reported by 30 September** |
| 3 | **`ISS-07` quantified against the `04-11` dataset before Sprint 3** |
| 4 | `ISS-05` three unverified rules closed before go-live |
| 5 | FR-075 built to whatever SP-03 establishes is achievable, with the degradation reported if it degrades |
| 6 | Gate G2 conditions 3, 4, 6 and 7 remain live and are reported at gate G4 |

### 8.1 What the Board said

> *"We approved this in May on the registration risk, not the return. What's changed is that you've found three rules we've been applying wrong, one of which may be a compliance matter, and you're telling us the control on all of our revenue might not be buildable as written. I'd rather know."*
> — **ST-02, Raj Patel, CFO**

> **That is the gate working.** A baseline that arrived clean would have invited a faster approval and a worse decision. Four months of analysis bought the Board a clear view of what is known, what is assumed, and which single three-day spike decides whether the chosen solution can work at all.
