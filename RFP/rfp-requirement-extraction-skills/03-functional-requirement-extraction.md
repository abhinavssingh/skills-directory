## Objective

Identify what the system must do by extracting functional requirements from the RFP.

## Extraction Technique

Scan the document for:

- Verb + Business Object statements
- User journeys and personas
- Explicit use cases
- Workflow and process descriptions

## Example

> "Users can submit applications and track status"

Extracted Functional Requirements:

- FR-01: Application submission
- FR-02: Application status tracking
- FR-03: User notifications

## Architect Mapping

For each functional requirement, identify:

- Domain (e.g., Investor, Opportunity, Content)
- Candidate services
- State handling requirements
- Workflow complexity (simple / multi-step / long-running)

## Required Outputs

- Functional Requirement List with unique FR-IDs
- Initial domain and service candidates mapped to each FR

## Output Specification (MANDATORY)

- **Artifact format:** Markdown (`.md`)
- **Output directory:** `root/artifacts/`
- **File naming:** Descriptive and RFP-specific
  _Example:_ `functional_requirements_baseline.md`
- **Ownership:** These Markdown files are the **authoritative source of truth** for functional requirements extraction
- **Source document:** `MoI_Investor_Portal_Implementation_Detailed_Scope.pdf`
- **Delivery rule:**
  All finalized outputs **must be written to Markdown files in `root/artifacts/`**.
  No final requirements should remain only in chat output.
