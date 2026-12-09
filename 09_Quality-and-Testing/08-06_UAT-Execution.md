# 08-06 — UAT EXECUTION REPORT

`Project-CareLink_08-06_UAT-Execution_v1.0`
**Executed:** 18–28 January 2027 · **20 testers, 6 roles, 189 scripts**
**Owner:** ST-03 Fiona Grady · **Project present in the room: nobody**

> `[Applied knowledge: Ch 26.5 User acceptance testing · Ch 19.2 Validation by the role that will live with it · Ch 27.2 Defect triage · Ch 25.5 Benefits depend on adoption]`

---

## 1. Results

| Role | Scripts | Passed 1st run | Failed | Passed after fix | Sign-off |
|---|---|---|---|---|---|
| **UR-03 Coordinators** | 48 | 45 | **3** | 48 | ✅ |
| **UR-01/02 Support workers** | 36 | 33 | **3** | 35 | ⚠️ **Qualified** |
| **UR-05 Finance** | 44 | 42 | **2** | 43 | ⚠️ **Qualified** |
| **UR-06 Compliance** | 32 | 30 | **2** | 32 | ✅ |
| **UR-04 Management** | 18 | 18 | — | 18 | ✅ |
| **UR-07 Participants** | 11 | 10 | **1** | 10 | ⚠️ **Qualified** |
| | **189** | **178 (94.2%)** | **11** | **186 (98.4%)** | **6 of 6** |

| | |
|---|---|
| Exit target | **≥ 95% passed** |
| **First run** | **94.2% — missed** |
| **After fixes** | **98.4% — met** |
| Severity 1 from UAT | **0** |
| Severity 2 from UAT | **4 — 2 fixed, 2 accepted with workarounds** |
| Phone calls logged | **23** — §7 |

---

## 2. The four Severity 2 defects UAT found

### 2.1 `DEF-052` — the participant is not told when nobody is coming

> **The most significant UAT finding, and it is a gap in `CR-01`'s scope rather than a build defect.**

| | |
|---|---|
| Found by | **ST-05**, coordinator, script **UAT-C21**: *"Nobody is available for Margaret's Thursday shift. Mark it unfilled."* |
| Behaviour | Shift marked **Unfilled** with a reason, counted at KPI-02, **escalated to ST-03** — exactly as `FR-025` and `FR-026` specify |
| **What ST-05 said** | *"So I've told Fiona, and the system has counted it, and Margaret finds out when nobody knocks on her door."* |
| The gap | `CR-01` scoped **three** notifications: service confirmation, plan balance, plan expiry. **A shift that will not happen is not one of them** |
| Why nobody caught it | **`05-00`'s card sort offered 14 items and this was not one of them.** Rank 4 was *"who is replacing my regular worker"* — a replacement, not an absence. **Nobody asked about the case where there is no replacement** |
| Severity | **2** — a participant is left expecting a service that will not arrive |

| Disposition | |
|---|---|
| Fix | **Notification on an unfilled shift** — participant told, with the coordinator's name and number |
| Effort | **5 points** |
| **Decision** | **Built before go-live.** Board, 29 January |
| Cost | **Nil** — within the partner's remaining fixed-price allowance |
| Recorded as | **`FND-80`** · `CR-06` *(nil-cost, noted not approved)* |

> **`05-00` §7 named this limitation in advance:** *"the card sort offered 14 items chosen by the analyst. A need outside those 14 had only the storytelling exercise to surface it."*
>
> It did not surface in storytelling either. **It surfaced when a coordinator was asked to do a real piece of work and noticed who was not in the room.** The analyst's 14 items, the Advisory Group's card sort, six phases of modelling and 189 scripts — and the finding came from one person reading a screen and asking who gets told.

### 2.2 `DEF-055` — the shift list disappears at midnight

| | |
|---|---|
| Found by | A Regional support worker, **testing at 20:40 after a full shift**, script **UAT-W14**: *"You are on a sleepover. Record the overnight period."* |
| Behaviour | The *My shifts* list (`SCR-01`) filters on **device date**. At 00:00 the list rolled over — **the shift the worker was still inside disappeared from view** |
| Consequence | The worker cannot complete a capture for a shift they are currently delivering. **Workaround: wait until morning** — which is the 3.54-day latency problem, reintroduced for ~1,900 overnight shifts a year |
| Relationship to `DEF-017` | **Same root, different surface.** `DEF-017` was the service *date* derived from the wrong clock; this is the *list filter* derived from the wrong clock. **`DEF-017`'s fix corrected the record and not the view** |
| Severity | **2** |
| Fixed | 26 January. **A shift remains in *today* until it is completed or 6 hours after its scheduled end** |

> **Found because a worker tested at 8:40pm.** `08-05` §4.1 recorded that support workers could only test evenings and one Saturday, and called it the honest constraint of testing a mobile workforce.
>
> **That constraint found the defect.** A UAT run between 9am and 5pm could not have found it, and a defect affecting 1,900 overnight shifts a year would have gone live.

### 2.3 `DEF-058` — a merged participant's history was unreachable

| | |
|---|---|
| Found by | **ST-08**, script **UAT-Q07**: *"Produce the 12-month evidence set for this participant"* — one of the 52 whose duplicate records were merged at migration |
| Behaviour | `FR-108` returned the evidence attached to the **surviving** record. Services recorded against the **discarded** record id were not retrieved |
| Volume | **52 participants, 6 of them with services on both records** |
| Consequence | **An incomplete evidence set, presented as complete** — the worst shape of failure for a registration audit |
| Severity | **2** |
| Fixed | 27 January. Evidence retrieval follows merge lineage; **the merge is shown in the output with its reason and author** |

> `07-10` §2.4 recorded that `FR-005`'s merge-reason requirement prevented a serious data incident. **This is the other side of the same requirement:** merging recorded *why*, and nothing recorded that the surviving record now has two histories.
>
> **Another relationship defect** — `08-03` §7's pattern, for the fifth time. Merge was correct. Retrieval was correct. **Nobody put them beside each other.**

### 2.4 `DEF-046` — which rule version rejected this line

Carried from `08-03` §3.1; **raised by ST-09 in UAT**, script UAT-F31.

| | |
|---|---|
| Behaviour | A batch is bound to a rule version *(`FR-059`)* and the header shows it. **The line-level exception view does not** |
| What ST-09 asked | *"Which version rejected this one?"* |
| Why it is a new question | **It only becomes askable once rule versioning exists.** For six years there was one version — his memory |
| Disposition | **Accepted with a workaround.** The version is on the batch header, correct, one click away |
| Hypercare | Yes — **a control that needs a click to another screen is a control that stops being used in March** |

---

## 3. The seven Severity 3 failures

| Role | Failure | Disposition |
|---|---|---|
| Coordinator | Unfilled-shift escalation email has no link back to the shift | Fixed |
| Coordinator | The release-reason list is alphabetical, so the most common reason is fifth | Fixed — ordered by frequency |
| Support worker | The incident path was found by 6 of 8, not 8 of 8 | **Training material amended** — not a build change |
| Finance | Exception list does not retain its sort between visits | Hypercare |
| Compliance | Credential override report has no date filter | Fixed |
| Participant | **Postal notification timing — §4** | **Fixed** |
| Support worker | Progress-note prompts scroll on a 5.0" screen | Fixed |

---

## 4. The Advisory Group's finding

Three Advisory Group members tested the eleven participant scripts. **Ten passed. One failed.**

| | |
|---|---|
| Script | **UAT-P09**: *"You receive the one-week plan-expiry warning by post."* |
| Behaviour | `FR-092` triggers the warning at **six, three and one weeks** before plan end, and `FR-091` offers **post** as a channel *(V5 defect 4 — two members asked for it)* |
| **The failure** | **Australia Post takes 3 to 5 business days.** A warning generated one week out **arrives two to four days before the plan ends** |
| What the member said | *"A week's notice by post isn't a week."* |
| Severity | **3** — the six- and three-week warnings still arrive usefully |
| Fixed | 27 January. **Postal notifications generate at 8, 4 and 2 weeks**; SMS and email unchanged |

> **A channel added because two people asked for it, with a timing assumption that was correct for the other two channels and wrong for this one.**
>
> It was found because **the people who asked for post were the people who tested post.** `05-00` §6 committed to inviting the Advisory Group to UAT; this is what that invitation bought.

---

## 5. Sign-off

| Role | Signatory | Date | Qualification |
|---|---|---|---|
| **UR-03 Coordinators** | ST-04, ST-05, ST-06 | 28 Jan | — |
| **UR-01/02 Support workers** | 8 testers, collectively | 28 Jan | **"We tested this tired, in the evenings. We think it's good. Ask us again in March."** |
| **UR-05 Finance** | ST-09, ST-02 | 28 Jan | **Subject to `DEF-046`** being fixed in hypercare |
| **UR-06 Compliance** | ST-08 | 28 Jan | — |
| **UR-04 Management** | ST-01, ST-03, ST-13 | 28 Jan | — |
| **UR-07 Participants** | Advisory Group chair | 28 Jan | **Subject to the postal timing fix being verified** |
| **Business owner** | **ST-03 Fiona Grady** | **29 Jan** | Countersigned |

### 5.1 The support workers' qualification

> *"We tested this tired, in the evenings. We think it's good. Ask us again in March."*

> **That is the most useful sentence in this report.** It is an accurate statement of the evidence: eight workers, after full shifts, on 36 scripts, in an environment with masked data and no real participants.
>
> It is also a condition. `08-08` §5 carries it into gate G5 as a measured hypercare commitment — **KPI-14 and KPI-04 read weekly for the first eight weeks, with the paper withdrawal on 31 March conditional on the exception rate** *(gate G2 condition 3)*.
>
> **Forcing an unqualified signature would have produced a cleaner document and destroyed the information.** `08-05` §5.1 allowed qualified sign-off on purpose, and three of six roles used it.

---

## 6. What the failing-by-design scripts produced

> `08-05` §3.1: every role gets at least one script where the expected outcome is that the system stops them.

| Script | Result | What the tester said |
|---|---|---|
| **UAT-C12** allocate to an expired credential | ✅ **Refused**, reason stated, override available | *"It told me why. That's the bit that was missing before."* |
| **UAT-F19** submit a batch with held lines | ✅ **Refused** | *"Good. I've submitted things I shouldn't have."* |
| **UAT-W08** finish a shift without a note | ✅ **Refused** | — |
| **UAT-Q05** delete an audit entry, as administrator | ✅ **Refused** | ST-08: *"Try it as Michael."* **Also refused** |

> ST-08 asked for the test to be re-run **as ST-12's administrator account**, unprompted. `07-13` §4 had already verified it; she verified it again, herself, because it is the control she will be asked about in July 2027.
>
> **A control that the person accountable for it has personally failed to break is a different thing from a control that passed a test.**

---

## 7. The 23 logged phone calls

`08-05` §7: nobody from the project in the room; every call to the BA logged, because a call is a finding.

| Calls | Subject | Became |
|---|---|---|
| **4** | *"Where do I find…"* — the same navigation question from three coordinators and a worker | **Training material amended.** The function was in the right place and not where people looked |
| **3** | *"Is it supposed to stop me?"* — on the failing-by-design scripts | **Nothing. Correct behaviour, and the testers were right to check** |
| **2** | Could not locate the incident path | **`08-04` §6's navigation issue, second sighting.** Training |
| **1** | **ST-09: which rule version rejected this line?** | **`DEF-046`** |
| **1** | **ST-05: does Margaret get told nobody is coming?** | **`DEF-052` — the most significant finding in UAT** |
| 1 | ST-08: can I retrieve a merged participant's full history? | **`DEF-058`** |
| 11 | Environment, credentials, test data | Housekeeping |

> **Three of the four Severity 2 defects arrived as phone calls**, and all three were phrased as questions rather than as faults. A tester who finds something odd does not log a defect; they ask whether they have misunderstood.
>
> **Had the BA been sitting beside them, all 23 would have been answered in ten seconds and none would have been recorded.** `08-05` §7 predicted this and it is the clearest return on an uncomfortable process decision in the whole project.

---

## 8. One thing worth recording

189 scripts, 20 testers, and the three findings that mattered came from:

| Finding | Where it came from |
|---|---|
| **`DEF-052`** nobody tells the participant their shift is cancelled | A coordinator asking **who is not in the room** |
| **`DEF-055`** the shift list rolls over at midnight | A worker **testing at 8:40pm after a full shift** |
| **UAT-P09** a week's notice by post isn't a week | **The two people who asked for post, testing post** |

> None of the three is a defect against a requirement. **All three are requirements nobody wrote**, found by putting a real piece of work in front of the person who does it — late at night, on their own channel, in their own words.
>
> `_Phase-7-Completion-Check` §9 concluded that *analysis asks what people do; delivery finds out what happens.* **UAT is narrower again: it finds out what happens to the person the analysis did not think to ask.**
