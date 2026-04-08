---
title: Multimodal Models
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [multimodal, vision, audio]
sources: []
---

# Multimodal Models

## Overview
Multimodal models process and generate across multiple modalities (text, images, audio, video). They unify understanding and generation across formats that were previously handled by separate models.

## Capabilities
- **Vision understanding:** Describe, analyze, and reason about images
- **Vision generation:** Create images from text (DALL-E, Stable Diffusion)
- **Audio understanding:** Transcription and comprehension ([[whisper]])
- **Audio generation:** Text-to-speech, music generation
- **Video understanding:** Analyze video content and temporality
- **Document understanding:** OCR and layout analysis

## Key Models
- [[gpt-4]] (vision) — Text + image understanding
- [[gemini]] — Natively multimodal (text, image, audio, video)
- GPT-4o — Text, image, audio with real-time voice
- [[claude]] — Vision understanding
- LLaVA — Open-source vision-language model

## Architecture Approaches
- **Encoder-decoder:** Separate encoders per modality, shared decoder
- **Unified transformer:** Single architecture processes all modalities
- **Token-based:** Images/audio converted to tokens, processed like text

## Relationships
- [[large-language-models]] — Extended with multimodal capabilities
- [[transformer]] — Base architecture adapted for multimodal input
- [[segment-anything]] — Vision-specific foundation model
- [[openai]], [[google-deepmind]], [[anthropic]] — Leading multimodal development
