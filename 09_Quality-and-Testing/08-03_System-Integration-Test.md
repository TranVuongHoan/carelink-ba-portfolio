# 08-03 — SYSTEM AND INTEGRATION TEST REPORT

`Project-CareLink_08-03_System-Integration-Test_v1.0`
**Executed:** 4–22 January 2027 · **Run by:** delivery partner, BA witnessing · **Technical sign-off:** ST-12

> `[Applied knowledge: Ch 26.2 Test levels · Ch 26.3 Executing against test conditions · Ch 27.2 Defect severity · Ch 24.1 Interface testing]`

---

## 1. Execution summary

| Level | Conditions | Passed first run | Failed | Passed after fix |
|---|---|---|---|---|
| **Negative suite** | **15** | **14** | **1 — Severity 1** | **15** |
| System test | 247 | 203 | 44 | **247** |
| Integration test | 31 | 25 | 6 | **31** |
| Migration and reconciliation | 18 | 17 | 1 | **18** |
| Retention and deletion | 12 | 10 | **2 — one Severity 1** | **12** |
| | **323** | **269 (83.3%)** | **54** | **323** |

**323 of 323 passing at exit. 54 defects raised, 3 of them Severity 1.**

---

## 2. The three Severity 1 defects

### 2.1 `DEF-004` — the reconciliation silently passed on unsplit batches

> **The most serious defect in the project.** Found in week 1, by the negative suite, because of the condition added at `08-02` §3.1.

| | |
|---|---|
| **Requirement** | `FR-074` — compare `lines_sent` against the receipt count for every sub-batch |
| **Behaviour** | On a batch requiring a split, `lines_sent` was written per sub-batch and reconciliation worked. **On a batch of 500 lines or fewer — no split — `lines_sent` was never written.** It stayed at its initialised value of 0 |
| **Consequence** | The receipt count was compared against 0. **`0 == 0` evaluated true, the batch closed as reconciled, and a truncation on an unsplit batch would have gone undetected** |
| **Why it passed everywhere else** | Every test, every demo and every Sprint 3 condition used a 920-line batch, because that is the production weekly volume and the realistic case. **A split always happens at 920 lines** |
| **Why it matters in production** | A weekly batch of ~920 lines splits into **500 + 420**. The 420-line sub-batch is unsplit — **so the second half of every ordinary week's submission was unprotected** |
| Severity | **1** |
| Fixed | 7 January · **regression: all 15 negative conditions plus 6 new `RULE-13` boundary conditions** |

> **The control carrying 100% of RCS's revenue was passing for the wrong reason.** It passed in Phase 7's negative test, it passed in the Sprint 3 demo in front of ST-09 and ST-02, and it passed TC-010 as originally written.
>
> **Nothing in the build was wrong by inspection.** `lines_sent` was written in the split routine, which is where a developer naturally puts it, and the unsplit path returns early. The defect is a missing write on a path that looks trivial.
>
> **It was found because `08-02` §3 insisted on a condition on both sides of every threshold and on the threshold itself** — a clerical exercise that took half an hour. `08-01` §8's decision to run the negative suite in week 1 is why there were three weeks to fix it rather than three days.

### 2.2 `DEF-017` — offline capture across midnight recorded the wrong service date

| | |
|---|---|
| **Requirement** | `FR-052`, `FR-053` — offline capture, automatic sync |
| **Behaviour** | A shift starting 23:00 and finishing 01:00, captured offline and synced the following morning, recorded `service_date` as **the sync date**, not the shift date |
| **Consequence** | **Three downstream failures.** The service fell in the wrong week for `RULE-05`'s AUD 2,000 threshold; it fell in the wrong month for plan-budget drawdown; and where a plan ended at a month boundary it produced an **R01 rejection — no current plan on the service date** |
| Volume affected | **~1,900 overnight shifts a year** — personal care and sleepover supports |
| Severity | **1** — it generates the exact rejection code the project exists to remove |
| Fixed | 12 January. `service_date` now derived from `scheduled_start`, never from the sync clock |
| Regression | 14 conditions, including a shift spanning a month boundary and one spanning 30 June |

> **`CR-02` made this defect possible and also made it certain to be found.** Before `CR-02`, offline capture was a Regional fallback; afterwards, **every capture is a local write synced later**, so the midnight boundary is on the main path for all 118 workers rather than an edge case for 37.
>
> `07-11` §6 said a nil-cost change is the one most likely to skip its impact analysis. The impact analysis for `CR-02` produced four idempotency tests and **did not ask what happens to a date derived from a clock that is no longer the clock at capture time.**

### 2.3 `DEF-038` — retention deletion orphaned service evidence

| | |
|---|---|
| **Requirement** | `FR-107` — enforce retention per the seven signed `RETENTION_CLASS` definitions |
| **Behaviour** | `SHIFT` is retention class **R4 — operational, 3 years.** `SERVICE_RECORD` is class **R1 — statutory participant record, 7 years.** Deletion under R4 removed `SHIFT` rows whose `SERVICE_RECORD` and `PROGRESS_NOTE` were still within R1 |
| **Consequence** | **A service record with no shift to attach it to.** The evidence survives and becomes unattributable — no date, no worker, no participant linkage |
| Why it was not caught earlier | **V4 defect 2** found this shape for `AUDIT_EVENT` and fixed it there. **Nobody re-ran the question across the other 24 entities** |
| Severity | **1** — it degrades the registration evidence that BO-02 exists to protect |
| Fixed | 19 January. **R4 deletion now blocked while any R1 child exists**; `SHIFT` reclassified to R1 where a `SERVICE_RECORD` is attached |
| **Change to the baseline** | `RETENTION_CLASS` definitions amended and **re-signed by ST-08 on 20 January** — the third signature on this classification |

> **This is a Phase 5 design defect found in Phase 8.** The seven retention classes were assigned entity by entity, correctly in isolation, and **nobody checked them against the relationships in the data model.** `05-06` §7 lists the classes in a table; the ERD is three sections earlier in the same document.
>
> V4 found it for one entity and the fix was applied to that entity. **A defect found in one place and fixed in one place is a defect you have not understood** — and the general question, *"which parent is shorter-lived than its child?"*, would have taken ten minutes against the ERD.

---

## 3. The other 51 defects

| Severity | Count | Disposition |
|---|---|---|
| **1** | **3** | **All fixed and regression-tested** |
| **2** | 12 | **10 fixed · 2 deferred with Board-accepted workarounds** — §3.1 |
| 3 | 27 | 21 fixed · 6 to hypercare |
| 4 | 12 | 3 fixed · 9 to backlog |

### 3.1 The two Severity 2 defects going live with workarounds

| ID | Defect | Workaround | Board decision |
|---|---|---|---|
| **DEF-029** | A credential override *(FR-035)* records the countersignature but does not appear on the **KPI-09 report** until the following week's refresh | ST-08 reviews overrides from the audit log weekly | **Accepted.** Fix in hypercare. KPI-09 is still measurable, just not same-day |
| **DEF-046** | The exception list *(SCR-12)* does not display **which rule version** was applied to a line | ST-09 reads the version from the batch header, which is correct and one click away | **Accepted.** Raised by ST-09 in UAT — `08-06` §3.2 |

> **DEF-046 is the more interesting one.** `FR-059` binds a batch to a rule version and the binding works; the defect is that the *line-level* view does not show it. ST-09 found it because he asked **"which version rejected this line?"** — a question that only becomes askable once rule versioning exists.
>
> It is deferred because the information is available, one click away, correct. **It is on the hypercare list because a control that requires a click to a different screen is a control that stops being used in March.**

---

## 4. Integration test — the eight interfaces

| Interface | Conditions | Result |
|---|---|---|
| **INT-01** funder submission | 8 | ✅ **After `DEF-004`.** 499/500/501/1000/1001-line boundaries all correct |
| **INT-02** acknowledgement and rejection | 7 | ✅ Count reconciliation immediate; line reconstruction at day 12 verified against replayed advice |
| INT-03 remittance | 3 | ✅ |
| INT-04 payroll | 3 | ✅ 73,383 records; totals agree with `04-11` |
| INT-05 MYOB out | 3 | ✅ |
| INT-06 MYOB in | 2 | ✅ Payments reconciled to batch |
| **INT-07 notification** | 4 | ✅ SMS, email **and post**; **a reply reaches a person** |
| INT-08 identity and access | 1 | ✅ |
| | **31** | **31 of 31** |

### 4.1 FR-096 verified by test, not configuration

| Test | Result |
|---|---|
| Reply to a service confirmation | Coordinator queue, 1 min 40 s ✅ |
| Reply to a plan-expiry warning | Coordinator queue, **flagged as expiry-related** ✅ |
| Reply after opting out | **Still reaches a person** ✅ |
| Reply at 02:00 | Queued; auto-acknowledgement states when someone will see it ✅ |

> `US-076` was 3 points. **FND-16's condition for the entire notification feature was that a human remains reachable at every point**, and a no-reply number would have satisfied every other condition in INT-07.

---

## 5. Migration and reconciliation re-run at full volume

| Check | Result |
|---|---|
| Revenue FY2026 against `04-11` | **AUD 22,064,755** ✅ exact |
| Shifts · delivered · claim lines | 78,000 · 73,383 · 48,000 ✅ |
| Rejection rate · latency mean · within 24 h | 9.00% · 3.54 d · 15.57% ✅ |
| Participants after duplicate resolution | **400, from 58 rows → 52 participants** ✅ |
| **11,007 evidence gap** | **Visible as specified** — delivered shifts with no `SERVICE_RECORD` ✅ |
| **Rollback under test conditions** | **44 minutes** ✅ *(41 in the dry run)* |
| `DEF-038` retention regression | ✅ After fix |

> **`04-11`'s fifth use.** Built in Phase 4 as the most skippable deliverable in that phase; now the baseline, the `ISS-07` quantification instrument, the dashboard acceptance test, the migration reconciliation, and the system test oracle.

---

## 6. Exit criteria

| Criterion | Target | Actual |
|---|---|---|
| Severity 1 open | 0 | ✅ **0** — 3 raised, 3 fixed, all regression-tested |
| Severity 2 open | 0 or accepted | ✅ **2 accepted with workarounds** |
| **Negative conditions passing** | **15 of 15** | ✅ |
| System conditions passing | 247 | ✅ |
| Integration conditions passing | 31 | ✅ |
| Migration reconciliation exact | Yes | ✅ |
| Rollback verified | Yes | ✅ **44 min** |

**System and integration test complete, 22 January 2027. ST-12 signed.**

---

## 7. One thing worth recording

Three Severity 1 defects, and **none of them was a coding error that inspection would catch.**

| Defect | Shape |
|---|---|
| `DEF-004` | **A missing write on the path that looks trivial.** `lines_sent` was set in the split routine; the unsplit path returns early |
| `DEF-017` | **A date derived from the wrong clock**, on a path that `CR-02` moved from the edge to the centre |
| `DEF-038` | **A parent with a shorter retention than its child**, across two sections of the same design document |

> All three are **relationship defects** — between a branch and its sibling, between a capture time and a sync time, between a parent entity and a child entity. None is visible in the thing itself; each is visible only when two things are put beside each other.
>
> **And all three were found by someone asking a counting question rather than running a test:** are there conditions on both sides of this threshold? which paths does `CR-02` now make primary? which parent is shorter-lived than its child?
>
> `04-12` §8 concluded that *the notation you are most tempted to skip is the one that shows what the others cannot.* The Phase 8 version is narrower: **the check you are most tempted to skip is the one that compares two things you have each already checked alone.**
