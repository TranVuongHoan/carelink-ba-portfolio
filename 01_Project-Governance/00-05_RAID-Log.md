# 00-05 — RAID LOG

`Project-CareLink_00-05_RAID-Log_v1.0` — **living document, updated continuously**

> `[Applied knowledge: Ch 22.4 The RAID log as a capture and tracking tool · Ch 22.5 Where risk management sits within project management]`

---

## Sheet 1 — RISKS

*Links to `00-04`; content is not duplicated here.*

| ID | Summary | Rating | Owner | Last reviewed | Next review | Trend |
|---|---|---|---|---|---|---|
| RSK-05 | Regional coverage loss | Very high (20) | ST-12 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-02 | Source data quality | High (16) | ST-12 | 24 Feb 2026 | 10 Mar 2026 | ↑ Increasing |
| RSK-04 | Resistance over perceived monitoring | High (16) | ST-03 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-15 | Support worker digital confidence below assumption | High (16) | ST-03 | *(added after Phase 1)* | 10 Mar 2026 | ↑ New |
| RSK-07 | Audit milestone not met | High (15) | PM | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-09 | Seven-year retention obligation | High (15) | ST-08 | 24 Feb 2026 | 10 Mar 2026 | ↓ Decreasing |
| RSK-01 | Coordinator availability | High (12) | ST-03 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-03 | Funding body format change | High (12) | ST-09 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-06 | Licence cost overrun | High (12) | ST-02 | 24 Feb 2026 | 10 Mar 2026 | ↓ Decreasing |
| RSK-08 | Insufficient IT capacity post-handover | High (12) | ST-12 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-11 | Repeat of the 2023 training failure | High (12) | ST-01 | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-12 | Scope creep in Phase 7 | High (12) | BA | 24 Feb 2026 | 10 Mar 2026 | → Stable |
| RSK-13 | Subcontractor non-compliance | Medium (9) | ST-03 | 24 Feb 2026 | 07 Apr 2026 | → Stable |
| RSK-14 | Negative reaction to the chatbot channel | Medium (9) | ST-03 | 24 Feb 2026 | 07 Apr 2026 | → Stable |
| RSK-10 | Device capability | Medium (8) | ST-03 | 24 Feb 2026 | 07 Apr 2026 | → Stable |

---

## Sheet 2 — ASSUMPTIONS

| ID | Assumption | Status | Validator | Due | Linked risk if false |
|---|---|---|---|---|---|
| ASM-01 | M365 Business Premium licences already held | 🟡 In validation | ST-12 | 28 Feb 2026 | RSK-06 |
| ASM-02 | Claim file format stable for 18 months | 🟡 In validation | ST-09 | 15 Mar 2026 | RSK-03 |
| ASM-03 | ≥ 85% of support workers have a capable smartphone | 🔴 Not validated | ST-03 | 31 Mar 2026 | RSK-10 |
| ASM-04 | Excel data is of sufficient quality to migrate | 🔴 Not validated | ST-08 | 30 Apr 2026 | RSK-02 |
| ASM-05 | Coordinators can commit 4 hours per week | 🟡 In validation | ST-03 | 24 Feb 2026 | RSK-01 |
| ASM-06 | Board will approve a low-code configuration approach | 🔴 Not validated | ST-13 | 30 May 2026 | — |
| ASM-07 | Self-reported digital confidence reflects actual capability | 🔴 Not validated *(added after Phase 1)* | BA | 10 Apr 2026 | RSK-15 |

---

## Sheet 3 — ISSUES

*An issue has already occurred; a risk has not.*

| ID | Issue | Raised | Severity | Owner | Action | Due | Status |
|---|---|---|---|---|---|---|---|
| ISS-01 | No written documentation of the claim process exists; it resides only in ST-09's knowledge | 21 Feb 2026 | Medium | BA | Prioritise protocol analysis with ST-09 in the first week of Phase 2 | 20 Mar 2026 | 🟡 In progress |
| ISS-02 | 2024 service data sits on a decommissioned workstation; recoverability unconfirmed | 24 Feb 2026 | Low | ST-12 | Check backups; if unrecoverable, reduce the analysis window to 18 months | 07 Mar 2026 | 🟡 In progress |
| ISS-03 | The KPI-04 baseline (18%) is an estimate with no measurement source | *(raised after Phase 1)* | Medium | BA | Add to the scope of Phase 2 activity sampling | 10 Apr 2026 | 🟡 In progress |

---

## Sheet 4 — DEPENDENCIES

| ID | Dependency | Type | Depends on | Needed by | Impact if late |
|---|---|---|---|---|---|
| DEP-01 | Validation outcome for ASM-01 | Internal | ST-12 | 28 Feb 2026 | Phase 3 Business Case lacks licence figures |
| DEP-02 | Access to FY2025–FY2026 claim data | Internal | ST-02 approval | 03 Mar 2026 | Blocks all Phase 2 quantitative analysis |
| DEP-03 | Participant Advisory Group availability | External | ST-10 | 20 Mar 2026 | Customer voice missing before gate G1 |
| DEP-04 | Full June 2025 audit report | Internal | ST-08 | 27 Feb 2026 | Evidence for PP-06 incomplete |
| DEP-05 | Platform developer tenant environment | Internal | ST-12 | 15 Jun 2026 | Blocks Sprint 1 at Phase 7 |

---

## Sheet 5 — CHANGE LOG FOR THIS DOCUMENT

| Date | Change | Raised by |
|---|---|---|
| 17 Feb 2026 | Initial creation with 14 risks, 6 assumptions, 2 issues, 5 dependencies | BA |
| 24 Feb 2026 | First fortnightly review; all risk scores confirmed by owners | PM |
| *(end of Phase 1)* | RSK-15 added; ASM-07 added; ISS-03 added; RSK-04 and RSK-11 confidence upgraded from *assumed* to *evidenced* | BA |
