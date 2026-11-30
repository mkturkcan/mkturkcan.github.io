---
layout: project
title: Traffic Volume Estimation
permalink: /projects/traffic-volume-estimation/
description: Traffic volume estimation framework combining floating car data, traffic cameras, and network flow analysis.
img: assets/img/project_media/trafficvolume.svg
img_alt: Maps of the Manhattan study network with every road segment colored by estimated traffic volume at 8 AM, 3 PM, 6 PM, and 10 PM, beside the probe vehicle counts used as input
img_width: 1600
img_height: 900
img_caption: Calibrated traffic volume on every road segment of the Manhattan study network through the day, beside the 8 AM probe vehicle counts that feed the model. Re-rendered from the estimates in Fig. 9 of the paper.
thumb: assets/img/project_thumbnails/trafficvolume.webp
og_image: assets/img/og/traffic-volume-estimation.jpg
importance: 10
category: urban ai
topic: urban analytics
related_publications: kosikova2026trafficvolume
facts:
  - label: Role
    value: Co-author
  - label: Published
    value: Discover Civil Engineering, 2026
links:
  - label: Paper
    url: https://link.springer.com/article/10.1007/s44290-026-00657-x
    icon: paper
  - label: arXiv
    url: https://arxiv.org/abs/2605.09891
    icon: arxiv
keywords:
  - Floating car data
  - Traffic cameras
  - Graph neural networks
  - Network flow
  - Data assimilation
  - Manhattan traffic
  - Urban sensing
---

Citywide traffic volume monitoring rarely has dense loop-detector coverage; probe trajectories provide broad spatial reach but unknown market penetration rates, while municipal traffic cameras observe localized counts at discrete intersections. Published in *Discover Civil Engineering* (2026) and a finalist in the INRIX &times; MetroLab Challenge, this work fuses both modalities to estimate and forecast link-level volumes across a Manhattan arterial network.

## Method

The hybrid assimilation framework combines floating-car probe counts and 500+ public traffic camera detections with physics-informed cell transmission model (CTM) features, topology-aware graph neural network propagation, and ensemble square-root Kalman filtering (EnSRF). Calibrating probe penetration against camera counts produces spatially complete hourly volume estimates across every road segment of the study network.
