# Workflow Summary

## GraphRAG vs LightRAG

GraphRAG emphasizes graph construction and global relationship reasoning. It is useful when answers require multi-hop synthesis and explicit evidence-chain organization.

LightRAG emphasizes lighter deployment and practical query experimentation. It is useful when fast WebUI/API iteration matters and when the project needs to compare retrieval modes quickly.

## Local Verification Steps

1. Start local service and open WebUI/API documentation.
2. Upload test documents.
3. Chunk documents and extract entities/relations.
4. Build and inspect graph storage.
5. Test different query modes.
6. Compare answer behavior and traceability.

## Query Modes Tested

- Naive retrieval
- Local retrieval
- Global retrieval
- Hybrid/mix retrieval
- Streaming response

## Portfolio Interpretation

For graduate research, the value of this case is not that I created LightRAG itself. The value is that I practiced deployment, verification and architectural comparison, then connected those lessons to financial knowledge extraction and risk-document intelligence.
