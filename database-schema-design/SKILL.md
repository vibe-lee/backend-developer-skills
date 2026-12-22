---
name: database-schema-design
description: Design a relational database schema for an application feature. Use when asked to model entities, relationships, constraints, and indexes before implementing a migration.
---

# Database schema design

Model the application's data and invariants. Use database-migration when the user is ready to change an existing database.

## Inputs

Use the product behaviors, sample records, query patterns, current schema, data volume, and database engine. If the engine is unknown, keep the design conceptual and identify engine-specific decisions.

## Workflow

1. Extract entities, ownership, lifecycle, and invariants from real use cases. Separate facts stored in the database from values derived elsewhere.
2. Define keys, relationships, uniqueness, nullability, and referential behavior. Explain how the design prevents invalid states without overconstraining future cases.
3. Test the schema against important reads, writes, updates, and deletes using example records. Identify transaction boundaries and retention or privacy needs where relevant.
4. Propose indexes for evidenced access patterns, considering write cost and selectivity. Do not claim an index will help without a workload or plan.
5. Return a schema sketch, assumptions, rejected alternatives, and questions requiring product or operational input.

## Decision checks

- Write each invariant next to the table, key, or constraint that enforces it; mark invariants enforced only in application code.
- Test the model with at least one create, update, deletion, and important read example.
- Treat indexes as workload hypotheses with write cost, not as decoration on every foreign key.

## Safety rule

Do not encode an uncertain business rule as a database constraint until the owner confirms the invariant and existing data is checked.

## Output and connections

No live database is required for design. A Render Postgres connection, when available in the host app, can supply the current schema after the user selects the project and grants read access; other database connections can serve the same role. Do not inspect production data unnecessarily. In chat, work from sample data and DDL. Do not execute DDL or migrations as part of a design-only request.
