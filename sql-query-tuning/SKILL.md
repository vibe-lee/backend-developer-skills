---
name: sql-query-tuning
description: Diagnose and improve a slow SQL query using its execution plan and representative workload. Use when asked to tune a specific query, index choice, or database access path.
---

# SQL query tuning

Measure the query against representative data before changing SQL or indexes. Use performance-investigation for a wider application bottleneck.

## Inputs

Use the exact query and parameters, database engine and version, schema, relevant indexes, row counts, execution plan, and latency target. Remove secrets and sensitive data from shared plans.

## Workflow

1. Establish baseline latency and resource cost under realistic parameters. Inspect the plan for scans, joins, sorts, cardinality gaps, and repeated work; account for cache and concurrency.
2. Identify one dominant cause. Compare query shape, filtering, indexes, statistics, and application access patterns before choosing a change.
3. Test one candidate at a time in a safe environment. Consider index maintenance and write cost, not only the faster read.
4. Compare plans and measured timings under the same workload. Verify that the query returns equivalent results and respects ordering and null semantics.
5. Report the before and after evidence, chosen change, tradeoffs, and production validation needed.

## Decision checks

- Compare estimated and actual rows when a safe measured plan is available; a large mismatch may indicate statistics or correlation problems.
- Check result equivalence, parameter sensitivity, and ordering before accepting a faster query.
- State whether timings came from production, staging, or a local copy; avoid generalizing from unlike workloads.

## Safety rule

Treat production query experiments as operational changes: confirm cost and statement behavior before using measured execution or new indexes.

## Output and connections

Read-only schema and plan access helps; connect Render Postgres or the user's database provider in the host app when available. Never run expensive `EXPLAIN ANALYZE`, DDL, or writes on production without authorization. In chat, analyze pasted SQL, schema, and plans, and label estimates as unmeasured. For PostgreSQL, consult its current [EXPLAIN documentation](https://www.postgresql.org/docs/current/sql-explain.htm); do not apply PostgreSQL syntax to other engines.
