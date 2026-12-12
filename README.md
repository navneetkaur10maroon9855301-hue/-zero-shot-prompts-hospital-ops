Zero-Shot Prompts for Hospital Operations

**Competency:** CHO L3–4, CLO02 — Structured Zero-Shot Prompt Design  
**Repository:** `zero-shot-prompts-hospital-ops`  
**Framework:** R-T-C-F-C (Role, Task, Context, Format, Constraints)

## Overview

This repository contains five structured prompts for common hospital operations workflows: bed occupancy explanations, NABH news summaries, patient complaint classification, pre-surgery instruction translation, and TPA cashless-claim follow-up emails.

Each prompt adds role framing, task specificity, operational context, a defined output format, and constraints intended to reduce ambiguity and unsupported assumptions.

## Scorecard

| Task | Weak baseline | Strong prompt | Gain |
|---|---:|---:|---:|
| Bed Occupancy Rate | 2/5 | 4/5 | +2 |
| NABH news summary | 2/5 | 4/5 | +2 |
| Patient complaint classification | 2/5 | 4/5 | +2 |
| Pre-surgery translation | 3/5 | 3/5 | 0 |
| TPA delayed cashless claim email | 2/5 | 4/5 | +2 |
| **Average** | **2.20/5** | **3.80/5** | **+1.60** |

The relative average score increase is **72.7%** (1.60 ÷ 2.20). The strong-prompt scores are rubric-based assessments of prompt design, not measured or independently validated model-output scores. The pre-surgery translation prompt remains at 3/5 because the instruction needs stronger clinical safeguards before it can be considered ready for operational use.

## Scoring rubric

| Score | Label | Meaning |
|---:|---|---|
| 1 | Unusable | Vague or potentially unsafe; likely to produce unreliable output. |
| 2 | Weak (baseline) | Generic request with little context, formatting, or constraint guidance. |
| 3 | Acceptable | Clear intent, but important safeguards or workflow details are missing. |
| 4 | Strong | Most R-T-C-F-C elements are present; minor review or edits may still be needed. |
| 5 | Production-ready | Prompt and resulting output have been tested, reviewed, and approved for the intended workflow. |

## Prompts

### 1. 1. Explain 'Bed Occupancy Rate' to a new front-desk staff member (2/5 → 4/5)

```text
Role: Act as an experienced Hospital Operations Manager training new admissions staff.
Task: Explain what 'Bed Occupancy Rate' is, how it is calculated, and why it matters during patient check-in.
Context: Our 150-bed multi-specialty hospital uses real-time bed tracking to manage ER transfers and planned surgeries.
Format: Use a short definition, the standard formula (occupied bed-days ÷ available bed-days × 100 for a stated period), 3 bullet points on operational impact, and keep it under 150 words.
Constraints: Avoid complex statistical jargon, finance metrics (like ARPU), or academic definitions.
```

### 2. 2. Summarise a public news paragraph about NABH (2/5 → 4/5)

```text
Role: Act as a Hospital Quality & Accreditation Coordinator.
Task: Summarise the provided public news paragraph regarding NABH accreditation updates.
Context: The summary is for a weekly hospital leadership briefing focused on compliance and patient safety standards.
Format: Provide a 1-sentence headline takeaway followed by exactly 3 concise bullet points (max 60 words total).
Constraints: Do not speculate beyond the provided text, omit promotional fluff, and do not invent accreditation rules.
```

### 3. 3. Classify a patient complaint (billing, waiting time, staff behaviour, cleanliness) (2/5 → 4/5)

```text
Role: Act as a Patient Experience Triage Specialist.
Task: Classify the patient complaint into primary and secondary categories from: Billing, Waiting Time, Staff Behaviour, or Cleanliness.
Context: Complaints are logged into our hospital ticketing dashboard to route urgent service recovery to department heads.
Format: Output a 3-column Markdown table with columns: Primary Category, Secondary Category, and Key Evidence Phrase.
Constraints: Use ONLY the four allowed category names; do not write conversational filler or apologies.
```

### 4. 4. Translate pre-surgery fasting instruction into Hindi or Punjabi (3/5 → 3/5)

```text
Role: Act as a Certified Medical Interpreter in an Indian multi-specialty hospital.
Task: Translate the pre-surgery fasting (NPO) instruction into clear, polite, everyday Hindi (Devanagari script) and Punjabi (Gurmukhi script).
Context: This instruction is handed to elderly patients and their families at the pre-anesthesia checkup clinic.
Format: Present two clearly labeled sections (Hindi and Punjabi), each with a bold warning header and 3 short bullet points.
Constraints: Use everyday vocabulary. Translate only the fasting instructions supplied by the treating anaesthesia team; do not add or change fasting times or restrictions. If the source instruction is unclear, flag it for clinical confirmation. Do not present this translation as a substitute for the hospital's individualized instructions.
```

### 5. 5. Write an email to a TPA about a delayed cashless claim (2/5 → 4/5)

```text
Role: Act as a Hospital Insurance & TPA Desk Executive.
Task: Draft a formal follow-up email requesting urgent status and approval on a delayed cashless pre-authorization/claim.
Context: Patient [Patient Name], Policy #[Policy No.], Claim ID #[Claim ID], admitted on [Date] for [Procedure]; final bill submitted over 6 hours ago.
Format: Professional email with a clear subject line, concise 2-paragraph body, and a bulleted summary of claim details (under 180 words).
Constraints: Maintain a firm, courteous professional tone; do not threaten legal action or disclose unnecessary clinical history.
```

## Safety and implementation notes

- **Clinical instructions:** Translation must preserve the exact instructions issued by the treating anaesthesia team. Do not infer fasting start times, extend restrictions, or replace individualized clinical advice. Escalate unclear source instructions for clinical confirmation.
- **Bed occupancy:** State the reporting period and use a consistent definition of occupied and available bed-days. Confirm local reporting conventions before using the calculation in dashboards.
- **NABH summaries:** Supply the source paragraph. The model should summarize only that source and must not invent accreditation requirements or updates.
- **Complaint classification:** Use the allowed categories consistently. Route urgent or ambiguous complaints to the responsible hospital team rather than treating the classification as a clinical decision.
- **TPA communication:** Replace placeholders with verified claim information and follow the hospital's approved escalation process. Do not include unnecessary patient or clinical information.
- Review all generated content with the relevant hospital operations, quality, clinical, or insurance owner before operational use.

## Files

- `prompts.md` — this prompt collection and scorecard.
- `hospital-ops-prompt-log-corrected.xlsx` — corrected prompt log and scorecard workbook.
- `hospital-ops-guide-corrected.docx` — updated execution guide and evaluation scorecard.

## Suggested validation

Test each prompt with several representative, de-identified examples. Record output accuracy, instruction adherence, formatting, safety issues, and the amount of human editing required. Update scores only after those tests are completed and documented.
