---
layout: project
title: bikeped
seo_title: "bikeped: Real-Time Bicycle and Pedestrian Safety System"
permalink: /projects/bikeped/
description: Real-time bicycle and pedestrian safety system and evaluation testbed for urban intersections.
img: assets/img/project_media/bikeped.svg
img_alt: A 200-degree fisheye view under a viaduct with a cyclist approaching a pedestrian, the alert link between them, the same moment on the ground plane, and the cyclist-to-pedestrian distance over time with the alert interval shaded
img_width: 1600
img_height: 900
img_caption: A cyclist approaching a pedestrian in a real recording from the 200-degree fisheye camera. Detections are projected to the ground plane with the system's fisheye model, and the bikeped decision pipeline, run with its deployed settings, raises the alert 1.8 s before the closest approach.
thumb: assets/img/project_thumbnails/bikeped.webp
og_image: assets/img/og/bikeped.jpg
importance: 7
category: urban ai
topic: urban safety
github: https://github.com/mkturkcan/bikeped
huggingface: https://huggingface.co/datasets/mehmetkeremturkcan/bikeped
related_publications: turkcan2026bikeped
facts:
  - label: Role
    value: Creator and maintainer
  - label: Paper
    value: arXiv preprint, 2026
links:
  - label: GitHub
    url: https://github.com/mkturkcan/bikeped
    icon: github
  - label: arXiv
    url: https://arxiv.org/abs/2604.17046
    icon: arxiv
  - label: Documentation
    url: https://mkturkcan.github.io/bikeped/
    icon: docs
  - label: Simulator
    url: https://mkturkcan.github.io/bikeped/simulator/
    icon: demo
  - label: Dataset
    url: https://huggingface.co/datasets/mehmetkeremturkcan/bikeped
    icon: huggingface
artifacts: GitHub implementation, documentation, simulator, conformance scenarios, and Hugging Face dataset
keywords:
  - Bicycle and pedestrian safety
  - Fisheye perception
  - Edge AI
  - Real-time alerts
  - Ground-plane projection
  - CARLA scenarios
  - Conformance testing
---

`bikeped` is a real-time vulnerable-road-user safety system and conformance testbed designed around wide-angle (200-degree) fisheye intersection cameras and edge inference.

## Pipeline and Conformance Testbed

- **Fisheye perception and ground-plane projection.** The system pairs intrinsic fisheye camera calibration with fisheye-adapted pedestrian and cyclist detection, projecting image tracks onto a metric ground plane to estimate relative trajectories and time-to-closest-approach. On field recordings under an elevated viaduct, the deployed decision pipeline raises a cyclist-pedestrian collision alert **1.8 s** prior to closest approach.
- **Scenario conformance evaluation.** To benchmark alerting logic reproducibly across approach geometries and occlusion regimes, the release ships paired schematic and CARLA simulator conformance scenarios alongside replication scripts, documentation, an interactive browser simulator, and a companion Hugging Face dataset.
