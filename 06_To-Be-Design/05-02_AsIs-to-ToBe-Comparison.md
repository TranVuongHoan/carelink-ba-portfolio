# 05-02 — AS-IS TO TO-BE COMPARISON

`Project-CareLink_05-02_AsIs-to-ToBe-Comparison_v1.0`
**Date:** 10 July 2026

> `[Applied knowledge: Ch 12.6 Business process improvement · Ch 14.2 Gap analysis as a bridge to requirements · Ch 10.6 Choosing the right model]`

---

## 1. Purpose

Every one of the 14 capability gaps from `03-01` must land somewhere concrete, or the Business Case promised a benefit nothing delivers. This document is the audit of that claim: **gap → process change → use case → KPI.**

A gap with no process change and no use case behind it is a gap the design has not closed, whatever the Business Case says.

---

## 2. Gap closure matrix

| Gap | What was missing | To-Be change | Use case | KPI |
|---|---|---|---|---|
| **GAP-01** | Single participant record | PRC-01: parallel gateway removed; one record created once | UC-01, UC-02 | KPI-13 |
| **GAP-02** | Field service capture | PRC-04: capture in shift, offline, two taps | UC-07, UC-08 | KPI-03, KPI-04 |
| **GAP-03** | Rostering with a forcing function | PRC-02: reassignment happens in the system | UC-04, UC-10 | KPI-01 |
| **GAP-04** | Codified claim rules | PRC-05: rules engine, pre-submission validation | UC-14, UC-17 | KPI-05 |
| **GAP-05** | Claim submission integrity | PRC-05: submit-vs-acknowledge reconciliation | UC-15 | KPI-05 |
| **GAP-06** | Plan budget and expiry visibility | Alerting + CR-01 notification | UC-11, UC-12 | KPI-05, KPI-11 |
| **GAP-07** | Credential currency control | PRC-02: allocation blocked on expired credential | UC-19 | KPI-09 |
| **GAP-08** | Audit evidence retrieval | Evidence exists as a by-product of UC-07 | UC-18 | KPI-07 |
| **GAP-09** | Incident capture at source | PRC-04: incident recorded in the shift | UC-09 | KPI-08 |
| **GAP-10** | Operational reporting | Reporting on one record rather than thirteen stores | UC-18 *(partial)* | KPI-02 |
| **GAP-11** | Participant information channel | **CR-01 notification.** Portal deferred | UC-12 | KPI-12 |
| **GAP-12** | Rule ownership and versioning | `BUSINESS_RULE` first-class, owned by ST-08 | UC-17 | KPI-10 |
| **GAP-13** | Subcontractor service capture | **Not closed in release 1.** Data model only | — | — |
| **GAP-14** | Retention and access control | Designed in; classification signed 24 June | UC-20 | KPI-06 |

### 2.1 Coverage

| | Count | % |
|---|---|---|
| Gaps closed in release 1 | **12** | 85.7% |
| Gaps partially closed | **1** — GAP-10, reporting beyond the four core processes | 7.1% |
| **Gaps not closed** | **1** — GAP-13 subcontractors | 7.1% |

> **GAP-13 is declared, not quietly dropped.** It was descoped at gate G2 (DEC-05, release 2). The data model accommodates it so that release 2 costs no rework — constraint 8 — but 324 R06 rejections a year survive the To-Be. That is RSK-13, and it stays on the register at its full score.

---

## 3. Root cause closure

The four root causes from `02-09` are the real test. A design that closes symptoms and leaves root causes produces a newer system with the same problem — which is exactly what `03-01`'s congruence analysis warned about.

| Root cause | How the To-Be closes it | Residual |
|---|---|---|
| **RC-01** — no single source of truth | 13 physical stores → **1 record with derived views**. The creation path that produced the conflict no longer exists | Historical conflicts need remediation (CST-06); the To-Be prevents new ones |
| **RC-02** — recording is never forced | PRC-02 gateway C6 **eliminated**; PRC-04 "later" lane eliminated. The action and the record are the same action | A worker whose device fails needs an exception path — **Phase 6** |
| **RC-03** — rules live in a person | `BUSINESS_RULE` versioned, owned, executed by the system | 3 of 14 rules still untraceable to funder guidance — **ST-08, Phase 6** |
| **RC-04** — no feedback loop to the front line | Confirmation state visible to the worker; rejection mapped to code automatically | A loop that exists is not a loop anyone reads. KPI-10 measures use, not availability |

> **RC-01 was established as prerequisite to the other three** *(`02-09` §5)*. It is closed structurally, by removing the parallel creation path, not by a data-cleansing exercise. That ordering is why the To-Be can claim the other three.

---

## 4. The four processes, before and after

| Measure | PRC-01 | PRC-02 | PRC-04 | PRC-05 |
|---|---|---|---|---|
| Steps, As-Is | 11 | 9 + 3 modes | 14 | **23** |
| Steps, To-Be | 9 | 11 *(one mode)* | 10 | **7** |
| Records created | **4 → 1** | — | — | — |
| Custody transfers | — | — | **3 → 0** | — |
| Manual re-keying events | 3 → 0 | 2 → 0 | 1 → 0 | **4 → 0** |
| Gateways with no forcing function | 1 → 0 | **1 → 0** | 1 → 0 | — |
| Print steps | 1 → 0 | 1 → 0 | 1 → 0 | 0 |

> **PRC-02 gains two steps and saves 3.7 hours a week.** Step count is not the measure; it is a proxy that fails here. The To-Be adds explicit system interactions in place of telephone calls, and the telephone calls were never counted as steps because nobody documented them.
>
> Any redesign judged on step count alone will reject this model. That is worth stating plainly, because a reviewer will ask.

---

## 5. What gets worse

A To-Be that improves every measure has not been examined honestly.

| What gets worse | For whom | Size | Mitigation |
|---|---|---|---|
| **Time at the point of service** | UR-01, UR-02 support workers | Paper is faster than a screen at the moment of use — FND-22 | Two taps for the common case; measured at KPI-14; **RSK-19** |
| **Loss of autonomy in rostering** | UR-03 coordinators | Informal accommodations now need recording | IMP-P02; the coordinator role conversation — gate G2 condition 7 |
| **Role change, not role reduction** | ST-09 | From rule application to exception resolution and rule authoring | IMP-P04; ST-09 authored the rules the system will execute |
| **New dependency on connectivity** | UR-02 Regional | Offline sync is a dependency the paper process did not have | Constraint 3; field test — gate G2 condition 4 |
| **Visible failure** | All | Work that was invisible becomes measurable. 5.92% missed-or-late was always true; now it is reportable | Cultural, not technical. `01-01` §5 flagged this as the readiness risk, and no system design addresses it |

> The last row is the one that sinks implementations. The organisation is about to see, for the first time, how often it fails — and 5.92% was always the number. **A dashboard that shows the truth to an organisation not prepared for it generates defensiveness, not improvement.**

---

## 6. Benefit traceability

Every benefit line in the Business Case, mapped to the process change that produces it. If a line has no process change behind it, it was asserted.

| Benefit | AUD/yr | Produced by | Verified at |
|---|---|---|---|
| **BEN-01** Coordinator admin reduction | 73,626 | PRC-02 Mode 3 eliminated | KPI-01 |
| **BEN-02** Rejection reduction | 142,308 | PRC-05 pre-submission validation | KPI-05 |
| **BEN-03** Leakage recovery | 38,502 | PRC-04 capture at source | KPI-03 |
| **BEN-04** Audit preparation | 7,840 | UC-18, evidence as by-product | KPI-07 |
| **BEN-05** Enquiry call reduction | 4,789 | **CR-01 notification** — reattributed, see below | KPI-12 |
| **BEN-06** Reporting effort | — *(non-cash)* | One record, not thirteen stores | KPI-02 |
| | **267,065** | | |

> **BEN-05 was at risk and is now stronger.** It was originally produced by the participant portal, which DEC-05 descoped — leaving a benefit line in an approved Business Case with nothing behind it. `05-00` found that the three information needs participants ranked highest are met by notification, and CR-01 delivers it for AUD 11,400 inside the descope headroom.
>
> The benefit is intact. **It was not intact between 28 May and 7 July, and that is a six-week period in which the approved Business Case overstated the benefit.** It is recorded here rather than silently repaired.

---

## 7. The store count

`04-09` §3 versus §4 was the clearest statement of RC-01 in the project. The To-Be must answer it.

| | Logical | Physical, As-Is | Physical, To-Be |
|---|---|---|---|
| Data stores | 7 | **13** | **7** |
| Stores holding Participant | 1 | 4 | **1** |
| Stores holding Business Rule | 1 | 3 | **1** |
| Entities with an authoritative home | 20 | **0** | **20** |
| Stores outside backup and access control | 0 | **4** | **0** |

> **1.9× → 1.0×.** This is KPI-13, and it is the single measure that tells you whether CareLink did what it was bought to do. Every other benefit follows from it.
