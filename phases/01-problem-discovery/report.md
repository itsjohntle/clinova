# Phase 1 Report: Initial Direction

*September 17, 2026*

This report records the team's starting direction before any user research. The team charter written in the same phase is in [docs/team.md](../../docs/team.md). For what changed afterward, see the [Phase 1 summary](README.md).

## 1. Domain and Problem Area

- **Domain:** Clinical decision support (Health IT / EHR ecosystem)
- **Target users:** Physicians and care teams, with clinical researchers as secondary users
- **Problem:** Fragmented patient data

## 2. Initial Concept

The initial concept was an AI-supported clinical decision support system that could handle patient data fragmented across healthcare systems. It would integrate clinical data pulled from multiple sources, validate patient records, and keep each patient's profile continuously updated. At the same time, its models would look for patterns, changes, or possible concerns in the patient's data. Clinicians would get a more complete record and data-backed suggestions to support their decisions.

The models would be trained on free and open access datasets, ranging from generated healthcare data to real, de-identified data:

- **Synthea:** synthetic patient records generated to resemble real healthcare data
- **MIMIC-IV:** de-identified clinical data from real hospital records
- **PhysioNet:** clinical research database
- **UCI Diabetes:** a smaller dataset for testing pattern analysis

## 3. Working Assumptions

1. Healthcare data is fragmented across healthcare systems, which makes it hard for clinicians to see a complete view of a patient's history or lifestyle. Combining data from multiple sources would reduce information gaps and give providers a more current and accurate patient profile, supporting more confident clinical decisions.
2. AI and machine learning are more capable than humans at identifying patterns or changes in large datasets, so using them would save time for clinicians seeing many patients.
3. Training on diverse datasets would reduce the potential for biased recommendations toward underrepresented populations.
4. AI suggestions would always serve as support, never as a replacement. Healthcare professionals remain solely responsible for final decisions.
5. Patient privacy and data security would be maintained, including compliance with all data regulations and HIPAA requirements.

## 4. Preliminary Market Space

| Category | Examples | Limitation |
|---|---|---|
| EHR-native exchange | Epic Care Everywhere, Oracle Health, Seamless Exchange | Work well for exchanging and integrating records within existing systems, but not across different ecosystems. |
| National exchange networks | CommonWell, Carequality, TEFCA/QHINs, eHealth Exchange | Locate and exchange records across organizations, but do not guarantee completeness, consistency, or reconciliation. |
| Newer clinical AI tools | Abridge, Nuance DAX, Aidoc, Viz.ai | Capture a single visit or read a single scan. None builds the patient's full history over time. |

**Gap:** Tools for transporting and aggregating health records already exist, but none produces a continuously updated, comprehensive, and consistent patient record.

**Planned differentiators:**

- **Real-time analysis:** faster response to critical changes in patient status
- **Patient timeline:** shows when the record was accessed and what was modified
- **Severity scoring:** ranks records by severity to show whether a patient needs immediate care

## 5. Business Vision

The software would create value by reducing the time healthcare professionals spend manually reviewing fragmented patient information. It would organize relevant data, highlight meaningful changes, and generate concise reports for professional review. This could improve workflow efficiency and support more informed conversations with patients.

- **Value:** being the layer that turns fragmented data into specific care decisions, and producing accurate reports from clinicians' observations
- **Revenue:** institutional contracts, starting with pilot partnerships at hospitals, academic medical centers, and clinics, then per-facility licensing priced by facility size
- **Long-term viability:** partnerships with clinics, hospitals, research organizations, and healthcare technology providers

Because the system would handle sensitive clinical information, privacy, security, transparency, and human review would be essential to building it responsibly.

## 6. Next Steps (as planned at the time)

1. **User interviews:** talk with clinical staff to confirm how fragmented records affect their workflow and to set a baseline for the severity filter.
2. **System requirements:** define functional and non-functional requirements from user input and legal requirements such as HIPAA.
3. **Data model and architecture:** draft architecture diagrams for the patient timeline, real-time analysis, and severity filter.
