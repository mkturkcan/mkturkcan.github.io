---
layout: project
title: NYC Angled Intersections
seo_title: "NYC Angled Intersections: Causal Safety Evaluation and Turn Normalization"
permalink: /projects/nyc-angled-intersections/
description: Citywide causal evaluation of turn calming, aerial orthoimagery inventory of obtuse-turn throats, intersection risk scorecards, and painted-island turn normalization designs for NYC.
lede: Empirical safety evaluation and geometric design for skewed and angled intersections across New York City, combining causal crash panels, a 16-year citywide aerial inventory, and field-constructible turn normalization layouts.
img: assets/img/project_media/angled-hero.webp
img_alt: Map of New York City showing 1,502 shallow-angle forks, 2,869 attributed casualties from 2021 to 2025, and 1,551 modified obtuse-turn throats from 2008 to 2024
img_width: 1600
img_height: 667
img_caption: Citywide spatial distribution of all 1,502 shallow-angle street forks in New York City (10 to 50 degree branch separation), scaled by attributed injury and fatal casualties from 2021 to 2025.
thumb: assets/img/project_thumbnails/nyc-angled-intersections.webp
og_image: assets/img/og/nyc-angled-intersections.jpg
importance: 2
category: featured
topic: urban safety
github: https://github.com/mkturkcan/nyc-angled-intersections
huggingface: https://huggingface.co/datasets/mehmetkeremturkcan/nyc-angled-intersections
related_publications: turkcan2026squaring, turkcan2026slightlyangled
facts:
  - label: Role
    value: Author and data/tooling creator
  - label: Collaboration
    value: Pilot City with Andrew Smyth and Dee Nelson (NYC DOT)
  - label: Release
    value: Two Zenodo preprints, v1.0.0 dataset, fork viewer, and 16-year aerial gallery
links:
  - label: Project page
    url: https://mehmetkeremturkcan.com/nyc-angled-intersections/
    icon: website
  - label: Squaring the Turn
    url: https://zenodo.org/records/24664830
    icon: doi
  - label: Slightly Angled
    url: https://zenodo.org/records/24665068
    icon: doi
  - label: Data Release (v1.0.0)
    url: https://zenodo.org/records/24665710
    icon: dataset
  - label: GitHub
    url: https://github.com/mkturkcan/nyc-angled-intersections
    icon: github
  - label: Hugging Face
    url: https://huggingface.co/datasets/mehmetkeremturkcan/nyc-angled-intersections
    icon: huggingface
artifacts: Two Zenodo preprints (Squaring the Turn and Slightly Angled), 1,502-fork crash inventory with standalone HTML viewer, 2008-2024 aerial inventory of 14,534 reviewed obtuse-turn throats (345 MB orthophoto bundle on Hugging Face), and to-scale painted-island layout specifications
keywords:
  - Intersection safety
  - Turn normalization
  - Causal inference
  - Aerial orthoimagery
  - Geometric optimization
  - Vision Zero
  - New York City
acknowledgement: >-
  Developed as part of the <a href="https://www.pilot.city/ongoing-projects" target="_blank" rel="noopener noreferrer">Pilot City</a> project <em>Testing the Efficacy of 'Normalizing' Slight-Angled Intersections</em> with Andrew Smyth (Columbia University) and Dee Nelson (NYC Department of Transportation), announced by the <a href="https://www.nyc.gov/mayors-office/news/2026/11/pilot-city--mayor-mamdani-pairs-city-workers-and-researchers-fro" target="_blank" rel="noopener noreferrer">NYC Mayor's Office</a>.
---

Oblique and skewed urban intersections expose pedestrians to long crossings and wide, high-speed turning trajectories. This project pairs two citywide empirical studies of New York City intersection geometry and safety with an open dataset and interactive inspection tools.

## Squaring the Turn: Turn Normalization Effects and Design

In <a href="https://zenodo.org/records/24664830" target="_blank" rel="noopener noreferrer"><em>Squaring the Turn</em></a>, we harmonize inconsistent municipal turn-calming designations across the citywide street network, link each installation to its specific turning movement, and estimate turn-specific causal effects over more than a decade of injury crashes via two-way fixed-effects Poisson models with within-site non-turning negative controls.

- **Speed mediates turn-calming efficacy.** Relative to the pre-installation year, left-turn treatments reduce left-turn pedestrian casualties by **28%** (95% CI: 19&ndash;35%; right-turn estimate &minus;40%, 95% CI: &minus;65% to +4%). Effects scale directly with modeled fastest-path speed reductions (elasticity **0.95**) and concentrate at square turns (**&minus;32%**) rather than skewed turns (**&minus;4%**), where standard devices leave turning radii wide.
- **Citywide aerial audit (2008&ndash;2024).** Multi-reviewer consensus across biennial orthoimagery of all **14,534** obtuse-turn throats (&ge;105&deg;) at 8,590 intersections confirms **1,551** modified throats across 1,245 intersections, of which **37%** are absent from municipal project records. Existing modifications partially narrow throats (median residual width 16.3 m) without tightening turning radii and produce no statistically significant casualty reduction (**0%**; 95% CI: &minus;39% to +64%).
- **Constructible painted-island optimization.** We formulate a geometric optimization algorithm that synthesizes painted-island layouts bounded by at most two or three straight lines with circular corner fillets from municipal records, vehicle swept-path constraints, and the estimated speed elasticity. At the median obtuse left turn, the layout lowers fastest-path speed from **34.5 to 20.3 km/h** (predicted **40%** reduction in left-turn pedestrian casualties) and is geometrically feasible at **91%** of NYC's obtuse turns.

<figure class="project-figure">
  <img src="{{ '/assets/img/project_media/angled-geometry.webp' | relative_url }}" srcset="{{ '/assets/img/project_media/angled-geometry.webp' | image_srcset: '800,1200,1600' }}" sizes="(min-width: 1200px) 1120px, calc(100vw - 30px)" alt="Turn normalization geometry for a 135 degree left turn between 30 ft approaches comparing existing geometry, one-way painted islands, and two-way painted islands with a hardened centerline bar" width="1600" height="847" loading="lazy" decoding="async">
  <figcaption>Turn normalization geometry for a representative 135&deg; left turn between 30 ft approaches. Two simple painted islands reduce fastest-path radius from 45.5 m to 9.5 m (35 to 20 km/h) and crossing length from 12.9 m to 4.3 m.</figcaption>
</figure>

## Slightly Angled: Citywide Risk Modeling and Shallow-Angle Forks

In <a href="https://zenodo.org/records/24665068" target="_blank" rel="noopener noreferrer"><em>Slightly Angled</em></a>, we analyze five years of KABCO-graded crashes (2021&ndash;2025) across every at-grade intersection in New York City.

- **Interpretable scorecard near the noise ceiling.** Under spatially blocked cross-validation, an additive negative-binomial scorecard decomposing risk into baseline exposure and geometric design explains **60%** of Poisson deviance in injury crashes, tracking gradient-boosted trees (**64%**) and recovering **70%** of the theoretical gamma-Poisson noise ceiling (85%). Holding exposure fixed, geometry shifts expected risk by **3.6&times;** from the 5th to the 95th percentile.
- **Acute angles vs. rural priors.** Contrary to rural Highway Safety Manual skew penalties, acute corner angles associate monotonically with fewer urban crashes across every angle bin below 60&deg;, reaching **45% fewer injury crashes** at &le;30&deg;.
- **Treatment causality and shallow-angle forks.** Fixed-effects, lagged-baseline, Empirical-Bayes, and denied-request estimators across nine municipal treatments quantify injury-crash reductions for all-way stops (**&minus;42%**), new signals (**&minus;24%**), turn calming, and leading pedestrian intervals. Dedicated models over all **1,502** shallow-angle forks citywide (6,351 collisions, 2,869 casualties) show setting branch crosswalks back beyond the gore cuts pedestrian-injury crashes by **39%**. Translating these findings into eight citywide design rules projects annual reductions of **17.3%** in injury crashes and **25.5%** in fatal or serious-injury crashes.

<figure class="project-figure">
  <img src="{{ '/assets/img/project_media/angled-inventory.webp' | relative_url }}" srcset="{{ '/assets/img/project_media/angled-inventory.webp' | image_srcset: '800,1200,1600' }}" sizes="(min-width: 1200px) 1120px, calc(100vw - 30px)" alt="Spatial and temporal distribution of 1,551 modified obtuse-turn throats in New York City from 2008 to 2024 by feature type and earliest aerial survey year" width="1600" height="853" loading="lazy" decoding="async">
  <figcaption>Spatial and temporal distribution of 1,551 confirmed modified obtuse-turn throats identified from biennial NYC orthoimagery (2008&ndash;2024), classified by feature type and earliest survey year.</figcaption>
</figure>

## Open Data and Viewers

The <a href="https://zenodo.org/records/24665710" target="_blank" rel="noopener noreferrer">v1.0.0 release</a> provides the standalone HTML fork viewer over all 1,502 shallow-angle forks (filterable by road user, KABCO severity, borough, movement class, and attribution radius), the multi-reviewer aerial gallery across 1,551 modified throats with 10-survey 2006&ndash;2024 imagery strips on <a href="https://huggingface.co/datasets/mehmetkeremturkcan/nyc-angled-intersections" target="_blank" rel="noopener noreferrer">Hugging Face</a>, and to-scale painted-island specifications.
