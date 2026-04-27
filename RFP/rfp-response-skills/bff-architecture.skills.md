# Backend‑for‑Frontend (BFF) – Skills Guide

## Purpose

Help agents design UI‑optimized backend layers that decouple front‑end from core systems.

## When to Use

- Multiple client types (web, mobile, partners)
- Need for response aggregation
- Latency optimization
- UI‑specific transformations

## Common Patterns

- Dedicated BFF per channel
- GraphQL BFF
- REST aggregation layer

## Responsibilities

- API aggregation
- Payload shaping
- Authentication context propagation
- Caching UI‑specific data

## Diagram Guidance

- UI → BFF → Core services
- Clearly show separation from domain logic

## RFP Narrative Template

> A Backend‑for‑Frontend layer is implemented to optimize client interactions, reduce latency, and decouple user experience from backend service evolution.

## Benefits to Highlight

- Reduced frontend complexity
- Improved performance
- Better API governance
