# data-catalog-metadata

Make a dataset understandable and safe to use without inventing ownership or quality guarantees.

## Use it

- "Document ownership, lineage, and freshness for our orders dataset."
- "Create a field dictionary for this analytics table from the schema and ETL job."

## Inputs and access

A catalog or warehouse connection is optional. Schema, pipeline code, and non-sensitive examples support an offline draft.

## What to provide

Dataset schema, sample non-sensitive records, producer and consumer jobs, existing catalog entries, owners, update cadence, access policy, and known quality checks.

## What you get

A catalog-ready dataset entry with field meanings, lineage, ownership, and open gaps.

## How to judge the result

Every owner, lineage hop, and quality claim has a source or is marked unverified.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
