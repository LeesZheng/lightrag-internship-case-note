# GraphRAG and LightRAG Internship Case Note

Curated technical case note based on an AI application development internship at China Mobile Information Technology Guangzhou Branch from January 15 to February 14, 2026.

This repository does not include proprietary company materials or a copied third-party LightRAG repository. It only records the public-facing technical learning, workflow understanding and sanitized verification metrics that are appropriate for a portfolio.

## Project Context

The internship focused on hands-on comparison between GraphRAG and LightRAG workflows for knowledge-driven question answering. The work helped me understand how graph-enhanced retrieval, lightweight deployment and API/WebUI verification connect in practical AI systems.

## Verified Local Workflow

- Configured and tested a local LightRAG WebUI/API workflow.
- Verified local endpoints and Swagger/OpenAPI documentation.
- Uploaded and processed 3 test documents.
- Generated 15 text chunks.
- Built a graph with 133 nodes and 99 edges.
- Recorded 33 LLM response-cache entries.
- Tested naive, local, global, hybrid/mix and streaming query modes.

## Technical Takeaways

- GraphRAG is useful for global structure, multi-hop reasoning and evidence-chain organization.
- LightRAG is lighter to deploy and faster for iterative WebUI/API experimentation.
- Financial research has similar bottlenecks: large document bases, hidden relationships and a high requirement for traceable evidence.

## FinTech Transfer

Potential financial applications include:

- annual reports and filings analysis
- earnings-call evidence extraction
- policy and regulatory document retrieval
- risk-event knowledge graphs
- financial question answering with traceable sources

## Repository Structure

```text
.
├── notes/
│   └── workflow-summary.md
└── evidence/
    └── verified-metrics.json
```

## Boundary

This is a case-note repository rather than a code repository. It is designed to show what I learned and verified during the internship without exposing company files, private documents or a third-party codebase as my own work.
