---
title: Scaling Laws
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [training, optimization]
sources: []
---

# Scaling Laws

## Overview
Scaling laws describe the predictable relationship between model size, dataset size, compute budget, and loss. They suggest that simply making models bigger, training on more data, and using more compute consistently improves performance.

## Key Papers
- **Kaplan et al. (2020)** — "Scaling Laws for Neural Language Models" (OpenAI): Established power-law relationships between parameters, data, compute and loss
- **Hoffmann et al. (2022)** — "Training Compute-Optimal LLMs" (Chinchilla, DeepMind): Optimal training uses more data than previously thought; compute-optimal models are smaller but train longer

## Core Findings
- Loss follows power laws: L ∝ N^(-α) where N is parameters
- Compute-optimal training: Allocate budget optimally between model size and data
- **Chinchilla scaling:** Models were previously undertrained; 20 tokens per parameter is closer to optimal
- Returns are diminishing but don't saturate within tested ranges

## Impact
- Drove the race to scale: [[gpt-3]], [[gpt-4]], PaLM, Chinchilla, [[llama-3]]
- Changed training strategies: More emphasis on data quality and quantity
- Sparked debate: Is scaling the only path to better AI?

## Key Researchers
- [[ilya-sutskever]] — Early advocate of the scaling hypothesis
- [[dario-amodei]] — Co-authored key scaling research at [[openai]]
- Jared Kaplan — Led original scaling laws paper

## Relationships
- [[large-language-models]] — Scaling laws drive model growth decisions
- [[mixture-of-experts]] — Enables scaling parameters without proportional compute increase
- [[google-deepmind]] — Chinchilla paper reframed optimal training
