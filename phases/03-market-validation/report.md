# Phase 3 Report: Market and Competitor Review

*November 2026*

## 1. Where we started

Our [Phase 2 interviews](../02-user-research/report.md) with 15 healthcare workers produced four themes: excessive documentation, fragmented patient information, information that is hard to find, and frontline staff having little say over their tools. Every one of these problems lives inside hospital EHR systems. Outside developers can't reach those systems without approvals and patient data agreements we had no realistic path to. So we followed the evidence toward the people in our interviews we could actually build for: students.

Our refined concept is a charting practice platform for nursing students, built on synthetic patients generated with Synthea.

- Students practice on realistic, cluttered charts that mirror what they face in clinicals.
- They complete timed drills to find key facts, such as a baseline or a lab trend.
- They write assessment notes and SBAR handoffs that are checked against the chart's actual data, with flags for missing information, contradictions, and nonstandard wording.

This targets [Maya, our primary persona](../02-user-research/personas.md), and the student participants (P1, P2, P3, P12, P13), who described spending more time hunting through tabs and second-guessing themselves than learning about their patients. Because students can practice on their own, they don't have to wait on an instructor for feedback.

We used this review to find where competitors leave gaps and to decide where to spend limited build time. Academic EHRs already cover basic charting practice and instructor grading. Other simulation products already give instant feedback on notes. Leading with either would put us against established products. So we focused on two things: training students to find information in a messy chart, and checking their notes against the patient record itself. That makes our two core features the chart retrieval drills and the chart-grounded feedback engine. It also commits the architecture to a structured FHIR data layer, since feedback depends on comparing what the student writes to real chart values.

## 2. Market overview

Our target users are nursing students. U.S. schools enrolled 283,303 students in entry-level BSN programs in 2025, up 7.6% from the year before [1]. We also reviewed the EHR, interoperability, and AI documentation markets because they shape the systems students are training for.

### Size and growth

| Segment | Current size | Projected size | Annual growth (CAGR) | Source |
|---|---|---|---|---|
| EHR | $31.2B (2024) | $40.4B (2030) | 4.4% | P&S Intelligence [4] |
| Interoperability | $5.04B (2025) | $8.62B (2030) | 11.3% | Mordor Intelligence [5] |
| AI clinical documentation | $1.2B (2025) | $15.1B (2035) | 28.8% | Astute Analytica [2] |

Technavio projects 21.8% annual growth for the related ambient clinical intelligence market from 2025 to 2030 [3].

### Major players

EHR vendors are the largest players because they are built into how hospitals run. Epic is used in about 43% of US acute care hospitals, ahead of Oracle Health and MEDITECH [6].

AI scribes are growing quickly. Microsoft and Abridge lead the ambient scribe market with about 33% and 30% of it [7].

EHRs store the data and AI scribes write the notes. Neither helps someone in training find and trust what is already in the chart, which is the gap our interviews kept pointing to.

### Industry trends

Ambient AI is spreading fastest in hospitals on Epic: 62% of them had adopted an ambient AI tool by mid-2025 [8]. In one study of 263 clinicians, burnout fell from 51.9% to 38.8% after 30 days of use [9]. Trust is still the open question in a field that depends on accuracy. In our interviews, P7 described a chart summary that listed an old EKG as the latest when a newer one was on file. Summaries can be wrong without warning, so any AI-written summary needs checks that trace back to the chart.

More records are also moving between systems. Records exchanged through TEFCA, the national exchange network, grew from about 10 million in January 2025 to nearly 500 million by February 2026, and passed 1 billion that summer [10]. By September 2026, about 24,500 organizations were participating [11]. As more outside records arrive, charts get bigger and harder to navigate, which means students need more practice finding what matters.

The people who use these tools usually aren't the ones who buy them. Frontline staff want less documentation and faster information retrieval, but organization leaders make the final call. In nursing education, that means faculty and programs decide what students use.

## 3. Competitors

We reviewed three products. Elsevier SimChart is a direct competitor that offers nursing documentation practice. AMBOSS and Boards & Beyond are indirect competitors: they don't teach charting, but they compete for the same students' study time and budget.

### Elsevier SimChart

**What it is:** a web-based simulated EHR where nursing students practice documentation. It is part of Elsevier's nursing suite, which also covers coursework, NCLEX preparation, and clinical judgment.

**Who it's for:** LPN and RN programs. Schools and faculty adopt it, and students use it in courses, sim labs, and clinicals.

**Pricing:** institutional adoption. Students usually get access through a school code. The access card lists at $344.99 [13].

**Users:** students in programs that use Elsevier's nursing suite. Elsevier doesn't publish a user count.

**Hands-on review:**

- *First impressions:* the interface looks dated. The sidebar is dense, with many text blocks and nested tabs.
- *Strengths:* the dated look resembles many hospital systems, which helps students adjust to what they'll see in clinicals. Data is clearly labeled and organized into folders.
- *Onboarding:* there is no in-app guide, only videos on Elsevier's website. The number of tabs is a lot for a new user.
- *Gaps:* students chart in free text with no warnings, spellcheck, or feedback, so nothing checks a note against the chart. Typing long notes by hand is the same time burden our interviewees described.

**What students say:** SimChart has no ratings on the App Store, G2, or Capterra because programs choose it, not students. A 2024 survey of 72 nursing students at Howard University found that 85% considered it useful in their program and 79% said it gave them realistic documentation practice [12]. Usability was the weak point: only 36% found it easy to navigate, and fewer than half (46%) found it useful for NCLEX prep. The authors note that cost limits adoption at some schools. Overall, students see SimChart as worthwhile practice, but frustrating to use.

### AMBOSS

**What it is:** a medical learning and reference platform that combines a searchable library, exam practice, study tools, and clinical reference.

**Who it's for:** medical students, residents, and physicians, for exam prep and clinical decision support.

**Pricing:** the student membership is $149 per year and includes the library and 50 Qbank questions per month [15]. Unlimited Qbank access is sold separately. A free trial is available.

**Users:** more than 2 million [14]. AMBOSS reports that 66% of US medical students use it for exam prep.

**Hands-on review:**

- *First impressions:* the site is clean, with one box in the center that serves as both AI chat and search, and tabs for Learning, Clinical Care, and Teaching. Beyond that, the labels don't explain much about what each area does.
- *Strengths:* AI Mode builds question sets from a prompt and learning objectives, filters by exam, system, and discipline, and can build sessions from uploaded files. Questions support highlighting, lab panels, and explanations for each answer, followed by a performance summary with suggested topics. The library has articles, images, illustrations, and guidelines.
- *Onboarding:* our new trial account was locked on first sign-in, and support restored it by email. AI Mode shows a long disclaimer before each question. There are many entry points for the same task, and the AI won't help you find your way around the site. Some media, like a 3D skull model, loaded slowly.
- *Gaps:* no EHR or charting practice, and nothing for fragmented records or handoffs. Study plans looked the same across different learning objectives. The Teaching section requires institutional access.

**What students say:** the library app has a 4.9 average from 5.2K ratings on the App Store and 4.7 from 1.8K on Google Play. Trustpilot shows 3.0 from 16 reviews [16]. Positive reviews say the questions and explanations are well written and thorough, and many students use it during short breaks on clinical rotations. Negative reviews focus on the mobile app itself: small text, crashes, and missing features. Some find the format less exam-like, and some mention cost.

### Boards & Beyond

**What it is:** an online platform that pairs video lessons with board-style questions, so students can learn a topic, quiz themselves, and track performance in one place.

**Who it's for:** medical students preparing for the USMLE and COMLEX-USA.

**Pricing:** paid subscription, sold to individuals and through school licenses.

**Users:** more than 110,000 MD and DO students, mostly in the US [17].

**Hands-on review:**

- *First impressions:* clean and well organized, with a large library of PDFs, slides, and videos.
- *Strengths:* students can isolate the subjects they need, work through text and video material, and save notes for later.
- *Onboarding:* the amount of material can be overwhelming, and students have to plan their own study path without guidance.
- *Gaps:* teaching is limited to video and multiple-choice questions. It explains how documentation is done, but gives no way to practice it.

**What students say:** Boards & Beyond has no app and no ratings on the App Store, G2, or Capterra. Review sites with small samples skew negative: 2.8 on Trustpilot and 3.1 on WorthePenny [18]. Reddit gives a fuller picture. In an r/medicalschool thread, most replies defended it, praising the in-depth explanations, the slides as a quick second-pass review, and the videos as an overview before lectures. Students see it as a strong core resource for exam prep, but it is passive learning with no hands-on practice of clinical skills like charting.

### Feature comparison

Clinova features are marked **Planned** because none are built yet.

| Feature | SimChart | AMBOSS | Boards & Beyond | Clinova |
|---|---|---|---|---|
| **Charting and EHR practice** | | | | |
| Simulated EHR environment | ✓ | ✗ | ✗ | Planned |
| Realistic hospital-style chart layout | ✓ | ✗ | ✗ | Planned |
| Free-text documentation practice | ✓ | ✗ | ✗ | Planned |
| SBAR handoff practice | ✓ | ✗ | ✗ | Planned |
| Timed chart-retrieval drills | ✗ | ✗ | ✗ | Planned |
| **Feedback and AI support** | | | | |
| Instant automated feedback on notes | ✗ | ✗ | ✗ | Planned |
| Feedback checked against chart data | ✗ | ✗ | ✗ | Planned |
| Flags missing info or contradictions | ✗ | ✗ | ✗ | Planned |
| Flags nonstandard wording or spelling | ✗ | ✗ | ✗ | Planned |
| AI-generated practice questions | ✗ | ✓ | ✗ | ✗ |
| AI assistant for clinical questions | ✗ | ✓ | ✗ | ✗ |
| **Learning and study tools** | | | | |
| Question bank and exam prep | ✗ | ✓ | ✓ | ✗ |
| Video lessons | ✗ | Partial | ✓ | ✗ |
| Medical reference library | Partial | ✓ | Partial | ✗ |
| Performance analytics | Partial | ✓ | ✓ | Planned |
| Personalized study guidance | ✗ | Partial | ✗ | Planned (partial) |
| Highlighting and note-taking | ✗ | ✓ | ✓ | ✗ |
| **Usability and onboarding** | | | | |
| Built-in onboarding guide | ✗ | Partial | ✗ | Planned |
| Clear navigation for new users | ✗ | Partial | Partial | Planned |
| Mobile app | ✗ | ✓ | ✗ | ✗ |
| **Access and cost** | | | | |
| Built for nursing students | ✓ | ✗ | ✗ | ✓ |
| Usable without an instructor | ✗ | ✓ | ✓ | Planned |
| Free trial or free tier | ✗ | ✓ | ✓ | Planned |
| Student cost | $344.99 or school code | $149/yr, Qbank extra | Paid subscription | Core features planned free |

## 4. Positioning

### SWOT

| Strengths | Weaknesses |
|---|---|
| **Clear training focus:** practices one task, finding the relevant information in a complex chart and communicating it accurately, instead of teaching content or testing recall. | **Synthetic data needs shaping:** Synthea produces patient records, but we still have to turn them into nursing-relevant charts with realistic clutter, useful baselines and trends, and note-writing tasks. |
| **Feedback tied to the chart:** comparing notes and SBARs with source data can flag omissions, contradictions, and unclear wording, connecting chart review to documentation quality. | **AI feedback needs careful validation:** the system must tell a real contradiction from an acceptable paraphrase and avoid marking sound documentation as wrong. Instructors may need clear rubrics and a way to adjust feedback. |
| **Synthetic patients:** Synthea supports repeatable practice without using real patient records. | **Has to fit into coursework:** students and faculty may already use SimChart or other required platforms, so a standalone tool could add another login, workflow, or fee. |

| Opportunities | Threats |
|---|---|
| **Stand apart from study tools:** AMBOSS and Boards & Beyond focus on knowledge and exam prep. We can focus on chart navigation, synthesis, and clinical communication. | **SimChart is already in place:** it is built for course-based EHR practice, which gives it a strong position in the closest category. |
| **Complement existing EHR education:** add short drills, measurable retrieval skills, and chart-grounded feedback alongside SimChart. A course or LMS connection would make it easier for faculty to assign. | **School adoption is slow:** programs may require faculty review, accessibility and privacy checks, curriculum alignment, and procurement approval. |
| **Progressive practice:** scenarios can build from locating a baseline to reconciling conflicting values and writing a concise SBAR supported by the record. | **Trust and safety:** inaccurate feedback could teach students the wrong habits. Every flag needs to point to the chart facts behind it. |

### Where each product sits

Positions are the team's judgment from the hands-on reviews above.

```mermaid
quadrantChart
    title Chart practice vs. feedback tied to the chart
    x-axis Content and exam prep --> Chart practice
    y-axis Instructor grading or none --> Instant feedback tied to the chart
    quadrant-1 Our target
    quadrant-2 Instant feedback, no chart
    quadrant-3 Content only
    quadrant-4 Chart practice, graded by instructors
    SimChart: [0.8, 0.2]
    AMBOSS: [0.15, 0.55]
    Boards & Beyond: [0.1, 0.35]
    Clinova (planned): [0.85, 0.85]
```

### Value proposition

Clinova sits between EHR simulators and exam-prep tools. It gives nursing students realistic charts built from synthetic patients, timed drills to find critical facts and trends, and feedback that checks notes and SBAR handoffs against the source chart, with each flag tied to specific chart evidence. The plan is to build a prototype with reliable data checks, validate its feedback against nursing instructor rubrics, then pilot it in nursing courses and expand through faculty tools and LMS integration.

## 5. Conclusions

None of the three tools offers timed retrieval drills or feedback checked against the chart. Our interviewees struggled less with medical knowledge than with chart work: finding a baseline, trusting a value, and documenting it correctly. SimChart offers documentation practice without automated feedback and is hard to navigate. AMBOSS and Boards & Beyond teach content with no chart practice. Since real EHR access is out of reach, a platform built on synthetic patients and centered on retrieval drills and chart-grounded feedback is both feasible and distinct.

- **Compete on retrieval and grounded feedback.** None of the products we reviewed offers them, so they get most of our build time.
- **Complement SimChart.** Faculty make adoption decisions, so short, assignable drills that fit existing coursework are easier to adopt.
- **Make every AI flag traceable.** Each flag links to the chart value behind it, so students can check the feedback themselves.
- **Be realistic without being confusing.** The chart should feel like a real EHR, without SimChart's hard navigation or AMBOSS's many entry points.

## 6. Next steps (Phase 4)

- **Information architecture:** site map for students (dashboard, chart view, drills, note and SBAR editor, feedback, progress) and instructors (assignments, results, rubrics).
- **Chart data model:** map the Synthea FHIR resources we use (Patient, Encounter, Observation, Condition, MedicationRequest, notes) to chart tabs.
- **Wireframes:** low-fidelity wireframes for five flows: onboarding, a retrieval drill, writing a note or SBAR, reviewing feedback, and instructor assignments.
- **Clickable prototype:** a mid-fidelity prototype of the drill and feedback flows.
- **Technical spike:** load at least 10 Synthea patients into a FHIR server, add realistic clutter, and show them in a basic chart view.
- **Feedback engine test:** run an early version on sample notes with planted errors, and record how many it catches and how many correct statements it wrongly flags.
- **Usability check:** test the prototype with nursing students.

Together, these will show whether the structure works, whether synthetic data can drive a realistic chart, and whether chart-grounded feedback can be trusted.

Numbers in brackets refer to [sources](sources.md).
