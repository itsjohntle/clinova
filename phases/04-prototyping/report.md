# Phase 4 Report: Design Features and Why We Chose Them

*December 2026*

**Prototype:** [clickable low-fidelity prototype in Figma](https://www.figma.com/proto/P6OFGLbkMCMVz28QqENAX3) · [information architecture map in Figma](https://www.figma.com/design/P6OFGLbkMCMVz28QqENAX3) (page: DIA Map)

## 1. Product direction

Clinova Study Assistant is a web practice platform. A nursing student opens a synthetic patient chart, finds key facts under a timer, writes an SBAR handoff, and gets feedback checked against the chart's own data. This report explains which features from our wireframe sketches we kept, where each one came from, and the interview evidence and market gaps behind each choice.

The feature set is built around one core loop: choose a case, run a Chart Hunt drill, write an SBAR note, review feedback with chart evidence, and track progress. Everything else in the sketches either supports that loop or was left out.

We are building a desktop web app only. A full patient chart with tabs and a flowsheet doesn't fit a phone screen, and building for two platforms isn't realistic for a team our size.

## 2. Wireframe concepts

The team sketched [nine concepts](wireframes/) by hand on paper. Three of them became the core of the design. They differ in device, navigation, and core interaction, not just styling.

| | 1. Chart-First | 2. Mobile Drill Cards | 3. Split-Screen Workspace |
|---|---|---|---|
| **Device** | Desktop | Phone | Desktop |
| **Navigation** | Left sidebar (Home, Drills, Notes, Progress) | Bottom tab bar (Home, Cases, Drill, Me) | Hamburger menu and top tabs (Home, Patients, Workspace, Progress) |
| **Core interaction** | Move freely between drill, SBAR editor, and feedback from a dashboard | Tap a drill card, answer one question at a time, swipe through feedback cards | Pick a patient, write the SBAR with the chart open beside it, see flags while typing |
| **Screens** | Onboarding, Dashboard, Chart Hunt drill, SBAR editor with chart peek, Feedback, Progress | Home feed, Case library and search, Drill card, Feedback cards, Profile and class | Home, Patient list, Patient chart, Note workspace, AI grading, Progress report |
| **Strength** | Everything one click away; closest to a real EHR layout | Short, focused sessions; easy case search | Chart never leaves the screen while writing; feedback points to the exact chart value |
| **Weakness** | Dense; many choices for a first-time user | A full patient chart doesn't fit a phone | No timed drill; split panes are crowded on smaller laptops |

| Concept | Sketches |
|---|---|
| 1. Chart-First | [page 1](wireframes/concept-1-page-1.jpg) · [page 2](wireframes/concept-1-page-2.jpg) |
| 2. Mobile Drill Cards | [page 1](wireframes/concept-2-page-1.jpg) · [page 2](wireframes/concept-2-page-2.jpg) |
| 3. Split-Screen Workspace | [page 1](wireframes/concept-3-page-1.jpg) |

The other six concepts explored a linear drill flow, a notebook-style study page, and different dashboard and progress layouts. Ideas from them, like the drill brief with instructor notes and the per-question review, show up in the final screens.

![Concept 1: Chart-First](wireframes/concept-1-page-1.jpg)

## 3. Features and where they came from

We combined Concept 1's sidebar and EHR-style chart, Concept 2's one-question-at-a-time drill and searchable case library, and Concept 3's patient list, chart-beside-note workspace, evidence-highlighted feedback, and progress by SBAR section. Seven features made the final set.

| # | Feature | From | Why it's the best option |
|---|---|---|---|
| F1 | Timed Chart Hunt drill (5 questions, countdown, question counter) | 2 (one question at a time), with the chart layout from 1 | A fixed question count and visible timer make the skill measurable and repeatable. Free navigation lets students skip the hard part. |
| F2 | Chart viewer with tabs and a patient banner that stays on screen | 1 (chart tabs) and 3 (patient banner and flowsheet) | Interviewees lose time to tab sprawl. Tabs grouped by data type and a constant banner cut down on re-orienting. |
| F3 | SBAR editor with separate S, B, A, R panels and a chart peek | 1 (S, B, A, R panels) and 3 (chart beside the note) | Four panels teach structure, and the peek lets students check the chart without leaving the note. |
| F4 | Chart-grounded feedback, with each flag linked to the chart value it refers to | 1 (linked flags), 2 (flag cards), and 3 (evidence highlights) | None of the three competitors we reviewed offers this (Section 6). Evidence links let a student check the correction instead of just trusting it. |
| F5 | Progress view: find time by week, accuracy by chart section, most common SBAR flags | 1 (trend chart) and 3 (by SBAR section, weakest items) | Shows improvement over time and points to the weakest chart area and SBAR section. |
| F6 | Case library with specialty filters and search | 2 (search and specialty chips) and 3 (patient list filters) | Students pick practice that matches their rotation, without adding screens to the drill. |
| F7 | Light instructor touchpoints: a role at login, instructor notes on the drill brief, a class join code in settings | 1 (role at login), 2 (join a class), and 3 (assigned tasks on Home) | Faculty adoption was a risk named in [Phase 3](../03-market-validation/report.md). A light touchpoint addresses it without building a full grading tool. |

## 4. Evidence from our interviews

Our target user is [Maya, our primary persona](../02-user-research/personas.md), a nursing student early in her hospital rotations. She needs 30 to 45 minutes to chart one set of vitals and an assessment because she double-checks every drop-down. When her instructor asks for a heart failure patient's baseline dry weight, she clicks through notes for ten minutes and gives up. The prototype's demo case is built on that scenario: a 72-year-old heart failure patient and a drill question asking for the baseline dry weight.

| Participant | What they said | Feature it supports |
|---|---|---|
| P12, student nurse, first semester | Needs "30 to 45 minutes" to enter one set of vitals and a morning assessment because she is "double-checking every single drop-down menu" | F1 and F3: low-stakes practice before clinicals |
| P12, student nurse, first semester | The history is "buried in one tab," the labs in another, and the progress notes "somewhere else entirely" | F2: tabs by data type and a patient banner that stays on screen |
| P1, student nurse | "like six different tabs just for vitals" | F2 and F1: practice navigating tab sprawl |
| P1, student nurse | "you'll see six notes of the exact same thing with no differences, and you waste 30 minutes just skimming" | F1: charts include duplicate entries so students learn to find the one useful value |
| P1, student nurse | "one doctor might say collarbone, one might say clavicle" | F4: flags vague or nonstandard wording |
| P5, registered nurse | "I have to open up 20 different documents" | F1 and F2: the document hopping students will face on the floor |
| P11, operations leader | When one task can be charted several valid ways, reports miss the work | F3: one consistent note structure |
| P4, vocational nurse | "us nurses don't really have a say in what system we get to use" | F7: a light tool a student or instructor can adopt without a hospital system change |

Five of the 15 participants were students (four student nurses and one medical student), and student nurses have restricted system access. The other ten were practicing clinicians and leaders interviewed for our earlier concept, so we treat their charting pain as a picture of the environment students are about to enter, not as direct student feedback.

## 5. Usability principles applied

Each feature maps to a principle from Nielsen's ten usability heuristics, Norman's principles of feedback and constraints, or Krug's navigation guidance.

| Feature | Principle | How the design applies it |
|---|---|---|
| F1 Chart Hunt drill | Visibility of system status (Nielsen) | Countdown timer and a "2 of 5" counter are always on screen |
| F1 Chart Hunt drill | User control and freedom (Nielsen) | Skip, Retry, and the sidebar give a way out at every step |
| F2 Chart viewer | Recognition rather than recall (Nielsen) | Patient banner stays visible; tabs are labeled by data type so students don't have to remember where data lives |
| F3 SBAR editor | Constraints (Norman); match with the real world (Nielsen) | Four labeled panels guide what goes where; SBAR is the handoff format used in clinicals |
| F4 Feedback | Help users recognize, diagnose, and recover from errors (Nielsen) | Each flag names the problem, links to the chart value that contradicts the note, and offers Fix in editor |
| F4 Feedback | Feedback (Norman) | Flag counts and a "what you got right" panel appear right after submitting |
| F5 Progress | Visibility of system status (Nielsen) | Bars show find time by week and accuracy by chart section |
| F6 Case library | Flexibility and efficiency of use (Nielsen) | Search and specialty filters let returning students reach a case in one step |
| Sidebar | Consistency and standards (Nielsen); "you are here" indicators (Krug) | Same five destinations (Home, Cases, Drills, SBAR Notes, Progress) plus a profile chip on every screen, with the current page highlighted |

## 6. Market fit

[Phase 3](../03-market-validation/report.md) compared Elsevier SimChart, the closest competitor, with AMBOSS and Boards & Beyond. SimChart offers documentation practice without automated feedback and is hard to navigate: only 36% of surveyed students found it easy. AMBOSS and Boards & Beyond teach content with no chart practice. The feature set is built around that gap.

| Gap or competitor weakness | Our response | Feature |
|---|---|---|
| AMBOSS and Boards & Beyond teach content and exam prep, with no chart practice | Timed drills on synthetic charts with realistic clutter | F1, F2 |
| SimChart lets students chart in their own words, with no checks against the patient record | Feedback designed to compare the note to chart values, with a link to the evidence | F3, F4 |
| SimChart is hard to navigate (36% found it easy) | Persistent sidebar, patient banner, one linear path inside a drill | F2, navigation |
| Programs choose SimChart, and faculty adoption is a risk for us | Instructor notes on the brief and a role at login, without a full grading suite | F7 |
| A small team can't match large vendors feature for feature | Seven features on one core loop | Section 7 |

## 7. What we left out

We dropped several ideas from the sketches to keep the design focused on the core loop.

- **A mobile app (Concept 2).** A full patient chart doesn't fit a phone screen. Its one-question cards and case search carried over into the desktop drill.
- **Full instructor grading and assignment tools.** Instructor features stay light. Instructors who log in see the student screens plus instructor notes.
- **Free navigation inside a drill (Concept 1).** Removed so the drill stays measurable.
- **Live flags while typing (Concept 3).** Feedback comes after the student submits, so the student does the checking first.
- **Streaks and daily goals (Concept 2).** Left out. The onboarding tour stays short at three steps.

The prototype is grayscale on purpose. At low fidelity we were working out flow and how information is organized, not visual design. The feedback in the prototype is mocked: it shows how flags will look, not a working engine.
