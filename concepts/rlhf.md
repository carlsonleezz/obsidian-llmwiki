---
title: Reinforcement Learning from Human Feedback
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [alignment, training]
sources: []
---

# Reinforcement Learning from Human Feedback (RLHF)

## Overview
RLHF is an alignment technique that uses human preferences to train language models. After initial pre-training and supervised fine-tuning, a reward model is trained on human comparisons, and the LLM is optimized against it using PPO (Proximal Policy Optimization).

## Pipeline
1. **Supervised Fine-Tuning (SFT):** Train on instruction-response pairs
2. **Reward Model Training:** Collect human preference comparisons → train reward model
3. **PPO Optimization:** Optimize LLM against reward model with KL penalty to prevent reward hacking

## Key Innovations
- **DPO (Direct Preference Optimization):** Bypasses reward model, directly optimizes from preferences
- **Constitutional AI:** [[anthropic]]'s approach — uses AI feedback instead of human feedback ([[constitutional-ai]])
- **GRPO:** Group Relative Policy Optimization, another variant

## Challenges
- Reward hacking — Model optimizes for reward signal without genuine improvement
- Human feedback quality — Annotators may disagree or make errors
- Scalability — Collecting human preferences is expensive
- Alignment tax — Safety training may reduce raw capability

## Applications
- ChatGPT, [[gpt-4]], [[claude]], [[llama-3]] all use RLHF or variants
- Makes models more helpful, harmless, and honest

## Relationships
- [[anthropic]] — Pioneered Constitutional AI as alternative
- [[openai]] — Original RLHF paper (InstructGPT)
- [[ai-alignment]] — Core technique for current alignment approaches
- [[large-language-models]] — Standard part of modern training pipeline
