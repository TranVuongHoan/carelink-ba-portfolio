# 05-08 — AI USAGE LOG AND RESPONSIBLE AI APPENDIX

`Project-CareLink_05-08_AI-Usage-Log_v1.0`
**Date:** 24 July 2026 · **Accountable:** Lead Business Analyst · **Reviewed:** ST-08 Sandra Kovac (privacy), ST-12 Michael Chen (technical)

> `[Applied knowledge: Ch 37.1 Where AI helps the Business Analyst · Ch 37.2 Prompting for analysis work · Ch 37.3 What AI cannot do in business analysis · Ch 38.1 Responsible AI principles · Ch 38.2 Data protection when using AI tools]`

---

## 1. Why this document exists

AI assistance was used on this project. Three reasons to log it rather than leave it implicit:

1. **Accountability.** An AI-drafted deliverable with no record of what was verified is a deliverable with no author. The signature on `05-07` is a person's, and this log is what makes that signature meaningful.
2. **Data protection.** RCS holds sensitive participant information. What was *not* sent to an AI tool is as important as what was, and ST-08 needs to be able to check it.
3. **Honesty about where it helped.** AI was useful in some places and actively unhelpful in others, and a log that only records the successes teaches nothing.

---

## 2. Data protection rules applied

Agreed with ST-08 before any use.

| Rule | Applied |
|---|---|
| **No participant data**, identifiable or not, in any prompt | ✅ No exception |
| **No staff names.** Stakeholder codes only — ST-03, not Fiona Grady | ✅ |
| **No real financial figures** where they could identify RCS | ⚠️ **One exception — §5.1** |
| Prompts phrased against the **generic sector**, not the named client | ✅ |
| **No file uploads** of project documents | ✅ |
| Outputs treated as **draft input**, never as deliverable content | ✅ |
| Every AI-assisted section **verified against a primary source** before issue | ✅ Logged below |

> **An AI tool is an external data processor.** That is the whole of the rule. Pasting a participant's plan details into a prompt to ask for help wording a requirement is a disclosure, and the fact that it was convenient does not make it anything else.

---

## 3. Where AI was used

| # | Task | Deliverable | Value | Verification |
|---|---|---|---|---|
| **AI-01** | Draft logical component decomposition for a case-management platform in the disability sector | `05-07` §2–3 | **High** — saved ~4 hours of blank-page time | Every component checked against the 21 use cases. **3 added, 2 removed** |
| **AI-02** | Generate a candidate NFR checklist for offline-first field applications | `05-07` §5 | **Medium** — a useful completeness check | 11 of 19 kept; **8 rejected as not derived from our baseline** |
| **AI-03** | Review the use case diagram for include/extend misuse | `05-04` §3 | **High** — caught a real error | **1 genuine correction — see §4.1** |
| **AI-04** | Suggest sync-conflict strategies for intermittently connected mobile clients | `05-07` §4 | **High** — surfaced idempotency framing | Checked against ST-12's judgement; **one suggestion rejected as unsafe** |
| **AI-05** | Rephrase 14 acceptance criteria for testability | `05-05` | **Medium** | All 14 re-checked against their source finding; 9 improved, 5 reverted |
| **AI-06** | Summarise common BPMN To-Be anti-patterns | `05-01` | Low | Already known. **No change made** |
| **AI-07** | Draft migration defect categories | `05-06` §8 | **Low — misleading** | **Rejected. See §5.2** |

---

## 4. What AI genuinely contributed

### 4.1 AI-03 — a real correction

The first draft of `05-04` modelled **UC-09 Record incident** as `«include»` from UC-07.

The review flagged it: an include is unconditional, so modelling it that way requires an incident record on every shift. **The flag was correct**, and the model was changed to `«extend»` at a defined extension point.

> Worth being precise about why this was useful. It is a **rule-application** check — does this UML construct match its definition — and that is a class of error a human reviewer misses through familiarity and a model catches reliably.
>
> It is not analysis. The tool did not know that incidents are safety-relevant, that FND-71 found them on paper only, or that the extension point has to sit *inside* the shift rather than after it. **It caught a notation error; the design judgement around it was not its contribution.**

### 4.2 AI-04 — the idempotency framing

Asked for sync-conflict strategies, the output named idempotent upload keyed on a client-generated id. ST-12 confirmed it as the right mechanism and it became `05-07` §4.

> The honest account: the risk of duplicate records from retries was already on the register as RSK-11. **The contribution was the specific mechanism, not the recognition of the risk.** That is a fair description of where AI helped most on this project — naming a known solution to an already-identified problem.

### 4.3 AI-01 — the blank page

Component decomposition is a task where a reasonable first draft is worth real time, and reviewing a draft is faster than starting empty. Four hours saved, with three components added and two removed on review.

The two removed were a *"participant portal service"* — descoped at DEC-05, which the tool could not know — and a *"workforce optimisation engine"*, which is exactly the automation `05-03` §4 deliberately excludes.

> **Both removals are the same failure.** The tool proposed what a system of this kind usually has. It could not know what this organisation decided, and the second one would have removed a capability the coordinators have.

---

## 5. What was rejected, and why

### 5.1 The one data-protection exception

Drafting `05-07` §5 capacity figures, the prompt included **78,000 shifts and 48,000 claim lines a year** — real RCS volumes, with no client name, no participant data and no financial values.

| | |
|---|---|
| **Assessment** | Non-identifying operational volumes for an unnamed mid-size provider |
| **Raised with** | ST-08, same day, before the output was used |
| **ST-08's decision** | Acceptable. Not identifying |
| **Recorded here because** | **The judgement was the analyst's and it should be auditable.** A rule applied with one exception and no record is a rule nobody can check |

> This is the kind of thing that normally goes unrecorded because it felt obviously fine. Logging it is the point — the next analyst can see where the line was drawn and disagree.

### 5.2 AI-07 — rejected outright

Asked to draft migration defect categories, the output produced a clean, plausible, standard taxonomy: duplicates, incomplete records, format inconsistency, orphaned references, stale data.

**It was rejected.** `04-10` had already profiled the actual data and found the specific defects: 218 conflicting participants, 94 plan-date disagreements, 38 funding-reference disagreements, 45 duplicate participants across 51 rows, 11,007 missing timesheets, 3 untraceable rules.

> **The generic taxonomy is not wrong. It is worse than wrong — it is plausible.** A migration plan built on it would look complete, would pass review, and would have missed every number that matters.
>
> This is the clearest lesson in this log. **AI is strong on what problems of this kind usually look like, and silent on what this organisation's data actually contains.** Accepting the taxonomy would have replaced six weeks of investigation with a list anyone could have written without leaving their desk — and `02-01` committed 38.6% of investigation effort specifically to avoid that.

### 5.3 AI-02 — eight NFRs rejected

Eight of nineteen suggested NFRs were dropped: standard availability tiers, generic response-time targets, a browser support matrix, and similar.

> Not because they were wrong, but because **they were not derived from our baseline.** `05-07` §5's 1.5-second target exists because FND-22 found paper is faster at the moment of use. A generic *"page loads under 2 seconds"* has no finding behind it, and an NFR with no source cannot be defended when someone proposes relaxing it to save money.
>
> **An unsourced requirement is the first one cut.**

### 5.4 One suggestion rejected as unsafe

AI-04 also suggested *last-write-wins* for sync conflicts.

**Rejected.** On a service record, last-write-wins silently discards evidence of a delivered service — in a sector where that record is a registration obligation. `05-07` §4 retains both versions and routes them to a human.

> A defensible default in many systems. **Wrong here, for a domain reason the tool had no way to know.**

---

## 6. Where AI was deliberately not used

| Not used for | Why |
|---|---|
| **Analysing interview or focus group transcripts** | Participant and staff data. Prohibited by §2 — and the dissenting views at `02-05` §5 were valuable precisely because the facilitator noticed hesitation in the room |
| **Writing the Business Case** | `03-05` carries an investment recommendation. **Accountability cannot be delegated to a tool** |
| **Deciding the option** | `03-02` weighting is a judgement about what RCS values. A model would optimise a number nobody agreed to |
| **Root cause analysis** | `02-09` depends on knowing which of four plausible causes the evidence actually supports. AI generates plausible causes well — which is the problem |
| **Any participant-facing content** | ST-08 and the Advisory Group have not consented to it, and nobody asked them |
| **Stakeholder assessment** | Writing an AI characterisation of a named colleague's influence and attitude is not something to put in a file |

> **The pattern is consistent.** AI was used where the task is *apply a known pattern or check a rule*, and not used where the task is *judge what this evidence supports* or *take accountability for a recommendation*.
>
> The second category is most of business analysis.

---

## 7. Responsible AI — principles applied

> `[Applied knowledge: Ch 38.1]`

| Principle | How it was honoured | Where it was tested |
|---|---|---|
| **Accountability** | Every AI-assisted section has a named human author and a logged verification. `05-07` is signed by ST-12 | §3 |
| **Transparency** | This log exists, and `05-07` §0 declares the assistance on the document itself | — |
| **Data minimisation** | No participant data, no staff names, no uploads. One logged exception | §2, §5.1 |
| **Human oversight** | Nothing reached a deliverable unverified. **Three rejections and one unsafe suggestion caught** | §5 |
| **Fairness** | No AI involvement in any decision affecting an individual — not allocation, not eligibility, not assessment | §6 |
| **Contestability** | A participant can ask why a decision was made and get a human answer, because **no decision about a participant was AI-made** | §6 |

### 7.1 The principle that mattered most

**Human oversight**, and not as a formality. Four things were caught on review:

| Caught | Consequence if accepted |
|---|---|
| A generic migration taxonomy | Would have missed all six real defect classes, including the 11,007 |
| A "participant portal service" component | Would have reintroduced descoped scope into the architecture |
| A "workforce optimisation engine" | Would have automated away a coordinator capability the project deliberately protects |
| Last-write-wins sync | Would have **silently destroyed registration evidence** |

> Three of the four would have passed a casual review, because all three were plausible and well-formed. **The fourth would have caused a regulatory failure.**
>
> That is the argument for verification against primary sources rather than against plausibility — and it is the same argument `02-01` §4 made about the evidence standard, arriving from a different direction.

---

## 8. Effort and honest assessment

| | Hours |
|---|---|
| AI-assisted drafting | **~6** |
| **Verification of AI output** | **~4** |
| Net saving against drafting from scratch | **~5 hours**, against 11 days of Phase 5 effort — **~6%** |

### 8.1 What this is worth

**~6% of one phase.** Not transformative, and worth stating plainly against the claims made for these tools.

Where it was genuinely good:

- **Blank-page drafting** on a structure that follows a known pattern — AI-01.
- **Rule-application checking** — AI-03 caught a real UML error.
- **Naming a known mechanism** for an already-identified risk — AI-04.

Where it was useless or harmful:

- **Anything requiring knowledge of this organisation.** AI-07 produced a plausible wrong answer, which is worse than no answer.
- **Anything requiring a judgement about what evidence supports.**
- **Anything carrying accountability.**

> **The verification cost is two-thirds of the drafting cost**, and that ratio is the real finding. AI assistance on analysis work is not free — it converts drafting time into reviewing time, which is a good trade on patterned work and a bad one on anything that needs to be right about a specific organisation.
>
> `02-01` committed 38.6% of investigation effort to support workers and participants because the evidence standard demanded it. **No tool shortens that part**, and the one time AI offered to — AI-07 — the output was confident, well-structured and would have thrown away the entire investigation.
