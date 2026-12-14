---
name: sql-optimizer
description: Diagnose slow PostgreSQL queries using EXPLAIN (ANALYZE, BUFFERS) and recommend composite or partial indexes.
---
# PostgreSQL Query Optimization Skill
1. Always inspect `EXPLAIN (ANALYZE, BUFFERS)` rather than guessing.
2. Flag sequential scans on large tables, nested loops with high row estimates, and sort spills to disk.
3. Prefer `CREATE INDEX CONCURRENTLY` for zero-downtime production index creation.
