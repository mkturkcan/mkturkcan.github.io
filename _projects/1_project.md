---
layout: project
title: DART
seo_title: "DART: Real-Time Open-Vocabulary Object Detection"
permalink: /projects/dart/
description: Real-time open-vocabulary object detection from frontier vision models.
img: assets/img/project_media/dart.svg
img_alt: "DART detections with masks on three New York street photos: taxis, cars, pedestrians, traffic lights, and street signs on Fifth Avenue, an FDNY fire truck, and pedestrians, a bus, and a taxi in Times Square at night"
img_width: 1600
img_height: 900
img_caption: DART on New York street photos from the TLoNY dataset, with all nine prompts decoded in one batch. Fine-grained prompts separate taxis and fire trucks from generic cars and trucks, by day and at night. Masks are shown for illustration; the real-time path predicts boxes only.
thumb: assets/img/project_thumbnails/dart.webp
og_image: assets/img/og/dart.jpg
importance: 5
category: featured
topic: frontier vision
github: https://github.com/mkturkcan/DART
huggingface: https://huggingface.co/mehmetkeremturkcan/DART
related_publications: turkcan2026dart
facts:
  - label: Role
    value: Creator and maintainer
  - label: Adoption
    value: 790+ GitHub stars and 93 forks as of October 2026
  - label: Paper
    value: arXiv preprint, 2026
links:
  - label: GitHub
    url: https://github.com/mkturkcan/DART
    icon: github
  - label: arXiv
    url: https://arxiv.org/abs/2603.11441
    icon: arxiv
  - label: Hugging Face
    url: https://huggingface.co/mehmetkeremturkcan/DART
    icon: huggingface
keywords:
  - Open-vocabulary detection
  - Real-time inference
  - Backbone sharing
  - Batched multi-class decoding
  - TensorRT FP16 optimization
  - Adapter distillation
  - Release engineering
---

DART converts a promptable segmentation foundation model (SAM3) into a real-time multi-class open-vocabulary detector without retraining. Promptable segmentation backbones scale linearly in image-encoding cost with the number of queried classes because the ViT-H backbone is re-executed per prompt; DART removes this redundancy through single-pass visual encoding, cached text prompts, and batched decoding.

## Method

SAM3 runs its 32-block ViT-H backbone once for every class prompt. DART encodes the image once per frame into shared 3-level FPN features, precomputes and caches text embeddings for the active vocabulary, and decodes all prompts jointly in a single batched pass through the 6-layer fusion encoder and 6-layer decoder (with the mask head omitted for box detection). Both stages run as TensorRT FP16 engines on separate CUDA streams so backbone encoding for frame *t* + 1 overlaps with decoding for frame *t*.

<figure class="project-figure">
  <img src="{{ '/assets/img/project_media/dart-architecture.svg' | relative_url }}" alt="DART architecture: the ViT-H backbone encodes the image once, cached text embeddings for each class prompt are decoded in one batched encoder-decoder pass, class-wise NMS merges the per-class outputs, and on video the two TensorRT engines run on separate CUDA streams" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption>The DART inference pipeline. Feature maps, cached text embeddings, and per-class detections are extracted directly from the Fifth Avenue input image. Latencies are measured on one RTX 4080 at 1008 px.</figcaption>
</figure>

## Results

- **55.8 AP on COCO val2017** across all 80 classes zero-shot, using released SAM3 weights without fine-tuning.
- **15.8 FPS with four classes at 1008 px** on a single RTX 4080 with dual-stream pipelining (53 ms backbone, 19 ms batched decoder), compared with 13.8 FPS under sequential execution.
- **Distilled student backbones.** Pruning ViT-H to 16 blocks retains **53.6 AP** with a 26.6 ms backbone; distilling into an 8.2M-parameter RepViT-M2.3 backbone reaches **38.7 AP** at 13.9 ms backbone latency.

The public release provides inference and distillation code, TensorRT export scripts, benchmarks, and Hugging Face checkpoints.
