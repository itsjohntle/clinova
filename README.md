# Clinova Study Assistant

A charting practice platform that teaches nursing students to find what matters in a messy patient chart and to write notes that match it.

**Status:** research and design complete (September to December 2026). Build starts January 2027.

[![SBAR feedback screen from the Clinova prototype: each flag links to the chart value behind it](phases/04-prototyping/screens/sbar-feedback.png)](https://www.figma.com/proto/P6OFGLbkMCMVz28QqENAX3)

*Low-fidelity prototype. Click the image to try it in Figma.*

## The problem

Healthcare workers spend more time fighting their charting systems than using them. In 15 interviews with nurses, nursing and medical students, physicians, EMS, and healthcare leaders, four problems kept coming up:

- excessive documentation
- fragmented patient information
- critical information that's hard to find
- frontline staff having little say over the tools they use

Nursing students feel this first. One student nurse described her chart as "a scavenger hunt" and once spent 10 minutes looking for a patient's dry weight before giving up and asking a nurse.

## What we're building

Practice on realistic charts built from synthetic patients ([Synthea](https://synthea.mitre.org/)) in a structured FHIR data layer. No real patient data, ever.

- **Chart retrieval drills:** timed practice finding key facts, like baselines and lab trends, in a realistic, cluttered chart.
- **Chart-grounded feedback:** notes and SBAR handoffs are checked against the chart's actual data. Missing information, contradictions (for example, "lungs clear" when the chart shows crackles), and nonstandard wording are flagged, and every flag links to the chart evidence behind it.

Both core features are designed to be free for students.

## Why it's different

Academic EHRs teach data entry on clean charts and rely on instructor grading. Simulations and AI tutors score notes against an answer key or rubric. The tools we reviewed don't drill students on finding information in a messy chart or check notes against the chart itself. Clinova is designed to complement tools like SimChart, not replace them.

The feedback engine is planned around trained models rather than a general-purpose chatbot: a fine-tuned clinical encoder for claim extraction and a contradiction classifier that compares note claims to structured chart data.

## Timeline

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px', 'lineColor': '#94a3b8', 'cScale0': '#2e7d32', 'cScaleLabel0': '#ffffff', 'cScale1': '#b45309', 'cScaleLabel1': '#ffffff', 'cScale2': '#475569', 'cScaleLabel2': '#ffffff'}}}%%
timeline
    section Research and design · done
        Sep 2026 : 1 Problem discovery
        Sep to Oct 2026 : 2 User research
        Oct to Nov 2026 : 3 Market validation
        Nov to Dec 2026 : 4 Prototyping
    section Build · next
        Jan to Feb 2027 : 5 Core platform
        Feb to Mar 2027 : 6 Feedback models
        Apr 2027 : 7 Student testing
        May 2027 : 8 Release
```

| Phase | When | Status | Focus |
|---|---|---|---|
| [1. Problem discovery](phases/01-problem-discovery/README.md) | Sep 2026 | Done | Picked the domain, mapped existing tools, listed assumptions to test |
| [2. User research](phases/02-user-research/README.md) | Sep to Oct 2026 | Done | 15 interviews, thematic analysis, personas |
| [3. Market validation](phases/03-market-validation/README.md) | Oct to Nov 2026 | Done | Competitor teardown, market sizing, positioning |
| [4. Prototyping](phases/04-prototyping/README.md) | Nov to Dec 2026 | Done | Nine sketch concepts, information architecture, 12-screen clickable prototype |
| 5. Core platform and drills | Jan to Feb 2027 | Planned | Synthetic patient data layer, chart viewer, timed retrieval drills |
| 6. Feedback models | Feb to Mar 2027 | Planned | Claim extraction and contradiction detection, trained on notes with planted errors |
| 7. Student testing | Apr 2027 | Planned | Evaluate with real student notes written on synthetic patients |
| 8. Release | May 2027 | Planned | Public release of the free core features |

Key decisions and pivots are logged in [docs/decisions.md](docs/decisions.md).

## Repository

```
docs/      team charter and decision log
phases/    one folder per phase: goals, findings, and the documents produced
```

## My role

I'm John Le (JoL on the [team page](docs/team.md)).

- **Started the project.** Picked healthcare as the domain, recruited the team, and co-wrote the team charter.
- **Steered toward open data.** Hospital data access wasn't realistic, so I pushed to build on open and synthetic datasets. [Synthea](https://synthea.mitre.org/) became the base of the product.
- **User research.** Recruited and interviewed participants, and worked on the [thematic analysis](phases/02-user-research/report.md#2-themes) that turned 15 interviews into four themes.
- **Market and pivot.** Wrote the [SimChart teardown](phases/03-market-validation/report.md#elsevier-simchart), which found the gap Clinova fills: documentation practice with no feedback checked against the chart. Helped make the [pivot to nursing students](docs/decisions.md).
- **Design.** Sketched two of the three [core concepts](phases/04-prototyping/report.md#2-wireframe-concepts), Chart-First and Mobile Drill Cards. The prototype's sidebar and core loop (dashboard, Chart Hunt drill, SBAR editor, feedback, progress) come from Chart-First, and Mobile Drill Cards showed that a full chart doesn't fit a phone, which led to the desktop-only decision. Built the base [information architecture](phases/04-prototyping/information-architecture.md) and tied each feature to [interview evidence](phases/04-prototyping/report.md#4-evidence-from-our-interviews).

## Team

Six people with backgrounds in ML/AI engineering, cybersecurity, and software engineering. See [docs/team.md](docs/team.md).
