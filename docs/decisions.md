# Decision Log

Key decisions and pivots, newest last. Each entry records what we decided, why, and what we gave up.

---

## September 2026: Adopt the team charter

**Decision:** Weekly meetings, Discord as the main channel, majority-vote decisions, and a step-by-step conflict protocol. See [team.md](team.md).
**Why:** Six people with different specialties needed a clear way to make calls and handle slips before they became problems.

## September 2026: Initial direction is clinical decision support for fragmented patient data

**Decision:** Explore an AI-supported tool for physicians and care teams that reconciles patient data from multiple health systems into one current record and flags changes and concerns.
**Why:** Patient data is spread across vendors and organizations. Existing exchange tools move records but don't reconcile them, and newer clinical AI tools focus on a single visit or scan.
**Risks noted at the time:** Early reviewer feedback warned that EHRs are hard to integrate with because of how strictly patient records are controlled, and asked for a sharper statement of the value we would add. The business model was also called thin.
**What came next:** Phase 2 interviews would test whether fragmentation is a real, felt problem and for whom.
**Details:** [Phase 1](../phases/01-problem-discovery/README.md)

## October 2026: Build around four themes from the interviews

**Decision:** Use four themes to guide the design: excessive documentation, fragmented patient information, elusive information, and little say over tools. Work alongside existing systems instead of replacing them.
**Why:** Each of the first three came up in 11 of 15 interviews, and the fourth in 7. Interviews also showed that frontline staff rarely choose their tools and that changes to large systems are slow.
**What changed from Phase 1:** Fragmentation held up as a real problem, but it wasn't the only one. People also struggle to find information that is already in the chart.
**Details:** [Phase 2](../phases/02-user-research/README.md)

## November 2026: Focus on nursing students and build on synthetic patients

**Decision:** Build a charting practice platform for nursing students on synthetic patients (Synthea) in a FHIR data layer. The two core features are chart retrieval drills and feedback that checks notes and SBAR handoffs against the chart.
**Why:** The problems from Phase 2 live inside hospital EHRs, which an outside team can't reach without approvals and data agreements. Student participants described the same struggle to find information in a chart, and we can build for them on data we control. Of the three competitors we reviewed, none offers timed retrieval drills or feedback checked against the chart.
**What we gave up:** Working clinicians as the main user, and direct integration with hospital systems.
**Rule added:** Every AI flag must link to the chart value behind it.
**Details:** [Phase 3](../phases/03-market-validation/README.md)

## December 2026: Desktop-only design around one core loop

**Decision:** Build a desktop web app around one loop: choose a case, run a timed Chart Hunt drill, write an SBAR, review feedback with chart evidence, and track progress. The sidebar stays outside the drill and the path inside it is linear. Feedback comes after submit, and instructor features stay light.
**Why:** A full chart with tabs and a flowsheet doesn't fit a phone, and building for two platforms is too much for our team. A fixed, timed drill keeps the skill measurable. Faculty adoption matters, but a full grading tool would pull time away from the two core features.
**What we gave up:** A mobile app, live flags while typing, full instructor grading tools, and streaks and daily goals.
**Details:** [Phase 4](../phases/04-prototyping/README.md)
