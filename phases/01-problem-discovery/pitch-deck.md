# Phase 1 Pitch Deck: One Current Record from Fragmented Data

*September 17, 2026*

Slide-by-slide text of the Phase 1 pitch. The full written version is in the [Phase 1 report](report.md).

## 1. Domain and Problem Area

| | | |
|---|---|---|
| **Domain** | Focus area | Clinical decision support |
| | Ecosystem | Health IT / EHR ecosystem |
| **Target** | Primary users | Physicians and care teams |
| | Secondary users | Clinical researchers |
| **Problem** | Core challenge | Patient data is fragmented |
| | Impact | Review time competes with care |

## 2. Team and Roles

| Member | Role |
|---|---|
| QC | Lead, Back-End |
| TT | Testing, Front-End |
| CU | User Research, Back-End |
| JC | Testing, Development |
| JuL | Full-Stack |
| JoL | Back-End |

## 3. Operating Norms

- **Communication:** Discord, with weekly meetings Thursdays at 7:00 PM
- **Task tracking:** Discord Events
- **Performance issues:** set clear expectations, meet one-on-one, shift roles for a better fit
- **Missed deadlines:** communicate early
- **Disagreements:** each side presents its case, then the team votes

## 4. Mission

"To develop systems capable of unifying fragmented patient data and analyzing clinical data to improve healthcare outcomes."

1. **Unify patient data:** consolidate fragmented data across healthcare systems.
2. **Analyze clinical data:** find actionable insights and clinical patterns.
3. **Improve outcomes:** raise the quality of patient care and measurable health results.

## 5. Product Direction: AI-Supported Clinical Decision Support

1. **Data integration:** combine data from multiple sources to validate records.
2. **Pattern analysis:** models flag patterns, changes, or potential concerns.
3. **Clinical action:** a cohesive record plus data-backed suggestions.

## 6. Working Assumptions

1. Healthcare data is fragmented across healthcare systems.
2. AI identifies patterns and changes in large datasets better than humans.
3. AI suggestions support clinicians and do not replace them.
4. Training on diverse datasets reduces the potential for bias.
5. Patient privacy and data security are maintained.

## 7. Training Data: Publicly Available Datasets

- **Synthea:** synthetic patient records that resemble real healthcare data
- **MIMIC-IV:** de-identified clinical data from real hospital records
- **PhysioNet:** clinical research database
- **UCI Diabetes:** smaller dataset for testing pattern analysis

## 8. Market Landscape

| Category | Examples | Limitation |
|---|---|---|
| EHR-native exchange | Epic Care Everywhere, Oracle Health, Seamless Exchange | Works well inside one ecosystem, weak across different ones. |
| National exchange networks | CommonWell, Carequality, TEFCA/QHINs, eHealth Exchange | Deliver records across organizations, with no guarantee they are complete or consistent. |
| Newer clinical AI tools | Abridge, Nuance DAX, Aidoc, Viz.ai | Capture today's visit or read one scan. None builds the patient's full history over time. |

**The gap:** everyone moves the data around, but nobody turns it into one current, trustworthy record.

## 9. Business Model

- **Institutional contracts:** pilot partnerships with hospitals, academic medical centers, and clinics before scaling
- **Per-facility licensing:** pricing that scales with facility size

## 10. Differentiators

Existing tools transport and aggregate data, but none keeps a record that is continuously updated, comprehensive, and consistent.

- **Real-time analysis:** faster response to critical changes in patient status
- **Patient timeline:** easy review of record access and modification history
- **Severity scoring:** ranks records by severity to prioritize immediate care

## 11. Next Steps

1. **User interviews:** confirm how fragmented records affect clinical workflow and set a baseline for the severity filter.
2. **System requirements:** define functional and non-functional requirements from user input and legal requirements such as HIPAA.
3. **Architecture:** draft system diagrams for the patient timeline, real-time analysis, and severity filter.
