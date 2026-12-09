# 07-07 — SPRINT REVIEW AND DEMONSTRATION RECORD

`Project-CareLink_07-07_Sprint-Reviews_v1.0`
**Four reviews, 16 October – 11 December 2026**

> `[Applied knowledge: Ch 22.4 The sprint review as validation · Ch 19.2 Validation by the person who will live with it · Ch 7.5 Closing a facilitated session]`

---

## 1. What a sprint review is for on this project

Not a progress report. **The sprint review is the fourth and last opportunity to find that a requirement was right and the thing built from it was wrong** — after verification, walkthrough validation, and the wireframe sessions.

It caught three things the first three did not.

| Review | Stories | Accepted | Rejected or split |
|---|---|---|---|
| Sprint 1 · 16 Oct | 28 | 26 | **1 rejected, 1 split** |
| Sprint 2 · 6 Nov | 28 | 26 | 2 carried, 0 rejected |
| Sprint 3 · 27 Nov | 28 | 26 | 2 carried, 0 rejected |
| Sprint 4 · 11 Dec | 19 | **19** | None |
| | **103** | **97** | |

---

## 2. The three findings the reviews produced

### 2.1 US-074 — a correct implementation of a wrong requirement

**Rejected by ST-05 at the Sprint 1 review.** A failed notification raised a task in the coordinator's undifferentiated queue.

> *"On a Monday I have forty things in there. A message that didn't reach a family about a plan running out is not the same as a stale address."*

FR-094 said *"raise a human-visible action"*. The implementation met it. **A task in a queue of forty is human-visible and operationally invisible.**

**Rebuilt in Sprint 2:** failed notifications get their own banner; a failed **plan-expiry** notification escalates to ST-03 at 24 hours — the one whose silence costs AUD 486,023 a year.

### 2.2 US-025 — tested by the person whose workaround it removes

At the Sprint 2 review ST-04 was asked to change a shift **without recording it**, by any route she could find. She tried four — closing the panel mid-change, browser back, assigning without a reason, letting the screen time out.

**All four left the shift in its original state or in a recorded released state.**

> **FR-032 verified by a coordinator with eleven years of workarounds, which is a better test than the automated one that also passed.** RC-02 is closed in the component where it lived.

### 2.3 ST-09 at the Sprint 3 demo

Shown an exception list of 26 items where he used to work 920 lines by hand:

> *"Twenty-six. I can do twenty-six properly. Nine hundred I was doing from memory and hoping."*

> **IMP-P04 landing as `03-03` hoped.** The demo is where ST-09 saw his role change as a reduction in what he carries rather than a reduction in what he is for — and that is a different conversation from the one a change-management plan can have.

---

## 3. Attendance — who actually came

| Role | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| ST-03 Service Delivery Manager | ✅ | ✅ | ✅ | ✅ |
| Coordinators ST-04/05/06 | 3 | 3 | 2 | 3 |
| **Support workers** | **2** | **5** | 2 | **4** |
| ST-09 Finance | ✅ | ✅ | ✅ | ✅ |
| ST-08 Quality & Compliance | ✅ | ✅ | ✅ | ✅ |
| ST-02 CFO | — | ✅ | ✅ | ✅ |
| ST-12 IT | ✅ | ✅ | ✅ | ✅ |
| **Advisory Group** | — | — | **2** | **2** |

> **Support worker attendance is the number that matters and it took effort.** Workers are in participants' homes during business hours; a review scheduled for a Friday afternoon in the office excludes the role that carries 42% of the benefit.
>
> Sprints 2 and 4 were reviewed at **4:30pm with travel paid**, which is why five and four attended. Sprint 3's two were the cost of scheduling it at 2pm.

---

## 4. Decisions taken at reviews

| Review | Decision | Authority |
|---|---|---|
| S1 | US-074 rejected, rebuilt | ST-05, business owner's delegate |
| S1 | **Descope order invoked to item 5** | Project Board, 19 Oct |
| S2 | **Phase 7 not extended — 158 points above the 150 threshold** | Project Board |
| S2 | **Paper withdrawal 31 March 2027**, conditional on exception rate < 2% for 4 weeks | ST-03 — **gate G2 condition 3** |
| S2 | `CR-04` power banks, AUD 1,480 | Project Board |
| S3 | `ISS-04` voluntary disclosure lodged | ST-02 with ST-08 |
| S4 | **Release 1 accepted as complete for gate G4** | ST-03 |

---

## 5. What the Advisory Group said at Sprint 3

Two members attended and were shown the three notification types working against test data.

> *"I'd have known. That's the whole of it — I'd have known."*
> — on the plan-expiry warning

> *"You said two of the things we picked aren't in this one. You've said it twice now. I'd rather that than find out."*
> — the chair, on ranks 3 and 4

> **The second one is the `05-00` §6 commitment being measured by the people it was made to.** The commitment was never that they would get what they asked for; it was that they would be told the outcome. Being told twice, in plain terms, is what the chair is registering.

---

## 6. One thing worth recording

Four reviews, 103 stories, **one rejection.**

> A 1% rejection rate could mean the requirements were excellent or that nobody was looking hard. The evidence for the first is that the one rejection came from a coordinator looking at a working screen and saying something no document review had said in nine months — and that the Sprint 2 review included a deliberate attempt by a user to break the system's central control.
>
> **A review where nobody tries to break anything is a demonstration, not a validation.** The difference is whether you ask *"does this work?"* or *"can you make this fail?"*
