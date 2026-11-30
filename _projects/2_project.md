---
layout: project
title: GPTune
seo_title: "GPTune: GPT-2 Fine-Tuning Toolkit"
permalink: /projects/gptune/
description: Single-GPU fine-tuning and sampling toolkit for GPT-2 (117M and 774M) using truncated layer updates and gradient checkpointing.
img: assets/img/project_media/gptune.svg
img_alt: "GPTune's 16 GB preset for GPT-2 774M: text files are joined, byte-pair encoded, and sampled as 1,024-token windows; the embeddings and blocks h0 to h24 stay frozen while the last 128 weight tensors, from inside block h25 to h35, are trained with Adam; a detail of block h25 shows where the cut falls; and the released 774M and 117M checkpoints are listed"
img_width: 1600
img_height: 900
img_caption: GPTune's 16 GB GPU preset for GPT-2 774M. Updating only the final 128 of 432 transformer weight tensors (211.5M of 774.0M parameters, starting at tensor #304 inside block h25) with gradient checkpointing enables single-GPU fine-tuning under Adam.
thumb: assets/img/project_thumbnails/gptune.webp
og_image: assets/img/og/gptune.jpg
importance: 15
category: language systems
topic: language models
github: https://github.com/mkturkcan/GPTune
facts:
  - label: Role
    value: Creator and maintainer
  - label: Model
    value: GPT-2, up to 774M parameters
links:
  - label: GitHub
    url: https://github.com/mkturkcan/GPTune
    icon: github
artifacts: GitHub implementation, training script, sampling modes, and fine-tuning presets
keywords:
  - GPT-2 fine-tuning
  - Language model adaptation
  - Custom text generation
  - Command-line tooling
  - Single-GPU training
  - Early LLM systems
---

GPTune is a command-line fine-tuning and sampling toolkit released shortly after OpenAI's 774M-parameter GPT-2 checkpoint, designed to fit Adam fine-tuning of 36-layer GPT-2 onto a single 16 GB GPU.

## Implementation

- **Memory-bounded partial fine-tuning.** Rather than updating all 774.0M parameters, the 16 GB preset freezes token/position embeddings and blocks `h0`&ndash;`h24` (557.6M parameters) and updates only the final 128 of 432 transformer weight tensors (211.5M parameters, 27% of the model, splitting inside block `h25` at the attention output projection) using gradient recomputation between blocks and Adam (`lr = 2e-5`) with early stopping on a 0.99-EMA loss threshold.
- **Data and sampling pipeline.** Plain-text corpora (single files, directories, or globs) are concatenated with `<|endoftext|>` delimiters, byte-pair encoded into reusable `.npz` caches (50,257-token vocabulary), and sampled as random 1,024-token windows. Inference supports unconditional and interactive top-k (`k = 40`) generation, accompanied by nine released 774M and 117M checkpoints.
