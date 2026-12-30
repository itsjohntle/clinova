# Decision Log

Key decisions and pivots, newest last. Each entry records what we decided, why, and what we gave up.

---

## 2026-09-17: Adopt the team charter

**Decision:** Weekly meetings, Discord as the main channel, majority-vote decisions, and a step-by-step conflict protocol. See [team.md](team.md).
**Why:** Six people with different specialties needed a clear way to make calls and handle slips before they became problems.

## 2026-09-17: Initial direction is clinical decision support for fragmented patient data

**Decision:** Explore an AI-supported tool for physicians and care teams that reconciles patient data from multiple health systems into one current record and flags changes and concerns.
**Why:** Patient data is spread across vendors and organizations. Existing exchange tools move records but don't reconcile them, and newer clinical AI tools focus on a single visit or scan.
**Risks noted at the time:** Advisor feedback warned that EHRs are hard to integrate with because of how strictly patient records are controlled, and asked for a sharper statement of the value we would add. The business model was also called thin.
**What came next:** Phase 2 interviews would test whether fragmentation is a real, felt problem and for whom.
**Details:** [Phase 1](../phases/01-problem-discovery/README.md)

## October 2026: Build around four themes from the interviews

**Decision:** Use four themes to guide the design: excessive documentation, fragmented patient information, elusive information, and little say over tools. Work alongside existing systems instead of replacing them.
**Why:** Each of the first three came up in 11 of 15 interviews, and the fourth in 7. Interviews also showed that frontline staff rarely choose their tools and that changes to large systems are slow.
**What changed from Phase 1:** Fragmentation held up as a real problem, but it wasn't the only one. People also struggle to find information that is already in the chart.
**Details:** [Phase 2](../phases/02-user-research/README.md)

---

*Entries for Phases 3 and 4, including the pivot to nursing students, are in progress.*
