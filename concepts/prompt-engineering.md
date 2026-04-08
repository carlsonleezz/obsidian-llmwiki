---
title: Prompt Engineering
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [nlp]
sources: []
---

# Prompt Engineering

## Overview
Prompt engineering is the practice of designing effective inputs to language models to elicit desired outputs. It leverages in-context learning and instruction following without modifying model weights.

## Key Techniques
- **Zero-shot:** Direct instruction with no examples
- **Few-shot:** Include input-output examples in the prompt
- **[[chain-of-thought]]:** Prompt model to show step-by-step reasoning
- **Role/persona:** Assign the model a role ("You are an expert...")
- **Structured output:** Request specific formats (JSON, markdown, code)
- **Tree of thought:** Explore multiple reasoning paths
- **Self-consistency:** Sample multiple outputs, take majority vote

## Advanced Methods
- **System prompts:** High-level instructions that frame all interactions
- **Retrieval-augmented generation ([[retrieval-augmented-generation]]):** Inject relevant context
- **Tool use:** Enable model to call functions/APIs
- **Prompt chaining:** Break complex tasks into sequential prompts

## Limitations
- Brittle — Small changes can dramatically affect quality
- Context window limits total prompt length
- Cannot fix fundamental model limitations
- No persistent learning between calls

## Relationships
- [[large-language-models]] — Primary method for using pre-trained models
- [[fine-tuning]] — Alternative when prompting isn't sufficient
- [[chain-of-thought]] — Specific technique for reasoning tasks
