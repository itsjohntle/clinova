# Phase 4: Prototyping

**Status:** Complete (November to December 2026)

**Outcome:** A 12-screen clickable prototype built around one loop: find facts in a chart under a timer, write an SBAR handoff, and get feedback that links each flag to the chart.

**Try it:** [clickable prototype in Figma](https://www.figma.com/proto/P6OFGLbkMCMVz28QqENAX3)

## Goal

Turn the interview findings and the market gap into a design we could test and build: decide which features make the cut, how screens connect, and what a student does from login to feedback.

## What we did

- Sketched [nine wireframe concepts](wireframes/) by hand, then narrowed to three core directions: Chart-First, Mobile Drill Cards, and Split-Screen Workspace.
- Combined the best parts of each into seven features, each traced to interview evidence, a market gap, and a usability principle.
- Mapped the [information architecture](information-architecture.md): 12 screens, 4 user journeys, and the components and interactions on each screen.
- Built a grayscale, low-fidelity prototype in Figma: 12 screens, 92 interactive hotspots, and no dead ends.

## The core loop

```mermaid
flowchart LR
    A[Choose a case] --> B[Chart Hunt drill]
    B --> C[Write SBAR]
    C --> D[Feedback with chart evidence]
    D --> E[Progress]
    D -. Fix in editor .-> C
```

## Screens

**Chart Hunt drill:** find the baseline dry weight under a timer, in a chart with a duplicate entry as clutter.

![Chart Hunt drill](screens/chart-hunt-drill.png)

**SBAR editor:** four panels with a chart peek. Clicking a value inserts it with its source.

![SBAR editor](screens/sbar-editor.png)

**SBAR feedback:** the note says SpO2 95% on room air, and the chart shows 91% on 2 L. Every flag links to the chart value behind it.

![SBAR feedback](screens/sbar-feedback.png)

## Design decisions

| Decision | Why |
|---|---|
| Sidebar outside the drill, linear path inside it | Students move freely between areas, but the drill stays timed and measurable |
| Every flag links to chart evidence | The student checks the correction instead of trusting it |
| Desktop only | A full chart with tabs and a flowsheet doesn't fit a phone, and two platforms is too much for our team |
| Feedback after submit, not while typing | The student does the checking first |
| Light instructor features | A role at login and notes on the drill brief address faculty adoption without a full grading tool |

## Limits

- Five of our 15 interviews were with students, so student evidence is thin.
- The prototype hasn't been usability tested with nursing students.
- Feedback in the prototype is mocked. It shows how flags will look, not a working engine.

## Documents

- [Report](report.md): concepts, features and their sources, interview evidence, usability principles, market fit
- [Information architecture](information-architecture.md): screen map, screen contents, user journeys
- [Wireframes](wireframes/): all nine hand-drawn concepts
- [Screens](screens/): prototype screenshots

All patient data in the prototype is synthetic.
