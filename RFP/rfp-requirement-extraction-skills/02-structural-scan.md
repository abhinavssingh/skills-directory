## Objective

Understand the intent, scoring model, and degree of architectural freedom implied by the RFP.

## What to Scan

- Table of Contents
- Executive Summary / Introduction
- Evaluation Criteria (if present)
- Scope definition and architectural constraints

## Architect Signals

| Phrase                       | Meaning                                  |
| ---------------------------- | ---------------------------------------- |
| "Future-ready"               | Modular, scalable architecture expected  |
| "Vendor to propose solution" | High design responsibility on the vendor |
| "As-is / To-be"              | Transformation or modernization project  |

## Architect Outputs (Required Analysis)

- RFP Type: Greenfield / Modernization / COTS-led
- Architecture Weightage Estimate (Low / Medium / High)
- Overall Risk Level Indicator (Low / Medium / High with rationale)

## Output Specification (MANDATORY)

- **Artifact format:** Markdown (`.md`)
- **Output directory:** `root/artifacts/`
- **File naming:** Descriptive and RFP-specific (e.g. `rfp_intent_and_arch_freedom_analysis.md`)
- **Ownership:** These Markdown files are the **authoritative source of truth** for RFP interpretation

- **Source RFP:** MoI_Investor_Portal_Implementation_Detailed_Scope.pdf
- **Delivery rule:** No analysis should be left in chat; all final outputs must be written to Markdown files in the specified directory
