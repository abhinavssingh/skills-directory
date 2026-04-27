# Solution Architecture Skills Directory

## Purpose

This repository provides a structured, reusable **Solution Architecture knowledge base** to enable rapid, consistent, and high‑quality responses to RFPs, RFIs, and solution proposals.

It is designed for:

- Solution Architects
- Enterprise Architects
- AI Agents generating architecture content and diagrams

The goal is to **assemble proven architectural patterns**, not invent new ones per RFP.

---

## How to Use This Repository

### Step 1: Analyze the RFP

Extract:

- Functional requirements
- Non‑Functional requirements (NFRs)
- Constraints (security, compliance, legacy, cloud provider)

### Step 2: Map RFP Requirements to Skills Files

| RFP Requirement      | Skills File                        |
| -------------------- | ---------------------------------- |
| Deployment / Hosting | physical-architecture.skills.md    |
| UI / User Experience | frontend-architecture.skills.md    |
| API Strategy         | api-layer.skills.md                |
| Channel Optimization | bff-architecture.skills.md         |
| Core Logic           | business-logic.skills.md           |
| Data Management      | data-persistence.skills.md         |
| Performance          | caching-strategy.skills.md         |
| Security             | security-architecture.skills.md    |
| SLAs / Ops           | observability-operations.skills.md |

---

## Repository Structure

```text
│   README.md
│
├───prompt-library
│       Architecture_Extraction_Prompt.md
│       Diagram_Generation_Prompt.md
│       Performance_Scalability_Prompt.md
│       Physical_Architecture_Prompt.md
│       RFP_Architecture_Assembly_Prompt.md
│       Security_Architecture_Prompt.md
│
└───skills
        api-layer.skills.md
        bff-architecture.skills.md
        business-logic.skills.md
        caching-strategy.skills.md
        data-persistence.skills.md
        frontend-architecture.skills.md
        observability-operations.skills.md
        physical-architecture.skills.md
        security-architecture.skills.md
```
