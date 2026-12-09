# 02-10 — FINDINGS MIND MAP

`Project-CareLink_02-10_Findings-MindMap_v1.0`
**Date:** 3 April 2026 · **Source:** the wall built collaboratively at the `02-08` workshop, formalised

> `[Applied knowledge: Ch 9.1 Why Business Analysts need visualisation · Ch 9.2 Mind mapping · Ch 9.4 Comparing mind maps and fishbone diagrams · Ch 9.5 Visualisation in the BA capability picture]`

---

## 1. Why a mind map as well as a fishbone

The two tools answer different questions and the choice between them is not stylistic.

| | Fishbone *(`02-09`)* | Mind map *(this document)* |
|---|---|---|
| **Question answered** | *Why does one specific effect happen?* | *How does everything we found relate to everything else?* |
| **Structure** | Converges — many causes, one effect | Radiates — one centre, many branches |
| **Best for** | Diagnosing a defined problem | Holding 36 findings in one view without losing them |
| **Weakness** | One effect at a time; cross-links between problems are invisible | Does not establish causation |
| **Used here for** | Two ranked problems, in depth | The whole investigation, and the cross-links the fishbones cannot show |

The fishbones proved *why*. This map shows **how the problems feed each other** — which is what the Phase 3 options appraisal needs, because an option that fixes one branch and not its neighbours will not deliver the benefit it claims.

---

## 2. The map

```mermaid
mindmap
  root((RCS cannot see<br/>what it is doing))
    RC-01 No authoritative record
      Four stores none authoritative
        54.5% participants with conflicting fields
        94 conflicting plan end dates
        11.3% within-store duplication
      Roster degrades after Wednesday
        Changes agreed verbally
        34.6% workers doubt changes register
        6.0% shifts missed or late
      No contemporaneous delivery evidence
        Reconstructed from saved spreadsheet copies
        68 hours to assemble audit evidence
        NCR-2025-03
    RC-02 Recording separate from delivery
      Paper is the only field medium
        Faster than any alternative at point of use
        Must be transcribed by someone else
      67.3% record next day or in bulk
        Written from degraded memory
        Mean latency 3.52 days
        Only 15.5% within 24 hours
      Workers absorb the cost
        31.4 min per week re-keying
        Unpaid time after the shift
        Uncertain payment for irregular shifts
    RC-03 Rules held as tacit knowledge
      14 undocumented rules
        5 in unbacked private workbooks
        Learned orally in 2020
        Modified by trial and error
      23 process steps not 9
        7 systems touched per batch
        4 manual re-keying events
      85.1% of rejections are mechanical
        R01 plan not active 24.0%
        R02 name mismatch 20.6%
        R03 duplicate line 16.5%
        R04 invalid rate code 15.0%
      Silent truncation at 500 lines
        No detection control
        Losses never appear in rejection data
    RC-04 Information invisible to those who need it
      Coordinators read data aloud
        1,014 hours per year
        20,976 worker-initiated contacts
        65.4% receive out-of-date information
      Families telephone for what RCS holds
        40.3% of calls are six repeat types
        Four of six are visibility failures
        310 calls per month
      Managers see budget 28 days late
        Maximum 42 days
        AUD 47,000 unrecoverable in FY2026
        R07 rejections 4.9%
    Severity amplifiers
      Regional area
        70.8% device capability
        54.2% lose signal often
        13.3 hours admin burden
        2.5x over-represented in latency tail
      Scale growth
        Admin headcount plus 50%
        Revenue plus 21.4%
        Surplus margin 3.4% to 1.5%
    Workforce conditions
      Change scepticism outweighs monitoring fear 3 to 1
      Self-reported confidence understates capability
      Consequence anxiety not capability gap
      31.7% see timestamping as protective
```

---

## 3. Cross-links the fishbones could not show

A fishbone treats one effect at a time, so a cause that feeds two problems appears twice and looks like two causes. The map shows where they are the same cause.

| Cross-link | Branches joined | Consequence |
|---|---|---|
| **The unreliable roster is both an operational problem and an evidence problem** | RC-01 → RC-02 | FND-14 item 7 — the only proof of who delivered a service comes from the artefact FND-11 shows to be unreliable after Wednesday. One cause, two consequences, one of them a registration risk |
| **Late records cause claim rejections as well as compliance gaps** | RC-02 → RC-03 | R01 and R05 rejections partly originate in records that arrived after the plan boundary had moved. Fixing claim rules alone leaves this residue |
| **Coordinator telephone time and family enquiry calls are the same failure** | RC-04 internal | A coordinator reading a spreadsheet aloud to a worker, and a family ringing to ask who is coming, are both people requesting data RCS already holds. 1,014 hours plus 310 calls a month, from one cause |
| **Regional amplifies every branch rather than forming one** | Amplifier → all four | 70.8% device capability, 54.2% signal loss, highest admin burden, 2.5× over-represented in the latency tail. A regional fix does not address a cause; the organisational fix must be designed to work in Regional conditions or it fails for 31 people |
| **Worker payment uncertainty connects efficiency to retention** | RC-02 → CSF-04 | FND-17. The only link found between an operational failure and the workforce retention CSF — and it arrived from storytelling, not from any quantitative method |

---

## 4. What the map shows about the project's shape

| Observation | Implication for Phase 3 |
|---|---|
| **Every branch traces back to RC-01** | Any option that does not establish an authoritative record delivers partial benefit at best. This constrains the options appraisal before it starts |
| **RC-04's branches are the most numerous but the shallowest** | The visibility problems are many and individually small. They are the cheapest benefits to deliver once RC-01 exists, and the easiest to postpone without them |
| **RC-03's branch is self-contained** | Codifying the 14 rules delivers benefit relatively independently of the others, which makes it a candidate for early sequencing if RC-01 slips |
| **The workforce branch contains no problems, only conditions** | Nothing in the workforce branch is a cause of the seven pain points. It is the terrain the solution has to cross. It belongs in `09-03`, not in the problem statement |
| **Two branches carry registration risk rather than cost** | RC-01 and RC-02 feed FND-14. This is why the workshop ranked them above the larger monetary problem — and why the Business Case cannot be argued on cost alone |

---

## 5. Honest limits of this artefact

1. **A mind map shows association, not causation.** Every causal claim in it is carried from `02-09`, where it was tested. The map is a container, not an argument.
2. **It is one of several valid structures.** Centring on *"RCS cannot see what it is doing"* produced these four branches; centring on *"the organisation outgrew its tools"* would have produced a different and equally defensible map. The centre was chosen because it is the formulation the workshop reached on the wall, so it is the one the stakeholders recognise.
3. **The map is for navigation, not for decision.** It goes into the appendix of `02-12`, not into its recommendation. Nobody should approve an investment from a mind map.
