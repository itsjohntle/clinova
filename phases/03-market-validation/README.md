# Phase 3: Market Validation

**Status:** Complete (October to November 2026)

**Outcome:** We moved the focus to nursing students and settled on two core features: chart retrieval drills and feedback checked against the chart. None of the three competitors we reviewed offers either one.

## Goal

The Phase 2 problems all live inside hospital EHRs, which an outside team can't build into. We needed to find who we could actually serve, size the markets around them, and see where existing tools leave a gap.

## What we did

- Reviewed the EHR, interoperability, and AI documentation markets, and the trends shaping them.
- Did hands-on reviews of three products: Elsevier SimChart (direct competitor), AMBOSS and Boards & Beyond (indirect, same students' time and budget).
- Collected public ratings and a published survey of SimChart users.
- Compared features, ran a SWOT, and mapped where each product sits.

## What we found

| Product | What it does well | What it leaves open |
|---|---|---|
| SimChart | Realistic documentation practice (79% of surveyed students agreed) | Hard to navigate (36% found it easy), no automated feedback |
| AMBOSS | Large library, strong question bank, well rated | No charting or EHR practice |
| Boards & Beyond | Clear video lessons and board-style questions | Passive learning, no hands-on clinical practice |

Most of the evidence on SimChart comes from one survey of 72 students.

## What it meant for the design

| Finding | Design decision |
|---|---|
| Hospital EHRs are closed to outside teams | Build on synthetic patients (Synthea) in a FHIR data layer we control |
| None of the three competitors drills chart retrieval or checks notes against the chart | Make those the two core features |
| Faculty choose the tools students use | Design short, assignable drills that complement SimChart |
| Summaries can be wrong without warning | Every flag links to the chart value behind it |

## Limits

- Hands-on reviews used free trials and public pages. We didn't see instructor or institutional features.
- Ratings were checked by hand in late 2026 and will change.
- Market figures come from research firm estimates, which vary widely between firms.
- We didn't find a dollar figure for nursing education software, so we size the target by enrollment instead.

## Documents

- [Report](report.md): market overview, competitor reviews, feature comparison, SWOT, positioning
- [Sources](sources.md): every figure in the report and where it came from
