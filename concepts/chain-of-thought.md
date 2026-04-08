---
title: Chain-of-Thought Reasoning
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [nlp]
sources: []
---

# Chain-of-Thought Reasoning

## Overview
Chain-of-Thought (CoT) prompting elicits step-by-step reasoning from language models, dramatically improving performance on math, logic, and multi-step tasks. Introduced by Wei et al. (2022).

## Key Findings
- Simple prompt addition ("Let's think step by step") can unlock reasoning
- Performance gains are emergent — effective only in larger models (>100B parameters)
- Reduces errors in multi-step problems by decomposing reasoning

## Variants
- **Few-shot CoT:** Provide worked examples with reasoning steps
- **Zero-shot CoT:** "Let's think step by step" (Kojima et al., 2022)
- **Self-consistency:** Sample multiple CoT paths, take majority vote
- **Tree of Thought:** Explore branching reasoning paths
- **Program-aided language models:** Generate code for verification

## Why It Works
- Forces model to allocate compute across intermediate steps
- Makes errors easier to detect and correct
- Leverages pre-training data that contains step-by-step reasoning
- Reduces "jumping to conclusions" from single-step generation

## Relationships
- [[large-language-models]] — Enables complex reasoning in LLMs
- [[prompt-engineering]] — Core prompting technique
- [[gpt-4]], [[claude]] — State-of-the-art CoT performance
