# external-api-integration

Design a robust integration with a third party API.

## Use it

- "Integrate this payment provider into our checkout flow."
- "Review this external API client for retries and idempotency."

## Inputs and access

Provider documentation and a sandbox connection help. Otherwise supply the API contract and sample responses; never paste secrets.

## What to provide

Provider and operation, official API docs, auth method, examples, rate limits, and existing client code.

## What you get

A verified integration design or implementation with errors, retries, idempotency, tests, and monitoring.

## How to judge the result

Provider-specific assumptions are sourced and unsafe writes are not retried blindly.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
