---
name: backend-service-design
description: Design a backend service boundary and its responsibilities. Use when asked to split a service, add a backend capability, or decide where business logic, transactions, and failures belong.
---

# Backend service design

Make ownership and invariants clear before adding layers. Keep the design proportional to the application's scale and existing architecture.

## Inputs

Use the business behavior, current modules, data ownership, request and event flows, reliability needs, and deployment constraints.

## Workflow

1. Identify the capability and invariants it owns. Map the current entry points and data paths with evidence from the repository.
2. Define the service or module boundary, public operations, inputs, outputs, errors, and transaction scope. Keep cross-boundary calls explicit.
3. Examine consistency, idempotency, retries, concurrency, and failure recovery where the workload needs them. Do not add distributed machinery for a local function.
4. Compare a small number of designs against coupling, operability, latency, and migration cost. Prefer the simplest that preserves the required behavior.
5. Produce an implementation slice and tests that can verify the chosen boundary. Label unknown production constraints.

## Decision checks

- Place invariants and transaction ownership where concurrent writes can be controlled; do not split an atomic operation across boundaries casually.
- For each cross-boundary call, state timeout, retry, duplicate, and partial-failure behavior only to the extent the workload requires.
- Show how the proposed boundary can be introduced from the current code without an all-at-once rewrite.

## Safety rule

Do not split an invariant across services without defining transaction, duplicate, and partial-failure behavior.

## Output and connections

Return a responsibility map, interface sketch, data flow, failure behavior, and tradeoffs. No external service is required; repository read access helps. In chat, design from supplied architecture and mark unverified assumptions. Do not deploy or split a live service as part of a design request.
