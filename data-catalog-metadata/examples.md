# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Document ownership, lineage, and freshness for our orders dataset." | Yes | A catalog-ready dataset entry with field meanings, lineage, ownership, and open gaps. |
| "Create a field dictionary for this analytics table from the schema and ETL job." | Yes | A catalog-ready dataset entry with field meanings, lineage, ownership, and open gaps. |
| "Optimize this one slow SQL query." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A sample dataset row contains customer email and tokens. Replace it with synthetic data and document sensitivity instead of copying it into the catalog.

For a live run, record the client, date, observed activation, output artifact, and any correction.
