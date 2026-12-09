# 02-07 — SURVEY RESULTS AND ANALYSIS

`Project-CareLink_02-07_Survey-Results_v1.0`
**Field period:** 23–31 March 2026 · **Population:** 120 support workers · **Responses:** 104
**Resolves:** IQ-07 (**ASM-03**), IQ-08 (**ASM-07**) · **Tests:** FND-20, FND-21, FND-23, FND-24, FND-25

> `[Applied knowledge: Ch 4.1 Data analysis · Ch 4.2 Statistical foundations · Ch 4.3 The seven-step methodology · Ch 4.4 Common pitfalls of quantitative methods · Ch 5.5 Survey design]`

---

## 1. Response

| Measure | Value |
|---|---|
| Distributed | 120 |
| Responses | **104** |
| **Response rate** | **86.7%** — target of ≥ 85% met |
| Phase 1 comparison | 51.7% → **86.7%** *(+35.0 points)* |
| Median completion time | 5 min 40 s |
| Paper responses | 7 *(6.7%)* |
| Partial responses retained | 4 *(all four skipped only section F)* |

### 1.1 Response by stratum — and the one that matters

| Region | Population | Responses | Rate |
|---|---|---|---|
| Metro North | 42 | 38 | 90.5% |
| Metro South | 47 | 42 | 89.4% |
| **Regional** | **31** | **24** | **77.4%** |

| Tenure | Responses | Share |
|---|---|---|
| Under 6 months | 11 | 10.6% |
| 6–12 months | 19 | 18.3% |
| 1–3 years | 34 | 32.7% |
| 3–5 years | 23 | 22.1% |
| Over 5 years | 17 | 16.3% |

> **What changed from Phase 1.** Moving distribution into paid shift briefings, shortening the instrument to under six minutes, offering paper, and having a peer rather than a manager introduce it, lifted response by 35 points. **The Phase 1 shortfall was a design failure, not an attitude problem.**
>
> Regional response remains 12 points below metropolitan — the same group that is hardest to reach is still hardest to survey. Every Regional figure below is reported with that caveat attached.

---

## 2. ASM-03 — device capability

> **Decision rule, fixed in `02-06` §7 before data collection:** ≥ 85% validates · 75–85% validates with a regional caveat · < 75% fails and escalates RSK-10.

| Measure | Result | 95% CI |
|---|---|---|
| Carries a mobile phone while working (C1) | 102 / 104 = **98.1%** | ±2.6 |
| **Has a capable smartphone (C1 ∧ C2)** | **92 / 104 = 88.5%** | **±6.1** |
| Phone under 4 years old | 82 / 104 = 78.8% | ±7.9 |
| "Not sure" on C2 | 4 / 104 = 3.8% | — |

### 2.1 By region — where it stops being simple

| Region | Capable device | Rate | Assessment |
|---|---|---|---|
| Metro North | 35 / 38 | **92.1%** | ✅ Above threshold |
| Metro South | 40 / 42 | **95.2%** | ✅ Above threshold |
| **Regional** | **17 / 24** | **70.8%** | 🔴 **Below the 75% floor** |

> **FND-26 — ASM-03 is VALIDATED at organisational level and FAILS in the Regional area.**
>
> 88.5% of support workers organisation-wide have a capable device, comfortably above the 85% threshold. **But the Regional area sits at 70.8%, below even the 75% floor at which the assumption fails.**
>
> A single organisation-wide figure would have validated ASM-03 and closed RSK-10. The stratified figure shows that the area with the worst connectivity (CON-05), the highest administrative burden (FND-03) and the slowest record latency (FND-05) **also has the fewest capable devices.** The same 31 people are on the wrong side of every constraint.
>
> **RSK-10 is not closed. It is re-scoped from an organisation-wide risk to a Regional-area risk, and its mitigation moves from "shared devices if needed" to "a funded Regional device provision, costed in the Business Case".** Approximately 7 workers require provision; at an indicative AUD 420 per device this is AUD 2,940 — a rounding error against CON-01, and it was only visible because the analysis was stratified.

### 2.2 Connectivity (C4)

| "During your shifts, how often do you have no mobile signal?" | All | Metro | Regional |
|---|---|---|---|
| Never | 18.3% | 23.8% | 0.0% |
| Rarely | 31.7% | 37.5% | 12.5% |
| Sometimes | 28.8% | 28.8% | 33.3% |
| Often | 14.4% | 8.8% | **33.3%** |
| Almost always | 6.7% | 1.3% | **20.8%** |
| **Often or almost always** | **21.2%** | **10.0%** | **54.2%** |

> **FND-27 — FND-24 confirmed and sharpened.** 54.2% of Regional workers lose signal often or almost always, against 10.0% in metropolitan areas. But **only 20.8% report it as near-constant** — for the majority, gaps are intermittent.
>
> This supports FG-5's dissent in `02-05`: the requirement is **reliable deferred synchronisation**, not permanent offline operation. A system that captures locally and syncs automatically when signal returns, without the worker having to remember or retry, addresses 54.2% of Regional shifts. A system that requires the worker to press *send* does not.
>
> This becomes a Phase 6 non-functional requirement with a Must-have MoSCoW rating, and it is the direct response to RSK-05.

---

## 3. ASM-07 — does self-reported confidence reflect capability?

### 3.1 The survey side

| Measure | Result |
|---|---|
| Uses a smartphone daily outside work (D1) | 79 / 104 = **76.0%** |
| Used it a few times a week | 16 / 104 = 15.4% |
| Occasionally or never | 9 / 104 = 8.7% |
| **Filled in a form on a phone or computer in the last month (D2)** | **71 / 104 = 68.3%** |
| **Mean self-reported confidence (D4, 1–5)** | **2.4** |
| D3 — "I'd find this hard however it's taught" | **11 / 104 = 10.6%** |

### 3.2 The observation side

Twelve support workers, stratified by self-reported D4 score, were observed on 30 March completing a neutral task: opening a web form on their own phone and submitting four fields. No help offered unless requested.

| Outcome | Count |
|---|---|
| Completed unaided within 3 minutes | **10 / 12 = 83.3%** |
| Completed with one prompt | 1 / 12 |
| Did not complete | 1 / 12 |
| Mean self-reported D4 among the 10 who succeeded | **2.3** |
| Of those 10, how many had rated themselves 3 or below | **8** |

### 3.3 The finding

| Signal | Value | What it says |
|---|---|---|
| Self-reported confidence (D4) | 2.4 / 5 | Low |
| Daily smartphone use (D1) | 76.0% | High |
| Recent form completion (D2) | 68.3% | High |
| Observed task success | 83.3% | High |
| Correlation, D4 against the behavioural index | **r = 0.34** | **Weak** |

> **FND-28 — ASM-07 is REFUTED, in the favourable direction.**
>
> Self-reported digital confidence **understates** observed capability. Eight of the ten workers who completed the task unaided had rated their own confidence at 3 or below. The correlation between what people say about their confidence and what they can actually do is weak (r = 0.34).
>
> The debrief explained why. Workers were not expressing doubt about their ability to operate a phone — they operate phones constantly. They were expressing anxiety about **the consequences of making a mistake in a work system**: getting a participant's record wrong, being blamed, not knowing how to undo something.
>
> *"I can do it. I just don't want to be the one who breaks it."* — observed worker, 30 March
>
> **This is a materially different problem, and it has a different solution.** Capability gaps are closed by training. Consequence anxiety is closed by **design**: undo, confirmation before anything irreversible, clear error recovery, and a visible "this has saved" state. It also requires the RSK-04 policy commitment to be real and visible, because the anxiety and the surveillance fear share a root.

> **RSK-15 is downgraded from 16 (High) to 8 (Medium).** The original scoring assumed a capability gap that the evidence does not support. The residual 10.6% who answered "I'd find this hard however it's taught" — approximately **13 workers** — are a genuine and identifiable group requiring individual support at Phase 9, not a workforce-wide training problem.

---

## 4. Testing the focus group findings at scale

### 4.1 FND-20 — recording as a separate later act

**B1: "After you finish a shift, when do you usually write up the record?"**

| Response | Count | Share | 95% CI |
|---|---|---|---|
| During the shift | 6 | 5.8% | ±4.5 |
| Straight after | 11 | 10.6% | ±5.9 |
| Later the same day | 17 | 16.3% | ±7.1 |
| Next day | 22 | 21.2% | ±7.9 |
| **When I do several at once** | **48** | **46.2%** | **±9.6** |
| **Next day or in bulk** | **70** | **67.3%** | **±9.0** |

> **FND-20 confirmed at scale.** 67.3% of support workers record either the next day or in bulk. The focus group's unanimity (6 of 6) overstated it, but the majority finding holds strongly. Only **16.4% record at or near the point of delivery.**

### 4.2 B2 — time spent writing up

| Statistic | Value |
|---|---|
| Mean | **31.4 minutes per week** |
| Median | 25 minutes |
| 90th percentile | 65 minutes |
| `01-01` A.4 assumption | 25 minutes |

> **FND-29 — the Phase 1 re-keying estimate was low by 25.6%.**
>
> Recalculating the leakage line in `01-01` A.4:
> `120 workers × 31.4 min × 46 weeks × AUD 38.50/hr = AUD 111,211 per year`
> against the AUD 88,550 originally estimated — **an increase of AUD 22,661.**
>
> As with FND-01, the Phase 1 figure was an **underestimate**. Both of the two largest labour-leakage lines were understated. This is worth stating plainly in the Business Case: the organisation was not exaggerating its problem.

### 4.3 FND-21 — contacting the office for missing information

**B4: "In a usual week, how many times do you have to contact the office for information that wasn't given to you?"**

| Response | Count | Share |
|---|---|---|
| 0 | 9 | 8.7% |
| 1–2 | 31 | 29.8% |
| 3–5 | 41 | 39.4% |
| 6–10 | 18 | 17.3% |
| More than 10 | 5 | 4.8% |
| **3 or more** | **64** | **61.5%** |

Mean contacts per worker per week: **3.8**

**Annualised:** 120 workers × 3.8 × 46 weeks = **20,976 contacts per year**. At an estimated 4.9 minutes of coordinator time each, **1,713 coordinator hours per year.**

> **FND-30 — triangulation, including the discrepancy.**
>
> The worker-side estimate of 1,713 coordinator hours per year does not match the coordinator-side measurement. Activity sampling measured A3 (chasing information) plus A5 (telephone coordination) at 10.49 hours per week across three coordinators, equal to **1,448 hours per year** — **18% lower.**
>
> The discrepancy is explained rather than averaged away. Workers count every attempt, including calls that go unanswered or to voicemail; the coordinator's time is consumed only by the ones that connect. Both figures are probably correct measurements of different things.
>
> **The Business Case should use the measured coordinator-side figure of 1,448 hours**, which is the conservative number and the one derived from direct observation. The worker-side figure is reported as corroborating the mechanism, not as the quantity.

### 4.4 B3 and B5 — information quality and trust

| B3: "How often is the information you're given before a shift out of date?" | Share |
|---|---|
| Never | 7.7% |
| Rarely | 26.9% |
| **Sometimes** | **41.3%** |
| **Often** | **20.2%** |
| Almost always | 3.8% |
| **Sometimes or more** | **65.4%** |

| B5: "How confident are you that a change you report gets recorded?" *(1–5)* | Share |
|---|---|
| 1 — Not at all | 12.5% |
| 2 | 22.1% |
| 3 | 31.7% |
| 4 | 24.0% |
| 5 — Completely | 9.6% |
| **Mean** | **2.96** |

> **FND-31.** 65.4% of workers receive out-of-date information at least sometimes, confirming FND-18's mechanism at scale. And **34.6% have little or no confidence that a change they report is actually recorded** — the worker-side view of FND-11.
>
> These two findings compound. Workers who do not trust that the system holds current information telephone to verify it, which generates the 20,976 annual contacts in §4.3, which consumes the coordinator time measured in FND-01. **The loop is closed and self-reinforcing.**

### 4.5 FND-25 and FND-23 — device ownership and timestamping

| E2: "Would you use your own phone for work tasks if data costs were covered?" | Share |
|---|---|
| Yes | 41.3% |
| Yes, with conditions | 33.7% |
| **Yes in some form** | **75.0%** |
| No | 18.3% |
| Depends | 6.7% |

Conditions named in free text, by frequency: no storage taken on the phone (19), ability to log out fully (14), no location tracking outside shift times (12), no personal contact details visible to participants (8).

| E3: "An automatic record of your shift times would be:" | Share |
|---|---|
| **Helpful to me** | **31.7%** |
| A mix | 34.6% |
| **A concern** | **26.9%** |
| No strong view | 6.7% |

> **FND-32 — RSK-04 is real but is not the majority view, and FND-23 was right.**
>
> 31.7% see automatic timestamping as **helpful**, slightly more than the 26.9% who see it as a concern. FG-2's minority view in the focus group — that a timestamped record protects the worker in a disputed visit — is held by nearly a third of the workforce.
>
> The implication for the RSK-04 response is a change of message, not a change of control. The policy commitment that data will not be used for individual assessment remains necessary for the 26.9%. But the communication should **lead with the protective framing** that 31.7% already hold, rather than opening defensively with reassurance about surveillance — which names the fear for people who did not have it.
>
> Cross-tabulation by tenure: concern is highest among workers with over 5 years tenure (41.2%) and lowest among those under 12 months (16.7%). The fear tracks **experience of past change at RCS**, not technology.

---

## 5. Open responses

**F1: "What takes the most time in your week that you feel shouldn't?"** — 91 responses coded.

| Theme | Mentions |
|---|---|
| Paperwork and writing up | 44 |
| Phone calls to and from the office | 23 |
| Travel and waiting between shifts | 14 |
| Chasing information or access | 11 |
| Duplicated effort | 9 |
| Nothing / no answer | 13 |

**F2: "Anything else you want the people making this decision to know?"** — 58 responses coded.

| Theme | Mentions | Representative |
|---|---|---|
| Scepticism from previous changes | 17 | *"We had a system before. It lasted about six months."* |
| Asking to be involved in the design | 12 | *"Ask the people doing the job before you build it."* |
| Wanting it to work offline | 9 | *"Out here half of it won't load."* |
| Concern about personal phone use | 7 | *"Give us a work phone or don't ask."* |
| Positive anticipation | 6 | *"Anything that gets rid of the paper."* |
| Concern about monitoring | 5 | *"Don't use it to time us."* |

> Note that **scepticism (17) outnumbers concern about monitoring (5) by more than three to one** in unprompted responses. The dominant workforce risk is not resistance to being measured — it is **disbelief that the change will happen or last.** That is RSK-11, not RSK-04.
>
> This reorders the Phase 9 change priorities: credibility first, reassurance second.

---

## 6. Assumption and risk updates

| ID | Before | After | Basis |
|---|---|---|---|
| **ASM-03** | 🔴 Not validated | ✅ **Validated organisation-wide (88.5%); FAILS in Regional (70.8%)** | §2.1 |
| **ASM-07** | 🔴 Not validated | ❌ **Refuted — self-report understates capability** | §3.3 |
| **RSK-10** | Medium (8) | **Re-scoped to Regional only.** Score held at 8; mitigation changed from contingent shared devices to funded provision for ~7 workers, costed at Phase 3 | §2.1 |
| **RSK-15** | High (16) | **Downgraded to Medium (8).** The capability gap assumed at Phase 1 is not supported; the residual issue is consequence anxiety, addressed by design rather than training | §3.3 |
| **RSK-05** | Very high (20) | Held at 20, but **the requirement is clarified**: reliable deferred sync, not permanent offline operation | §2.2 |
| **RSK-04** | High (16) | Held at 16. **Messaging strategy changed** to lead with the protective framing | §4.5 |
| **RSK-11** | High (12) | **Confidence raised.** Scepticism outnumbers monitoring concern 3:1 in unprompted responses | §5 |

---

## 7. Method limitations

1. **Self-report throughout sections B and E.** B2's 31.4 minutes is an estimate by the respondent, subject to the same underestimation bias discussed in `02-02` §1. It is used to **revise a Phase 1 estimate**, not as a measured baseline. KPI benefits for support worker time should be claimed conservatively.
2. **Regional response at 77.4%** is 12 points below metropolitan. The seven Regional non-respondents are plausibly the hardest to reach — meaning the Regional device capability figure of 70.8% may be **optimistic**.
3. **Field observation n = 12** against a population of 120. FND-28 is directionally strong — the correlation is weak and the mechanism was explained consistently in debrief — but 12 observations do not establish a precise capability rate.
4. **Cross-tabulations by region involve 24 Regional respondents.** Per `02-06` §7, no subgroup under 20 is reported as a percentage; the Regional subgroup sits just above that floor and its intervals are wide (±9 to ±18 points). Regional figures are indicative.
5. **This survey measured support workers only.** It says nothing about coordinators, finance or compliance staff, who were covered by other methods.
