---
name: openapi-spec-maintenance
description: Create or maintain an OpenAPI description and keep it aligned with API behavior. Use when asked to update Swagger or OpenAPI files, examples, generated clients, or API documentation after a change.
---

# OpenAPI spec maintenance

Treat the OpenAPI document as a contract that consumers can use. Use api-contract-change when the decision is whether and how the API itself should evolve.

## Inputs

Use the existing OpenAPI version, source file, server behavior, examples, generator and linter configuration, and affected clients. Swagger is a tool family; use the project's actual OpenAPI version and tooling.

## Workflow

1. Compare current paths, methods, parameters, schemas, status codes, and authentication with implementation and tests.
2. Change only the affected operations and reusable components. Keep requiredness, nullability, formats, and error examples consistent with runtime behavior.
3. Validate the document with the project's parser or linter. Resolve references and inspect warnings; a schema-only pass does not prove the described API matches the server.
4. Regenerate clients or docs only when the project owns that workflow. Inspect generated diffs and verify representative requests or contract tests.
5. Report the contract delta, validation results, runtime mismatches, and any consumer migration needed.

## Decision checks

- Use the document's declared OpenAPI version; schema semantics and tooling can differ across versions.
- Check request and response examples against the schema and actual handler, including error responses.
- Report both document validation and runtime contract evidence; one does not establish the other.

## Safety rule

Do not publish a contract that passes schema validation while differing from deployed request, response, or error behavior.

## Output and connections

Local files are enough for an offline update. A live API or documentation service is optional and must be connected through the project or host app. In chat, return the changed YAML or JSON and mark unvalidated references. Recheck the [OpenAPI specification](https://spec.openapis.org/oas/) for version-specific rules; never silently upgrade the document's version.
