# 03-06 — BUSINESS CASE PRESENTATION

`Project-CareLink_03-06_Business-Case-Presentation_v1.0`
**Board meeting, 29 May 2026 · Gate G2 · 25 minutes presenting, 20 minutes questions**
**Presented by:** ST-01 Dr Helen Marsden (slides 1, 12) · Lead Business Analyst (slides 2–11)

> `[Applied knowledge: Ch 15.8 The business case document · Ch 9.1 Why Business Analysts need visualisation · Ch 7.3 Opening a session · Ch 3.6 CSFs and KPIs]`

---

## Design principles for this pack

| Principle | Application |
|---|---|
| **One message per slide** | Twelve slides, twelve messages. If a slide needs two sentences to summarise, it is two slides |
| **The Board has read the papers** | The business case went out 22 May. This is not a reading of it. It is the argument and the decision |
| **Lead with viability, not efficiency** | The Phase 2 recommendation was explicit. An efficiency pitch invites a cost debate; a viability pitch invites a decision |
| **Name the weaknesses before the Board finds them** | Slide 10 exists for this. A business case that presents no downside is not believed |
| **No technology before slide 7** | The first six slides must stand without naming a platform, or the Board is being asked to approve a product rather than a decision |

---

## SLIDE 1 — Why we are here
**Presented by ST-01 · 90 seconds**

> **We grew 21% and lost half our margin doing it. This is a decision about whether we can keep operating the way we do.**

| | FY2024 | FY2026 |
|---|---|---|
| Revenue | 18.2 m | **22.1 m** |
| Surplus margin | 3.4% | **1.5%** |
| Administrative headcount | 22 | **33** |

**Speaker note.** Three sentences, then hand over. A long sponsor opening turns a working session into an audience, and the room never recovers.

---

## SLIDE 2 — What we did
**45 seconds**

> **Five weeks. Eight methods. Everything in this pack is measured, not estimated.**

| | |
|---|---|
| 420 | randomised work observations |
| 194 | service records audited |
| 4,320 | claim rejections analysed |
| 400 | participant records matched across four systems |
| 104 | survey responses — 87% of the workforce |
| 11 | interviews, one workshop, 16 people in the room |

**Speaker note.** This slide buys the credibility for everything after it. Do not linger — the point is that the numbers are not opinions.

---

## SLIDE 3 — What is actually wrong
**2 minutes**

> **Four systems hold the same information. None of them is in charge. Nobody can say what was scheduled, what changed, or what was delivered.**

```mermaid
flowchart LR
    R["Rostering<br/>spreadsheet"] --- X(("?"))
    O["Outlook<br/>contacts"] --- X
    P["Paper<br/>files"] --- X
    M["Accounting<br/>system"] --- X
    X --> C(["54.5% of participants<br/>have conflicting information<br/>94 disagree on plan end date"])

    classDef s fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef q fill:#FBF0E2,stroke:#A2461C,stroke-width:2px,color:#12202A
    classDef o fill:#F7E3E3,stroke:#8B2F2F,stroke-width:2px,color:#12202A
    class R,O,P,M s
    class X q
    class C o
```

**Speaker note.** This is the whole diagnosis. If the Board takes one slide away, it is this one.

---

## SLIDE 4 — What it costs
**2 minutes**

> **AUD 427,797 a year that we can measure. Our surplus is AUD 331,000.**

| | AUD/year |
|---|---|
| Coordinators re-keying, chasing, rebuilding | 73,626 |
| Coordinators reading information aloud to workers who cannot see it | 47,455 |
| Support workers writing up records a second time | 111,211 |
| Claims rejected and reworked | 179,888 |
| Assembling audit evidence by hand | 7,888 |
| Handling calls that ask what we already know | 16,139 |
| Less double-counting we identified | (8,400) |
| **Total verified** | **427,797** |

**Speaker note.** Be ready for *"is this number reliable?"* Answer: it is lower than our Phase 1 estimate on two lines and higher on two others, we removed AUD 8,400 of double-counting that the CFO identified, and **we excluded AUD 165,200 we could not independently verify.**

---

## SLIDE 5 — The part that is not about money
**2 minutes**

> **We cannot prove who delivered which service. The audit is in July 2027.**

| | |
|---|---|
| Evidence locations for one audit request | **6, four of them paper** |
| Staff hours to assemble it | **68** |
| Delivered services with no signed record | **11,007 — 15%** |
| What we use to prove delivery | **saved copies of a spreadsheet that is unreliable after Wednesday** |
| Expired credentials found in a personal spreadsheet | **24** |

**Speaker note.** Pause here. This is the slide that changes the decision from *should we invest* to *can we afford not to*. Registration is 100% of revenue.

---

## SLIDE 6 — Doing nothing has a price
**90 seconds**

> **Administrative growth alone consumes this year's surplus during FY2027.**

| | FY2026 | FY2027 | FY2028 |
|---|---|---|---|
| Administration cost | 3.38 m | **3.96 m** | **4.63 m** |
| Surplus available | 331,000 | **(244,000)** | **(916,000)** |

**Speaker note.** Do-nothing is not the safe option. It is the option with a known cost arriving inside eighteen months.

---

## SLIDE 7 — What we considered
**2 minutes** · *first mention of any solution*

> **Six options. Two failed a single test: does it fix the thing everything else depends on?**

| Option | Outcome |
|---|---|
| Do nothing | Baseline — slide 6 |
| Do minimum: document the rules, validate in Excel | **Rejected.** Fixes the rules against four systems that still disagree. Our fallback if this case is declined |
| Buy sector-specific software | Appraised — 4.00 |
| **Configure on what we already own** | **Recommended — 4.50** |
| Build bespoke | Appraised — 3.65 |
| Outsource claims | **Rejected.** Exports the key-person risk rather than closing it |

**Speaker note.** Expect *"why not just buy a product?"* — slide 8 answers it.

---

## SLIDE 8 — Why this option
**2 minutes**

> **The recommended option wins on every weighting we tested, including the one that weights cost hardest.**

| Weighting | Buy product | **Recommended** | Bespoke |
|---|---|---|---|
| Workshop priorities | 4.00 | **4.50** | 3.65 |
| Cost-dominant | 3.60 | **3.90** | 3.05 |
| Compliance-dominant | 4.33 | **4.73** | 4.50 |
| Five-year total cost | 3.40 | **4.35** | 3.20 |

> **The decisive difference is not the score. Buying a product has a 10% chance of not fitting how we work — and we cannot test that before committing. Our option's main risk is whether people adopt it, and we will see that from Sprint 2.**

**Speaker note.** Ongoing cost: AUD 37,800 a year for the recommendation against AUD 62,000 for the product. That gap recurs forever.

---

## SLIDE 9 — The numbers
**2 minutes**

| | |
|---|---|
| Investment | **AUD 495,893** |
| Annual benefit at run rate | **AUD 267,065** |
| 5-year NPV | **+AUD 332,642** |
| Benefit–cost ratio | **1.67** |
| Payback from go-live | **2.6 years** |
| Ongoing cost | AUD 37,800/year |

**Sensitivity**

| Scenario | NPV |
|---|---|
| Base | +332,642 |
| Benefits 25% below plan | +125,500 |
| Costs +15%, benefits −15% | +41,300 |
| **Adoption below 70%** | **−185,000** |

**Speaker note.** The case survives a 40% benefits shortfall. It fails if adoption fails. That is one identifiable failure mode, and slide 10 names it.

---

## SLIDE 10 — What we are asking you to accept
**2 minutes**

> **Five things this Board should know before approving.**

| | |
|---|---|
| **1** | **The case fails if adoption fails.** If paper survives alongside the new way, people do both, and it collapses. 22 of 96 workers predicted this exact failure |
| **2** | We take on a platform we have never run, with **one IT person** |
| **3** | **We own the response when the funder changes the rules.** A vendor would have carried that |
| **4** | Cash reserves fall to **39 days**, below the 45-day guideline, for the duration |
| **5** | We left **AUD 165,200** of plausible benefit out of the case because we could not verify it |

**Speaker note.** Say all five. A business case with no downside is not believed, and the Board will find these anyway.

---

## SLIDE 11 — Conditions we recommend attaching
**90 seconds**

> **Seven conditions. Six of them cost nothing but attention.**

| | Condition | Addresses |
|---|---|---|
| 1 | Rule ownership assigned before build | Funder change falls on us |
| 2 | Process ownership for claims assigned | 14 rules in one person's head |
| 3 | **Paper withdrawal date set and owned** | **The failure mode on slide 10** |
| 4 | Offline capability tested at our three worst Regional sites in Sprint 2 | Not discovered at go-live |
| 5 | Training budget confirmed non-transferable | It was cut last time |
| 6 | Knowledge transfer written into the partner contract | One IT person |
| 7 | Coordinator role conversation held before go-live | We are removing 30% of their work |

**Speaker note.** Conditions 1, 2 and 3 are what separate this from the 2023 CRM. They appear in no technology plan and they are the first things that get cut under pressure.

---

## SLIDE 12 — The decision
**Presented by ST-01 · 60 seconds**

> **Approve AUD 495,893, with the self-service channel deferred to release 2, subject to the seven conditions.**

| | |
|---|---|
| ☐ | Approve |
| ☐ | Approve with amended conditions |
| ☐ | Defer to the July meeting |
| ☐ | Reject |

**If deferred:** the July 2027 audit buffer reduces from four months to one, and RSK-07 escalates. **If rejected:** do-minimum should be commissioned instead, not nothing.

---

## Anticipated questions

| Question | Answer |
|---|---|
| *"Can we do it cheaper?"* | Yes — do-minimum, around AUD 40,000, recovers perhaps AUD 90,000 a year on claims. It leaves latency, audit evidence, budget visibility and the four systems untouched. It is a real fallback, not a straw man |
| *"Why not buy a proven product?"* | Three times the ongoing cost, a single large cutover our workforce cannot absorb at 2.0/5 headroom, and a fit risk we cannot test before committing |
| *"How confident are you in AUD 427,797?"* | It is the verified subset. Two Phase 1 lines went up, two went down, AUD 8,400 of double-counting was removed at the CFO's identification, and AUD 165,200 was excluded as unverifiable |
| *"What if people do not use it?"* | Then the case fails — slide 10. It is measured from month three at 90% adoption and it is a gate G6 condition. We will know early |
| *"Can we afford it?"* | Yes, without borrowing. Not comfortably — 39 cash days. And the reserves that make it affordable are being consumed at AUD 575,000 a year by the problem itself |
| *"Why is the BA so sure about the root cause?"* | Two independent five-whys chains, the activity model and the capability assessment reached it separately. Three methods, three phases, one answer |
| *"What happens if the funder changes the rules?"* | The rules are configuration, not code. The partner covers the first 12 months contractually, and condition 1 assigns ownership after that. It is our risk and it is named |
| *"Is July 2027 really at risk?"* | Go-live is targeted for March 2027, giving a four-month buffer. If the build slips more than three weeks we descope further rather than move go-live |

---

## Logistics

| | |
|---|---|
| Papers issued | 22 May 2026 — seven days ahead |
| Pack | Business case 14 pages, plus a one-page summary |
| Room | Board room, projector, printed copies of slides 3, 4 and 9 |
| Attending | ST-13 Board, ST-01, ST-02, ST-03, ST-08, BA |
| **ST-08 attends specifically** | To answer registration questions directly. The compliance exposure should not be relayed through the analyst |
| Minuted | Conditions recorded verbatim; the descope decision recorded explicitly |
| Follow-up | Outcome communicated to everyone who took part in Phase 2 — including all 104 survey respondents — via shift briefings by 5 June |
