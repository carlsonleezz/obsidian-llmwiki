---
title: Quantization
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [inference, optimization]
sources: []
---

# Quantization

## Overview
Quantization reduces the numerical precision of model weights (and activations) to decrease memory usage and increase inference speed. Typically reduces from FP16/BF16 to INT8, INT4, or lower.

## Methods
- **Post-Training Quantization (PTQ):** Quantize after training, no retraining needed
  - GPTQ — Quantize using calibration data
  - AWQ — Activation-aware weight quantization
  - GGUF/llama.cpp — CPU-optimized quantization formats
- **Quantization-Aware Training (QAT):** Train with quantization in the loop
- **Dynamic Quantization:** Quantize activations on-the-fly during inference

## Common Formats
- **INT8:** 2x memory reduction, minimal quality loss
- **INT4 (GPTQ/AWQ):** 4x memory reduction, slight quality loss
- **GGUF:** llama.cpp format, multiple quantization levels (Q4_K_M, Q5_K_M, etc.)
- **GPTQ:** GPU-optimized, good for batched inference

## Impact
- Run 70B models on consumer GPUs (24GB VRAM)
- Run 7B models on phones and laptops
- Enable [[fine-tuning]] via QLoRA on consumer hardware

## Quality Trade-offs
- INT8: Negligible quality loss in most cases
- INT4: Small degradation, often acceptable for chat/code
- Below INT4: Significant quality loss, research-only

## Relationships
- [[large-language-models]] — Makes large models deployable
- [[fine-tuning]] — QLoRA combines quantization with LoRA
- [[mixture-of-experts]] — Quantization helps fit all experts in memory
- [[llama-3]] — Widely quantized for local deployment
