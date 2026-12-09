# 06-10 — REQUIREMENTS VALIDATION RECORD

`Project-CareLink_06-10_Requirements-Validation_v1.0`
**Date:** 2 September 2026 · **Six sessions, 20 August – 1 September 2026**

> `[Applied knowledge: Ch 19.2 Validation versus verification · Ch 19.5 Walkthroughs and reviews · Ch 7.2–7.5 Facilitation · Ch 19.1 Testability · Ch 5.4 Pitfalls of confirmatory questioning]`

---

## 1. Verification first — what the BA checked alone

> `[Applied knowledge: Ch 19.2]` · Verification is *is the requirement well-formed*. Validation is *is it the right requirement*. The first is the analyst's job; the second belongs to the role that will live with it.

| Check | Requirements failing | Action |
|---|---|---|
| States one testable behaviour | **7** | Split into 14 |
| Unambiguous — no *fast*, *easy*, *appropriate*, *as required* | **11** | Rewritten with a number or a named condition |
| Traceable to a `BR` and a source | **2** | **FR-016 and FR-103 — weak source, retained at Could and flagged** *(`06-09` §5.4)* |
| Non-conflicting | **5** | Resolved at `06-02` §4 |
| Solution-independent | 4 | Restated as a need |
| Single priority, single verification method | 0 | — |

**29 defects found by inspection before any stakeholder saw the catalogue.**

> That is the point of verifying first. **A stakeholder asked to validate a badly-formed requirement will spend the session fixing the wording**, and never reach the question of whether the requirement is right.

---

## 2. The six validation sessions

| # | Date | Role | Scope | Format | Defects |
|---|---|---|---|---|---|
| **V1** | 20 Aug | **UR-01 / UR-02 support workers** — 6, incl. 3 Regional | EP-03 | **Hands-on walkthrough of a clickable prototype** | **9** |
| **V2** | 24 Aug | **UR-03 coordinators** — all 3 | EP-01, EP-02 | Walkthrough | 6 |
| **V3** | 26 Aug | **UR-05 finance** — ST-09, ST-02 | EP-04, EP-05 | Walkthrough + rule-by-rule | **7** |
| **V4** | 27 Aug | **UR-06 compliance** — ST-08 | EP-05, EP-08, retention | Document review + sign-off | 4 |
| **V5** | 28 Aug | **UR-07 participants** — Advisory Group, 7 | EP-06 notification content | Facilitated review | **5** |
| **V6** | 1 Sep | **ST-12** | NFRs, interfaces, migration | Technical review | 3 |
| | | | | | **34** |

**34 validation defects on top of 29 verification defects. 63 in total, on 136 requirements.**

> **That ratio is normal and worth stating.** A requirements baseline that emerges from validation unchanged was not validated — it was presented. Any review process finding zero defects is measuring compliance, not correctness.

---

## 3. V1 — support workers, hands-on · the session that mattered most

> `02-05` found the most experienced worker defended paper on speed grounds. `02-07` found 34.6% had no confidence a report registered. **Neither view would have survived a document walkthrough** — a person handed a requirements table will approve it.
>
> So V1 used a clickable prototype and a stopwatch. Six workers, three Regional, **none of whom had been involved in design** *(NFR-15's condition)*.

### 3.1 The nine defects

| # | What happened | Change |
|---|---|---|
| **1** | Two taps became **four** in practice — the shift had to be opened and the participant confirmed first | **FR-038/FR-039 criteria tightened: two taps from the shift list, not from inside the shift.** `US-030` re-estimated 8 → 13 |
| **2** | A worker completed a shift, then realised she had the wrong participant. No way back | **New: FR-051a** — completion reversible within 15 minutes without an amendment record |
| 3 | The progress note prompts were written in RCS management language | FR-044 prompts rewritten by the workers, in the session |
| 4 | *Not yet sent* was read as *failed* | FR-055 state labels rewritten: **"Saved on your phone — will send when you have signal"** |
| **5** | A Regional worker asked what happens if the shift is cancelled while she is offline | **Gap. Nothing in the baseline covered it.** New: **FR-053a** — on sync, a conflict between an offline capture and an online cancellation is surfaced to a human, never auto-resolved |
| 6 | Incident recording was three screens deep | FR-048 criteria: reachable in one action from the shift |
| 7 | Two workers on one shift could each see the other's note | FR-047 scoped to own portion only |
| 8 | Arrival tap needed confirmation — *"are you sure?"* | Removed. A mis-tap is correctable; a confirmation dialog on every arrival is 6,100 extra taps a month |
| 9 | **Stopwatch: 4.2 seconds against NFR-01's 1.5** | Prototype, not the build. **Recorded as the baseline SP-01 must beat** |

### 3.2 Defect 5 is the important one

> A Regional worker asked: *"What if the shift gets cancelled while I'm out of signal, and I've already written it up?"*
>
> **Nothing in 136 requirements covered it.** Not the use case specifications, not the sync design at `05-07` §4, not the conflict strategy — which assumed a service record is written by exactly one worker and therefore write-write conflict is structurally rare. **It is rare between two workers. It is not rare between a worker and a coordinator.**
>
> A naive implementation would let last-write-wins discard either the cancellation or the service record. `05-08` §5.4 rejected last-write-wins on safety grounds for a different reason and arrived at the same answer: **retain both, surface to a human.** FR-053a makes that explicit for this case.
>
> **The person who found it has been doing the job for eleven years and was asked to click through a prototype for forty minutes.** That is the argument for V1's format over a document review, and it is worth more than the other eight defects combined.

---

## 4. V2 to V6 — defects by session

### V2 — coordinators, 6 defects

| # | Defect | Change |
|---|---|---|
| 1 | *"Unfilled"* and *"not yet allocated"* were the same state | Separated. FR-025 covers escalated unfilled only |
| 2 | Pre-population would copy a pattern a participant had outgrown | FR-017: pattern flagged stale after 8 weeks without review |
| 3 | **The release-reason list omitted the most common real reason** — *"participant asked for someone else"* | Added, with ST-08's agreement on how it is recorded |
| 4 | The 30-day credential flag would reach ST-08 but not the coordinator doing the rostering | FR-027 extended to both |
| 5 | No way to see which shifts a specific worker had lost this week | FR-034 extended — a worker repeatedly losing shifts is a conversation, not a statistic |
| 6 | *"Instant"* in FR-033 was not a number | **Rewritten as NFR-05, one second** |

### V3 — finance, 7 defects

| # | Defect | Change |
|---|---|---|
| **1** | **`RULE-15`'s "under two hours" was wrong — the funder threshold is under *three*** | `RULE-15` corrected. **ST-09 had been applying two hours for six years.** See §5 |
| 2 | Exception resolution needed a *reason code*, not free text, to be reportable | FR-067 amended |
| 3 | A held line and a failed line looked identical in the list | FR-064 display states separated |
| 4 | The 10% halt threshold would trigger on a small batch of 30 lines | FR-070: minimum 200 lines before the proportional test applies |
| 5 | Simulation against 8 weeks misses quarterly funder patterns | FR-085: 8 weeks default, **up to 52 selectable** |
| 6 | ST-09 could propose a rule and also resolve the exception it created | **Noted, accepted.** Two staff; segregation is not available. Compensating control: FR-083 publication restricted to ST-08 |
| 7 | *"Without re-keying"* in FR-072 was untestable | Rewritten as: **zero fields re-entered on correction** |

### V4 — compliance, 4 defects · **signed**

| # | Defect | Change |
|---|---|---|
| 1 | Retention class R6 at 2 years conflicted with R1 where a notification evidences a service | R6 amended: **7 years where the notification is the only evidence of contact** |
| 2 | Deletion under R4 would orphan `AUDIT_EVENT` rows | FR-107: audit rows survive the record they describe |
| 3 | `source_verified = false` was reportable but not *alertable* | FR-089: quarterly report to ST-08, not on-demand only |
| 4 | **No requirement covered a participant's right to see what is held about them** | **New: FR-108a** — a participant's own record exportable on request, inside release 1 |

> **Defect 4 is a scope addition from a compliance review, and it was accepted without a `CR`** because it falls under FR-108's existing evidence-retrieval mechanism — the same query, a different requester. ST-08 raised it; `05-00`'s card sort had it at rank 7 and did not prioritise it. **A participant's statutory right does not wait for a card sort.**

### V5 — Advisory Group, 5 defects

| # | Defect | Change |
|---|---|---|
| 1 | Draft confirmation message named the worker in full | **First name only.** The group's own decision |
| 2 | Plan balance expressed in line-item codes | Rewritten in plain words; **NFR-17 Year 8 reading level applied** |
| 3 | Expiry warning at 6 weeks read as alarming | Rewritten: what happens next, and who to contact |
| 4 | **Two members wanted notifications by post** | FR-091: post as a channel for plan balance. **Not assumed; asked** |
| 5 | *"Who do I ring?"* was not in any message | **Every notification carries a name and a number** — FND-16's condition, made literal |

> **Defect 4 cost nothing and would have been missed by every other method.** `05-00` §7 flagged that device capability had not been surveyed; this is the consequence arriving. The assumption that a notification means SMS is the kind that survives a design review and fails two people in production.

### V6 — ST-12, 3 defects

| # | Defect | Change |
|---|---|---|
| 1 | **SP-03's premise unconfirmed** — FR-075 assumes line-level acknowledgement | **Escalated. `ISS-06`, Sprint 0.** See §6 |
| 2 | NFR-06's 3× growth sizing lacked a storage figure | Added: 3× volume at 7-year retention |
| 3 | FR-109 migration had no rollback | Added: cutover reversible for 72 hours |

---

## 5. The rule correction found in validation

`RULE-15` as catalogued at `06-06`: *two shifts of under **two** hours on the same day merge into one claim line.*

**The funder threshold is under three hours.** ST-09 checked the guidance during V3, at the BA's request, rather than confirming from memory.

| | |
|---|---|
| Effect of the error | Pairs of shifts between 2 and 3 hours were claimed as **two lines** where the funder expects **one** |
| Rejection code | **R03 duplicate line** |
| Estimated share of the 713 R03 rejections | Being quantified against the `04-11` dataset |
| Tracked as | **`ISS-07`**, ST-09 with ST-08 |

> **This is the second rule in two months found to differ from its source**, after `RULE-05` and `RULE-06` at `06-02` §3.3. Three of sixteen rules were being applied differently from how they are written down.
>
> **The pattern is consistent and it is not carelessness.** A rule learned from rejections is calibrated by feedback, and the feedback is asymmetric and slow. Six years of it produces a rule that works — mostly — and differs from the source in ways nobody can see, because nobody has read the source since.
>
> **`RULE_VERSION.source_authority` is the entire answer to this**, and this is now the third independent piece of evidence for it.

---

## 6. `ISS-06` — the validation defect that could change a requirement

ST-12 asked the question the BA should have asked in Phase 5:

> *"FR-075 says the alert must name the specific unacknowledged lines. Does the funder's acknowledgement actually identify lines individually, or does it just return a count?"*

| | |
|---|---|
| **Status** | **Unknown.** `06-06` located the 500-line limit in the interface specification on 31 July. Line-level acknowledgement was not checked |
| If line-level **is** available | FR-074 and FR-075 build as written |
| If **only a count** is available | **FR-075 cannot be built as specified.** The control degrades to a count comparison — still detects truncation, cannot name what was lost |
| Resolution | **SP-03, Sprint 0** |
| Tracked as | **`ISS-06`**, ST-12 with ST-09 |

> **The requirement carrying 100% of revenue rests on an unverified assumption about an external interface.** It was written in Phase 5, it passed verification, it passed the traceability check, and it took a technical reviewer asking a blunt question to expose it.
>
> **A count comparison is weaker and still worth having** — the As-Is had nothing, which is why FND-51's history is unrecoverable. The baseline goes to gate G3 with FR-075 **conditional on SP-03**, stated as such, rather than with a confident requirement nobody has tested against the funder.

---

## 7. Changes arising from validation

| Change | Type | Effect on baseline |
|---|---|---|
| **FR-051a** reversible completion, 15 min | New | +3 points, Sprint 2 |
| **FR-053a** offline-cancellation conflict to a human | **New — gap** | **+5 points, Sprint 2** |
| **FR-108a** participant's own record on request | New — compliance | +3 points, Sprint 4 |
| `RULE-15` threshold corrected 2 → 3 hours | **Correction** | None to effort; `ISS-07` raised |
| FR-033 restated as **NFR-05** | Reclassification | NFR count 18 → 19 |
| 11 requirements reworded for ambiguity | Clarification | None |
| 7 requirements split into 14 | Clarification | None to scope |
| FR-075 made **conditional on SP-03** | **Risk disclosure** | **Flagged at gate G3** |

**Revised totals: `FR` 121 · `NFR` 19 · release-1 effort 520 points.**

> **Three new requirements and one correction, from six sessions.** Two of the three were gaps nobody had found in five phases, and both were found by the person who would have hit them first — a Regional support worker and a compliance officer.

---

## 8. Sign-offs

| Role | Signatory | Date | Qualification |
|---|---|---|---|
| UR-01 / UR-02 support workers | 6 attendees, collectively | 20 Aug | **"Subject to the capture being as fast as promised"** |
| UR-03 coordinators | ST-04, ST-05, ST-06 | 24 Aug | — |
| UR-05 finance | ST-09, ST-02 | 26 Aug | **Subject to `ISS-07` quantification** |
| UR-06 compliance | **ST-08** | 27 Aug | Retention classes signed |
| UR-07 participants | Advisory Group chair | 28 Aug | **Subject to notification content review before Sprint 1 ends** |
| Technical | **ST-12** | 1 Sep | **Subject to `ISS-06` resolution in Sprint 0** |
| Business owner | **ST-03** | 2 Sep | — |

> **Three of seven sign-offs are qualified, and each qualification is a real condition with an owner and a date.** An unqualified sign-off from six support workers who have just been told their work will be measured would have told us nothing.
>
> The workers' qualification — *"subject to the capture being as fast as promised"* — is the honest version of FND-22, and it is now a condition on the baseline rather than a risk on a register.
