---
name: api-contract-change
description: Plan and implement a change to an application API while accounting for consumers and compatibility. Use when asked to add, remove, or alter endpoints, request fields, response fields, or events.
---

# API contract change

Treat the contract as the behavior consumers observe, not just a handler signature.

## Inputs

Use the proposed change, current schema or handler, known clients, versioning policy, examples, and compatibility requirements. Verify framework-specific commands or API behavior from project files or current vendor docs before relying on them.

## Workflow

1. Describe the old and proposed request, response, error, and event behavior with concrete examples.
2. Trace consumers and producers across source, generated clients, docs, tests, and stored data. Mark external consumers unknown when they cannot be inspected.
3. Decide whether the change is additive, behavior-changing, or breaking. Where needed, plan a transition such as parallel fields, versioning, or a deprecation window rather than silently changing a contract.
4. Update implementation, schema, examples, and relevant tests together when coding is requested. Check invalid input, authorization, and error behavior where affected.
5. Verify the contract from a consumer perspective and report any rollout or coordination needed.

## Decision checks

- Check whether a newly required field, changed default, narrowed enum, altered error, or changed ordering breaks existing consumers.
- Treat client generation, examples, docs, and contract tests as one change surface; identify the source of truth.
- If consumers cannot be enumerated, present the compatibility assumption and a migration path before removing behavior.

## Safety rule

Treat consumer-visible changes as potentially breaking until known and unknown consumers, rollout order, and error behavior have been assessed.

## Output and connections

Return a contract diff, compatibility decision, changed artifacts, and verification. No external service is required. In plain chat, draft the contract and migration plan from supplied material. Never invent endpoint names, client behavior, or a vendor API.
