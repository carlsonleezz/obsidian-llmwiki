---
title: DALL-E
created: 2026-04-08
updated: 2026-04-08
type: entity
tags: [model, vision]
sources: []
---

# DALL-E

## Overview
DALL-E is [[openai]]'s text-to-image generation model, demonstrating that language models can understand and generate visual content from natural language descriptions.

## Versions
- **DALL-E 1 (Jan 2021):** 12B parameter discrete VAE + Transformer
- **DALL-E 2 (Apr 2022):** CLIP + Diffusion model, higher quality
- **DALL-E 3 (Oct 2023):** Integrated with ChatGPT, much better text rendering

## Key Features
- Text-to-image generation from natural language prompts
- Inpainting and outpainting (edit existing images)
- Style transfer and variation generation
- DALL-E 3: Improved text rendering in images

## Impact
- Popularized AI image generation for the public
- Sparked debate about AI art, copyright, and artist displacement
- Drove development of competing models (Midjourney, Stable Diffusion)

## Technical Approach
- DALL-E 1: Discrete VAE + Autoregressive Transformer
- DALL-E 2: CLIP text encoder + Diffusion prior + Decoder
- DALL-E 3: T5 text encoder + Diffusion, trained on highly detailed captions

## Relationships
- [[openai]] — Developer
- [[multimodal-models]] — Vision generation capability
- [[segment-anything]] — Meta's complementary vision model
- Stable Diffusion — Open-source competitor
