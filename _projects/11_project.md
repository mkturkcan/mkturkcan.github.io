---
layout: project
title: Boundless
seo_title: "Boundless: Photorealistic Synthetic Data for Urban Object Detection"
permalink: /projects/boundless/
description: Unreal Engine 5 synthetic data system for photorealistic urban object detection.
lede: A photorealistic synthetic data pipeline built on Unreal Engine 5 that replaces manual data collection and annotation for object detection in dense urban streetscapes.
img: assets/img/project_media/boundless.svg
img_alt: Boundless street scenes in fog, snow, rain, and at night, with 3D bounding boxes on vehicles and pedestrians
img_width: 1600
img_height: 900
img_caption: Boundless scenes under fog, snow, rain, and night conditions, with automatically exported 3D bounding boxes.
thumb: assets/img/project_thumbnails/boundless.webp
og_image: assets/img/og/boundless.jpg
importance: 11
category: urban ai
topic: synthetic data
github: https://github.com/mkturkcan/boundless
huggingface: https://huggingface.co/datasets/mehmetkeremturkcan/boundless-i2x
related_publications: turkcan2024boundlessgeneratingphotorealisticsynthetic
facts:
  - label: Role
    value: Lead author and system creator
  - label: Paper
    value: arXiv preprint, 2024
  - label: Engine
    value: Unreal Engine 5, built on the City Sample
links:
  - label: arXiv
    url: https://arxiv.org/abs/2409.03022
    icon: arxiv
  - label: Infrastructure dataset
    url: https://huggingface.co/datasets/mehmetkeremturkcan/boundless-i2x
    icon: huggingface
  - label: Aerial dataset
    url: https://huggingface.co/datasets/mehmetkeremturkcan/boundless-drone
    icon: huggingface
  - label: Code
    url: https://github.com/mkturkcan/boundless
    icon: github
  - label: Benchmark code
    url: https://github.com/mkturkcan/constellation-benchmarks
    icon: github
artifacts: Synthetic datasets for infrastructure and aerial viewpoints, benchmark code, and a reproducible generation methodology
keywords:
  - Unreal Engine 5
  - Synthetic data
  - Object detection
  - Domain transfer
  - Procedural environments
  - 3D annotation
  - Urban perception
acknowledgement: >-
  This work began while I was a postdoc in the <a href="https://www.ee.columbia.edu/" target="_blank" rel="noopener noreferrer">Department of Electrical Engineering</a> (<a href="https://www.aidl.ee.columbia.edu/" target="_blank" rel="noopener noreferrer">AIDL Lab</a>) at Columbia University.
---

Boundless is a photorealistic synthetic data pipeline built on the Unreal Engine 5 City Sample for training urban object detectors without manual annotation. It randomizes lighting, weather (clear, fog, rain, snow, night), camera placement, and traffic density while exporting 2D and 3D bounding boxes directly from the simulation state.

## Cross-Domain Evaluation and Release

Evaluated zero-shot on real-world medium-altitude intersection footage, a detector trained on Boundless outperforms an equivalent detector trained on CARLA renders by **+7.8 mAP**, closing a substantial fraction of the sim-to-real gap documented in <a href="{{ '/projects/constellation/' | relative_url }}">Constellation</a>. The public release includes datasets for elevated infrastructure (`boundless-i2x`) and aerial drone (`boundless-drone`) viewpoints alongside generation and benchmark code.
