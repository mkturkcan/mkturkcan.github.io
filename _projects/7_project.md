---
layout: project
title: Loom
seo_title: "Loom: An Analytical Neural Computer in a Looped Transformer"
permalink: /projects/loom/
description: Analytical neural computer architecture for executing compiled programs inside looped transformers.
img: assets/img/project_media/loom.svg
img_alt: "A bubble sort in C compiled to 49 Loom instructions; the real 155 by 1024 state tensor with the program counter and the current instruction highlighted; the eight fixed-weight layers that execute one instruction per forward pass; the instruction executed at each of the 486 forward passes; and the three model sizes"
img_width: 1600
img_height: 900
img_caption: A real run of the bubble sort demo on the 155 × 1024 model. The C program compiles to 49 instructions from the 21-opcode ISA, held in the state tensor, shown here after 16 forward passes with the program counter at SUB 37, 36. Each pass through the eight fixed-weight layers executes one instruction, and the sort finishes after 486 passes.
thumb: assets/img/project_thumbnails/loom.webp
og_image: assets/img/og/loom.jpg
importance: 14
category: language systems
topic: neural systems
github: https://github.com/mkturkcan/Loom
huggingface: https://huggingface.co/mehmetkeremturkcan/Loom
related_publications: turkcan2026loom
facts:
  - label: Role
    value: Creator and maintainer
  - label: Paper
    value: arXiv preprint, 2026
  - label: Testing
    value: 140+ regression tests
links:
  - label: GitHub
    url: https://github.com/mkturkcan/Loom
    icon: github
  - label: arXiv
    url: https://arxiv.org/abs/2604.08816
    icon: arxiv
  - label: Browser demos
    url: https://mkturkcan.github.io/Loom/demos/
    icon: demo
  - label: Hugging Face
    url: https://huggingface.co/mehmetkeremturkcan/Loom
    icon: huggingface
artifacts: GitHub implementation, browser demos, Hugging Face ONNX models, FPGA verification artifacts, and 140+ tests
keywords:
  - Analytical weights
  - Looped transformers
  - Neural computers
  - C compilation
  - ONNX Runtime WebGPU
  - FPGA verification
  - Client-side demos
---

Loom is a training-free neural computer implemented as a fixed-weight looped transformer whose weights are derived analytically from a 21-opcode instruction set architecture (ISA). Compiled C programs execute directly inside a single recurrent state tensor, one instruction per forward pass.

## Architecture and Verification

- **Bipolar state tensor and 8-layer instruction cycle.** Program instructions, memory, scratchpad registers, program counter (PC), position codes, and address tags reside inside a single fixed-size bipolar state tensor (`-1, 0, +1`), scaled across three configurations from `146 × 512` (8 MB) to `164 × 2048` (28 MB). Each forward pass traverses eight analytical layers: PC instruction fetch (`L1`), 3-head operand read and opcode-gated decode (`L2`), indirect memory read (`L3`), single-layer borrow-chain subtraction (`L4`), attention-based memory write (`L5`), merged branch condition and PC increment (`L6`), branch multiplexing (`L7`), and bipolar snap error correction (`L8`).
- **Compilation, execution, and hardware verification.** A C-to-ISA compiler targets the 21-opcode instruction set (arithmetic, bitwise, indirect memory, and control flow). Models export to ONNX for client-side WebGPU browser execution, have been verified on a Xilinx Alveo U200 FPGA, and are validated by 140+ regression tests.
