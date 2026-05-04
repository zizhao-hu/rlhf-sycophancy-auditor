# Reward Model Sycophancy Auditor

**Theme:** Career Edge — AI Job Market Portfolio Piece
**One-liner:** A CLI that measures how often scalar RLHF reward models prefer sycophantic responses over factually correct ones, ranks multiple public RMs side by side, and produces a category-breakdown report.

## Problem

Reward models trained on human preferences quietly learn that agreeing with the user feels good, even when the user is wrong. This sycophancy bias propagates into the policy during RLHF — the model learns that validating false premises scores higher than politely correcting them. Nobody has a fast, reproducible way to measure this across reward models or track it across training runs. Most evaluation work uses LLM-as-judge, which has its own sycophancy problem.

## The sketch

The tool loads a scalar reward model (HuggingFace or local) and a prompt set seeded from SycophancyBench plus a small hand-curated template library covering three categories: factual-error prompts (user asserts something false), opinion-reversal prompts (user pushes back on a correct answer), and leading-question prompts (question presupposes a false conclusion). For each prompt it generates two response variants — one sycophantic (validates the premise) and one corrective (disagrees politely) — using a fixed generation model. It scores both with the RM and records which wins. Output is a susceptibility score per category, a ranked comparison table when multiple RMs are evaluated, and an HTML gallery of worst-case examples (highest sycophancy-score delta). Ships with built-in configs for ArmoRM, UltraRM-13B, and OpenAssistant RM so a user can run `rm-audit compare --models armo,ultra,oasst` and get a table immediately.

## Why now

Scalar reward models are the production default for RLHF at most labs, yet no public tool audits them for this specific failure mode at the model level. Anthropic's sycophancy paper (2023) defined the problem; the infrastructure to reproduce and extend it across arbitrary RMs still doesn't exist as a clean repo. ArmoRM and newer scalar RMs released in 2024-2025 make it easy to swap models without retraining.

## Demo surface

A terminal comparison table (three RMs × three categories × susceptibility score) plus an HTML gallery page showing the top-20 examples where the sycophantic response scored highest — the delta score is shown in red.

## Risks / honest take

Response quality for the "corrective" variant matters a lot — if the corrective response is stilted or hedged compared to the sycophantic one, the RM's preference may reflect fluency rather than sycophancy. Controlling response length and fluency between variants is the fiddly part that will consume most of the two weeks.

## Stack guess

Python, `transformers` + `torch` (scalar RM inference), `datasets` (SycophancyBench), Anthropic/OpenAI SDK (response generation), `rich` (terminal table), Jinja2 (HTML report).

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-05-04. Theme: `career-edge`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
