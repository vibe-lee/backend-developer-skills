---
name: database-migration
description: Plan or implement a database schema or data migration with compatibility and recovery checks. Use when asked to add or alter tables, columns, indexes, constraints, or stored data in a live application.
---

# Database migration

Make the data change safe for the application's deployment pattern and actual database. Never assume a migration is reversible simply because the tool can generate a down file.

## Inputs

Use the current schema, desired data shape, database engine and migration framework, application reads and writes, data size, rollout constraints, and backup policy. Ask for missing production facts before proposing irreversible steps.

## Workflow

1. Inspect existing migrations, models, queries, and deployment order. Identify old and new application versions that may run at the same time.
2. Classify the change: additive schema, backfill, constraint, destructive removal, or data rewrite. Note locking, runtime, nullability, and compatibility risks when relevant.
3. Plan an expand, backfill, verify, and contract sequence when a single step would break mixed versions or large data. Keep backfills restartable and observable where the system requires them.
4. Write and test migration code only with the project's actual framework and database behavior. Validate on representative data or a safe copy before production execution.
5. State recovery options: restore, compensating migration, feature rollback, or manual repair. Separate a tested recovery path from an assumed one.

## Decision checks

- For each phase, state which old and new application versions can read and write safely.
- Estimate lock or backfill risk from table size and engine behavior; make long-running work resumable where required.
- Define a verification query or invariant and a recovery path for partial completion before scheduling execution.

## Safety rule

Do not run production DDL, backfills, or destructive statements from a planning request; require a reviewed sequence and recovery path.

## Output and connections

Return the sequence, application coordination, verification queries or checks, and recovery plan. Database access is needed only for execution; configure it through existing project secrets or connections, never the skill folder. In plain chat, draft a plan from the supplied schema. Do not run production migrations or destructive statements without authorization.
