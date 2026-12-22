# sql-query-tuning

Measure and improve a slow SQL query.

## Use it

- "Tune this slow orders query using its plan."
- "Explain why this PostgreSQL query scans the whole table."

## Inputs and access

A Render Postgres connection is optional for read only EXPLAIN and schema inspection; otherwise supply SQL, schema, indexes, and an execution plan. Avoid production writes.

## What to provide

SQL and parameters, schema, indexes, row counts, execution plan, environment, and latency target.

## What you get

A measured bottleneck, candidate change, before and after plans, and tradeoffs.

## How to judge the result

The faster query returns equivalent results under representative parameters.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
