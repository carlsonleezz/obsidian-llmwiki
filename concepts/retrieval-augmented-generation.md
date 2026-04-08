---
title: Retrieval-Augmented Generation
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [nlp]
sources: []
---

# Retrieval-Augmented Generation (RAG)

## Overview
RAG combines information retrieval with language model generation. Instead of relying solely on parametric knowledge, the model retrieves relevant documents from an external corpus and uses them as context for generation.

## Pipeline
1. **Indexing:** Chunk documents, create embeddings, store in vector database
2. **Retrieval:** Given a query, find relevant chunks via semantic similarity
3. **Generation:** Pass retrieved context + query to LLM for grounded response

## Components
- **Embedding models:** Convert text to dense vectors (OpenAI ada, Cohere, BGE)
- **Vector databases:** Store and search embeddings (Pinecone, Weaviate, ChromaDB, Qdrant)
- **Chunking strategies:** Fixed-size, semantic, recursive splitting
- **Reranking:** Cross-encoder models to refine retrieved results

## Variants
- **Naive RAG:** Simple retrieve-then-generate
- **Advanced RAG:** Query rewriting, reranking, multi-step retrieval
- **Modular RAG:** Flexible pipeline with routing, filtering, and fusion
- **Agentic RAG:** Model decides when and what to retrieve

## Strengths vs Weaknesses
- Reduces hallucination by grounding in real documents
- Knowledge can be updated without retraining
- Limited by retrieval quality and context window
- Latency overhead from retrieval step

## Relationships
- [[large-language-models]] — RAG augments LLM knowledge
- [[prompt-engineering]] — Retrieved content injected via prompts
- [[fine-tuning]] — Alternative approach for domain knowledge
- LLM Wiki pattern — Compiles knowledge once vs. retrieving per query
