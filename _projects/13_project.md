---
layout: project
title: StreetNet
seo_title: "StreetNet: Open-Vocabulary Street Asset Inventories at City Scale"
permalink: /projects/streetnet/
description: Training-free open-vocabulary pipeline for city-scale georeferenced street asset inventories from street-level panoramas.
lede: A training-free vision pipeline that converts street-level panoramas into georeferenced municipal asset inventories across 22 classes, mapping 3.09M verified assets across all five boroughs of New York City.
img: assets/img/project_media/streetnet-overview.webp
img_alt: StreetNet panorama projection into four perspective views, SAM 3.1 and Mask2Former open-vocabulary segmentation, self-calibrated MoGe-3 ground-contact ranging, and multi-view fusion across neighboring panoramas in Harlem
img_width: 1600
img_height: 1107
img_caption: StreetNet pipeline on a Harlem street-level panorama. Four 90-degree perspective views are segmented with SAM 3.1 and Mask2Former, localized in metric coordinates via road-plane self-calibrated MoGe-3 geometry, and fused across neighboring panoramas.
thumb: assets/img/project_thumbnails/streetnet.webp
og_image: assets/img/og/streetnet.jpg
importance: 1
category: featured
topic: urban mapping
github: https://github.com/mkturkcan/streetnet
huggingface: https://huggingface.co/datasets/mehmetkeremturkcan/streetnet-nyc
related_publications: turkcan2026streetnet
facts:
  - label: Role
    value: Creator and sole author
  - label: Collaboration
    value: Pilot City DOT Vision Lab with Andrew Smyth and Catrina Cuadra (NYC DOT)
  - label: Scale
    value: 3.09M verified NYC assets from 401k panoramas across 22 classes
links:
  - label: Project page
    url: https://mehmetkeremturkcan.com/streetnet/
    icon: website
  - label: Preprint (Zenodo)
    url: https://zenodo.org/records/24665400
    icon: doi
  - label: Code
    url: https://github.com/mkturkcan/streetnet
    icon: github
  - label: NYC Asset Map
    url: https://huggingface.co/datasets/mehmetkeremturkcan/streetnet-nyc
    icon: dataset
  - label: Interactive Viewer
    url: https://huggingface.co/spaces/mehmetkeremturkcan/streetnet-viewer
    icon: map
artifacts: Zenodo preprint, open-source detection and mapping code, five-borough NYC asset inventory (3.09M assets across 22 classes), and an interactive map viewer linked to source panoramas
keywords:
  - Open-vocabulary segmentation
  - Street-level panoramas
  - Monocular metric geometry
  - Multi-view fusion
  - Urban mapping
  - SAM 3.1
  - MoGe-3
  - SigLIP 2
acknowledgement: >-
  Developed as part of the <a href="https://www.pilot.city/ongoing-projects" target="_blank" rel="noopener noreferrer">Pilot City</a> <em>DOT Vision Lab</em> collaboration with Andrew Smyth (Columbia University) and Catrina Cuadra (NYC Department of Transportation), announced by the <a href="https://www.nyc.gov/mayors-office/news/2026/11/pilot-city--mayor-mamdani-pairs-city-workers-and-researchers-fro" target="_blank" rel="noopener noreferrer">NYC Mayor's Office</a>.
---

Municipal agencies maintain millions of street-level assets (signals, signs, hydrants, curb ramps, catch basins, and street trees) using field surveys that are expensive to conduct and rapidly fall out of date. StreetNet builds georeferenced municipal asset inventories directly from street-level panoramas without task-specific training labels.

## Method

StreetNet decouples GPU perception from CPU geometric fusion so detection runs once per panorama and emits compact Parquet records alongside lightweight crosswalk and occlusion sidecars.

- **Perspective projection and open-vocabulary segmentation.** Each panorama is projected into four 90-degree pinhole views (pitched &minus;10&deg;, 1008 &times; 1008 px). SAM 3.1 segments 34 natural-language prompts spanning 22 functional classes in fixed-shape batches, complemented by Mask2Former (Mapillary Vistas) for low-relief curb ramps, catch-basin ensembling, and street-scene semantics.
- **Self-calibrated monocular localization.** MoGe-3 (ViT-G) predicts metric 3D point maps self-calibrated per panorama against unobstructed roadway pixels, requiring no external LiDAR or ground-truth depth. Distance-prone pole and overhead classes use self-calibrated range; ground and surface classes intersect a leveled road plane and automatically fall back to vehicle-masked depth when parked cars occlude an object's base.
- **Multi-view fusion and verification.** Observations across overlapping panoramas are parallelized across 1 km tiles (60 m halos) and merged via bounded average-linkage clustering, anisotropic Cauchy refinement, zero-GIS spatial context priors for crosswalks and manholes, occlusion-aware support estimation, and zero-shot multi-distractor SigLIP 2 verification.

<figure class="project-figure">
  <img src="{{ '/assets/img/project_media/streetnet-map.webp' | relative_url }}" srcset="{{ '/assets/img/project_media/streetnet-map.webp' | image_srcset: '800,1200,1600' }}" sizes="(min-width: 1200px) 1120px, calc(100vw - 30px)" alt="Five-borough New York City street asset density map and Harlem close-up at W 125th St and Lenox Ave showing 3,088,313 verified assets across 22 classes" width="1600" height="1097" loading="lazy" decoding="async">
  <figcaption>Five-borough New York City asset map: 3,088,313 verified assets across 22 classes derived from 401,419 spatially uniform panoramas, with a Harlem detail at W 125th St and Lenox Ave.</figcaption>
</figure>

## Evaluation

- **Municipal survey benchmark.** Evaluated against surveyed NYC municipal inventories after NAD83(2011)-to-ITRF2020 datum alignment, StreetNet reaches **0.57 F1 at 3 m**, outperforming projection, triangulation, and ground-plane fusion baselines by **13.1 F1 points**.
- **Label-blind visual audit.** To decouple genuine mapping errors from parked-vehicle occlusion and stale or mis-geocoded municipal records, a strictly label-blind visual audit with an out-of-family open-weight VLM (Qwen3.8-27B) confirms **85.1% Rogan-Gladen-adjusted macro precision** and **82.3% real-world F1** on curb-surveyed inventories.
- **Citywide throughput.** Progressive spatial scheduling and batched half-precision inference process all five boroughs of New York City (401,419 panoramas, 3.09M verified assets) in roughly five days on four GPUs.
