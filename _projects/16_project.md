---
layout: project
title: Valdrada
seo_title: "Valdrada: Real-Time Five-Borough Digital Twin of New York City"
permalink: /projects/valdrada/
description: Real-time digital twin of New York City compiled from municipal records, with per-frame segmentation, depth, 3D boxes, and a CARLA-style Python API.
lede: An explicit, persistent world model of all five boroughs of New York City compiled from municipal records, rendering real-time traffic, pedestrians, and synchronized pixel-level supervision behind a CARLA-style Python API.
img: assets/img/project_media/valdrada-sensors.webp
img_alt: Valdrada synchronous multi-modal output at W 120th St and Amsterdam Ave showing RGB, semantic segmentation, instance segmentation with visible and amodal 3D boxes, and metric depth
img_width: 1600
img_height: 1173
img_caption: "One synchronous simulation step at W 120th St and Amsterdam Ave in Valdrada: RGB, semantic segmentation, instance segmentation with visible and amodal bounding boxes, and depth rendered directly from the underlying scene state."
thumb: assets/img/project_thumbnails/valdrada.webp
og_image: assets/img/og/valdrada.jpg
importance: 4
category: featured
topic: digital twins
github: https://github.com/mkturkcan/valdrada
huggingface: https://huggingface.co/datasets/mehmetkeremturkcan/valdrada
facts:
  - label: Role
    value: Creator and maintainer
  - label: Coverage
    value: 1,085,937 buildings across all five NYC boroughs
  - label: Interfaces
    value: WebGL2 browser client, Unreal Engine 5 client, Blender Cycles, CARLA-style Python API
links:
  - label: Project page
    url: https://mehmetkeremturkcan.com/valdrada/
    icon: website
  - label: GitHub
    url: https://github.com/mkturkcan/valdrada
    icon: github
  - label: Live browser demo
    url: https://huggingface.co/spaces/mehmetkeremturkcan/valdrada
    icon: demo
  - label: Compiled city dataset
    url: https://huggingface.co/datasets/mehmetkeremturkcan/valdrada
    icon: dataset
artifacts: Open-source WebGL2 and Unreal Engine 5 simulator, tile streaming compiler for NYC municipal records, CARLA-style Python API, precompiled five-borough dataset on Hugging Face, and an interactive browser demo
keywords:
  - Digital twins
  - Explicit world models
  - Sim-to-real transfer
  - Synthetic supervision
  - WebGL2
  - Unreal Engine 5
  - Traffic simulation
---

Valdrada compiles New York City's public municipal records into a real-time digital twin covering all five boroughs. Rather than encoding world dynamics inside an opaque neural latent state, Valdrada maintains an explicit, persistent geometric and behavioral representation—including off-screen actors—from which observations and supervision channels are rendered synchronously.

## Architecture and State Representation

- **Compiled municipal geometry.** The city state encodes **1,085,937** buildings (footprints, heights, floor counts, land uses, and facade materials from municipal footprint, tax-lot, and facade inspection records) alongside street centerlines, lane widths, directions, speed limits, and signalized intersections, streamed in spatial tiles.
- **Explicit traffic and pedestrian dynamics.** Vehicles follow lane graphs under the Intelligent Driver Model with lane changes and signal phases; pedestrians traverse sidewalk graphs. Every rule is inspectable and programmatically modifiable.
- **Synchronized ground truth and sim-to-real conditioning.** Every camera frame can return aligned RGB, semantic segmentation, instance masks, visible and amodal bounding boxes, and depth rendered directly from the scene state through a Python API modeled on CARLA. These structural channels also serve as conditioning signals for photorealistic sim-to-real video world models, and offline renderers support Blender Cycles and Unreal Engine 5.
