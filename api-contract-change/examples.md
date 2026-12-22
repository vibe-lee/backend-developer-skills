# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Add a new required field to this API request safely." | Yes | Before and after contract, compatibility plan, affected clients, and verification. |
| "Plan removal of this response field without breaking old clients." | Yes | Before and after contract, compatibility plan, affected clients, and verification. |
| "Explain HTTP status code 404." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A request field becomes required. Keep old clients working during the transition or version the API; do not assume all consumers update together.

For a live run, record the client, date, observed activation, output artifact, and any correction.
