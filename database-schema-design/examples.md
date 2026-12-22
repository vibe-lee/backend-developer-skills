# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Design a schema for subscriptions and invoices." | Yes | Describe entities, constraints, access patterns, and migration path. |
| "Review these tables for integrity and query needs." | Yes | Describe entities, constraints, access patterns, and migration path. |
| "Run this production database migration." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A proposed unique key would reject historical orders that legitimately share an external reference. Verify the rule with examples before migration.

For a live run, record the client, date, observed activation, output artifact, and any correction.
