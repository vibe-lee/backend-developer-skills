# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Update the OpenAPI spec for this endpoint change." | Yes | Identify contract drift and produce spec changes and validation. |
| "Check this spec against the request handlers." | Yes | Identify contract drift and produce spec changes and validation. |
| "Decide whether removing this public API field is compatible." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The spec says a field is optional but the handler rejects requests without it. Mark contract drift and align the implementation or spec before release.

For a live run, record the client, date, observed activation, output artifact, and any correction.
