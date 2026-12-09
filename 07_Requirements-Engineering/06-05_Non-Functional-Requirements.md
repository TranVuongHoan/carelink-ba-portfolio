# 06-05 — NON-FUNCTIONAL REQUIREMENTS CATALOGUE

`Project-CareLink_06-05_Non-Functional-Requirements_v1.0`
**Date:** 13 August 2026 · **18 requirements** · **Technical review:** ST-12 Michael Chen

> `[Applied knowledge: Ch 16.1 Non-functional requirements · Ch 16.2 Making an NFR measurable · Ch 16.4 Security and protection by design · Ch 19.1 Testability]`

---

## 1. The rule applied to every row

**Every NFR states a number and the condition under which it is measured.** An NFR without both is an aspiration, and an aspiration is the first thing cut when the build runs late.

Every number below is derived from the `04-11` measured baseline or from a `FND`. **`05-08` §5.3 rejected eight AI-suggested NFRs for failing this test** — generic availability tiers and response-time targets with no source behind them. An unsourced NFR cannot be defended when somebody proposes relaxing it.

---

## 2. The catalogue

### Performance

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-01** | Arrival or completion shall be confirmed to the worker within **1.5 seconds** | Stopwatch, 4-year-old mid-range Android handset, 4G and offline | **FND-22** — paper is faster at the moment of use | **Must** | 2 |
| **NFR-02** | Field capture shall function on the devices support workers already carry — Android 11+ and iOS 15+, screen ≥ 5.0" | Device matrix test | `02-11` — workers carry their own phones | **Must** | 2 |
| **NFR-03** | The roster screen shall load within **3 seconds** at 400 participants and 1,500 weekly shifts | Test at production volume | UR-03 interruption profile, `02-02` | Must | 1 |
| **NFR-04** | A claim batch of **920 lines** shall validate within **5 minutes** | Test at production volume | 48,000 lines/yr ÷ 52 | Must | 3 |
| **NFR-05** | A credential and availability check on reallocation shall complete within **1 second** | Test | `06-02` §4 conflict 1 | Must | 2 |

### Capacity

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-06** | The solution shall support **78,000 shifts, 48,000 claim lines, 400 participants and 180 staff per year, sized for 3× growth** | Volume test at 3× | `04-11` actuals; 21.4% two-year revenue growth | Must | 3 |

### Availability and offline

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-07** | Core services shall be available **99.5%** of business hours, measured monthly | Monitoring | — | Should | 4 |
| **NFR-08** | **Field capture shall not depend on back-end availability at all.** A worker shall complete a full shift's capture with no connectivity | Test: back end offline for the duration of a shift | **Constraint 3** · UR-02 loses signal on 54.2% of shifts | **Must** | 2 |
| **NFR-09** | A device shall hold **7 days** of cached reference data for offline reading | Test | UC-05, UC-06 | Should | 2 |
| **NFR-10** | Recovery point objective **15 minutes**; recovery time objective **4 hours** for core services | Restore test | — | Should | 4 |

### Security and privacy

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-11** | Participant data shall be encrypted in transit and at rest | Inspection and penetration test | IMP-I04 · RSK-09 | **Must** | 1 |
| **NFR-12** | Unsynchronised records on a device shall be encrypted at rest and retained no longer than **7 days** | Test | **RSK-09** — device loss is the exposure | **Must** | 2 |
| **NFR-13** | The audit log shall be append-only and not deletable by **any** role | **Negative test, including as administrator** | Constraint 7 · FR-106 | **Must** | 4 |
| **NFR-14** | Access shall be granted by role, with no account holding a permission its role does not require | Inspection of the role matrix plus test | Constraint 7 | Must | 1 |

### Usability and accessibility

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-15** | A support worker shall complete a first unassisted capture after **no more than 20 minutes** of training | **Observed, with workers who were not involved in design** | CST-08 · IMP-P01 | **Must** | 2 |
| **NFR-16** | All interfaces shall meet **WCAG 2.2 AA** | Automated scan plus manual audit | `05-00` §7 — two Advisory Group members use large print | Should | 4 |
| **NFR-17** | Notification content shall be readable at a **Year 8 reading level** | Readability score plus Advisory Group review | `05-00` §6 commitment | Could | 3 |

### Maintainability

| ID | Requirement | Measured how | Source | P | Spr |
|---|---|---|---|---|---|
| **NFR-18** | A funder rule or interface format change shall be implementable by RCS staff **with no software deployment** | **Demonstration: ST-08, unaided, no developer present** | **Constraint 5** · RSK-03 · RSK-17 | **Must** | 3 |

**18 requirements · Must 9 · Should 6 · Could 3**

---

## 3. The three that will be argued about

| NFR | The argument against | Why it holds |
|---|---|---|
| **NFR-01 — 1.5 seconds** | Expensive to meet; easy to relax to 3 seconds and nobody notices in a demo | **FND-22 is the whole problem.** Paper is faster at the moment of use, and the most experienced focus group participant defended it on exactly those grounds. Relax this and workers return to paper — losing BEN-03 (AUD 38,502/yr) **and** the registration exposure that justified the investment. It is cheaper to meet than to lose |
| **NFR-08 — capture does not depend on availability** | *"Nothing is 100%"* | It is not an uptime claim. It states that **capture must not be coupled to the back end**, which is an architectural decision, not a service level. It is achievable, and it is what makes 54.2% signal loss a non-issue instead of a 37-worker problem |
| **NFR-15 — 20 minutes, with workers not involved in design** | Hard to pass; tempting to test with the pilot group | A pilot group that co-designed the screens will pass any usability test. **The population that matters is the 118 workers who see it for the first time at go-live**, and CST-08's training budget was made non-transferable at gate G2 precisely so this could not be absorbed by "more training" |

> All three share a shape: **each is a requirement whose relaxation is invisible at the time and expensive eighteen months later.** Naming them here, with the argument already written, is what makes them survivable in a delivery meeting.

---

## 4. What is deliberately not an NFR

| Not specified | Why |
|---|---|
| Browser support matrix | ST-12's to set once the platform is chosen. A BA fixing it in the baseline constrains a decision that is not the BA's |
| Specific hosting region | ST-12 with ST-08. `05-07` §8 — open by design |
| Concurrent-user ceiling | 180 staff total; concurrency is not a constraint at this size and specifying one invents a number |
| A generic *"the system shall be user-friendly"* | Not testable. The testable parts are NFR-01, NFR-15 and NFR-16 |

---

## 5. Where each NFR is verified

| Phase | NFRs |
|---|---|
| **Sprint 2 exit** | NFR-01, 02, 08, 09, 12, 15 — **the field-capture set, and gate G2 condition 4** |
| **Sprint 3 exit** | NFR-04, 06, 18 |
| **Phase 8 — system and UAT** | NFR-03, 05, 11, 13, 14, 16, 17 |
| **Phase 9 — post go-live** | NFR-07, 10, measured over the first operating month |

> **Six NFRs are verified at Sprint 2 exit, not at UAT**, and that is the most important scheduling decision in this catalogue. If NFR-01 or NFR-08 fails, the solution approach is wrong and the project needs to know in week 27, not week 38 — by which time AUD 400,000 has been spent and the only remaining options are to accept a system workers will not use or to stop.
