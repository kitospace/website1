---
title: RAG Retrieval: Dense vs Sparse vs Hybrid
description: When to use dense embeddings, sparse (BM25) retrieval, or hybrid—and what the benchmarks actually show.
date: 2025-01-15
tags: [RAG, NLP, Retrieval]
---

# RAG Retrieval: Dense vs Sparse vs Hybrid

Retrieval-augmented generation lives or dies by retrieval quality. Choose the wrong strategy and you get hallucinations, missed context, or irrelevant chunks. The three main approaches—dense, sparse, and hybrid—each have trade-offs. Here's what actually works in practice.

## Dense Retrieval

Dense retrieval uses learned embeddings: you encode both the query and documents into vectors (typically 384–1024 dimensions) and retrieve by similarity—usually cosine or dot product. Models like `text-embedding-3-small`, `bge-m3`, and `e5` have become standard.

**Pros:** Captures semantic meaning. "machine learning" and "deep learning" map close together even without lexical overlap. Handles paraphrasing and synonyms well.

**Cons:** Struggles with exact matches, rare entities, and precise numbers. If the question is "What is the exact budget for Q3?" and the document says "Q3 budget: $2.1M", a dense model might rank a loosely related paragraph higher. Dense models also need good training data; domain mismatch hurts.

**When to use:** General Q&A, semantic search, when user queries are phrased differently from the source text. Best when you have sufficient in-domain or multi-domain training.

## Sparse Retrieval (BM25)

Sparse retrieval treats text as bags of words. BM25 is the canonical algorithm: it scores based on term frequency, inverse document frequency, and document length normalization. No neural network—just lexical overlap.

**Pros:** Excellent for exact matches, IDs, product codes, dates, and rare terms. Zero training required. Fast and interpretable. On keyword-heavy queries (e.g., "error code 404" or "API v2 migration"), BM25 often beats dense.

**Cons:** No semantic understanding. "car" and "automobile" won't match. Typos and paraphrasing break it. Synonym-heavy domains (legal, medical) suffer.

**When to use:** Technical documentation, log search, product catalogs, anything where exact strings matter. Also useful as a fallback when embeddings fail.

## Hybrid Retrieval

Hybrid combines both: run dense and sparse retrieval, merge the result lists (typically Reciprocal Rank Fusion or similar), and optionally rerank. In practice, hybrid almost always outperforms either alone on mixed query types.

**How it works:**
1. Run dense retrieval → top K (e.g., 50)
2. Run BM25 → top K (e.g., 50)
3. Fuse scores (RRF: `1/(k + rank)`, sum across retrievers)
4. Rerank top N with a cross-encoder (optional but recommended)

**Why it wins:** Queries are diverse. Some are semantic ("How do I handle authentication?"), some are lexical ("What changed in v3.2?"). Hybrid covers both. On BEIR and similar benchmarks, hybrid consistently beats single-retriever setups by 5–15% on NDCG/MRR.

**When to use:** Production RAG systems. The extra latency (two retrievals + optional reranking) is usually acceptable, and the quality gain is worth it. If you can only run one retriever, choose based on your query distribution—but if you can afford two, go hybrid.

## Practical Takeaways

1. **Don't default to dense only.** Many teams do. BM25 is free, fast, and often surprisingly good—especially for technical content.
2. **Benchmark on your data.** Public benchmarks (MS MARCO, BEIR) are useful but not gospel. Your domain and query distribution matter more.
3. **Hybrid + reranking** is the sweet spot for production: better recall, better precision, fewer hallucinations. The cost is latency—typically 100–300 ms extra.
4. **Chunking matters as much as retrieval.** A great retriever with bad chunks will still fail. Align chunk boundaries with how users ask questions.

If you're building RAG today, start with hybrid. Tune dense vs sparse weights (often 50/50 or 60/40 dense) based on your eval set. Add reranking once retrieval is solid. That's the path that scales.
