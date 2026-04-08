---
title: Attention Mechanism
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture]
sources: []
---

# Attention Mechanism

## Overview
The attention mechanism allows neural networks to dynamically focus on relevant parts of input when producing each output element. It computes weighted sums where weights reflect relevance.

## Types
- **Self-attention:** Each element attends to all elements in the same sequence
- **Cross-attention:** Elements from one sequence attend to another (e.g., decoder attending to encoder)
- **Causal (masked) attention:** Each position can only attend to previous positions (autoregressive)
- **Multi-head attention:** Multiple parallel attention computations capture different relationships

## Core Computation
```
Attention(Q, K, V) = softmax(QK^T / √d_k) × V
```
- Q (query), K (key), V (value) are learned projections
- Scaling by √d_k prevents softmax saturation
- Enables parallel computation (unlike RNNs)

## History
- Bahdanau et al. (2015) — Original attention for seq2seq translation
- Vaswani et al. (2017) — Self-attention as sole mechanism ([[transformer]])
- Flash Attention (2022) — Memory-efficient exact attention computation
- GQA, MQA — Grouped/multi-query attention for inference efficiency

## Relationships
- [[transformer]] — Built entirely on attention mechanism
- [[large-language-models]] — All modern LLMs use attention
- [[google-deepmind]] — Google Brain published "Attention Is All You Need"
