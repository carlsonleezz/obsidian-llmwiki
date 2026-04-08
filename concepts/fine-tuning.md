---
title: Fine-Tuning
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [training, optimization]
sources: []
---

# Fine-Tuning

## Overview
Fine-tuning adapts a pre-trained model to specific tasks or domains by continued training on targeted data. It's more efficient than training from scratch and can specialize general models.

## Approaches
- **Full Fine-Tuning:** Update all model parameters on task-specific data
- **LoRA (Low-Rank Adaptation):** Train small adapter matrices, freeze original weights
- **QLoRA:** LoRA on quantized base model (4-bit), enables fine-tuning on consumer GPUs
- **Prefix Tuning:** Learn continuous prompts prepended to inputs
- **Adapter Layers:** Insert small trainable modules between frozen layers

## When to Fine-Tune
- Domain-specific knowledge (medical, legal, code)
- Specific output format or style
- Improved performance on narrow tasks
- When [[prompt-engineering]] and [[retrieval-augmented-generation]] aren't sufficient

## Tools
- **Axolotl:** YAML-config fine-tuning framework
- **Unsloth:** 2-5x faster fine-tuning with memory optimizations
- **TRL:** Hugging Face's training library for [[rlhf]] and SFT
- **PEFT:** Parameter-efficient fine-tuning library (LoRA, QLoRA)

## Pitfalls
- Catastrophic forgetting — Model loses general capabilities
- Overfitting on small datasets
- Alignment degradation — Safety fine-tuning may be undone
- Data quality matters more than quantity

## Relationships
- [[large-language-models]] — Fine-tuning extends pre-trained models
- [[rlhf]] — A form of fine-tuning for alignment
- [[quantization]] — Enables QLoRA fine-tuning on consumer hardware
