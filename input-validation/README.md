# input-validation

Define validation for untrusted inputs at system boundaries.

## Use it

- "Validate this signup endpoint input."
- "Review these webhook fields and error responses."

## Inputs and access

No external service is required. Repository access helps; otherwise supply schemas, examples, and business rules.

## What to provide

Boundary, input format, business rules, parser or framework, downstream consumers, and error conventions.

## What you get

Accepted shape, rejection rules, error contract, implementation or schema, and test cases.

## How to judge the result

Absent, null, empty, unknown, malformed, and unauthorized cases have deliberate behavior.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
