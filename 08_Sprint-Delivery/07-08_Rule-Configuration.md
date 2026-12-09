# 07-08 — RULE CONFIGURATION RECORD

`Project-CareLink_07-08_Rule-Configuration_v1.0`
**Configured:** Sprints 1–3 · **Author:** ST-08 Sandra Kovac · **BA support only**

> `[Applied knowledge: Ch 18.2 Business rules as configuration · Ch 20.3 Rule versioning and ownership · Ch 22.2 The BA supporting without owning]`

---

## 1. What this record is

The seed data for `BUSINESS_RULE` and `RULE_VERSION` as published at go-live, and the record of **who authored each rule and on what authority.**

> **ST-08 configured all sixteen.** The BA sat beside her for the first four and was not present for the remaining twelve. That is deliberate: a rule catalogue configured by the analyst is a rule catalogue the business does not own, and `RSK-16` would have moved from ST-09 to the project.

---

## 2. The published rule set — v1.0, effective 1 February 2027

| ID | Rule | `source_authority` | Verified | Version | Author |
|---|---|---|---|---|---|
| **RULE-01** | Referral accepted only where funder eligibility criteria for the service category are met | Funder eligibility guidance §3 | ✅ | 1.0 | ST-08 |
| **RULE-02** | No allocation or claim without a plan current on the service date | Funder claim conditions §2.1 | ✅ | 1.0 | ST-08 |
| **RULE-03** | Signed agreement and recorded consent before first service | Registration conditions cl. 4.2 | ✅ | 1.0 | ST-08 |
| **RULE-04** | Credential current for the service type; RCS flags expiry within 30 calendar days | Funder: currency. **30-day flag: RCS practice** | ⚠️ **Partly** | 1.1 | ST-08 |
| **RULE-05** | Over **AUD 2,000 per participant per week** requires ST-03 approval | Funder claim conditions §7.2 | ✅ | **1.1** | ST-08 |
| **RULE-06** | Under **two clear business days'** notice is short notice for billing | Funder cancellation guidance §5 | ✅ | **1.1** | ST-08 |
| **RULE-07** | Non-delivery billable only where the participant cancelled short-notice and the worker attended or could not be reallocated | Funder cancellation guidance §5 | ✅ | 1.0 | ST-08 |
| **RULE-08** | Consecutive-shift maximum without documented approval | RCS workforce policy | ✅ | 1.0 | ST-08 |
| **RULE-09** | Delivered duration outside tolerance reviewed by the coordinator before claiming | RCS practice, aligned to funder variance guidance | ✅ | 1.0 | ST-08 |
| **RULE-10** | Amendment inside the correction window; outside it needs ST-03. **Original always retained** | Registration conditions cl. 6.1 | ✅ | 1.0 | ST-08 |
| **RULE-11** | Open incident holds the affected claim line | **Empirically derived from R08 rejections** | 🔴 **No** | 1.0 | ST-08 |
| **RULE-12** | Completed service record must carry a progress note | **Empirically derived** | 🔴 **No** | 1.0 | ST-08 |
| **RULE-13** | Sub-batches of no more than **500 lines**; funder truncates silently above | **Funder interface specification §2.4** | ✅ | **1.1** | ST-08 |
| **RULE-14** | Participant identity precedence: funder record for plan and funding; RCS intake for contact and support | **RCS precedence rule** | ✅ | 1.0 | **ST-08, countersigned ST-12** |
| **RULE-15** | Two shifts under **3 hours**, same day, same participant and service type → **one** claim line | Funder claim construction §4.3 | ✅ | **1.4** | ST-08 |
| **RULE-16** | Shift delivered by two workers → **two** claim lines, one per allocation | Funder claim construction §4.4 | ✅ | 1.0 | ST-08 |

**16 rules. 13 verified. 3 carried at `source_verified = false`.**

---

## 3. The four rules that are not at version 1.0

| Rule | Why |
|---|---|
| **RULE-04** v1.1 | *"30 days"* clarified as **calendar**, not working days — `07-03` §3.1 escalation 4. Shorter is safer |
| **RULE-05** v1.1 | **Per participant per week**, corrected from per claim. `06-02` §3.3. ST-09 had been routing ~40 unnecessary approvals a year |
| **RULE-06** v1.1 | **Two clear business days**, corrected from *"about a day"*. `06-02` §3.3 — **the correction that produced `ISS-04`** |
| **RULE-15** v1.4 | **3 hours**, corrected from 2. `06-10` §5 → **`ISS-07`, AUD 106,418/yr** |

> **Four of sixteen rules were wrong as practised.** Three corrections were found by asking where a rule was written down; one by asking a person to look rather than confirm.
>
> **The version numbers are the point.** `RULE-15` is at 1.4 because the correction went through draft, simulation, review and publication — and the rationale field on each version says why. Nine months ago this rule was a threshold in one person's memory with no history and no author.

---

## 4. The three unverified rules — `ISS-05`

| Rule | Status at go-live | Owner |
|---|---|---|
| **RULE-04** *(30-day flag only)* | Enforced. RCS practice stricter than the funder requires, deliberately | ST-08 |
| **RULE-11** | Enforced. **May be over-cautious — could be delaying billable revenue** | ST-08 |
| **RULE-12** | Enforced. Required for BO-02 regardless of the funder's claim rules | ST-08 |

> **All three are enforced and flagged.** Six years of rejections is real evidence, and switching them off because no citation was found would be worse analysis than leaving them on.
>
> **`FR-089`'s quarterly unverified-rule report was descoped** in Sprint 1 *(`07-03` §7, item 4, 2 points)*. ST-08 tracks these three manually until release 2. That is a small, honest consequence of a descope decision, recorded so that it is a known manual control rather than a forgotten automated one.

---

## 5. Who may do what

| Action | Who | Enforced by |
|---|---|---|
| **Propose** a rule change | ST-09, coordinators, ST-02 | FR-084 |
| **Publish** a rule version | **ST-08 only** | FR-083 |
| Countersign where simulation shows > 5% of lines affected | ST-02 | FR-086 |
| Simulate before publishing | **Required** | FR-085 — `CR-03` |
| Edit a published version | **Nobody.** A change is a new version | FR-080 |

### 5.1 The segregation RCS does not have

`06-10` V3 defect 6: **ST-09 can propose a rule and also resolve the exception it creates.** With two people in finance, segregation of duties is not available.

| | |
|---|---|
| **Accepted** | By ST-02, recorded |
| **Compensating control** | FR-083 — publication restricted to ST-08, who is outside finance |
| Reported | In the gate G4 pack, so the auditor hears it from RCS rather than finds it |

---

## 6. One thing worth recording

Sixteen rules, four of them wrong as practised, and the method that found every one was the same: **ask for the citation.**

> `02-03`'s protocol analysis recovered what ST-09 does. It was excellent investigation and it produced fourteen rules nobody had ever written down.
>
> **It did not check any of them**, because the technique is designed to capture tacit knowledge faithfully — and a faithful capture of a drifted rule is a faithfully recorded error.
>
> The check cost one three-hour workshop and one question repeated sixteen times. It found **AUD 106,418 a year of under-claiming and AUD 61,340 of disclosed over-claiming**, and it is the single highest-return hour in this project.
