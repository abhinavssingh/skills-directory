# API Layer Architecture – Skills Guide

## Purpose

Enable agents to design robust, secure, and scalable APIs.

## Key Decisions

- API style (REST / GraphQL / Async)
- Versioning strategy
- Gateway & management tooling
- Throttling & quotas

## Core Components

- API Gateway
- Authentication & authorization
- Rate limiting
- Logging & monitoring

## Best Practices

- Contract‑first design
- Backward compatibility
- Idempotent operations
- Consistent error handling

## Diagram Guidance

- External clients → API Gateway → Services
- Highlight security & rate limits

## RFP Narrative Template

> The API layer follows industry best practices, incorporating centralized governance, security enforcement, versioning, and lifecycle management.

## Quality Attributes

- Security ✅
- Scalability ✅
- Developer Experience ✅
