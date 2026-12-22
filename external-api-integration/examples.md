# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Integrate this payment provider into our checkout flow." | Yes | Specify contracts, auth, retries, errors, and tests. |
| "Review this external API client for retries and idempotency." | Yes | Specify contracts, auth, retries, errors, and tests. |
| "Change the response contract of our own public API." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A payment API times out after the request may have succeeded. Check provider idempotency or status before retrying the charge.

For a live run, record the client, date, observed activation, output artifact, and any correction.
