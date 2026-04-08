---
title: GPT-3
created: 2026-04-08
updated: 2026-04-08
type: entity
tags: [model]
sources: []
---

# GPT-3

## Overview
GPT-3 is [[openai]]'s 175B parameter language model (2020) that demonstrated emergent in-context learning capabilities. It established the scaling paradigm and directly led to ChatGPT and [[gpt-4]].

## Key Facts
- **Released:** June 2020 (paper), November 2022 (ChatGPT/InstructGPT)
- **Parameters:** 175 billion
- **Training data:** 300B tokens from web, books, Wikipedia
- **Context:** 2048 tokens (original), 4096 (ChatGPT)

## Significance
- Demonstrated few-shot in-context learning at scale
- Showed emergent capabilities not present in smaller models
- Led to InstructGPT → ChatGPT product launch (Nov 2022)
- Sparked the modern AI boom and LLM race

## Key Innovations
- In-context learning: Learn tasks from examples in the prompt
- Zero/few-shot transfer across diverse tasks
- Scaling hypothesis validation ([[scaling-laws]])

## Limitations
- Prone to hallucination
- Limited reasoning on complex tasks
- Training data cutoff
- Safety concerns led to [[rlhf]] fine-tuning (InstructGPT)

## Relationships
- [[openai]] — Developer
- [[gpt-4]] — Successor with major capability advances
- [[ilya-sutskever]] — Core contributor
- [[dario-amodei]] — Led development before founding [[anthropic]]
- [[scaling-laws]] — Validated by GPT-3's performance
