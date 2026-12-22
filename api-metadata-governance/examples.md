# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Audit ownership and lifecycle metadata for these internal APIs." | Yes | An API inventory delta with verified ownership, lifecycle, version, and gaps. |
| "Update our API catalog after this service version change." | Yes | An API inventory delta with verified ownership, lifecycle, version, and gaps. |
| "Change the response schema of this endpoint." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The last committer left the team. Check ownership records and service contacts before changing the API catalog owner.

For a live run, record the client, date, observed activation, output artifact, and any correction.
