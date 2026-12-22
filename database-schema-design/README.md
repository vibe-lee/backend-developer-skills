# database-schema-design

Design tables, keys, and constraints around data invariants.

## Use it

- "Design a schema for subscriptions and invoices."
- "Review these tables for integrity and query needs."

## Inputs and access

A Render Postgres connection is optional for inspecting a live schema; connect it through the host app with least privilege. Otherwise provide DDL and query patterns.

## What to provide

Use cases, current schema, sample records, query patterns, volume, and database engine.

## What you get

A schema sketch with invariants, keys, relationships, index rationale, and migration questions.

## How to judge the result

Important create, update, delete, and read cases fit the model.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
