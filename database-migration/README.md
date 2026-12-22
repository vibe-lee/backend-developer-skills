# database-migration

Plan or implement schema and data changes with rollout and recovery in view.

## Use it

- "Plan a migration to split the users table without downtime."
- "Add a non-null column and backfill existing rows safely."

## Inputs and access

Schema and migration files help. Database access is needed only to execute; use project-managed credentials. In chat, supply schema and deployment constraints.

## What to provide

Current schema, target shape, engine, migration tool, data size, deployment order, and backup policy.

## What you get

A phased migration, verification queries, application coordination, and recovery path.

## How to judge the result

Old and new application versions remain compatible through each phase where required.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
