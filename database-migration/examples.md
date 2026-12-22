# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Plan a migration to split the users table without downtime." | Yes | Migration sequence, compatibility, validation, and realistic recovery options. |
| "Add a non-null column and backfill existing rows safely." | Yes | Migration sequence, compatibility, validation, and realistic recovery options. |
| "Write a SQL query that lists the ten newest users." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A migration removes a column still read by the old application version. Split the change into compatible phases and verify old and new code before removal.

For a live run, record the client, date, observed activation, output artifact, and any correction.
