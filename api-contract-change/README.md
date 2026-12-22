# api-contract-change

Change an API with explicit consumer and compatibility checks.

## Use it

- "Add a new required field to this API request safely."
- "Plan removal of this response field without breaking old clients."

## Inputs and access

Current contract, consumers, and project documentation help; no external service is required. In chat, provide schema and request or response examples.

## What to provide

Current contract, proposed behavior, consumers, schema, examples, and version policy.

## What you get

A contract diff, compatibility decision, coordinated artifacts, and consumer verification.

## How to judge the result

Requiredness, defaults, errors, events, and generated clients are considered.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
