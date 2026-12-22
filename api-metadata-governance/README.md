# api-metadata-governance

Maintain metadata that helps consumers find the right API and know who owns its lifecycle. Keep it aligned with the implemented contract.

## Use it

- "Audit ownership and lifecycle metadata for these internal APIs."
- "Update our API catalog after this service version change."

## Inputs and access

Catalog, GitHub, or gateway access is optional for live records; repository specs and ownership files support an offline audit.

## What to provide

API specifications or route definitions, service inventory, repository ownership files, deployment records, support contacts, versioning and deprecation policy, and known consumers.

## What you get

An API inventory delta with verified ownership, lifecycle, version, and gaps.

## How to judge the result

Metadata is traceable to current source records and does not claim deployment from a catalog entry alone.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
