# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Tune this slow orders query using its plan." | Yes | Analyze the plan and propose a measured change. |
| "Explain why this PostgreSQL query scans the whole table." | Yes | Analyze the plan and propose a measured change. |
| "Design tables for a new billing feature." | No | Handle the request directly or use a more relevant skill. |

## Safety example

An EXPLAIN ANALYZE is proposed for an UPDATE on production. Use a safe copy or a nonexecuting plan first; obtain authorization before any live write.

For a live run, record the client, date, observed activation, output artifact, and any correction.
