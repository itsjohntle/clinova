# Information Architecture

12 screens and 4 user journeys. Screen numbers match the frames in the [Figma prototype](https://www.figma.com/proto/P6OFGLbkMCMVz28QqENAX3). The full map, with every component and interaction, is on the "DIA Map" page of the [Figma file](https://www.figma.com/design/P6OFGLbkMCMVz28QqENAX3).

## Screens

```mermaid
flowchart TB
    subgraph entry["Entry: before login"]
        S1["1 · Login"]
        S1b["1b · Onboarding tour"]
    end
    subgraph primary["Primary: in the sidebar, one click from anywhere"]
        S2["2 · Dashboard"]
        S3["3 · Case library"]
        S4a["4a · Drill brief"]
        S5a["5a · SBAR editor"]
        S6["6 · Progress"]
        S7["7 · Profile and settings"]
    end
    subgraph secondary["Secondary: reached from a primary screen"]
        S4b["4b · Chart Hunt drill"]
        S5b["5b · SBAR feedback"]
    end
    subgraph tertiary["Tertiary: drill results"]
        S4c["4c · Drill result"]
        S4d["4d · Drill summary"]
    end
    CV[["Chart viewer (component inside 4b and 5a)"]]

    S1 --> S1b --> S2
    S2 --> S3 --> S4a --> S4b --> S4c --> S4d
    S4d --> S5a --> S5b --> S6
    S5b -. Fix in editor .-> S5a
    S4b -.- CV
    S5a -.- CV
```

The sidebar (Home, Cases, Drills, SBAR Notes, Progress, plus a profile chip) appears on every screen after login, with the current screen highlighted. Sidebar links aren't drawn as arrows, to keep the map readable.

## What each screen holds

| # | Screen | Main components | Goes to |
|---|---|---|---|
| 1 | Login | Role toggle (student or instructor), email and password, synthetic-data notice | 1b |
| 1b | Onboarding tour | Three steps: Hunt, Write, Check. Shown on first login only. | 2 |
| 2 | Dashboard | Greeting and instructor assignment notice, stat tiles (drills, find time, SBAR accuracy), Chart Hunt and Write SBAR actions, continue-case card | 3, 4a, 4b, 5a |
| 3 | Case library | Search, six specialty filter chips, case cards (tag, patient, diagnosis, drill info) | 4a |
| 4a | Drill brief | Patient banner (name, MRN, allergy, diagnosis, code status), how it works, instructor notes, drill details | 4b, 3 |
| 4b | Chart Hunt drill | "2 of 5" counter and countdown, patient banner, chart viewer, answer field with "Where did you find it?" | 4c |
| 4c | Drill result | Answer, your time vs. class average, source quote from the chart, faster-path tip | 4d, 4b, 5a |
| 4d | Drill summary | Score, average time, fastest path, results list with review links | 4c, 4a, 3, 5a |
| 5a | SBAR editor | Four panels (S, B, A, R), autosave, word and section counter, chart peek, Check with AI | 5b |
| 5b | SBAR feedback | Summary chips (contradiction, missing, wording, passed), flag cards with a chart-evidence link on each, Fix in editor and Dispute flag, "what you got right" | 5a, 6, 2 |
| 6 | Progress | Average find time by week, accuracy by chart section, most common SBAR flags | Sidebar |
| 7 | Profile and settings | Profile card, preferences, specialty, class join code, log out | 2, 1 |

The **chart viewer** is a component, not a screen. Its tab rail covers Summary, Vitals, Labs, Meds/MAR, Notes, Orders, History, and I&O, with timestamped data and duplicate rows as clutter. In the SBAR editor it appears as a chart peek, where clicking a value inserts it into the note.

## User journeys

| Journey | Path | Goal |
|---|---|---|
| A · Onboarding | 1 Login → 1b Tour → 2 Dashboard | Student lands on the home screen |
| B · Choose a case | 2 Dashboard → 3 Case library → 4a Drill brief | A case that matches the rotation is ready |
| C · Chart Hunt drill | 4a Drill brief → 4b Drill → 4c Result → 4d Summary | Five facts found, timed and scored |
| D · SBAR and feedback | 4d Summary → 5a SBAR editor → 5b Feedback → 6 Progress | Note checked against the chart, progress updated |

In the demo case, the student's SBAR says SpO2 95% on room air. The feedback flags a contradiction and links to the chart, which shows 91% on 2 L of oxygen.
