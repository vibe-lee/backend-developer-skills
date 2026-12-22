---
name: input-validation
description: Design or improve validation of untrusted application input at a defined boundary. Use when asked to validate API requests, forms, files, configuration, or events and return useful errors.
---

# Input validation

Make accepted data shapes explicit at the boundary before business logic consumes them. Use security-review for a broader threat analysis.

## Inputs

Use the input format, business rules, current parser and framework, downstream consumers, and existing error conventions. Separate syntactic validity from authorization and business state.

## Workflow

1. Enumerate accepted fields, types, ranges, encodings, size limits, and cross-field rules. Resolve how absent, null, empty, and unknown fields differ.
2. Parse with a maintained parser, then validate the parsed values. Normalize only when the contract permits it; do not silently turn invalid data into a different request.
3. Validate at the trust boundary and enforce invariants again where data can bypass that boundary. Avoid relying on client-side checks for server safety.
4. Return errors that help callers correct input without leaking sensitive internals. Test valid, boundary, malformed, oversized, and ambiguous cases.
5. Verify downstream code only receives the validated shape and report any compatibility change to existing clients.

## Decision checks

- Specify absent, null, empty, extra, and malformed values separately when they lead to different behavior.
- Enforce resource-level authorization after parsing; valid input does not imply permission.
- Test the same validation boundary through the public interface, not only a helper that callers can bypass.

## Safety rule

Validation is not authorization; verify that a valid request can affect only resources the caller may access.

## Output and connections

No external service is required. In chat, provide a schema or validation routine from supplied rules and identify missing business decisions. Do not claim a particular library API without checking the project's installed version. Consult [OWASP's input validation guidance](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) when security-sensitive details matter.
