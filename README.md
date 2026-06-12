# Analytics Portfolio — Ally Low

Data modeling and pipeline work built in production environments.

## Projects

### Workforce Utilization Model
Materialized view built on a recursive CTE that resolves a 4-level 
org hierarchy, with ramp exclusion logic that prorates available hours 
at week boundaries. Built in PostgreSQL, consumed by Metabase for 
weekly reporting.
- Tools: PostgreSQL, Metabase
- Key concepts: recursive CTEs, materialized views, org hierarchy 
  traversal, ramp period proration

### HubSpot Data Pipeline
Production sync pipeline with hybrid refresh strategy — open deals 
sync on every run, closed deals captured once and skipped thereafter, 
soft-delete on archived records. Handles rate limiting with exponential 
backoff.
- Tools: JavaScript, PostgreSQL, HubSpot API
- Key concepts: incremental sync strategy, soft deletes, API rate 
  limiting, upsert patterns

### View Architecture (target-setting vs. pacing)
Architecture decision to materialize the target-setting view 
(expensive recursive logic, refreshed on schedule) and keep the 
pacing view as a regular view reading from it (stays fresh without 
re-running heavy computation).
- Tools: PostgreSQL
- Key concepts: materialized vs. regular views, dependency management, 
  refresh orchestration

## Stack
PostgreSQL · Metabase · HubSpot API · JavaScript · SQL

## In progress
Learning Python and dbt. Building toward analytics engineering roles.
