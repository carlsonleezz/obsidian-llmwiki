---
title: Transformer Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, model]
sources: []
---

# Transformer Architecture

## Overview
The transformer is the dominant neural network architecture for sequence modeling, introduced in "Attention Is All You Need" (Vaswani et al., 2017). It replaced recurrence with self-attention, enabling parallel processing and long-range dependencies.

## Key Components
- **Self-Attention:** Each token attends to all other tokens, computing weighted representations
- **Multi-Head Attention:** Multiple attention heads capture different relationships
- **Feed-Forward Networks:** Position-wise MLP applied after attention
- **Positional Encoding:** Sine/cosine or learned embeddings inject sequence order
- **Layer Normalization:** Stabilizes training (pre-norm and post-norm variants)

## Variants
- **Encoder-only:** BERT — bidirectional understanding (masked language modeling)
- **Decoder-only:** GPT series — autoregressive generation (causal attention)
- **Encoder-decoder:** T5, original transformer — sequence-to-sequence tasks
- **Mixture of Experts:** [[mixture-of-experts]] — sparse activation for efficiency

## Impact
- Foundation of all modern [[large-language-models]]
- Enabled [[scaling-laws]] to drive AI progress
- Adopted for vision (ViT), audio (Whisper), and [[multimodal-models]]

## Relationships
- [[google-deepmind]] — Google Brain researchers published the original paper
- [[gpt-4]], [[claude]], [[gemini]], [[llama-3]] — All built on transformer variants
- [[attention-mechanism]] — Core innovation enabling the architecture
- [[mixture-of-experts]] — Efficiency improvement for large models
