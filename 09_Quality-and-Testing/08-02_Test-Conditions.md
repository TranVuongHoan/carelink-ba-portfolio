# 08-02 — TEST CONDITIONS AND COVERAGE

`Project-CareLink_08-02_Test-Conditions_v1.0`
**Date:** 6 January 2027 · **412 test conditions** · **Written by:** BA · **Reviewed by:** ST-12, ST-08

> `[Applied knowledge: Ch 26.3 Deriving test conditions from requirements · Ch 19.1 Testability · Ch 20.2 Traceability into test · Ch 26.4 Coverage analysis]`

---

## 1. How a test condition was derived

One condition per **distinct behaviour**, not one per requirement. A requirement with three branches produces three conditions, and a requirement with no branches produces one.

| Source | Conditions |
|---|---|
| 121 functional requirements | **247** |
| 20 non-functional requirements | **38** |
| 16 business rules | **54** — including both sides of every boundary |
| 8 interfaces | **31** |
| 12 negative tests | **12** |
| Migration and reconciliation | **18** |
| Retention and deletion, 7 classes | **12** |
| | **412** |

---

## 2. Coverage

| Object | Count | With ≥ 1 condition | Coverage |
|---|---|---|---|
| Functional requirements | 121 | **121** | **100%** |
| Non-functional requirements | 20 | **20** | **100%** |
| Business rules | 16 | **16** | **100%** |
| Interfaces | 8 | **8** | **100%** |
| Business requirements | 18 | **18** *(via UAT)* | **100%** |
| Design constraints | 8 | **8** | **100%** |
| Screens | 14 | **14** | **100%** |
| **Use cases** | 24 | **21** | **87.5%** — UC-22/23/24 are release 2 |

### 2.1 What 100% does and does not mean

> **It means every requirement has at least one condition. It does not mean every behaviour is covered.**
>
> Coverage of *requirements* is a counting exercise. Coverage of *behaviour* is a judgement, and the honest statement is that **412 conditions cover the behaviour the project knows about.** `08-03` §2.1's Severity 1 was covered by a condition nobody had thought to write until the boundary was tested — and it had been passing all through Phase 7.

---

## 3. Boundary conditions — where the defects live

Every rule with a threshold gets conditions on both sides of it and on it.

| Rule | Threshold | Conditions |
|---|---|---|
| **RULE-05** | AUD 2,000 per participant per week | 1,999.99 · **2,000.00** · 2,000.01 · and across a week boundary |
| **RULE-06** | Two clear business days | 2 days · **exactly 2 clear business days** · Fri→Mon · Fri→Tue · across a public holiday |
| **RULE-08** | Consecutive-shift maximum | max−1 · **max** · max+1 |
| **RULE-09** | Duration variance tolerance | inside · **on** · outside |
| **RULE-13** | **500 lines** | 499 · **500** · 501 · 1,000 · **exactly 1,000** · 1,001 |
| **RULE-15** | Under 3 hours, same day | 2:59 · **3:00** · 3:01 · two shifts spanning midnight |
| **RULE-10** | Correction window | inside · **on the boundary** · outside |
| **NFR-01** | 1.5 s | measured over 60 trials, worst case reported |
| **NFR-20** | 35% battery over 11 hours | measured over a real round |

### 3.1 The `RULE-13` conditions, and why there are six

| Condition | What it tests |
|---|---|
| 499 lines | No split. `lines_sent` = 499 |
| **500 lines** | **No split. `lines_sent` = 500** |
| 501 lines | Split 500 + 1 |
| 1,000 lines | Split 500 + 500 |
| **Exactly 1,000 with the second sub-batch short-receipted** | **Reconciliation on a split batch** |
| 1,001 lines | Split 500 + 500 + 1 |

> **The 500-line condition is the one that found the Severity 1.** It is the most common case in production — a weekly batch is ~920 lines, so most sub-batches are exactly 500 — and it is the case a developer is least likely to write a test for, because *"no split needed"* reads like the trivial path.

---

## 4. Rules tested on both the funder's side and RCS's

`08-06` §5 and `07-08` §4 found that three rules had `source_verified = false` because **no funder source existed — not because the rule was wrong.** The test conditions distinguish them.

| Rule | Tested as | Conditions |
|---|---|---|
| RULE-11 incident holds the claim line | **RCS policy** | 4 — including releasing the hold on closure |
| RULE-12 progress note mandatory | **RCS registration policy** | 3 — including the exception path |
| RULE-04 30-day credential flag | **RCS practice, stricter than the funder** | 3 — funder minimum, RCS flag, and the gap between them |

> The distinction matters in test because **a funder rule is tested against the funder's specification and an RCS policy rule is tested against what RCS decided.** Conflating them produces a test that cites a source which does not exist.

---

## 5. Negative test conditions — the twelve

Run in **week 1**, per `08-01` §8.

| # | Condition — the system shall **not** permit | Requirement |
|---|---|---|
| **TC-001** | A second participant store to be written | FR-003 |
| **TC-002** | A partial participant record to be committed on interruption | FR-004 |
| **TC-003** | Allocation to a worker whose credential expires before the shift date | FR-019 |
| **TC-004** | An allocation to be released without the shift becoming unfilled | **FR-031** |
| **TC-005** | Any interface path to change an allocation without persisting it | **FR-032** |
| **TC-006** | A service record to complete without a progress note | FR-043 |
| **TC-007** | A retried upload to create a second service record | **FR-054** |
| **TC-008** | A line with missing data to pass validation | FR-065 |
| **TC-009** | A batch to be submitted containing any line not passed | FR-071 |
| **TC-010** | A batch to close without `lines_sent` reconciling | **FR-074** |
| **TC-011** | A conflicting rule to be published | FR-087 |
| **TC-012** | An audit row to be deleted, by any role | FR-106 |

### 5.1 TC-010's conditions were rewritten after week 1

As first written, TC-010 submitted a 920-line batch, short-receipted one sub-batch, and verified the alert. **It passed.**

> It passed because the batch was split, and on a split batch `lines_sent` is written per sub-batch. **On an unsplit batch it was not written at all** — which `08-03` §2.1 is about.
>
> **TC-010 now has four conditions:** split batch short-receipted · split batch fully receipted · **unsplit batch short-receipted** · **unsplit batch fully receipted.** The third one failed.

---

## 6. Conditions by test level

| Level | Conditions | Week |
|---|---|---|
| **Negative suite** | **12** *(now 15 after TC-010's expansion)* | **1** |
| System test | 247 | 1–3 |
| Integration test | 31 | 2–3 |
| Non-functional | 38 | 2–3 |
| Migration and reconciliation | 18 | 3 |
| Retention and deletion | 12 | 3 |
| **UAT** | **189 scripts** over the 18 BR | **3–4** |

---

## 7. What is deliberately not test-covered

| Not covered | Why |
|---|---|
| **The 11,007 historical services with no evidence** | Unrecoverable. **There is nothing to test** — the gap is declared, and `07-10` §3.1 makes it visible in the data rather than silent |
| The 62% of unrecorded historical roster changes | Same |
| INT-09 subcontractor behaviour | Release 2. **Only the schema's presence is inspected** |
| The 4 descoped FR | Not built |
| Payroll calculation, MYOB internals | Out of boundary |
| **Funder-side behaviour beyond the documented interface** | **RCS cannot test the funder's system.** The 500-line truncation was established by test submission in Sprint 0 and is a known behaviour, not a verified one |

### 7.1 The last row is the uncomfortable one

> **FR-074 and FR-075 depend on the funder's receipt being accurate.** The project has verified that CareLink detects a mismatch between what it sent and what the receipt reports. It has **not** verified — and cannot — that the receipt reports what the funder actually accepted.
>
> If the funder's receipt is itself wrong, CareLink's reconciliation will agree with it. **That residual is not testable from RCS's side**, and it is on the register as part of `RSK-21`, not presented as closed.

---

## 8. One thing worth recording

412 conditions, 100% requirement coverage, and **the most expensive defect in the phase was found by a condition that did not exist when the conditions were written.**

> TC-010 as originally written tested reconciliation on a split batch, because that is what `FR-074` describes and what the Sprint 3 demo showed. It passed in Phase 7 and it passed again in week 1.
>
> The unsplit case was added because the BA, writing §3.1 of this document, noticed that **six `RULE-13` conditions were needed and only three had been written** — and that *"no split needed"* is the most common case in production.
>
> **Coverage analysis found the gap, not testing.** Writing down what the boundaries are, and then counting whether each has a condition on both sides, is a half-hour clerical exercise that located the one defect capable of silently losing claims on every ordinary week.
