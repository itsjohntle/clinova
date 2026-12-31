# Phase 1: Problem Discovery

**Status:** Complete (2026-09-08 to 2026-09-17)

**Outcome:** We picked a domain (clinical decision support for fragmented patient data) and formed the team. The specific product idea from this phase was later dropped, but the problem it targeted carried through to the current product.

## Goal

Choose a problem area worth months of work, check whether anyone already solves it, and write down the assumptions that later research would need to test. We also set up how the team would work together.

## What we did

- Picked a domain: clinical decision support inside the Health IT / EHR ecosystem.
- Wrote an initial product concept and five working assumptions.
- Did a desk review of existing tools that move or interpret patient data.
- Sketched a business model.
- Wrote a team charter: roles, meeting cadence, decision rules, and a conflict protocol. See [docs/team.md](../../docs/team.md).

No users were interviewed in this phase. Everything here is assumption, and Phase 2 tested it.

## The initial concept

An AI-supported clinical decision support system for physicians and care teams. It would:

1. Pull patient data from multiple health systems and reconcile it into one current record.
2. Use models to spot patterns, changes, and possible concerns in that record.
3. Give clinicians a single view plus data-backed suggestions, with the clinician making every final call.

Planned differentiators were real-time record analysis, a patient timeline showing record access and edits, and a severity score to flag patients needing immediate care.

## Market scan

| Category | Examples | What they leave open |
|---|---|---|
| EHR-native exchange | Epic Care Everywhere, Oracle Health Seamless Exchange | Work inside one vendor's ecosystem, weaker across vendors. |
| National exchange networks | CommonWell, Carequality, TEFCA/QHINs, eHealth Exchange | Move records between organizations, but don't guarantee they are complete or consistent. |
| Clinical AI tools | Abridge, Nuance DAX, Aidoc, Viz.ai | Capture a single visit or read a single scan. None builds a running patient history. |

**Gap we saw:** plenty of tools move patient data around, but none turns it into one current, reconciled record.

**Business model sketched:** institutional contracts with pilot hospitals and academic medical centers, then per-facility licensing.

## Working assumptions, and what happened to them

| # | Assumption (Phase 1) | What happened | Where it was tested |
|---|---|---|---|
| 1 | Patient data is fragmented across systems, and that makes it hard for clinicians to see the full picture. | **Held.** Fragmented patient information came up in 11 of 15 interviews. A nursing student described her chart as "a scavenger hunt." | Phase 2 |
| 2 | AI finds patterns in large datasets better than humans do, so it saves clinicians time. | **Dropped as stated.** It was never sourced. The current product uses trained models for narrow, checkable jobs (extracting claims from a note and comparing them to the chart), and the student still does the finding. | Planned for Phase 6 |
| 3 | Training on diverse datasets reduces bias against underrepresented groups. | **Changed.** Training data is now synthetic patients (Synthea), with labels from notes with deliberately planted errors. How well Synthea covers different populations is an open question. | Open |
| 4 | AI suggestions support clinicians and never replace them. | **Held, and made stricter.** It became a product rule: every flag must link to the chart evidence behind it. | [Phase 3](../03-market-validation/README.md) |
| 5 | Privacy and HIPAA compliance will be maintained. | **Settled by design.** The product uses only synthetic patients and never touches real patient data. | Phase 3 |
| (unstated) | An independent team can integrate with hospital EHRs. | **Dropped.** Hospital EHRs are closed systems with approval and data-access hurdles. This led to the pivot toward training nursing students on infrastructure we control. | [Phase 3](../03-market-validation/README.md) |
| (unstated) | The main users are physicians and care teams. | **Changed.** The primary user is now the nursing student. | [Phase 3](../03-market-validation/README.md) |

## Feedback we got

Advisor feedback named the main risk early: *"EHR are difficult to integrate with given the stringent criteria used to manage these records. You will need to be more specific and exact about how you will add value."* The same comments called the business model "a bit brief." Both points came back in later phases. See [docs/decisions.md](../../docs/decisions.md).

## What we would do differently

Looking back, a few claims in the Phase 1 report would not hold up:

- **MIMIC-IV was listed as a "free and open access" dataset.** It requires PhysioNet credentialing, human-subjects training, and a signed data use agreement. PhysioNet was also listed separately, though it is the platform that hosts MIMIC-IV.
- **The severity score had a regulatory problem we didn't mention.** Software that flags patients for immediate care generally falls under FDA medical device rules.
- **Assumption 2 was stated as fact with no source.**
- **The privacy plan was a promise to comply with HIPAA, not a mechanism for doing it.**

## Documents

- [Report](report.md): domain, concept, working assumptions, market scan, business vision, next steps
- [Pitch deck](pitch-deck.md): 11-slide summary of the same direction
- [Team charter](../../docs/team.md): roles, working agreements, conflict protocol
