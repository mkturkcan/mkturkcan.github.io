---
layout: project
title: G1 Patrol & Sidestep
seo_title: "G1 Patrol & Sidestep: Humanoid Urban Navigation and Foundation Model Benchmark"
permalink: /projects/g1-patrol/
description: Procedural NYC humanoid and quadruped navigation in Isaac Lab, paired with Sidestep, a closed-loop benchmark of 15 foundation models among moving pedestrians.
lede: Hierarchical locomotion and onboard-sensor navigation for Unitree G1 and B2-W robots in procedural New York City streets, alongside Sidestep, a closed-loop benchmark comparing 15 foundation models against classical planners and sensor-distilled RL.
img: assets/img/project_media/g1-patrol.svg
img_alt: Unitree G1 humanoid navigating a New York sidewalk and crosswalk, Unitree B2-W quadruped in an indoor lab, and Sidestep closed-loop goal-track success rates comparing navigation models, general VLMs with and without PAI, classical planners, and sensor-distilled RL
img_width: 1600
img_height: 900
img_caption: Procedural New York City street and indoor evaluation suites for Unitree G1 and B2-W in Isaac Lab 3.0 / Isaac Sim 6.1, paired with Sidestep closed-loop goal-track success rates across 192 seeded episodes.
thumb: assets/img/project_thumbnails/g1-patrol.webp
og_image: assets/img/og/g1-patrol.jpg
importance: 3
category: featured
topic: robot learning
github: https://github.com/mkturkcan/g1_patrol
related_publications: turkcan2026sidestep
facts:
  - label: Role
    value: Creator and sole author
  - label: Release
    value: v1.0.0 code, environments, policies, and Sidestep preprint (Zenodo)
  - label: Simulators
    value: Isaac Lab 3.0, Isaac Sim 6.1, Newton (MuJoCo-Warp)
links:
  - label: G1 Patrol
    url: https://mehmetkeremturkcan.com/g1_patrol/
    icon: website
  - label: Sidestep Benchmark
    url: https://mehmetkeremturkcan.com/g1_patrol/sidestep/
    icon: website
  - label: Unitree B2-W
    url: https://mehmetkeremturkcan.com/g1_patrol/b2w/
    icon: website
  - label: Zenodo v1.0.0
    url: https://zenodo.org/records/24660481
    icon: doi
  - label: GitHub
    url: https://github.com/mkturkcan/g1_patrol
    icon: github
artifacts: Open-source Isaac Lab 3.0 training and reproduction scripts, 50 Hz locomotion and 10 Hz distilled navigation checkpoints, Unitree B2-W navigation and safety shield stack, Sidestep preprint and supplementary material
keywords:
  - Humanoid navigation
  - Embodied foundation models
  - Isaac Lab
  - Teacher-student distillation
  - Predictive affordances
  - Safety shield
  - Sim-to-real transfer
acknowledgement: >-
  Supported by the NSF Engineering Research Center for Smart Streetscapes (CS3), award EEC-2133516.
---

Deploying mobile robots on urban sidewalks requires closed-loop control among moving pedestrians who may react only at close range. This release pairs two complementary systems built in Isaac Lab 3.0 and Isaac Sim 6.1: **G1 Patrol**, a procedural New York City training and evaluation suite for the Unitree G1 humanoid and B2-W wheeled quadruped, and **Sidestep**, a paired closed-loop benchmark evaluating 15 open foundation models against classical planners and sensor-trained reinforcement learning.

## G1 Patrol and Unitree B2-W

The environment is a grid of 16 m &times; 10 m tiles spanning six urban topologies (sidewalks, sidewalk sheds, crosswalks, construction zones, doorways, and pedestrian plazas) across ten difficulty levels populated by social-force pedestrians, 65% of whom are timed to cross the robot's path and 10&ndash;40% of whom are distracted until within 1 m.

- **Three-stage hierarchical control.** A blind 50 Hz locomotion policy trained in Newton (MuJoCo-Warp) with randomized payload, friction, torque limits, latency, and sensor biases tracks velocity commands over curbs, broken pavement, and ramps. A 10 Hz PPO navigation teacher trained under an adaptive success-based curriculum is distilled into onboard-sensor students observing 3 s accumulated height maps from either a Livox MID-360 LiDAR or an Intel RealSense D435i depth camera. Across all 120 scenario tiles, the privileged teacher reaches **63.8%** success, the LiDAR student **64.2%**, and the depth student **59.2%**, with falls in at most **0.22%** of episodes.
- **Unitree B2-W and kinematics-aware safety shield.** For indoor lab navigation, a DAgger-distilled student fuses RS-Helios-5515 LiDAR with dual D435i depth cameras behind an independent safety shield that checks stopping admissibility under latency, braking limits, and closing speeds toward tall returns. The shield and guard reduce structure contacts from **10.3% to 2.2%** and moving-robot pedestrian contacts from **6.9% to 0.7%**, while lifting goal completion from **72.5% to 76.0%**.

## Sidestep: Foundation Models in Closed-Loop Crowds

Sidestep evaluates 15 open foundation models across 33 model-interface configurations (specialized navigation/VLA models, embodied reasoning models, and general VLMs) episode-for-episode against classical planners (DWA, ORCA, Route-ORCA) and sensor-distilled RL policies.

<figure class="project-figure">
  <img src="{{ '/assets/img/project_media/sidestep-benchmark.svg' | relative_url }}" alt="Sidestep closed-loop evaluation architecture linking Isaac Lab procedural NYC street tiles, egocentric observations and optional causal video realism track, static VLMnav vs Predictive Affordance Interface action filtering, and paired comparison of 15 foundation models against classical planners and RL" width="1600" height="860" loading="lazy" decoding="async">
  <figcaption>Sidestep closed-loop benchmark architecture. Foundation models and reference controllers execute identical seeded episodes with synchronized observation logging, Predictive Affordance Interface (PAI) trajectory filtering, and an optional causal video realism track.</figcaption>
</figure>

- **Perception-foresight dissociation.** Specialized navigation and VLA models reach only **5&ndash;14%** goal-track success, trailing a blind goal seeker (**19%**; **58%** on empty streets vs. 7&ndash;22% for navigation models). General VLMs with static VLMnav arrows reach **24&ndash;42%** and fail primarily through pedestrian collisions (29&ndash;38%), despite localizing pedestrians (68&ndash;69% balanced accuracy) and classifying walking direction (59&ndash;61%) well above chance.
- **Predictive Affordance Interface (PAI).** Filtering candidate actions with 2 s constant-velocity collision forecasts without retraining significantly improves nine of ten models (up to **+26 percentage points**), raising Gemma 4 31B from **34% to 62%** while cutting pedestrian collisions from 35% to 15%. A resolution-IV fractional factorial ablation isolates motion anticipation as the largest single contributor.
- **Reference baselines, stress tests, and video realism.** Under ideal perception, DWA (**64%**), ORCA (**67%**), sensor-distilled RL (**66&ndash;71%**), and occupancy-mapped Route-ORCA (**80%**) still outperform PAI-guided VLMs; however, onboard monocular tracking eliminates the classical planners' margin and doubled crowd density eliminates the RL margin. Streaming causal photorealistic video transfers into the closed loop leaves PAI-guided VLM success statistically unchanged and does not rescue specialized navigation models.

| Controller family | Best configuration | Goal-track success | Notes |
|:--|:--|--:|:--|
| Blind baseline | Goal seeker | 19% | 58% with pedestrians removed |
| Navigation &amp; VLA models | 5 configs tested | 5&ndash;14% | 7&ndash;22% even without pedestrians |
| General VLM (static arrows) | VLMnav interface | 24&ndash;42% | 29&ndash;38% pedestrian collision rate |
| General VLM + PAI | Gemma 4 31B + PAI | 62% | +28 pp over VLMnav; collisions 35% &rarr; 15% |
| Classical planners | DWA / ORCA / Route-ORCA | 64% / 67% / 80% | Advantage vanishes under monocular tracking |
| Sensor-distilled RL | LiDAR / Depth / Privileged | 66% / 68% / 71% | Advantage vanishes at 2&times; crowd density |

<p class="table-caption">Summary of closed-loop Sidestep goal-track success rates across 192 paired seeded episodes.</p>
