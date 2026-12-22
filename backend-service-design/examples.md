# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Where should billing rules live in this backend?" | Yes | Map ownership, interfaces, transactions, and failure behavior. |
| "Design a service boundary for the notification flow." | Yes | Map ownership, interfaces, transactions, and failure behavior. |
| "Debug this failing backend request from its logs." | No | Handle the request directly or use a more relevant skill. |

## Safety example

An order and payment must change together. Identify the consistency boundary before moving payment logic to a separate service.

For a live run, record the client, date, observed activation, output artifact, and any correction.
