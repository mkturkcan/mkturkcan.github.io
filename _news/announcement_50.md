---
layout: post
date: 2026-11-29 12:00:00-0500
inline: true
related_posts: false
---

I released <em>StreetNet: Open-Vocabulary Street Asset Inventories from Panoramas at City Scale</em> on <a href="https://zenodo.org/records/24665400" target="_blank" rel="noopener noreferrer">Zenodo</a> alongside the <a href="https://mehmetkeremturkcan.com/streetnet/" target="_blank" rel="noopener noreferrer">project page</a>, <a href="https://github.com/mkturkcan/streetnet" target="_blank" rel="noopener noreferrer">code</a>, <a href="https://huggingface.co/datasets/mehmetkeremturkcan/streetnet-nyc" target="_blank" rel="noopener noreferrer">five-borough NYC asset map</a>, and <a href="https://huggingface.co/spaces/mehmetkeremturkcan/streetnet-viewer" target="_blank" rel="noopener noreferrer">interactive viewer</a>, developed under our Pilot City <em>DOT Vision Lab</em> collaboration with Andrew Smyth and Catrina Cuadra (NYC DOT). StreetNet combines SAM 3.1, Mask2Former, road-plane self-calibrated MoGe-3 monocular geometry with vehicle-masked depth fallback, bounded multi-view fusion, and zero-shot SigLIP 2 verification into a training-free mapping pipeline. Evaluated against surveyed NYC municipal inventories after NAD83(2011)-to-ITRF2020 alignment, it achieves 0.57 F1 at 3 m (+13.1 F1 over baselines); a label-blind Qwen3.8-27B visual audit confirms 85.1% Rogan-Gladen-adjusted macro precision and 82.3% real-world F1, scaling to 3.09M assets across 401k panoramas in roughly five days on four GPUs.
