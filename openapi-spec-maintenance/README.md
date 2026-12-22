# openapi-spec-maintenance

Keep an OpenAPI document aligned with implemented behavior.

## Use it

- "Update the OpenAPI spec for this endpoint change."
- "Check this spec against the request handlers."

## Inputs and access

No external service is required. Project OpenAPI tooling and code help; otherwise supply the spec and endpoint behavior.

## What to provide

Current spec, OpenAPI version, handler behavior, examples, and generator or linter config.

## What you get

A contract-aligned spec change, validation result, runtime mismatches, and client impact.

## How to judge the result

Document validity and server behavior are checked separately.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
