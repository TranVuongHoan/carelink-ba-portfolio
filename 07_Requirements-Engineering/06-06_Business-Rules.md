# 06-06 — BUSINESS RULES CATALOGUE

`Project-CareLink_06-06_Business-Rules_v1.0`
**Date:** 15 August 2026 · **16 rules** · **Owner:** ST-08 Sandra Kovac (PRC-15)
**Validated:** 31 July 2026 workshop — ST-09, ST-08, ST-02

> `[Applied knowledge: Ch 18.2 Business rules as a separate concern · Ch 2.4 Protocol analysis · Ch 20.3 Rule versioning and ownership · Ch 17.4 Validating tacit knowledge]`

---

## 1. Why this is a catalogue and not a requirements section

> `[Applied knowledge: Ch 18.2]`

A business rule is true whether or not a system exists. `RULE-02` — *a plan must be current before a service is claimed* — was true of RCS in 2019, when the whole process was paper.

**If rules are written as functional requirements, a funder rule change becomes a software change**, and RSK-17 stays at 16 for the life of the system. Separating them is what makes `UC-17` possible and `NFR-18` meaningful.

| | As-Is | To-Be |
|---|---|---|
| Where the rules lived | **Two spreadsheets on one laptop and one person's memory** | `BUSINESS_RULE` + `RULE_VERSION`, owned by ST-08 |
| Who could change one | Nobody formally. In practice, ST-09 | **ST-08, with simulation, no developer** |
| How many were documented | 0 of 14 | **16 of 16** |
| How many trace to a published source | **Unknown** | **13 of 16** — three flagged |

---

## 2. From 14 tacit rules to 16 catalogued rules

> `02-03` recovered 14 tacit rules by think-aloud, all marked `pending validation`. The 31 July workshop closed that status. `06-02` §3.2 records what happened; this is the resulting map.

| `TR` | Outcome | Becomes |
|---|---|---|
| TR-01 | Confirmed | `RULE-01` |
| TR-02 | **Two rules conflated** | `RULE-15` **and** `RULE-09` |
| TR-03 | Confirmed | `RULE-02` |
| TR-04 | Confirmed | `RULE-03` |
| TR-05 | Confirmed, partly empirical | `RULE-04` |
| TR-06 | **Corrected** — per participant per week, not per claim | `RULE-05` |
| TR-07 | **Two rules conflated** | `RULE-16` **and** `RULE-08` |
| TR-08 | **Corrected** — clear business days, not 24 hours | `RULE-06` |
| TR-09 | Confirmed | `RULE-07` |
| TR-10 | Confirmed | `RULE-10` |
| TR-11 | Confirmed, empirical | `RULE-11` |
| TR-12 | Confirmed, empirical | `RULE-12` |
| TR-13 | **Corrected** — exactly 500, silent truncation confirmed | `RULE-13` |
| TR-14 | Confirmed | `RULE-14` |

**14 → 16.** Two `TR` codes each held two independent decisions, because ST-09 described both halves in one breath — in his head they are one consideration.

---

## 3. The catalogue

### Eligibility and identity

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-01** | A referral is accepted only where the person meets the funder's eligibility criteria for the service category requested | Funder eligibility guidance §3 | ✅ | FR-001, UC-01 |
| **RULE-02** | A service may not be allocated or claimed unless the participant holds a plan that is current on the service date | Funder claim conditions §2.1 | ✅ | FR-009, FR-060 |
| **RULE-03** | A signed service agreement and recorded consent must exist before the first service is delivered | Registration conditions cl. 4.2 | ✅ | FR-011 |
| **RULE-14** | Where participant records conflict, precedence follows the signed precedence rule: funder record for plan and funding fields, RCS intake record for contact and support fields | **RCS precedence rule, ST-08** | ✅ | FR-005, FR-109 |

### Workforce

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-04** | A worker may not deliver a service type for which their required credential is not current on the service date. RCS additionally flags a credential expiring within 30 days | Funder: currency required. **30-day flag: RCS practice** | ⚠️ **Partly** | FR-019, FR-027 |
| **RULE-08** | A worker may not be allocated more than the consecutive-shift maximum without documented approval | RCS workforce policy | ✅ | FR-020 |

### Service delivery and recording

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-09** | A delivered duration outside tolerance of the scheduled duration must be reviewed by the coordinator before claiming | RCS practice, aligned to funder variance guidance | ✅ | FR-042 |
| **RULE-10** | A service record may be amended within the correction window; outside it, amendment requires Service Delivery Manager authorisation. **The original is always retained** | Registration conditions cl. 6.1 | ✅ | FR-051 |
| **RULE-11** | A shift carrying an open incident has its claim line held until the incident is closed | **Empirically derived from R08 rejections** | 🔴 **No** | FR-049 |
| **RULE-12** | A completed service record must carry a progress note | **Empirically derived.** Registration conditions imply it; no explicit funder claim rule found | 🔴 **No** | FR-043 |

### Billing and cancellation

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-06** | A shift change notified with less than **two clear business days'** notice is treated as short notice for billing purposes | Funder cancellation guidance §5 — **corrected from "about a day"** | ✅ | FR-050, FR-060 |
| **RULE-07** | A non-delivery is billable where the participant cancelled at short notice and the worker attended or was unable to be reallocated; not billable otherwise | Funder cancellation guidance §5 | ✅ | FR-046 |

### Claim construction — **constraint 4**

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-15** | Two shifts of under two hours on the same day for the same participant and service type are claimed as **one** line | Funder claim construction §4.3 | ✅ | FR-062 |
| **RULE-16** | A shift delivered by two workers produces **two** claim lines, one per allocation, each for its own portion | Funder claim construction §4.4 | ✅ | FR-063 |

> **These two rules are AUD 331,412 a year.** 713 R03 duplicate-line rejections were an unresolved many-to-many relationship *(FND-60)*, compensated by a person who learned the pattern from six years of rejections. `RULE-15` and `RULE-16` are what the associative entity `CLAIM_LINE_SHIFT` exists to make expressible — and they are the two rules that **did not exist as separate statements** until the 31 July workshop.

### Claim approval and submission

| ID | Rule | `source_authority` | Verified | Enforced at |
|---|---|---|---|---|
| **RULE-05** | Claims exceeding **AUD 2,000 for one participant in one week** require Service Delivery Manager approval before submission | Funder claim conditions §7.2 — **corrected from per-claim** | ✅ | FR-068 |
| **RULE-13** | A claim batch is submitted in sub-batches of **no more than 500 lines**. The funder truncates without notice above this limit | **Funder interface specification §2.4 — located 31 July** | ✅ | FR-073, FR-074 |

---

## 4. The three unverified rules

| Rule | Why it is still enforced | Risk of codifying it | Owner · tracked as |
|---|---|---|---|
| **RULE-04** *(30-day flag)* | Conservative, and credential lapse is a registration matter | Low. RCS practice stricter than the requirement, deliberately | ST-08 · `ISS-05` |
| **RULE-11** | Derived from R08 rejections. Holding an incident-affected line has worked for six years | **Medium.** May be over-cautious; could be delaying billable revenue unnecessarily | ST-08 · `ISS-05` |
| **RULE-12** | Registration conditions imply a record of support provided | Low. Required for BO-02 regardless of whether the funder's claim rules demand it | ST-08 · `ISS-05` |

> **They are enforced, flagged, and reported until closed** *(FR-069, FR-089)*. Six years of rejections is real evidence, and switching them off because no citation was found would be worse analysis than leaving them on.
>
> What the project refuses to do is **record a guess as guidance.** `source_verified = false` is the difference, and it is why `05-06` §4.1 calls it the most consequential boolean in the data model.

---

## 5. The two corrections that are findings

### 5.1 `RULE-05` — six years of drift

ST-09 applied the AUD 2,000 threshold **per claim**, where the funder specifies **per participant per week**. He had been routing roughly **40 approvals a year** that did not need one.

> Nobody was wrong. **A rule learned from rejections drifts conservative, because the feedback is asymmetric:** over-applying it costs an approval email, under-applying it costs a rejected claim. Six years of that asymmetry produces a rule stricter than its source.
>
> This is the strongest argument in the project for `source_authority`. A rule with a citation can be checked against the citation; a rule in somebody's head can only be checked against their memory of the last time it went wrong.

### 5.2 `RULE-06` — a live compliance exposure

The rule was applied as *"about a day's notice"*. Funder guidance specifies **two clear business days**. A Friday-afternoon change for a Monday shift was treated as compliant and is not.

| | |
|---|---|
| Raised with | **ST-08, 31 July 2026** |
| Historical exposure | **Unquantified** |
| Tracked as | **`ISS-04`** |
| Action | ST-08 to determine whether disclosure is required, with ST-02 |

> **This is a finding Phase 6 produced that no earlier phase could have.** `02-03` recorded what ST-09 does; it took checking the rule against its source to find that what he does and what the funder requires differ. **Writing down a tacit rule is not the same as validating it**, and the project spent four months with fourteen rules documented and none verified.

---

## 6. Ownership and change

| | |
|---|---|
| **Process owner** | PRC-15 Business Rule Management — **ST-08 Sandra Kovac**, appointed at `04-01` §2.1 *(gate G2 condition 1)* |
| **Who may propose** | Finance Officer (ST-09), coordinators, ST-02 — `FR-084` |
| **Who may publish** | **ST-08 only** — `FR-083` |
| **Required before publication** | Simulation against the preceding 8 weeks — `FR-085` · conflict check — `FR-087` |
| **Second authorisation** | Where simulation shows > 5% of lines affected — `FR-086`, ST-02 |
| **Version binding** | A batch is bound to the version in force at assembly — `FR-059` |

> **RSK-16 stated as a test:** ST-09 can take annual leave without stopping 100% of RCS revenue. That is the acceptance criterion for this catalogue, and it is `05-05` §7 AC-6.
