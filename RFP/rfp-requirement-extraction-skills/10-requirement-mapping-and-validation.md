# Step 10: Map Requirements to Architecture & Validate Gaps

## Objective

Create traceability and reduce delivery risk.

## Mapping Table

| Requirement       | Type | Architecture Decision |
| ----------------- | ---- | --------------------- |
| High availability | NFR  | Multi-AZ              |
| Secure access     | NFR  | IAM + OAuth           |
| SAP integration   | FR   | Adapter API           |

## Gap Handling

- Identify ambiguities
- Raise clarification questions
- Document assumptions

## Final Outputs

- Requirement → Architecture mapping
- Risk & assumption register
- Artifact type → Markdown (.md)
- Exact folder path → e.g. root/artifacts
- File ownership / purpose → “authoritative source”
