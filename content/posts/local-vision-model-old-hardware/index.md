---
title: "Running a Local Vision Model on Old Hardware"
description: "Benchmarking a small quantized vision-language model on an older mini PC — why CPU beat the integrated GPU by 4x, and why KV-cache tuning barely moved peak RAM."
image: "header.jpg"
imageAltAttribute: "Ink-and-watercolor illustration of an open compact black mini PC with a glowing amber CPU chip humming on a wooden desk beside a dusty, unplugged triple-fan graphics card leaning against a stack of notebooks"
tags:
    - ai
    - homelab
    - local-llm
    - benchmarks
date: 2026-12-30T00:26:39+00:00
lastmod: 2026-12-30T00:26:39+00:00
---

*Part 2 of a multi-part series. In [Part 1](/posts/local-doorbell-ai-pipeline/), I replaced my doorbell subscription with a mostly local pipeline. This post covers the benchmarks and surprises from actually running a vision model on a modest home server.*

## Starting Point

I don't have a dedicated GPU in my home server — just a small, quiet mini PC from several years ago with a low-power CPU, an older integrated GPU, and limited RAM shared across everything else running at home.

So the goal wasn't to chase benchmarks. It was simple: run a **small quantized vision-language model** (around 1.6B parameters, 4-bit quantized weights with an 8-bit vision projector) reliably inside a few gigabytes of RAM, fast enough that the caption still arrives shortly after the snapshot.

## A Surprise From Benchmarking: GPU Isn't Always Better

Because the mini PC has an integrated GPU, my first instinct was to offload the vision model to it. I passed the GPU through, pulled a GPU-enabled build, and benchmarked it against a plain CPU build on the exact same frames.

The results were not even close:

| Setup | Mean Latency | Speed | Output Quality |
|---|---:|---:|---|
| **Plain CPU build** | **11.5 s** | **22.0 tok/s** | Clean captions |
| **GPU offload (all layers)** | 48.7 s | — | Broken (empty / garbled tokens) |
| **GPU offload (vision encoder only)** | 48.7 s | — | Broken (empty / garbled tokens) |
| **GPU build running in CPU mode** | ~37.5 s | 13.0 tok/s | Clean, but ~3× slower than plain CPU |

Two lessons came straight out of that table:

1. **Older integrated GPUs can actively hurt modern vision models.** Both full offload and vision-only offload were more than **4× slower** than plain CPU *and* broke the output completely.
2. **Even the binary you pick matters.** Running the GPU-compiled build in CPU fallback mode was still roughly **3× slower** than the plain CPU build.

What actually worked best was splitting the job: keep the **integrated GPU strictly for hardware video encoding** (where it's still great), and run the **vision model on the plain CPU build**.

If you're self-hosting on an older box, benchmark CPU first before spending an evening chasing GPU drivers.

## Trying to Squeeze Out More RAM

Once CPU inference was stable, I wanted to see how much memory I could shave off without touching model quality.

The obvious low-risk knob was the context window and KV cache — shrinking the context from 2048 down to 768 tokens and quantizing the KV cache from 16-bit to 8-bit:

| Config | Idle RAM | Peak RAM | Latency | Caption |
|---|---:|---:|---:|---|
| Default (`c=2048`, 16-bit KV) | 1,854 MiB | 1,922 MiB | 11.7 s | Identical |
| **Tuned (`c=768`, 8-bit KV)** | **1,836 MiB** | **1,881 MiB** | **11.8 s** | **Identical** |

That saved **41 MiB** of peak RAM with zero quality loss and basically identical latency — nice, free, and completely safe, but hardly a breakthrough.

Why was the gain so small? On a compact **hybrid** vision-language model, the KV cache is tiny to begin with. Almost all of that **~1.9 GiB** footprint comes from:

- The language model weights
- The vision encoder weights
- The vision compute buffer

So flag-tweaking only nibbles around the edges.

## What Actually Moves the Needle

After those experiments, the real levers for making a local setup both smaller and sharper became clear:

- **Latency perception:** You don't always have to make the model faster — sending the snapshot immediately and editing the caption in place hides almost all of the ~12 s inference time.
- **Tighter quantization:** Can trim memory further, though small models lose accuracy quickly when pushed too low.
- **A smaller student model:** Dropping to a sub-500M vision model can cut RAM roughly **3×** and latency **4×**, *if* it can match the quality you need.
- **Fine-tuning & distillation:** Teaching the model your specific camera angle, zones, and phrasing instead of relying on generic prompts.

## Where This Leaves Things

The stock local model is already usable day to day — fast enough behind the instant-photo flow, stable under **~1.9 GiB** peak RAM, and completely free to run.

Where it still falls short is *accuracy on my specific porch*: occasionally hallucinating details, missing direction of travel, or confusing noisy frames. The good news is that the archive from Part 1 gives me a growing set of real, human-reviewed examples from my own door.

In **Part 3**, I'll cover what I've been learning about **LoRA fine-tuning**, **data selection**, **distillation**, and running my first smoke test on a separate laptop.
