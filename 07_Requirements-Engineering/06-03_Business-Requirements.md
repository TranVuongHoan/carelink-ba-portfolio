# 06-03 — BUSINESS REQUIREMENTS CATALOGUE

`Project-CareLink_06-03_Business-Requirements_v1.0`
**Date:** 6 August 2026 · **Approved:** ST-03 Fiona Grady, ST-01 Dr Helen Marsden

> `[Applied knowledge: Ch 18.1 Levels of requirement · Ch 18.3 Writing a well-formed requirement · Ch 1.5 Business objectives and the BA's mandate]`

---

## 1. What a business requirement is here

A **`BR`** states what the business must be able to do. It is solution-independent: it would still be true if RCS met it with paper, people or a different product.

> Eighteen `BR` statements are the bridge between the five business objectives the Board approved and the 118 functional requirements the build is contracted against. **If a `FR` cannot be traced up to a `BR`, it is a feature somebody wanted.**

---

## 2. The catalogue

### BO-01 — Restore net surplus margin to 3.0% within 24 months of go-live

| ID | Business requirement | Source | Gap | KPI | Priority |
|---|---|---|---|---|---|
| **BR-01** | RCS must be able to prepare and submit a claim batch without a person applying rules from memory | FND-49, `02-03` | GAP-04 | KPI-05 | **Must** |
| **BR-02** | RCS must be able to detect, before submission, any claim line that a known funder rule would reject | FND-50, R01–R05 | GAP-04 | KPI-05 | **Must** |
| **BR-03** | RCS must be able to confirm that every claim line prepared has reached the funder | **FND-51** | GAP-05 | KPI-05 | **Must** |
| **BR-04** | RCS must be able to produce a claim for every service it delivers | FND-48 — 11,007/yr | GAP-02 | KPI-03 | **Must** |
| **BR-05** | RCS must be able to reduce the administrative effort consumed by roster changes | FND-41, `02-02` | GAP-03 | KPI-01 | **Must** |

### BO-02 — Eliminate the registration-condition exposure arising from incomplete service evidence

| ID | Business requirement | Source | Gap | KPI | Priority |
|---|---|---|---|---|---|
| **BR-06** | Every delivered service must have a complete, attributable record created on the day of delivery | FND-45, FND-47 | GAP-02 | KPI-03, KPI-04 | **Must** |
| **BR-07** | RCS must be able to produce the evidence for a named participant's support over a stated period on request | `02-04` — 68 hrs | GAP-08 | KPI-07 | **Must** |
| **BR-08** | An incident occurring during a service must be recorded by the person present, at the time | **FND-71** | GAP-09 | KPI-08 | **Must** |
| **BR-09** | RCS must be able to demonstrate that no worker delivered a service for which their credential had lapsed | FND-43 | GAP-07 | KPI-09 | **Must** |
| **BR-10** | RCS must be able to show who accessed a participant's record, and when | GAP-14, IMP-I04 | GAP-14 | KPI-06 | **Must** |

### BO-03 — Establish a single authoritative record for each participant, plan and service

| ID | Business requirement | Source | Gap | KPI | Priority |
|---|---|---|---|---|---|
| **BR-11** | Each participant, plan and service must have exactly one authoritative record | **RC-01**, FND-37, FND-64 | GAP-01 | KPI-13 | **Must** |
| **BR-12** | A change to an operational fact must be recorded by the act of making the change | **RC-02**, FND-42 | GAP-03 | KPI-04 | **Must** |
| **BR-13** | RCS must be able to see a participant's remaining plan budget and plan expiry before either causes a service failure | FND-58, GAP C | GAP-06 | KPI-05, KPI-11 | **Must** |

### BO-04 — Reduce the organisation's dependence on undocumented individual knowledge

| ID | Business requirement | Source | Gap | KPI | Priority |
|---|---|---|---|---|---|
| **BR-14** | Every rule governing a claim must be recorded, owned, versioned and traceable to its authority | **FND-62, FND-66, FND-70** | GAP-12 | KPI-10 | **Must** |
| **BR-15** | A change to a funder rule must be implementable by RCS staff without a software change | RSK-03, RSK-17 | GAP-12 | KPI-10 | **Must** |
| **BR-16** | No single business process may depend on one named individual to operate | **RSK-16** — ST-09 ran 100% of revenue | GAP-12 | — | **Should** |

### BO-05 — Improve the experience of participants and the support workforce

| ID | Business requirement | Source | Gap | KPI | Priority |
|---|---|---|---|---|---|
| **BR-17** | A participant must be told that their service occurred, what their plan balance is, and when their plan ends — **without having to ask** | **FND-54, FND-75, FND-76**, `05-00` | GAP-11 | KPI-12 | **Must** |
| **BR-18** | A support worker must be able to record a service in less time than the paper process took, and be able to see that the record arrived | **FND-22, FND-31** | GAP-02 | KPI-14 | **Must** |

---

## 3. Coverage check

| | |
|---|---|
| Business objectives | **5 of 5** have at least two `BR` |
| Capability gaps | **12 of 14** — GAP-13 release 2, GAP-10 met through BR-07/BR-11 |
| Root causes | **4 of 4** — RC-01 BR-11 · RC-02 BR-12 · RC-03 BR-14/15 · RC-04 BR-18 |
| KPIs | **14 of 14** traced |
| Pain points | **7 of 7** — PP-07 via BR-17 |
| `BR` with no `FR` behind them | **0** — verified at `06-09` |

### 3.1 The only Should

**BR-16** — *no process may depend on one individual* — is the single `BR` not classified Must.

> Not because key-person risk is acceptable, but because **BR-14 and BR-15 deliver most of it mechanically.** Once rules are owned, versioned and configurable, ST-09's irreplaceability largely dissolves as a by-product. The residual — cross-training and documented succession for the exception-resolution role — is an organisational action, not a system requirement, and classifying it Must would put an HR commitment inside a software baseline.
>
> It stays on the register as **RSK-16** at a reduced score, and gate G2 condition 6 puts knowledge transfer in the partner contract.

---

## 4. Three statements that nearly became business requirements

| Proposed | Why it is not a `BR` |
|---|---|
| *"Improve staff morale"* | Not testable, not traceable, and not something a system delivers. **The measurable part became BR-18**, which has a stopwatch behind it |
| *"Become the preferred provider in the region"* | A strategic aspiration. No `BO` carries it; `01-01`'s TOWS analysis did not support it; no KPI measures it |
| *"Prepare for NDIS pricing changes"* | **Already covered by BR-15.** A rule change is a rule change, whether it comes from a price review or a guidance update |

> The first is the one worth noting. *"Improve morale"* is how BR-18 arrived, and it was the right instinct badly stated. **Rewriting it as a measurable claim about capture time and record confidence kept the need and made it defensible** — and both halves trace to a finding, FND-22 and FND-31.
