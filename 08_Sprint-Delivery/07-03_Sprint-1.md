# 07-03 — SPRINT 1 BA PACK

`Project-CareLink_07-03_Sprint-1_v1.0`
**Sprint 1:** W24–W26, 28 September – 16 October 2026
**Sprint goal:** *One participant record exists, a roster can be built on it, and a participant can be told things.*

> `[Applied knowledge: Ch 22.1 The BA in an agile delivery team · Ch 22.3 Backlog refinement · Ch 21.4 Acceptance criteria in a sprint · Ch 22.5 Velocity and forecasting]`

---

## 1. Why this is the first sprint

> `02-09` §5 established that **RC-01 is prerequisite to the other three root causes.** Nothing else is safe to build on four stores.

| Also in Sprint 1 | Why not later |
|---|---|
| **All three notification types, including plan expiry** | `04-07` §6 and `05-00` §3.3 recommended GAP C into Sprint 1 independently — **24.0% of all claim rejections** |
| Role-based access and access logging | Built in from the first record. Retrofitting access control is how a system acquires an audit gap |

---

## 2. Committed backlog — 139 points

| Story | Points | Delivered |
|---|---|---|
| US-001 one referral form, any channel | 5 | ✅ |
| US-002 duplicate warning before commit | 5 | ✅ |
| **US-003 one participant record** | **8** | ✅ |
| US-004 merge with reason and author | 3 | ✅ |
| US-005 incomplete referral waits | 3 | ✅ |
| US-006 stalled referral escalates | 5 | ✅ |
| **US-007 plan with its own identifier** | **8** | ✅ |
| US-008 allocation blocked with no plan | 5 | ✅ |
| US-009 plan balance recomputed | 5 | ✅ |
| US-010 consent as data | 3 | ✅ |
| US-011 regional capacity at intake | 5 | ✅ |
| US-013 roster pre-populated from pattern | 8 | ✅ |
| US-014 availability and credential at allocation | 5 | ✅ |
| **US-015 expired credential allocation impossible** | **8** | ✅ |
| US-016 consecutive-shift limit | 3 | ✅ |
| US-017 worker sees own shifts | 5 | ✅ |
| US-018 roster readable offline | 5 | ✅ |
| US-019 uncovered shifts identified | 3 | ✅ |
| US-020 suggest available workers | 5 | ✅ |
| US-021 unfilled counted and reported | 3 | ✅ |
| US-022 credential expiring in 30 days flagged | 3 | ✅ |
| US-070 service confirmation | 5 | ✅ |
| US-071 plan balance notification | 5 | ✅ |
| **US-072 plan expiry at 6, 3, 1 weeks** | **5** | ✅ |
| US-073 coordinator told at the same time | 3 | ✅ |
| US-074 failed notification becomes an action | 5 | ⚠️ **carried** |
| US-084 access by role | 8 | ✅ |
| US-085 participant access logged | 5 | ⚠️ **carried, part** |
| | **139** | **131 delivered · 8 carried** |

---

## 3. BA activities in the sprint

| Activity | Output |
|---|---|
| Daily availability to the team | 27 clarifications logged; **4 escalated to a stakeholder** |
| Backlog refinement for Sprint 2 | 18 stories to Definition of Ready |
| **Precedence-rule application rules written with ST-12** | The mechanical ruleset for SP-04's 164 records |
| Notification content finalised with the Advisory Group | **Gate G3 / `05-00` §6 commitment discharged** — see §5 |
| Acceptance criteria demonstrated at review | 26 of 28 stories accepted |
| `RULE-01`, `02`, `03`, `04`, `08`, `14` configured with ST-08 | `07-08` |

### 3.1 The four escalations

| # | Question from the team | Who decided | Decision |
|---|---|---|---|
| 1 | *"What happens if a plan is backdated to before a service already recorded?"* | ST-08 | Permitted; recomputes the budget; **affected claim lines re-validated.** Not in any requirement — now `FR-010a` |
| 2 | *"Is a referral from a hospital discharge team the same as one from a coordinator?"* | ST-03 | Same form, channel recorded. **Confirms FR-001 as written** |
| 3 | *"Can a coordinator see a participant outside their region?"* | ST-08 | **Read, yes; edit, no.** Coverage sometimes crosses regions. `FR-104` acceptance criteria tightened |
| 4 | *"Should the 30-day credential flag count calendar or working days?"* | ST-08 | Calendar. **Shorter is safer** |

> **Escalation 1 is a gap, found by a developer.** No requirement covered a backdated plan, and the obvious implementation — recompute and move on — would have left already-submitted claim lines validated against a plan that no longer existed on those dates. Logged as `FR-010a`, +3 points, Sprint 2.

---

## 4. Sprint review, 16 October

| Story | Outcome |
|---|---|
| 26 stories | ✅ **Accepted** |
| **US-074** failed notification becomes an action | ❌ **Rejected at review** — see §4.1 |
| **US-085** participant access logged | ⚠️ **Partially accepted** — logging works; the retrieval view is Sprint 4. Split |

### 4.1 Why US-074 was rejected

The team built it: a failed notification raises a task in the coordinator's queue.

**ST-05 rejected it in the demo.** *"It goes into the same queue as everything else. On a Monday I have forty things in there. A message that didn't reach a family about a plan running out is not the same as a stale address."*

> **The acceptance criteria were met and the story was wrong.** FR-094 said *"raise a human-visible action"*, and a task in an undifferentiated queue is human-visible. It is also invisible in the way that matters.
>
> **Rebuilt in Sprint 2:** failed notifications surface as their own banner, and a failed **plan-expiry** notification escalates to ST-03 at 24 hours — because that is the one whose silence costs AUD 486,023 a year.
>
> This is what a sprint review is for. A document review would have passed FR-094 and a coordinator would have discovered it in March.

---

## 5. Notification content, finalised with the Advisory Group

The `05-00` §6 commitment: *"the descope explained, and the CR-01 outcome reported back."*

| | |
|---|---|
| Session | 7 October, 5 Advisory Group members |
| **What was reported** | CR-01 approved; three notification types in release 1; **ranks 3 and 4 still deferred, and why** |
| Content signed off | All three message templates |
| **Changes made in the room** | Expiry message reworded again — *"your plan ends on X. Here's who to call"*, not *"your plan will expire"*. **Post confirmed as a channel for two members** *(V5 defect 4)* |

> They were told that two of the seven things they called essential are not in release 1. **Being told is the commitment; being satisfied was never promised.** The chair's response is in `07-07` §2.

---

## 6. Velocity and forecast

| | |
|---|---|
| Committed | 139 |
| **Delivered** | **131** |
| Velocity | **43.7 points/week** — includes team ramp-up |
| Carried | 8 |

### 6.1 The forecast problem, stated at the review

| | |
|---|---|
| Release-1 demand remaining | **431 points** *(562 − 131)* |
| Weeks remaining in Phase 7 | **8** — Sprints 2, 3, 4 |
| Required velocity | **53.9 points/week** |
| Sprint 1 velocity | **43.7** |
| **Gap** | **≈ 82 points** |

**Three options were put to the Project Board on 19 October:**

| Option | Effect |
|---|---|
| **A — Extend Phase 7 by two weeks** | Go-live slips to W46. Phase 8 unaffected |
| **B — Invoke the agreed descope order** | `06-08` §6 — 13 points to item 5, then item 6 is the Board's |
| **C — Expect velocity to rise after ramp-up** | **Unverified.** Standard, and usually wrong |

**Board decision: B, plus a conditional C.** Descope to item 5 immediately; team forecasts 55 points/week from Sprint 2; **if Sprint 2 lands below 150 points, option A is taken at the Sprint 2 review and go-live slips.**

> **This is why the descope order was written in `06-08` §6 before anybody needed it.** The decision took eleven minutes, because the order, the consequence of each item, and the authority for item 6 were all already agreed. The alternative — deciding what to cut in week 27 with a CFO in the room — is how a project loses a control instead of a convenience.

---

## 7. Descope invoked

| Order | Item | Points | Lost |
|---|---|---|---|
| 1 | FR-103 user-defined reports *(US-083)* | 3 | A new management question needs a release |
| 2 | FR-102 Board-pack export *(US-082)* | 3 | Monthly retyping continues |
| 4 | FR-089 unverified-rule quarterly report *(part US-069)* | 2 | **ISS-05 tracked manually by ST-08** |
| 5 | FR-028 credential document concealment | 2 | Handled as an access-matrix matter instead |
| — | **FR-016 participant preference annotation** *(US-012 part)* | 3 | Preferences stay verbal. **Weak source — `06-09` §5.4** |
| | | **13** | |

**Item 6 — FR-017 roster pre-population, 8 points — not invoked. Reserved to the Board.**

| | |
|---|---|
| Revised release-1 demand | **549 points** |
| Delivered to date | 131 |
| Remaining | **418 over 8 weeks = 52.3/week** |

> **Four of the five descoped items are Coulds with no benefit line behind them, and one — FR-016 — was flagged in the traceability matrix as having a weak source.** `06-09` §5.4 named it as a candidate before anyone was under pressure. That is the traceability matrix doing the job it is for.

---

## 8. Risk and issue movement

| Item | Movement |
|---|---|
| **RSK-01** delivery capacity | **raised 6 → 9.** Velocity 19% below the plan in Sprint 1 |
| **RSK-02** migration data quality | held at 6. SP-04's mechanical ruleset written |
| **RSK-16** key-person dependency | **6 → 3** confirmed. Six rules now configured by ST-08, not ST-09 |
| **`ISS-09`** | **NEW.** US-074's queue design — notification failures need their own channel. Sprint 2 |
| **`FR-010a`** | **NEW.** Backdated plan recomputation. +3 points, Sprint 2 |

---

## 9. One thing worth recording

Twenty-six of twenty-eight stories were accepted and the sprint still produced two findings nobody had: **a backdated plan breaks already-validated claim lines**, and **a correct notification failure handler is useless in a shared queue.**

> Neither is a defect against a requirement. Both are requirements nobody wrote, found by a developer asking a question and by a coordinator looking at a working screen.
>
> **Five phases of analysis, 63 validation defects, and a clickable prototype did not find either.** The thing that found them was working software in front of the person who will use it — which is the entire argument for delivering in increments rather than specifying harder.
