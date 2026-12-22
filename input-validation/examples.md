# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Validate this signup endpoint input." | Yes | List accepted inputs, rejection rules, and error cases. |
| "Review these webhook fields and error responses." | Yes | List accepted inputs, rejection rules, and error cases. |
| "Audit this endpoint for all security vulnerabilities." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A valid invoice ID belongs to another tenant. Reject the operation at the authorization boundary even though the input schema passes.

For a live run, record the client, date, observed activation, output artifact, and any correction.
