---
name: data-catalog-metadata
description: Document and govern metadata for datasets and data products. Use when asked to define ownership, meaning, freshness, lineage, sensitivity, and discoverability in a data catalog.
---

# data-catalog-metadata

Make a dataset understandable and safe to use without inventing ownership or quality guarantees.

## Inputs

Dataset schema, sample non-sensitive records, producer and consumer jobs, existing catalog entries, owners, update cadence, access policy, and known quality checks.

## Workflow

1. Identify the dataset’s purpose, grain, identifiers, fields, and authoritative producer. Distinguish raw, derived, and curated datasets.
2. Trace lineage from sources through transformations to important consumers, marking unverified hops.
3. Record owner, steward, refresh cadence, retention, sensitivity, access rules, and quality indicators from project evidence.
4. Define metadata that answers common consumer questions: meaning, units, null semantics, freshness, compatibility, and known limitations.
5. Update the catalog only when requested and supported; compare the saved entry with the source schema and pipeline afterward.

## Decision checks

- A table name or ETL job does not prove the business meaning of a field.
- Do not publish sample personal data or credential-bearing connection details in catalog documentation.
- Distinguish measured freshness and quality from a stated service target.

## Safety rule

Do not publish personal records, secrets, or unverified ownership in catalog examples or descriptions.

## Output and connections

Return a catalog-ready dataset description, field dictionary, lineage sketch, ownership and quality gaps. A catalog or warehouse connection is optional; use schema and pipeline files or pasted records without one. Use [W3C DCAT](https://www.w3.org/TR/vocab-dcat-3/) when interoperability with catalog standards matters.
