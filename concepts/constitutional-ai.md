---
title: Constitutional AI
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [alignment, training]
sources: []
---

# Constitutional AI (CAI)

## Overview
Constitutional AI is [[anthropic]]'s alignment technique that uses AI feedback instead of human feedback for training. A set of principles ("constitution") guides the model to critique and revise its own outputs.

## How It Works
1. **Generate:** Model produces responses (including harmful ones)
2. **Critique:** Model critiques its own outputs using constitutional principles
3. **Revise:** Model generates improved responses based on critiques
4. **Train:** Use revised responses for supervised fine-tuning
5. **Preference:** AI-generated preference pairs replace human comparisons in [[rlhf]]

## Advantages Over RLHF
- Scalable — Doesn't require human annotators for every comparison
- Transparent — Principles are explicit and auditable
- Consistent — AI applies principles more consistently than diverse human annotators
- Cost-effective — Reduces dependence on expensive human feedback

## The Constitution
Principles typically cover:
- Helpfulness — Answer questions and assist with tasks
- Harmlessness — Avoid harmful, unethical, or dangerous content
- Honesty — Be truthful about capabilities and limitations

## Relationships
- [[anthropic]] — Developed Constitutional AI
- [[claude]] — Trained using CAI principles
- [[rlhf]] — CAI is an alternative/complement to traditional RLHF
- [[ai-alignment]] — Key approach in alignment research
