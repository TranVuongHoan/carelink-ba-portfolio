# 07-02 — WIREFRAME AND UI SPECIFICATION

`Project-CareLink_07-02_Wireframes_v1.0`
**Date:** 2 October 2026 · **14 screens** · **Reviewed with:** 6 support workers, 3 coordinators, ST-09, ST-08

> `[Applied knowledge: Ch 23.1 Wireframing and low-fidelity design · Ch 23.3 Designing for the constrained user · Ch 16.3 Usability as a measurable requirement · Ch 8.1 User role analysis as a design input]`

---

## 0. Design principles, each traced

| # | Principle | Source |
|---|---|---|
| **D1** | **The common case needs no decisions.** Arrive and complete are single taps with no confirmation dialog | FND-22 · `06-10` V1 defect 8 |
| **D2** | **Two record states, always visible** — *Saved on your phone* and *Sent* | `07-01` §1.3 · FND-31 |
| **D3** | **No mode switch at the signal boundary.** The screen is identical online and off | **`CR-02`** |
| **D4** | **Nothing is printed.** Every screen replaces a printout that was stale on issue | FND-39, FND-44 |
| **D5** | **Plain words, not system words.** Labels written by the people who use them | `06-10` V1 defect 4, V5 defect 2 |
| **D6** | **One action from the shift to anything urgent** — incident, change, help | `06-10` V1 defect 6 |
| **D7** | **Exceptions are visible, not hidden.** An override shows its own status | FR-035, FR-101 |

> **D1 is the one that gets designed away.** Every reviewer who sees a single-tap *Arrive* with no confirmation asks what happens on a mis-tap. The answer is that a mis-tap is correctable in fifteen seconds *(FR-051a)* and a confirmation dialog costs **6,100 extra taps a month** across the workforce. The cheap safeguard is the expensive one.

---

## 1. Screen inventory

| ID | Screen | Role | Story | Sprint |
|---|---|---|---|---|
| **SCR-01** | My shifts — today | UR-01/02 | US-028 | 2 |
| **SCR-02** | Shift detail and participant information | UR-01/02 | US-029, US-012 | 2 |
| **SCR-03** | **In-shift capture** | UR-01/02 | US-030, US-031 | 2 |
| **SCR-04** | Progress note | UR-01/02 | US-037, US-038 | 2 |
| **SCR-05** | Incident | UR-01/02 | US-043 | 2 |
| **SCR-06** | My records and sync state | UR-01/02 | US-036 | 2 |
| **SCR-07** | Roster — week view | UR-03 | US-013, US-017 | 1 |
| **SCR-08** | **Reallocation panel** | UR-03 | US-025, US-026 | 2 |
| **SCR-09** | Participant record | UR-03 | US-003, US-007 | 1 |
| **SCR-10** | Referral intake | UR-03 | US-001, US-002 | 1 |
| **SCR-11** | Claim batch workbench | UR-05 | US-046, US-060 | 3 |
| **SCR-12** | Exception list | UR-05 | US-052, US-054 | 3 |
| **SCR-13** | Rule editor and simulation | UR-06 | US-065, US-066 | 3 |
| **SCR-14** | KPI dashboard | UR-04 | US-077 | 4 |

---

## 2. SCR-03 — In-shift capture · **the most important screen in the system**

> BEN-03 (AUD 38,502/yr) and the registration exposure both depend on this screen being faster than a pen. NFR-01 and NFR-15 are both measured on it.

### 2.1 Layout — state A, before arrival

```
┌─────────────────────────────────────────┐
│ ‹ Today                        ⚙  👤    │   40pt bar, back always visible
├─────────────────────────────────────────┤
│                                         │
│  MARGARET OKONKWO                       │   24pt bold — who, first
│  Personal care · 2 hours                │   16pt
│  9:00 – 11:00 · 14 Hastings St          │   16pt
│                                         │
│  ┌───────────────────────────────────┐  │
│  │                                   │  │
│  │        I'VE ARRIVED               │  │   ◀ 88pt tall, full width
│  │                                   │  │     single tap, no dialog · D1
│  └───────────────────────────────────┘  │
│                                         │
│  ▸ Support information                  │   collapsed by default
│  ▸ Last 3 visits                        │
│                                         │
├─────────────────────────────────────────┤
│  ⚠ Report a problem    📞 Call office   │   ◀ one action to urgent · D6
└─────────────────────────────────────────┘
│ ● Saved on your phone · will send       │   ◀ persistent state strip · D2
└─────────────────────────────────────────┘
```

### 2.2 Layout — state B, after arrival

```
┌─────────────────────────────────────────┐
│ ‹ Today                        ⚙  👤    │
├─────────────────────────────────────────┤
│  MARGARET OKONKWO                       │
│  Personal care · 2 hours                │
│                                         │
│  ✓ Arrived 9:04                  undo   │   ◀ FR-051a · 15-minute window
│                                         │
│  ┌───────────────────────────────────┐  │
│  │                                   │  │
│  │        I'M FINISHED               │  │   ◀ second and last tap
│  │                                   │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ▸ Support information                  │
├─────────────────────────────────────────┤
│  ⚠ Report a problem    📞 Call office   │
└─────────────────────────────────────────┘
│ ● Saved on your phone · will send       │
└─────────────────────────────────────────┘
```

### 2.3 Interaction flow

```mermaid
flowchart TB
    A["SCR-01 · today's shifts"] -->|"tap shift"| B["SCR-03 state A"]
    B -->|"**TAP 1** — I've arrived"| C["Local write · 0.4 s<br/>timestamp recorded"]
    C --> D["SCR-03 state B"]
    D -->|"undo, within 15 min"| B
    D -->|"**TAP 2** — I'm finished"| E["Local write<br/>end timestamp"]
    E --> F["SCR-04 · progress note<br/>**mandatory** · RULE-12"]
    F -->|"note saved"| G["✓ Record complete<br/>Saved on your phone"]
    G -.->|"background, invisible"| H["Sent · FR-053"]
    H -.-> I["Participant notified<br/>UC-12.1 · FR-090"]
    B -->|"⚠ report a problem"| J["SCR-05 incident<br/>or<br/>non-delivery · FR-046"]
    D -->|"⚠ report a problem"| J

    classDef s fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef tap fill:#FBF0E2,stroke:#A2461C,stroke-width:2px,color:#12202A
    classDef bg fill:#E3F0E8,stroke:#2E6A45,color:#12202A
    class A,B,D,F,J s
    class C,E tap
    class G,H,I bg
```

### 2.4 Specification

| Property | Value | Source |
|---|---|---|
| Taps for the common case | **2**, plus the note | FR-038, FR-039 |
| Confirmation dialog | **None** | `06-10` V1 defect 8 |
| Confirmation latency | **≤ 1.5 s from the local write** — measured 0.4 s | NFR-01 as amended |
| Minimum touch target | **88 pt** on the primary action, 44 pt elsewhere | NFR-16 |
| Behaviour with no signal | **Identical. No banner, no mode indicator** | **D3 · `CR-02`** |
| State strip | Persistent, bottom, **plain words** | D2, D5 |
| Undo window | **15 minutes**, no amendment record | FR-051a |
| Offline storage | Encrypted, **7-day maximum retention on device** | NFR-12 |

> **§2.1 and §2.2 differ by three lines.** That is deliberate: the screen a worker sees before arriving and after arriving should be the same screen with one thing changed, because a worker holding a phone in a participant's hallway is not reading a new layout.

---

## 3. SCR-08 — Reallocation panel · **where BEN-01 is won or lost**

> US-025 at 13 points, the largest unsplit story. FR-031 and FR-032 are enforced by this screen having **no path** that releases a shift without recording it.

```
┌──────────────────────────────────────────────────────────────┐
│  SHIFT SH-041872 · Thu 15 Oct · 9:00–11:00                   │
│  Margaret Okonkwo · Personal care · Metro South              │
├──────────────────────────────────────────────────────────────┤
│  CURRENTLY: Tomas Nilsen                                     │
│                                                              │
│  This shift is falling through because                        │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Worker unavailable — sick                          ▾   │  │  ◀ required
│  └────────────────────────────────────────────────────────┘  │     fixed list
│     · Worker unavailable — sick                              │     incl. V2 defect 3
│     · Worker unavailable — other                             │
│     · Participant cancelled                                  │
│     · Participant asked for someone else        ◀ V2 def 3   │
│     · Coordinator-initiated change                           │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │          RELEASE AND FIND A REPLACEMENT                │  │  ◀ ONE action
│  └────────────────────────────────────────────────────────┘  │     FR-031
│                                                              │
│  ─── AVAILABLE AND QUALIFIED ──────────────────── 0.6 s ──── │  ◀ NFR-05
│   ○ Amara Okafor      worked here 14 times · ✓ current       │
│   ○ Jenny Whitlock    worked here 3 times  · ✓ current       │
│   ○ Priya Raman       new to this participant · ✓ current    │
│                                                              │
│  ─── NOT OFFERED ──────────────────────── why · FR-034 ───── │
│   ✗ Daniel Moss       Cert IV expired 02 Oct       ⚠         │
│   ✗ Sam Weatherall    already on 6 consecutive shifts        │
│   ✗ Kirra Johnson     unavailable Thursdays                  │
│                                                              │
│  ┌──────────────────────────┐  ┌──────────────────────────┐  │
│  │  ASSIGN                  │  │  MARK UNFILLED           │  │
│  └──────────────────────────┘  └──────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 3.1 The structural property

```mermaid
flowchart LR
    A["Shift allocated"] -->|"reason selected"| B["RELEASE AND<br/>FIND REPLACEMENT"]
    B --> C[("Allocation released<br/>**persisted**")]
    C --> D{"Replacement?"}
    D -->|"Assign"| E[("New SHIFT_ALLOCATION<br/>**persisted**")]
    D -->|"Mark unfilled"| F[("Unfilled + reason<br/>**persisted** · KPI-02")]
    E & F --> G["Notify outgoing,<br/>incoming, participant"]
    X["❌ No screen path,<br/>no API path,<br/>no keyboard shortcut<br/>that reaches D<br/>without passing C"]:::no

    classDef no fill:#F7E3E3,stroke:#8B2F2F,stroke-dasharray:4 3,color:#12202A
    classDef s fill:#E2EFEF,stroke:#0B5D63,color:#12202A
    classDef p fill:#E3F0E8,stroke:#2E6A45,stroke-width:2px,color:#12202A
    class A,B,D,G s
    class C,E,F p
```

> **The *NOT OFFERED* section with reasons is V2 defect 5 and it earns its space.** A coordinator who cannot see why a worker is unavailable will telephone to check — and a telephone call is where the As-Is process leaked. **Showing the reason removes the motive for the workaround**, which is a more reliable control than forbidding it.
>
> **The ⚠ on an expired credential is a path to the override**, not a dead end. FR-035 allows it with a countersignature; D7 means it shows its own status afterwards. A screen with no override would get one invented by telephone.

---

## 4. SCR-11 and SCR-12 — Claim batch workbench and exception list

> 23 steps become 7. ST-09's role changes from applying the rules to resolving what the rules could not.

### 4.1 SCR-11 — batch workbench

```
┌───────────────────────────────────────────────────────────────┐
│  BATCH CB-2026-42 · week ending 11 Oct · rules v1.4           │  ◀ FR-059
├───────────────────────────────────────────────────────────────┤
│   924 lines assembled        AUD 428,117                      │
│                                                               │
│   ████████████████████████████████████░░░  898 passed         │
│   ░░                                        26 exceptions     │
│                                                               │
│   ⚠  3 lines held — open incident · RULE-11                   │
│   ⚠  2 lines failed an unverified rule · FR-069               │  ◀ visible
│   ⚠  1 participant over AUD 2,000 → awaiting ST-03 · RULE-05  │
│                                                               │
│  ┌─────────────────────┐  ┌──────────────────────────────┐    │
│  │  REVIEW 26          │  │  SUBMIT  ⊘ blocked           │    │  ◀ FR-071
│  └─────────────────────┘  └──────────────────────────────┘    │
├───────────────────────────────────────────────────────────────┤
│  SUBMISSION AND RECONCILIATION                                │
│   Sub-batch 1   500 sent  →  500 receipted      ✓             │
│   Sub-batch 2   424 sent  →  410 receipted      ⚠ 14 short    │  ◀ FR-074
│                                                               │
│   ⚠  14 lines unaccounted for in sub-batch 2.                 │
│      Specific lines identified by 29 Oct (15 business days).   │  ◀ FR-075 v1.2
│      Alerted to ST-02 at 09:14 today.                          │     the honest
│                                                               │     wording
└───────────────────────────────────────────────────────────────┘
```

> **The last block is `07-01` §3.3 made visible to the user.** The screen does not claim to know which lines were lost, because the funder does not say. **It states the number, the sub-batch, the date the lines will be named, and that a human was told.** A screen that said *"14 lines failed to submit"* with no identification would be a lie dressed as a feature.

### 4.2 SCR-12 — exception list

Ordered by **claim value, not count** — FND-73 found the value-Pareto differs from the count-Pareto, so a list ordered by frequency puts ST-09's attention in the wrong place.

```
┌───────────────────────────────────────────────────────────────┐
│  26 EXCEPTIONS · grouped by rule · ordered by value            │
├───────────────────────────────────────────────────────────────┤
│  RULE-02 · no current plan on service date          8 lines   │
│    AUD 3,847                                     ▸ expand     │
│  ─────────────────────────────────────────────────────────────│
│  RULE-15 · merge candidates, 2 of 3 under 3 hours   6 lines   │
│    AUD 2,104                                     ▸ expand     │
│  ─────────────────────────────────────────────────────────────│
│  RULE-11 · open incident — **HELD, not failed**     3 lines   │  ◀ V3 def 3
│    AUD 1,890                                     ▸ expand     │
│  ─────────────────────────────────────────────────────────────│
│  RULE-12 · progress note missing                    5 lines   │
│    AUD 1,243   → returned to coordinator         ▸ expand     │
│  ─────────────────────────────────────────────────────────────│
│  CANNOT EVALUATE · missing duration                 4 lines   │
│    AUD 983     **failed, not passed** · FR-065   ▸ expand     │
└───────────────────────────────────────────────────────────────┘

  Resolving a line requires a reason CODE, not free text · V3 def 2
```

---

## 5. SCR-13 — Rule editor and simulation

> `CR-03` built this. The acceptance test is **ST-08 using it with no developer present** — FR-082, by demonstration.

```
┌───────────────────────────────────────────────────────────────┐
│  RULE-15 · same-day short shift merge            version 1.4  │
├───────────────────────────────────────────────────────────────┤
│  Rule text                                                    │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Two shifts of under 3 hours on the same day for the     │  │
│  │ same participant and service type are claimed as one    │  │
│  │ line.                                                   │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  Source authority   Funder claim construction §4.3            │
│  Verified           ✓ yes · checked 26 Aug 2026 · ST-09       │  ◀ FR-081
│  Effective from     01 Nov 2026                               │
│  Why changed        Threshold was 2 hours in error. Funder    │
│                     guidance specifies 3. ISS-07.             │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  SIMULATE AGAINST LAST  [ 8 weeks ▾ ]   up to 52        │  │  ◀ V3 def 5
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  ── SIMULATION RESULT ──────────────────────────────────────  │
│   7,412 lines re-evaluated                                    │
│      211 lines would MERGE that previously did not            │
│   AUD 97,640 of claim value affected  ·  2.85% of lines       │
│   ⚠  under the 5% second-authorisation threshold · FR-086     │
│                                                               │
│  ┌──────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │  PUBLISH         │  │  SAVE DRAFT    │  │  DISCARD      │  │
│  └──────────────────┘  └────────────────┘  └───────────────┘  │
│   Publication restricted to Quality & Compliance · FR-083     │
└───────────────────────────────────────────────────────────────┘
```

> **The *Verified* field is the single most consequential control in this screen.** `05-06` §4.1 called `source_verified` the most consequential boolean in the data model; this is where a person sets it, and where the next analyst sees that three of sixteen rules have it unset.
>
> **The simulation panel is `CR-03`, AUD 9,400.** `07-01` §2.1 option C — ST-09 running this by hand in a spreadsheet — would have cost nothing and rebuilt RSK-16 inside the solution bought to remove it.

---

## 6. The remaining screens

| ID | Layout summary | Key design decision |
|---|---|---|
| **SCR-01** My shifts | Vertical list, today first, each row: time · participant · service · suburb. **Yesterday's incomplete shifts pinned at the top in amber** | A missed record is surfaced, not buried. The 11,007 began as records nobody was reminded about |
| **SCR-02** Shift detail | Participant name, service, address, then collapsed sections: support information · access notes · last 3 visits · emergency contact. **Nothing requires scrolling before the Arrive button on a 5" screen** | D1. The button's position is fixed regardless of how much support information exists |
| **SCR-04** Progress note | Four structured prompts *(what was done · how the participant was · anything changed · anything needed)* plus free text. **Prompts written by the workers in V1** | V1 defect 3. Management wording was replaced in the session |
| **SCR-05** Incident | Reachable in one action from SCR-03. Type · what happened · who was told · immediate action. **Saves locally and syncs with priority** | D6, FND-71. A safety record must not wait for signal |
| **SCR-06** My records | Three groups: *Sent* · *Saved on your phone* · *Needs attention*. **No sync button** — syncing is automatic | FR-053. A sync button makes the worker responsible for a failure that is not theirs |
| **SCR-07** Roster week view | 7 columns × shift rows, colour by state: allocated · unfilled · changed · delivered. **Unfilled shifts never collapse out of view** | KPI-02. An unfilled shift that scrolls away is the As-Is |
| **SCR-09** Participant record | One record, tabs: plan · services · notifications sent · incidents · access log. **A migrated record with a resolved conflict carries a visible marker** | US-091. A coordinator should know which records were reconstructed |
| **SCR-10** Referral intake | One form, channel recorded as a field. **Duplicate warning appears inline before Save, never after** | FR-002. A warning after commit is a report, not a control |
| **SCR-14** KPI dashboard | 14 KPIs, each with baseline · current · target · trend. **Each tile links to the records behind it** | A dashboard nobody can drill into produces arguments about the number instead of action on it |

---

## 7. What was reviewed, and what changed

| Session | Who | Changes made |
|---|---|---|
| 29 Sep | 6 support workers, 3 Regional | **11 changes.** Progress note prompts rewritten · *Not yet sent* relabelled · arrival confirmation removed · incident moved to one action · emergency contact promoted above support information |
| 30 Sep | 3 coordinators | **7 changes.** *Not offered* reasons added · release-reason list extended · unfilled shifts made non-collapsing · migrated-record marker added |
| 1 Oct | ST-09, ST-02 | **5 changes.** Exception list ordered by value · held separated from failed · reason codes replacing free text · reconciliation wording made literal |
| 1 Oct | ST-08 | **3 changes.** *Verified* field made prominent · simulation range selectable to 52 weeks · publication restriction stated on the screen |

**26 changes from four sessions, before any screen was built.**

> **The single cheapest thing in this phase.** Four sessions, 26 changes, and the alternative is finding the same 26 things at UAT in week 38 — when each one is a defect against a built screen rather than a line moved on a drawing.
