# Physical / Deployment Architecture – Skills Guide

## Purpose

Guide agents to design cloud, hybrid, or on‑prem deployment architectures suitable for RFPs.

## Key Decisions to Make

- Hosting model (Cloud / Hybrid / On‑Prem)
- Region & availability strategy
- Network isolation strategy
- Scalability & fault tolerance approach

## Common Patterns

- Single Region, Multi‑AZ
- Multi‑Region Active‑Passive
- Multi‑Region Active‑Active
- Hybrid (On‑Prem + Cloud)
- Edge + Cloud (CDN driven)

## Mandatory Diagram Elements

- Region(s) & Availability Zones
- VPC / VNET boundary
- Public & Private subnets
- Load balancer / ingress
- Application tier
- Data tier
- Secure access (VPN/Bastion)

## Diagram Guidance

- Use **logical + deployment** diagrams
- Prefer **C4 Model Level 2** for RFPs
- Show separation of concerns visually

## RFP Narrative Template

> The proposed solution adopts a highly available, fault‑tolerant physical architecture leveraging multi‑availability zone deployment, ensuring resilience, scalability, and operational stability.

## Non‑Functional Mapping

- Availability ✅
- Scalability ✅
- Reliability ✅
- Disaster Recovery ✅
