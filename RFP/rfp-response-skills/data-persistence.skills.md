# Data & Persistence Strategy – Skills Guide

## Purpose

Guide agents to choose appropriate storage technologies per domain.

## Storage Patterns

- RDBMS for transactions
- NoSQL for scale & flexibility
- Object storage for documents/media
- Event stores for async workflows

## Key Decisions

- Consistency vs availability
- Transaction scope
- Schema evolution
- Data ownership

## Diagram Guidance

- Map services → databases
- Avoid shared database anti‑patterns
- Clearly label data responsibility

## RFP Narrative Template

> The solution adopts a polyglot persistence approach, ensuring each data domain uses the most appropriate storage technology for performance and reliability.

## Quality Attributes

- Data integrity ✅
- Scalability ✅
- Compliance ✅
