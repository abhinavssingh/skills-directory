# Step 4: Extract Non-Functional Requirements (NFR)

## Objective

Identify quality attributes that drive architecture.

## Explicit NFR Keywords

- Performance
- Availability
- Scalability
- Security
- Compliance

## Implicit NFR Signals

| Phrase          | Hidden NFR        |
| --------------- | ----------------- |
| 24x7 operations | High availability |
| Peak usage      | Elastic scaling   |
| Regulatory      | Audit & security  |

## Architect Responsibility

If missing, define assumptions and call them out explicitly.

## Output

- NFR list mapped to architecture drivers
- Artifact type → Markdown (.md)
- Exact folder path → e.g. root/artifacts
- File ownership / purpose → “authoritative source”
