---
title: Large Language Models
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [model, architecture]
sources: []
---

# Large Language Models (LLMs)

## Overview
Large Language Models are neural networks trained on massive text corpora to predict the next token (autoregressive) or fill in masked tokens. They exhibit emergent capabilities at scale including reasoning, coding, and instruction following.

## Key Properties
- **Scaling:** Performance improves predictably with more parameters, data, and compute ([[scaling-laws]])
- **Emergent abilities:** Capabilities like reasoning and coding appear at certain scale thresholds
- **In-context learning:** Can learn tasks from few examples in the prompt (no gradient updates)
- **Instruction following:** Fine-tuned models follow natural language instructions

## Training Pipeline
1. **Pre-training:** Next-token prediction on trillions of tokens (web, books, code)
2. **Supervised Fine-Tuning (SFT):** Instruction-response pairs for helpfulness
3. **[[rlhf]] / DPO:** Human preference alignment for safety and quality

## Major Families
- [[gpt-4]] — [[openai]]
- [[claude]] — [[anthropic]]
- [[gemini]] — [[google-deepmind]]
- [[llama-3]] — [[meta-ai]]

## Key Techniques
- [[fine-tuning]] — Adapting to specific tasks
- [[prompt-engineering]] — Crafting effective inputs
- [[retrieval-augmented-generation]] — Grounding in external knowledge
- [[quantization]] — Reducing model size for deployment
- [[chain-of-thought]] — Step-by-step reasoning

## Open Questions
- Path to AGI: Are LLMs sufficient or is a new paradigm needed?
- [[yann-lecun]] argues autoregressive LLMs lack true understanding
- Alignment: Can we reliably control superhuman systems?
- Compute costs: Unsustainable growth or efficiency gains will compensate?
