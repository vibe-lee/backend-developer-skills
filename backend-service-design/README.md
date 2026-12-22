# backend-service-design

Design a backend capability or service boundary.

## Use it

- "Where should billing rules live in this backend?"
- "Design a service boundary for the notification flow."

## Inputs and access

No external service is required. Repository read access helps; otherwise supply architecture and behavior.

## What to provide

Capability, current modules, data ownership, request flows, reliability needs, and deployment constraints.

## What you get

A responsibility map, interface sketch, transaction ownership, failure behavior, and migration slice.

## How to judge the result

Boundaries preserve important invariants and handle partial failures.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
