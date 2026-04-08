---
title: Mixture of Experts
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, optimization]
sources: []
---

# Mixture of Experts (MoE)

## Overview
Mixture of Experts is a model architecture that activates only a subset of parameters for each input token. This allows scaling total parameters without proportional compute increase.

## How It Works
- Model contains multiple "expert" sub-networks (typically feed-forward layers)
- A gating network routes each token to top-k experts
- Only selected experts process each token (sparse activation)
- Result: 1T total parameters but only 100B active per token

## Key Models Using MoE
- Mixtral 8x7B — 8 experts, 2 active per token (Mistral)
- Switch Transformer (Google) — 1 expert per token
- GPT-4 (rumored) — Likely MoE architecture
- Grok-1 — 8 experts, 2 active (xAI)

## Advantages
- Parameter efficiency — More parameters per FLOP
- Specialization — Different experts can specialize for different inputs
- Scaling — Enables very large models with manageable compute

## Challenges
- Training instability — Balancing expert utilization
- Load balancing — Ensuring experts are used evenly
- Memory — All experts must fit in memory despite sparse activation
- Routing complexity — Gating network design

## Relationships
- [[transformer]] — MoE replaces dense FFN layers in transformers
- [[scaling-laws]] — MoE changes the compute-optimal scaling curves
- [[quantization]] — Helps manage memory for all experts
- [[large-language-models]] — Growing trend in frontier models
