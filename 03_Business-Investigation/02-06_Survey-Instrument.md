# 02-06 — SURVEY INSTRUMENT

`Project-CareLink_02-06_Survey-Instrument_v1.0`
**Population:** 120 support workers (census attempt) · **Field period:** 23–31 March 2026
**Resolves:** IQ-07 (ASM-03), IQ-08 (ASM-07) · **Contributes to:** IQ-06, IQ-12

> `[Applied knowledge: Ch 5.5 Survey design · Ch 5.4 Common pitfalls of qualitative research · Ch 4.4 Common pitfalls of quantitative methods · Ch 4.2 Statistical foundations]`

---

## 1. What this survey must achieve

A survey is the wrong instrument for most discovery questions — it cannot probe, cannot follow a thread, and rewards the respondent for finishing rather than for thinking. It is the **right** instrument for exactly two things here:

1. **A threshold question.** ASM-03 asks whether at least 85% of support workers have a capable device. A threshold cannot be resolved by six people in a focus group; it needs a near-census.
2. **Testing focus group hypotheses at scale.** FND-20 to FND-25 are drawn from six people. The survey tests which of them hold across 120.

Everything the survey is *not* good at was given to another method.

---

## 2. Design constraints

| Constraint | Source | Design response |
|---|---|---|
| Workload headroom scores 2.0/5 | `01-01` §B.3 | Maximum 7 minutes. Piloted and timed; final median completion 5 min 40 s |
| Phase 1 survey achieved only 51.7% among this group | `01-01` §B.2 | Distributed in paid shift briefings, not by email; see §6 |
| Technology confidence 2.1/5 | `01-01` §B.3 | Paper and online versions both offered; 7 of 104 responses came back on paper |
| Fear of performance monitoring, 34 of 96 in Phase 1 | RSK-04 | Anonymity stated at the top of page 1 in plain language, and no question asks for identity, participant names or shift details |
| The instrument must not lead | `02-01` §6.2 | No question names a technology, a product, or the project. The word "app" appears nowhere |

---

## 3. The instrument

> **Introduction text, as printed:**
>
> *This survey is anonymous. We do not ask your name and there is no way to identify you from your answers. Nothing here is used in performance reviews or supervision. It takes about six minutes. Your answers help decide how shift recording works in future — if you'd rather not answer a question, skip it.*

### Section A — About your work (4 items)

| # | Question | Type | Purpose |
|---|---|---|---|
| A1 | Which area do you mainly work in? | Metro North / Metro South / Regional | Stratification |
| A2 | How long have you worked at RCS? | Under 6 months / 6–12 months / 1–3 years / 3–5 years / Over 5 years | Stratification; tests whether tenure predicts attitudes |
| A3 | In a usual week, how many shifts do you work? | 1–5 / 6–10 / 11–15 / More than 15 | Exposure weighting |
| A4 | Do you usually work mostly: | Weekdays / Weekends / Evenings or overnight / A mix | Context |

### Section B — Recording shifts today (5 items)

| # | Question | Type | Purpose |
|---|---|---|---|
| B1 | After you finish a shift, when do you usually write up the record? | During the shift / Straight after / Later the same day / Next day / When I do several at once | Tests **FND-20** at scale |
| B2 | In a usual week, roughly how long do you spend writing up records? | Open numeric, minutes | Tests the 25 min/week figure in `01-01` A.4 |
| B3 | How often does the information you're given before a shift turn out to be out of date? | Never / Rarely / Sometimes / Often / Almost always | Tests **FND-18** at scale |
| B4 | In a usual week, how many times do you have to contact the office for information that wasn't given to you? | 0 / 1–2 / 3–5 / 6–10 / More than 10 | Tests **FND-21** at scale; corroborates **FND-02** |
| B5 | When you report a change — a cancellation, a time change — how confident are you that it gets recorded? | 1 Not at all – 5 Completely | Tests **FND-11** from the worker's side |

### Section C — Device and connectivity (4 items)

> This section answers **ASM-03** and must be unambiguous. Phrasing was tested in the pilot specifically because "do you have a smartphone" is not the same question as "do you have a smartphone that can run this".

| # | Question | Type | Purpose |
|---|---|---|---|
| C1 | Do you have a mobile phone you carry while working? | Yes / No | Base |
| C2 | Is it a smartphone — one that can open websites and use maps? | Yes / No / Not sure | **ASM-03 core measure** |
| C3 | Roughly how old is it? | Under 2 years / 2–4 years / Over 4 years / Not sure | Capability proxy |
| C4 | During your shifts, how often do you have no mobile signal? | Never / Rarely / Sometimes / Often / Almost always | Tests **CON-05** and **FND-24** at scale |

### Section D — Confidence with digital tools (4 items)

> This section answers **ASM-07**. Note that D1–D3 ask about **specific tasks**, not about general confidence. A general question ("how confident are you with technology?") measures self-image; a task question measures something closer to capability. D4 retains the general question deliberately so that the two can be compared.

| # | Question | Type | Purpose |
|---|---|---|---|
| D1 | How often do you use a smartphone for things like banking, booking, or messaging outside work? | Daily / A few times a week / Occasionally / Never | Behavioural measure |
| D2 | Have you filled in a form on a phone or computer in the last month? | Yes / No / Not sure | Behavioural measure |
| D3 | If you had to learn a new way of recording your shifts, how would you prefer to learn? | Shown once in person / Written steps I keep / A short video / Try it myself / I'd find this hard however it's taught | Feeds `09-03`; the last option is the **real** confidence signal |
| D4 | How confident do you feel about learning new digital tools at work? | 1 Not at all – 5 Very confident | General self-report, for comparison against D1, D2 and field observation |

### Section E — Priorities (3 items)

| # | Question | Type | Purpose |
|---|---|---|---|
| E1 | If one of these stopped being part of your job tomorrow, which would you pick? *(choose one)* | Six options drawn from the focus group dot vote, order randomised per respondent | Tests the `02-05` §4.3 ranking at scale |
| E2 | Would you be willing to use your own phone for work tasks if the organisation covered data costs? | Yes / Yes with conditions / No / Depends | Tests **FND-25**; informs RSK-10 |
| E3 | If a record of your shifts was kept automatically with times, would you see that as mostly: | Helpful to me / A mix / A concern / No strong view | Tests **FND-23** against **RSK-04** at scale |

### Section F — Open response (2 items)

| # | Question |
|---|---|
| F1 | What takes the most time in your week that you feel shouldn't? |
| F2 | Is there anything else you want the people making this decision to know? |

---

## 4. Bias controls applied

> `[Applied knowledge: Ch 5.5 and Ch 4.4]`

| Control | Implementation |
|---|---|
| **No leading questions** | No question names a technology, product or the project. B3 asks *how often* information is out of date, not *does it frustrate you that* information is out of date |
| **Balanced scales** | All Likert items run 1–5 with a true neutral midpoint and symmetric labels |
| **Randomised option order** | E1's six options are presented in a randomised order per respondent, so position does not create the ranking |
| **Separating behaviour from self-image** | D1 and D2 ask what the respondent **does**; D4 asks what they **feel**. The gap between them is itself a finding |
| **Acquiescence control** | E3 offers "no strong view" as an explicit option so agreement is not the path of least resistance |
| **No forced choice on sensitive items** | E2, E3 and both open items are skippable; skip rates are reported in `02-07` rather than hidden |
| **Numeric estimate anchoring avoided** | B2 is an open numeric field. A banded question ("0–15 / 15–30 / 30–60 minutes") would have anchored the answer |
| **Attention check** | None used. With 22 items and a six-minute completion time, an attention-check item would cost more goodwill than the data quality it buys |

---

## 5. Pilot

| Parameter | Detail |
|---|---|
| Pilot group | 8 support workers, not in the focus group, stratified across all three regions |
| Date | 19–20 March 2026 |
| Method | Completed the draft, then a 10-minute debrief on wording |

### Changes made as a result

| Original | Problem found | Revised |
|---|---|---|
| C2: *"Is your phone a modern smartphone?"* | Four of eight read "modern" as "recent model" and answered No while holding a capable device | *"Is it a smartphone — one that can open websites and use maps?"* |
| B2 was banded: *0–15 / 15–30 / 30–60 / 60+ minutes* | Six of eight chose the 15–30 band; the debrief revealed three were rounding to the nearest band rather than estimating | Changed to an **open numeric field**. The pilot's own clustering was evidence of anchoring |
| D4 originally appeared **before** D1–D3 | Answering the general confidence question first coloured the behavioural answers | D4 **moved after** D1–D3 |
| E3 originally read *"Would an automatic record of your shift times concern you?"* | Leading, and presupposes concern | Rewritten as a four-option balanced item including "Helpful to me" first |
| Original length 28 items, median 9 min 10 s | Exceeded the 7-minute constraint | Six items cut: three demographic items already held in HR data, and three duplicating focus group ground |

> **Why the pilot is documented.** Five substantive changes came out of eight people and ninety minutes. Without the pilot, C2 alone would have understated device capability by an estimated 15 to 20 points — and ASM-03 would have been recorded as **failed** when it is in fact met. A pilot is not a formality.

---

## 6. Distribution plan

| Element | Approach | Rationale |
|---|---|---|
| Channel | **In person, at paid shift briefings** across all three regional offices | Directly addresses the 2.0/5 workload headroom and the Phase 1 response shortfall |
| Introduced by | ST-05 Amara Okafor, designated change champion | A peer, not a manager, and not the analyst |
| Format | QR code to a mobile form, plus printed copies for anyone who prefers paper | 2.1/5 technology confidence means an online-only survey would bias the sample toward the confident |
| Timing | 23–27 March at briefings; open until 31 March for those on leave | Covers the full roster cycle |
| Follow-up | A single reminder at the following week's briefing. **No individual chasing** | Chasing identifiable non-respondents would undermine the anonymity promise |
| Target | **≥ 85% response** | Below 75%, the ASM-03 finding is reported with an explicit non-response caveat rather than as settled |

---

## 7. Analysis plan, fixed before data collection

> Stating the analysis plan before seeing the data is what stops the analyst from finding whatever supports the Phase 1 hypothesis.

| Question | Measure | Decision rule |
|---|---|---|
| ASM-03 | C1 = Yes **and** C2 = Yes, as a proportion of all respondents | **≥ 85% → validated.** 75–85% → validated with a regional caveat. < 75% → **failed**, and RSK-10 is escalated |
| ASM-07 | Correlation between D4 (self-report) and a behavioural index built from D1, D2 and D3; cross-checked against field observation of 12 workers | If D4 **understates** observed capability, RSK-15 is downgraded. If it **overstates**, RSK-15 is escalated |
| FND-20 | B1 responses of "when I do several at once" or "next day" | Reported as a proportion with a 95% confidence interval |
| FND-21 | B4 responses of 3 or more contacts per week | Reported as a proportion; multiplied out to an annual volume |
| FND-24 | C4 cross-tabulated by A1 region | Regional "often" or "almost always" above 40% supports FND-24 |
| FND-23 vs RSK-04 | E3 distribution | Reported as a full distribution, not collapsed into a for/against split |
| Open items | Thematic coding by the BA, independently reviewed by ST-08 | Themes with fewer than 5 mentions reported as minority views, not suppressed |

All proportions are reported with 95% confidence intervals. No subgroup with fewer than 20 respondents is reported as a percentage.
