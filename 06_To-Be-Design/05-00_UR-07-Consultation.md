# 05-00 — PARTICIPANT ADVISORY GROUP CONSULTATION

`Project-CareLink_05-00_UR-07-Consultation_v1.0`
**Date:** 2 July 2026 · **Closes:** the gate G3 condition declared at `02-12` §9
**Attending:** 7 Advisory Group members, 2 family carers, BA, ST-03

> `[Applied knowledge: Ch 5.1 Focus groups · Ch 7.2–7.5 The four stages of facilitation · Ch 8.1 User role analysis · Ch 5.4 Common pitfalls of qualitative research]`

---

## 1. Why this session exists

`02-12` §9 declared a scope gap in the gate G1 document rather than hiding it:

> *"Participants and families were consulted about how their enquiries are handled. They were never asked what they want to be able to see about their own support. This was raised by ST-10 at the workshop, in the open slot deliberately scheduled for what the agenda had missed. **The analyst did not find it.**"*

The gap did not block gate G1 — no root cause depended on it. It blocks **gate G3**, because baselining participant-facing requirements without having asked participants is how a project builds the wrong thing confidently.

**Complication.** The participant self-service channel was descoped to release 2 at gate G2 (DEC-05). This session was still held, for two reasons: the descope must be explained to the people it affects, and a consultation cancelled because the feature was cut teaches the Advisory Group that consultation is contingent on convenience.

---

## 2. Method

| Element | Choice | Why |
|---|---|---|
| Format | 90-minute facilitated session, in person, at the Metro South office | Two members have mobility needs that make video difficult |
| Facilitator | BA | Not an RCS manager — the same reasoning as the `02-05` focus group |
| Opening | **The descope stated first, plainly** | Starting with a question about a feature that has been deferred would have been dishonest |
| Core exercise | Card sort — 14 candidate information items, sorted into *essential / useful / not needed* | Private sort before discussion, per the `02-01` §6.2 bias controls |
| Second exercise | *"Tell me about a time you needed to know something and couldn't find out"* | Storytelling, for the exception cases |
| Accessibility | Large-print cards; one member supported by a carer; session recorded with consent | — |

---

## 3. What was found

### 3.1 The card sort

14 items, 9 participants sorting. **Essential** = placed essential by 6 or more.

| Rank | Information item | Essential | Release |
|---|---|---|---|
| **1** | **Confirmation that a service actually happened** | **9 of 9** | **Release 1 — see §4** |
| **2** | **How much of my plan budget is left** | **8 of 9** | **Release 1 — see §4** |
| 3 | Who is coming tomorrow, and when | 7 of 9 | Release 2 |
| 4 | Who is replacing my regular worker | 7 of 9 | Release 2 |
| 5 | When my plan ends | **6 of 9** | **Release 1 — see §4** |
| 6 | How to change or cancel a booking | 5 of 9 | Release 2 |
| 7 | What was recorded about my support | 4 of 9 | Release 2 |
| 8–14 | Worker qualifications, service history export, feedback form, etc. | ≤ 3 | Not prioritised |

### 3.2 The finding nobody expected

Items 1, 2 and 5 are the top three, and **none of them needs a participant-facing channel.**

| Item | What the participant actually asked for |
|---|---|
| *"Confirmation that a service actually happened"* | Not a portal. **A text message after the shift** |
| *"How much of my plan budget is left"* | Not a dashboard. **A figure, monthly, however it arrives** |
| *"When my plan ends"* | **A reminder, six weeks out**, to them and to RCS at the same time |

> **FND-75.** The three highest-priority participant information needs are satisfied by **outbound notification**, not by a self-service channel. The descoped feature was a portal; what participants asked for is a message.
>
> This reverses the assumption behind the descope. DEC-05 deferred PP-07 on the basis that it was workshop rank 6 of 6 and carried no registration exposure. **That reasoning holds for the portal and not for the notification.**

### 3.3 Why this matters more than it looks

Item 5 — *"when my plan ends"* — is **GAP C** from the service blueprint, arriving from the participant's side.

| | |
|---|---|
| GAP C, from RCS's side *(`04-07` §3)* | 1,037 R01 rejections a year, AUD 486,023 of claim value |
| GAP C, from the participant's side | *"I didn't know it had run out until they said the visit wasn't covered"* |
| What closes it | Plan expiry visible before it causes a failure |

> **The same intervention closes the single largest rejection category and the participant's third-highest information need.** `04-07` §6 already recommended moving GAP C into Sprint 1 on financial grounds alone. This consultation gives it a second, independent justification.

### 3.4 The storytelling exercise

Three accounts, each a different shape of the same gap.

> *"I rang on the Tuesday to ask if anyone had been on the Monday, because Mum couldn't remember. They said they'd check and ring me back. They rang back Thursday."*

The record did not exist on Tuesday. Mean latency 3.54 days — the family experienced FND-04 directly, from the other side.

> *"Nobody tells you anything until something goes wrong. Then everybody rings."*

The absence of conversation C13 *(`04-06` §4)*, described by somebody who has never seen a conversation diagram.

> *"I didn't know it had run out until they said the visit wasn't covered. I'd have chased the renewal myself if I'd known — I'm the one with the most reason to."*

> **FND-76.** Participants and families are **willing and motivated to prevent plan-expiry failures** and are currently the only party not told. The person with the strongest incentive to act is the one kept uninformed.

---

## 4. Recommendation — a scope change, raised through the change process

> This is a scope **increase** against a baseline the Board approved five weeks ago. It goes through `CR-01`, not through a quiet addition.

| | |
|---|---|
| **CR-01** | Add outbound notification for three items — service confirmation, plan balance, plan expiry warning — to **release 1** |
| Not added | The self-service portal. **Remains deferred to release 2** |
| Estimated cost | **AUD 11,400** — notification only, no portal, no authentication, no participant login |
| Funding | Within the AUD 24,107 of headroom created by the DEC-05 descope |
| Benefit | Plan-expiry warning alone addresses rejection code R01 — 1,037 claims, AUD 486,023 of claim value a year |
| Risk | **Reduces RSK-14.** FND-16's condition — a human reachable at every point — is satisfied trivially: a notification is not a substitute for a person |
| Decision authority | Project Board — under the AUD 25,000 delegation at `00-02` §3 |

> **The honest framing for the Board.** The analyst did not ask participants what they wanted at Phase 2. ST-10 raised it; the gap was declared in the gate G1 document; and asking the question five weeks after the descope produced a cheaper and better-targeted answer than the feature that was cut.
>
> **The descope was correct and the thing descoped was the wrong thing.** Both statements are true.

---

## 5. Gate G3 condition — closed

| Condition | Status |
|---|---|
| *"UR-07 participant consultation held before requirements are baselined"* | ✅ **Closed, 2 July 2026** |

### 5.1 UR-07 profile updated

| Attribute | Before *(`02-11`)* | After this session |
|---|---|---|
| Evidence base | One Advisory Group representative, 300 coded calls | **9 participants and carers, card sort plus storytelling** |
| Device and digital capability | **Unknown — not surveyed** | Mixed and not a constraint: all three priority needs work by SMS or post |
| Primary need | Assumed: self-service lookup | **Outbound notification, not lookup** |
| Hard constraint | A human reachable at every point | **Unchanged and reconfirmed** |

---

## 6. Commitments made in the room

| Commitment | By | Status |
|---|---|---|
| Written summary circulated to all nine attendees for correction | 9 Jul 2026 | ✅ Done; one correction incorporated |
| **The descope explained, and the CR-01 outcome reported back** | After the Project Board decision | Scheduled |
| Advisory Group invited to UAT for the notification feature | Phase 8 | Scheduled |
| Release 2 scope shaped with the Advisory Group, not presented to them | Release 2 planning | Committed |

> The second commitment is the one that matters. A consultation that produces a recommendation and never reports the outcome is worse than no consultation, because it teaches the group that being asked means nothing.

---

## 7. Method limitations

1. **n = 9**, self-selected from an Advisory Group that already engages with RCS. Participants who do not engage are not represented, and they are plausibly the ones least well served.
2. **No participant with high support needs attended directly** — two were represented by family carers. The carer's view and the participant's view are not identical, and this session cannot distinguish them.
3. **The card sort offered 14 items chosen by the analyst.** A need outside those 14 had only the storytelling exercise to surface it. One did — item 5's framing as a *shared* reminder rather than a notification came from the storytelling, not the cards.
4. **This was one session, five weeks after a descope decision.** Had it been held before gate G2, as `02-12` §9 implicitly should have scheduled it, CR-01 would have been part of the original Business Case rather than a change against it.
