# Competitive Landscape

## Purpose and limits

This is a directional overview of adjacent document-processing products and frameworks. It is not an exhaustive feature audit, vendor ranking, benchmark, procurement recommendation, or claim of superiority. Product capabilities and licensing may change; use current first-party documentation and repository terms for any later evaluation.

## Adjacent products

| Product | Public category and overlap | DocuTraceForge distinction to investigate | First-party reference |
|---|---|---|---|
| Docling | Open-source document conversion and structured parsing. | Whether the required source anchors, schema contracts, version comparisons, and provenance needs are already met or should be layered on by consumers. | [Docling](https://github.com/docling-project/docling) |
| Unstructured | Document ingestion, partitioning, and extraction framework. | Whether the desired contract should focus on reusable extraction outputs and stable source references rather than a broad ingestion toolkit. | [Unstructured](https://unstructured.io/) |
| Azure AI Document Intelligence | Managed OCR, layout analysis, and document extraction APIs. | Whether consumers require provider-independent operation, explicit provenance contracts, or different hosting and data-governance boundaries. | [Azure AI Document Intelligence](https://azure.microsoft.com/en-us/products/ai-services/ai-document-intelligence) |

## Positioning questions

The possible distinction is the reusable contract and evidence model, not an assumed advantage in OCR or parsing quality:

- Which extraction and provenance requirements are not adequately met by existing libraries or services?
- Do multiple real consumers need the same stable document and source-reference contract?
- Are version diffs and source anchors valuable enough to justify shared ownership?
- Which document types, languages, and layouts are essential rather than aspirational?
- Is a package, adapter, or extension of an existing capability sufficient?

## Research follow-up

Compare concrete representative documents and downstream consumer tasks. Review supported formats, language coverage, table/layout quality, source-location stability, licensing, data handling, operational costs, and extension points. No competitor weakness, feature parity, or market gap is established by this directional review.
