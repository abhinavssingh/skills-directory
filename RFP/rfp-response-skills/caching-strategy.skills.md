# Caching Strategy – Skills Guide

## Purpose

Optimize system performance and reduce backend load.

## Cache Layers

- Browser cache
- CDN cache
- Application cache
- Distributed cache (Redis/Memcached)

## Common Patterns

- Cache‑aside
- Write‑through
- Time‑based expiration

## Key Decisions

- Cache invalidation strategy
- TTL policies
- Consistency requirements

## Diagram Guidance

- Show cache layers explicitly
- Indicate cache hit/miss paths

## RFP Narrative Template

> A multi‑layer caching strategy is implemented to minimize latency and optimize backend resource utilization while ensuring data consistency.

## Quality Attributes

- Performance ✅
- Cost efficiency ✅
