---
layout: project
title: PAVE and Urban Safety Edge Analytics
permalink: /projects/pave-urban-safety/
description: Real-time video analytics for pedestrian safety over edge and end devices.
img: assets/img/project_media/pave.svg
img_alt: "A street camera view of Amsterdam Avenue and West 120th Street with tracked vehicles and pedestrians, a turning minivan's predicted danger zone reaching a pedestrian on the crosswalk, the same moment on a bird's-eye map, and per-frame latency of the edge pipeline"
img_width: 1600
img_height: 900
img_caption: "A moment from the COSMOS testbed camera at Amsterdam Avenue and West 120th Street, with danger zones recomputed for this figure: each moving vehicle's footprint swept along its predicted path for the next 2 seconds, and a pedestrian inside one. Phones compare their own position against the zones locally, so no personal data leaves the device. Bottom: per-frame latency of the edge pipeline on an NVIDIA A100, from Table 3 of the paper."
thumb: assets/img/project_thumbnails/pave.webp
og_image: assets/img/og/pave-urban-safety.jpg
importance: 8
category: urban ai
topic: edge ai
related_publications: ghasemi2025realtime
facts:
  - label: Role
    value: Co-author and applied AI contributor
  - label: Recognition
    value: Best Paper Award, ACM/IEEE Symposium on Edge Computing 2025
links:
  - label: Paper
    url: https://dl.acm.org/doi/10.1145/3769102.3770618
    icon: paper
  - label: Best Paper note
    url: https://wimnet.ee.columbia.edu/ghasemi-best-paper-award/
    icon: award
  - label: CS3 Situational Awareness
    url: https://cs3-erc.org/research/situational-awareness/
    icon: website
keywords:
  - Edge video analytics
  - Trajectory prediction
  - Privacy-preserving warning systems
  - Real-time deployment
  - Pedestrian safety
  - City-scale sensing
---

PAVE is an edge-assisted intersection safety system that computes short-horizon vehicle danger zones from elevated street cameras and delivers collision warnings to pedestrians' mobile devices without uploading user location data. The ACM/IEEE SEC 2025 paper received the Best Paper Award.

## System and Field Evaluation

- **Low-latency edge analytics.** Live 4K video from the COSMOS testbed camera at Amsterdam Avenue and West 120th Street is decoded, cropped to the intersection ROI, detected, and tracked on an edge NVIDIA A100 in **7.6 ms** (YOLOv8s), **10.6 ms** (YOLOv8m), or **14.2 ms** (YOLOv8x) per frame.
- **Privacy-preserving local alert matching.** Each moving vehicle's footprint is projected onto the ground plane and swept along its predicted 2 s trajectory. The edge server broadcasts only compact anonymized danger-zone polygons over MQTT; each pedestrian's phone compares those zones locally against its own UWB-refined position (~20 cm accuracy), keeping personal trajectories strictly on device.
- **Live field trials.** Across 24 live trials in rain on the COSMOS testbed, warnings reached phones **0.2 to 0.94 s** (mean 0.6 s) before the vehicle entered the pedestrian's zone, bounded primarily by ~0.7 s camera streaming latency (~1.6 s projected lead time with low-latency cameras).
