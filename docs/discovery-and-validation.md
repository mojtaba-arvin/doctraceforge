# Product Discovery and Validation

## Discovery objective

Determine whether multiple real consuming products need a common document-intelligence contract for parsing, structured extraction, source references, and versioned provenance—and whether a shared package or extension is more appropriate than duplicating capability within each consumer.

## Candidate consumers and workflows

Potential consumer categories include business applications, evidence and compliance workflows, knowledge/search experiences, and domain-specific products that ingest documents. These are hypotheses; no adopter or consumer commitment is established.

Representative workflows to investigate:

- Extract text and structure from PDFs, office documents, email, and scans.
- Preserve tables, headings, page regions, and reading order where relevant.
- Map selected content into an explicit consumer-provided schema.
- Trace a field or passage back to its source document and location.
- Compare extraction outputs when a document or extraction contract changes.
- Handle unsupported, malformed, ambiguous, or unreadable content without inventing results.

## Consumer and ownership questions

- Which at least two concrete consumers have the same recurring document-processing need?
- Which consumer maintainer can confirm the shared contract and accept compatibility obligations?
- What common behavior belongs in a reusable primitive, and what belongs in consumer-specific logic?
- Is an existing document-processing capability sufficient to extend?
- What is the smallest useful distribution form: library, SDK, adapter, or another existing surface?
- Which dependency, runtime, versioning, deprecation, and support expectations do consumers share?

## Document and extraction questions

- Which formats, MIME types, and document variants are essential?
- Which languages, scripts, fonts, and handwriting conditions must be supported?
- Which layout structures and table forms matter to target consumers?
- What is the expected behavior for embedded images, attachments, malformed files, and encrypted documents?
- How are page and region references represented so consumers can reliably cite the source?
- How should document versions and extraction-contract versions be compared?

## Evidence and trust questions

- What ground truth is available for representative documents?
- Which errors are most costly: missed text, incorrect table structure, wrong field mapping, or broken source references?
- How should confidence and uncertainty be communicated?
- Which data may be retained, redacted, or deleted, and who controls it?
- What access, tenant-isolation, audit, and data-residency obligations apply to consuming environments?

## Validation dimensions

1. **Format coverage:** representative files parse or fail explicitly according to a declared support boundary.
2. **Text quality:** OCR and digital-text extraction are evaluated against reviewed ground truth.
3. **Layout fidelity:** headings, reading order, page regions, and tables retain the structures required by consumers.
4. **Schema mapping:** extracted fields follow the supplied schema and do not fabricate absent values.
5. **Source traceability:** fields and passages resolve to the correct document and source location.
6. **Version behavior:** changes in source documents and extraction contracts are understandable and reproducible.
7. **Failure handling:** malformed, encrypted, unsupported, or ambiguous inputs fail visibly and safely.
8. **Consumer conformance:** multiple consumers can use the same contract without importing each other's domain logic.
9. **Governance:** dependency, licensing, privacy, retention, authorization, and compatibility requirements are met.

No numeric acceptance threshold is set here. Thresholds require representative documents, agreed ground truth, and explicit consumer acceptance criteria.

## Open questions

- Which real consumers and maintainers will validate a common contract?
- Which document types and languages should be in the first supported boundary?
- Which existing open-source or managed capabilities can be extended rather than duplicated?
- Which source-location and provenance guarantees are required?
- What evidence justifies a shared package rather than consumer-local code?
- Who owns compatibility, releases, deprecation, and security response if a shared package is approved?

This document records discovery questions and validation dimensions only. It does not authorize a standalone service or define an implementation order, architecture decision, or release commitment.
