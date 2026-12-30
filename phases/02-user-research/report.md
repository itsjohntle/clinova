# Phase 2 Report: What 15 Interviews Told Us

*October 2026*

The electronic record holds both too much and not enough. Too much, because notes are written for auditors, payers, and courts as well as the next clinician. Not enough, because the facts someone needs at a handoff are often buried or locked in another system.

## 1. Participants

| ID | Role | Setting | Records used |
|---|---|---|---|
| P1 | Student nurse | Rotations at several large hospitals | Epic, CPRS |
| P2 | Student nurse, 4th year | Children's and academic hospitals | PowerChart, Epic |
| P3 | Student nurse | Hospital placement | Care Everywhere, paper downtime forms |
| P4 | Licensed vocational nurse | Rehabilitation facility | Facility EHR, recently replaced |
| P5 | Registered nurse | Federal and community hospitals | CPRS, Epic, TruBridge |
| P6 | EMT | Transport between facilities | Patient care report on a tablet |
| P7 | Anesthesiologist | Large integrated health system | Epic |
| P8 | Internist | Hospital, now outpatient | Cerner, Sunrise, Epic |
| P9 | Mental health assistant | Pediatric ER | Cerner, observation app |
| P10 | Retired physician | Managed care quality | Claims and encounter data |
| P11 | Operations and systems leader | Large health system | Epic, at the reporting level |
| P12 | Student nurse, 1st semester | Hospital rotation | Epic, paper reference sheet |
| P13 | Medical student, 2nd year | Not yet in clinical rotations | Paper-based history training |
| P14 | Medical assistant | Specialty clinic | Clinic EHR, moving to an in-house system |
| P15 | Registered nurse, clinic manager | Military health system | MHS Genesis, Joint Legacy Viewer |

## 2. Themes

A theme counts for a participant only if they raised it in their own words.

### Excessive documentation (11 of 15)

Charting often takes longer than the event it records. A restraint crisis is "like legit 5 minutes," while the process around it can take "an hour or two" (P9). P5 owes four assessments for each of five patients in the first three hours of a shift. P12 needs "30 to 45 minutes" to enter vitals and a morning assessment because she is "double-checking every single drop-down menu."

Part of the reason is that the next clinician isn't the only reader. EMT reports have to be "super bulletproof" in case of a lawsuit (P6). Physician notes that once took three lines now take "10 to 15 minutes" to meet coding requirements (P8).

> "I can't spend so much of my time on an administrative burden. I'd rather be assessing patients or educating patients instead of looking through piles of paper" (P15)

### Fragmented patient information (11 of 15)

Information is split at three levels:

- **Inside one record:** one Epic setup has "like six different tabs just for vitals" (P1).
- **Across applications:** P5 charts in one program, gives medications in another, and reaches physicians through Teams or a pager.
- **Across organizations:** P14 can't see records from offices on other software, and P15 said getting records from a civilian hospital "can be difficult."

We expected gaps between organizations. We didn't expect them inside one: patients from another clinic in the same health system sometimes arrive without their prenatal records (P1).

```mermaid
flowchart LR
    A[Outside hospital] -->|"Records not linked,<br/>incomplete, or late<br/>(P1, P3, P7, P10)"| B[Admitting hospital]
    B -->|"Face sheet<br/>retyped by hand<br/>(P6)"| C[Transport]
    C -->|"Weekend arrivals come<br/>before records are scanned<br/>(P4)"| D[Nursing facility]
```

### Elusive information (11 of 15)

Often the information is there but hard to find. "You'll see six notes of the exact same thing with no differences, and you waste 30 minutes just skimming through them" (P1). Search doesn't always help, because "one doctor might say collarbone, one might say clavicle" (P1). The same result can sit in several places: "if I'm looking for someone's HIV results, I can actually look for it in, like, 4 different places" (P15).

Summaries can also be wrong without warning. P7 described one that reported an old EKG as the latest when a newer one was on file.

One participant saw it differently: P2 said gaps are rarely noticed because the verbal handoff fills them in.

### Little say over their tools (7 of 15)

Most people we asked said tool decisions happen above them, with "the hospital higher ups" (P2) or administrators who pick what is "easiest or like what they're partnered with" (P4). P11 described feedback as a "game of telephone" from staff to managers to developers. P14 was the exception: the clinic builds its own system, and staff meet with the software team every week.

Flexible systems cause trouble for leaders too. When a task can be charted three valid ways and the report reads only one, completed work looks undone (P11).

```mermaid
flowchart LR
    T[One task] --> A[Path A]
    T --> B[Path B]
    T --> C[Path C]
    A --> R[Report reads path A only]
    B -. missed .-> R
    C -. missed .-> R
    R --> X[Work looks undone] --> M[Charts checked by hand]
```

## 3. What people want

| Goal | Evidence |
|---|---|
| Time with patients, not screens | P1, P7, P9, P12, P15 |
| To understand a patient's current state, and why, quickly | "They have a condition, and all of a sudden it's fine now, but you don't know why" (P1). Also P7, P8, P12, P14 |
| Safe handoffs | "I know I'm not gonna miss anything" (P5, on a well-connected Epic setup). Also P9 |
| Records that are accurate and hold up later | P6, P9, P10, P11 |
| Less grunt work, with people still making the decisions | AI is fine "as long as they're the ones making the decision" (P9). Also P1, P6, P8, P15 |

## 4. Where work breaks down

| Pain point | What happens | Evidence |
|---|---|---|
| Re-documenting unchanged findings | Time spent with nothing new recorded, and a longer chart for the next reader | P1, P5 |
| Finding history by hand | Slow reviews and values copied manually | P1, P7, P12, P14 |
| Incomplete records at transitions | Decisions made on partial history | P1, P3, P4, P7, P14, P15 |
| Missed orders and buried alerts | Late labs and missed observations | P1, P5, P9 |
| Interruptions and short staffing | Lost place mid-task and delayed charting | P2, P4, P5, P14 |
| Several ways to record the same thing | Inconsistent baselines and manual audits | P9, P11, P15 |
| Summaries that are wrong without warning | Clinicians re-check what the record says | P7 |

## 5. How people work around it

| Workaround | Why |
|---|---|
| Paper summary sheets (P1, P2, P12) | "you don't have to dig around an electronic health record" (P1) |
| Asking a person instead of the record (P2, P3, P5, P9, P12) | Faster than searching |
| Reading everything, or keyword search (P1, P7, P12, P14) | No way to filter by trend or abnormal result |
| Templates, and charting in idle moments (P6, P8, P15) | Saves time later |
| Paper during outages (P3, P5, P9) | The system is down |
| Formal record requests (P3, P14, P15) | The other facility isn't connected |

Epic was the most praised system, but how well it worked depended on how each organization set it up.

## 6. Why this matters for students

Five of the 15 participants are students (P1, P2, P3, P12, P13). P12 runs into the same search problem as experienced clinicians, with restricted access and an instructor waiting for the answer. P13 is still learning to take histories on paper and hasn't reached the clinic yet. Clinova Study Assistant is designed to give students practice with realistic charts before they need those skills on a shift.

See [personas](personas.md) for how these findings come together, and the [Phase 2 summary](README.md) for design ideas and limits.
