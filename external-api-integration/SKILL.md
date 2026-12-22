---
name: external-api-integration
description: Integrate an application with a third-party API using verified documentation and resilient failure handling. Use when asked to call an external service, consume its events, or replace an existing integration.
---

# External API integration

Build against the provider's actual contract and the application's failure tolerance. Use api-contract-change for changing an API your application provides.

## Inputs

Use provider documentation, authentication method, request and response examples, limits, webhook behavior if applicable, and the project's existing client conventions. Verify current facts from the provider before naming endpoints or SDK methods.

## Workflow

1. Define the business operation and data mapping. Choose a supported provider API version and record the source for version-specific behavior.
2. Keep credentials in the project's secret mechanism. Scope access to the needed operations and avoid logging tokens or sensitive payloads.
3. Handle timeouts, rate limits, retries, idempotency, pagination, and partial failure only where the provider and operation require them. Do not retry an unsafe write blindly.
4. Add contract-oriented tests using controlled fixtures or a provider sandbox when available. Verify real integration behavior only with authorized access.
5. Report assumptions, error and recovery behavior, test evidence, and operational monitoring needed.

## Decision checks

- Classify operations as safe to retry, conditionally retryable with idempotency support, or unsafe to retry.
- Define behavior for provider timeouts, rate limits, malformed responses, and webhook duplicates when applicable.
- Keep provider-specific field mapping and version assumptions explicit so contract drift can be detected.

## Safety rule

Do not exercise money-moving, message-sending, or data-changing provider calls with real customer data while merely testing an integration.

## Output and connections

Provider access is needed for live calls; configure it through the host app or project environment, never the skill folder. Without access, implement against verified public docs and mock fixtures or draft an integration plan. In plain chat, request the provider and target operation before inventing an endpoint.
