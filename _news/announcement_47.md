---
layout: post
date: 2026-11-29 09:00:00-0500
inline: true
related_posts: false
---

I released <a href="https://zenodo.org/records/24660481" target="_blank" rel="noopener noreferrer">G1 Patrol &amp; Sidestep v1.0.0</a> on Zenodo alongside the <a href="https://github.com/mkturkcan/g1_patrol/tree/v1.0.0" target="_blank" rel="noopener noreferrer">code</a>, <a href="https://mehmetkeremturkcan.com/g1_patrol/" target="_blank" rel="noopener noreferrer">G1 Patrol</a> and <a href="https://mehmetkeremturkcan.com/g1_patrol/b2w/" target="_blank" rel="noopener noreferrer">Unitree B2-W</a> suites, and the <a href="https://mehmetkeremturkcan.com/g1_patrol/sidestep/" target="_blank" rel="noopener noreferrer">Sidestep</a> benchmark preprint. Built in Isaac Lab 3.0 and Isaac Sim 6.1, G1 Patrol pairs a 50 Hz locomotion policy with 10 Hz teacher-student navigation distilled to onboard LiDAR and depth sensing across procedural NYC streets. On identical seeded episodes, Sidestep evaluates 15 open foundation models across 33 configurations against classical planners (DWA, ORCA, Route-ORCA) and sensor-distilled RL: diagnostic probes show VLMs localize pedestrians and infer walking direction without anticipating motion, and filtering candidate actions with a 2 s constant-velocity Predictive Affordance Interface (PAI) improves nine of ten models by up to +26 percentage points (lifting Gemma 4 31B from 34% to 62%).
