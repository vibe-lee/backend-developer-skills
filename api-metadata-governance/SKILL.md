---
name: api-metadata-governance
description: Keep API inventory metadata accurate across a software organization. Use when asked to document API ownership, lifecycle, audience, version, deprecation, and discovery records for services or endpoints.
---

# api-metadata-governance

Maintain metadata that helps consumers find the right API and know who owns its lifecycle. Keep it aligned with the implemented contract.

## Inputs

API specifications or route definitions, service inventory, repository ownership files, deployment records, support contacts, versioning and deprecation policy, and known consumers.

## Workflow

1. Inventory the affected APIs and identify the authoritative contract and deployment environment.
2. Verify owner, audience, purpose, authentication class, lifecycle state, version, support channel, and dependencies from source records.
3. Compare catalog metadata with OpenAPI files and deployed behavior where available; separate ownership metadata from operation-level contract details.
4. Propose corrections to missing or conflicting records, including deprecation dates and migration links only when approved sources provide them.
5. Apply authorized catalog or documentation updates, re-read saved records, and report unresolved ownership or version conflicts.

## Decision checks

- Do not infer an API’s owner solely from the last committer.
- A deprecated label needs a supported timeline and migration path; do not invent either.
- An API catalog entry is not proof that a route is deployed or supported.

## Safety rule

Do not assign ownership, support status, or deprecation dates from a guess or the last commit alone.

## Output and connections

Return an API inventory delta with verified owners, lifecycle, versions, audiences, gaps, and proposed updates. A catalog, GitHub, or API gateway connection is optional; use repository files and supplied records without it. Use the project’s [OpenAPI documents](https://spec.openapis.org/oas/) as contract evidence when present.
