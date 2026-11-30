---
layout: about
title: About
permalink: /
subtitle: Member of Technical Staff at <a href="https://antioch.com/" target="_blank" rel="noopener noreferrer">Antioch</a>
description: "Member of Technical Staff at Antioch working on physical AI: high-fidelity simulation, sim-to-real transfer, urban perception, robot learning, and medical robotics."

profile:
  align: right
  image: prof_pic.webp
  image_alt: Portrait of Mehmet Kerem Turkcan
  image_width: 480
  image_height: 720
  image_circular: false
  more_info: >
    <p><a href="https://antioch.com/" target="_blank" rel="noopener noreferrer">Antioch</a></p>
    <p>New York, NY</p>
    <p><a href="mailto:mkt2126@columbia.edu">mkt2126@columbia.edu</a></p>

news: true
latest_posts: false
selected_papers: true
social: true
---

I am a Member of Technical Staff at <a href="https://antioch.com/" target="_blank" rel="noopener noreferrer">Antioch</a>, working on high-fidelity simulation for physical AI. My research spans urban computer vision, simulation and sim-to-real transfer, robot learning, medical robotics, machine learning systems, and computational neuroscience. Most of this work ships as public systems, including real-time detectors, city-scale simulators, benchmarks, and datasets. Outside research, I make independent games and films.

Previously, I was an Associate Research Scientist at <a href="https://www.columbia.edu/" target="_blank" rel="noopener noreferrer">Columbia University</a> in <a href="https://www.civil.columbia.edu/" target="_blank" rel="noopener noreferrer">Civil Engineering &amp; Engineering Mechanics</a> and the <a href="https://cs3-erc.org/" target="_blank" rel="noopener noreferrer">Center for Smart Streetscapes (CS3)</a>. Most recently, working with Andrew Smyth and the NYC Department of Transportation through the <a href="https://www.pilot.city/ongoing-projects" target="_blank" rel="noopener noreferrer">Pilot City</a> initiative (<a href="https://www.nyc.gov/mayors-office/news/2026/11/pilot-city--mayor-mamdani-pairs-city-workers-and-researchers-fro" target="_blank" rel="noopener noreferrer">NYC Mayor's Office announcement</a>), I contributed to two municipal research projects: <em>DOT Vision Lab</em> with Catrina Cuadra (NYC DOT) and <em>Testing the Efficacy of 'Normalizing' Slight-Angled Intersections</em> with Dee Nelson (NYC DOT). This work produced <a href="https://mehmetkeremturkcan.com/streetnet/" target="_blank" rel="noopener noreferrer">StreetNet</a>, a training-free open-vocabulary pipeline that maps 3.09M street assets across all five boroughs from street-level panoramas, as well as the citywide intersection safety studies <a href="https://zenodo.org/records/24664830" target="_blank" rel="noopener noreferrer"><em>Squaring the Turn</em></a> and <a href="https://zenodo.org/records/24665068" target="_blank" rel="noopener noreferrer"><em>Slightly Angled</em></a> alongside the <a href="https://mehmetkeremturkcan.com/nyc-angled-intersections/" target="_blank" rel="noopener noreferrer">NYC Angled Intersections</a> open data and interactive viewers.

In urban perception and simulation, I created <a href="{{ '/projects/dart/' | relative_url }}">DART</a> for real-time open-vocabulary object detection and led <a href="{{ '/projects/urbanomnidetect/' | relative_url }}">UrbanOmniDetect</a> and UrbanOmniView for calibration-free monocular 3D detection (CVPR 2026 DriveX Workshop, oral). Related urban sensing work includes <a href="{{ '/projects/bikeped/' | relative_url }}">bikeped</a>, <a href="{{ '/projects/pave-urban-safety/' | relative_url }}">PAVE</a> (ACM/IEEE SEC 2025 Best Paper), and a <a href="{{ '/projects/congestion-pricing/' | relative_url }}">city-scale study of NYC congestion pricing</a> across 910 public traffic cameras. Our <a href="{{ '/projects/constellation/' | relative_url }}">Constellation</a> benchmark (IJCV 2026) measured the sim-to-real drop of CARLA-trained detectors on elevated street cameras, motivating <a href="{{ '/projects/boundless/' | relative_url }}">Boundless</a> (Unreal Engine 5 synthetic data) and <a href="https://mehmetkeremturkcan.com/valdrada/" target="_blank" rel="noopener noreferrer">Valdrada</a>, a five-borough New York City digital twin compiled from public records with per-frame segmentation, depth, and 3D boxes behind a CARLA-style Python API. In robot learning, <a href="https://mehmetkeremturkcan.com/g1_patrol/" target="_blank" rel="noopener noreferrer">G1 Patrol</a> trains hierarchical locomotion and onboard-sensor navigation policies for Unitree G1 humanoids and B2-W quadrupeds in procedural NYC street environments (Isaac Lab), and <a href="https://mehmetkeremturkcan.com/g1_patrol/sidestep/" target="_blank" rel="noopener noreferrer">Sidestep</a> benchmarks 15 open foundation models closed-loop against classical planners and sensor-distilled RL policies.

In <a href="{{ '/projects/medical-robotics-foundation-models/' | relative_url }}">medical robotics</a>, I led work on surgical world models, monocular surgical kinematics, and Surgical SAM 3.1 for instrument and anatomy segmentation. I am a co-author of <a href="https://open-h.github.io/open-h-embodiment/" target="_blank" rel="noopener noreferrer">Open-H-Embodiment</a> (780 hours of video and kinematics across 20 robotic platforms and 50 institutions, used to train GR00T-H), extending earlier postdoctoral collaborations with Northwell Health on robotic surgery and endoscopy training.

<div class="home-work-samples my-4" aria-label="Examples of applied AI systems">
  <a class="home-work-sample" href="{{ '/projects/dart/' | relative_url }}">
    <img src="{{ '/assets/img/project_thumbnails/dart.webp' | relative_url }}" srcset="{{ '/assets/img/project_thumbnails/dart-240.webp' | relative_url }} 240w, {{ '/assets/img/project_thumbnails/dart-360.webp' | relative_url }} 360w, {{ '/assets/img/project_thumbnails/dart.webp' | relative_url }} 720w" sizes="(max-width: 575.98px) 96px, (max-width: 799.98px) 162px, 229px" alt="DART detections of pedestrians, a bus, and a taxi in Times Square at night" width="720" height="405" decoding="async">
    <span class="home-work-sample__label">DART</span>
    <span class="home-work-sample__detail">Real-time open-vocabulary detection</span>
  </a>
  <a class="home-work-sample" href="{{ '/projects/urbanomnidetect/' | relative_url }}">
    <img src="{{ '/assets/img/project_thumbnails/urbanomni.webp' | relative_url }}" srcset="{{ '/assets/img/project_thumbnails/urbanomni-240.webp' | relative_url }} 240w, {{ '/assets/img/project_thumbnails/urbanomni-360.webp' | relative_url }} 360w, {{ '/assets/img/project_thumbnails/urbanomni.webp' | relative_url }} 720w" sizes="(max-width: 575.98px) 96px, (max-width: 799.98px) 162px, 229px" alt="UrbanOmniDetect 3D cuboids on cars, a bus, and pedestrians seen from above a New York avenue" width="720" height="405" loading="lazy" decoding="async">
    <span class="home-work-sample__label">UrbanOmniDetect</span>
    <span class="home-work-sample__detail">Calibration-free monocular 3D detection</span>
  </a>
  <a class="home-work-sample" href="{{ '/projects/medical-robotics-foundation-models/' | relative_url }}">
    <img src="{{ '/assets/img/project_thumbnails/openh.webp' | relative_url }}" srcset="{{ '/assets/img/project_thumbnails/openh-240.webp' | relative_url }} 240w, {{ '/assets/img/project_thumbnails/openh-360.webp' | relative_url }} 360w, {{ '/assets/img/project_thumbnails/openh.webp' | relative_url }} 720w" sizes="(max-width: 575.98px) 96px, (max-width: 799.98px) 162px, 229px" alt="Surgical SAM 3.1 masks of two graspers and a hook in a laparoscopic frame" width="720" height="405" loading="lazy" decoding="async">
    <span class="home-work-sample__label">Medical Robotics</span>
    <span class="home-work-sample__detail">Surgical world models and Open-H-Embodiment</span>
  </a>
</div>

## Work and leadership

- **Deployed sensing:** Led multimodal perception pipelines targeting 900+ New York City intersections and CS3's three urban testbeds: <a href="https://www.cosmos-lab.org/" target="_blank" rel="noopener noreferrer">COSMOS PAWR</a> (New York City), <a href="https://cait.rutgers.edu/datacity/" target="_blank" rel="noopener noreferrer">DataCity</a> (New Brunswick), and <a href="https://www.mobintel.org/" target="_blank" rel="noopener noreferrer">FAU MobIntel</a> (West Palm Beach).
- **Publications:** Papers at CVPR, ICML, ACM UIST, ACM/IEEE SEC (Best Paper Award, 2025), IEEE INFOCOM, USENIX VehicleSec, IEEE PerCom, and EDM, and in IJCV, IEEE T-ITS, <em>eLife</em>, and <em>Surgical Endoscopy</em>.
- **Open-source systems:** <a href="https://github.com/mkturkcan/DART" target="_blank" rel="noopener noreferrer">DART</a>, <a href="https://github.com/mkturkcan/generative-agents" target="_blank" rel="noopener noreferrer">generative-agents</a>, and <a href="https://github.com/mkturkcan/valdrada" target="_blank" rel="noopener noreferrer">Valdrada</a> have 2,000+ combined GitHub stars, alongside public releases for <a href="https://github.com/mkturkcan/streetnet" target="_blank" rel="noopener noreferrer">StreetNet</a>, <a href="https://github.com/mkturkcan/g1_patrol" target="_blank" rel="noopener noreferrer">G1 Patrol</a>, and <a href="https://github.com/mkturkcan/nyc-angled-intersections" target="_blank" rel="noopener noreferrer">NYC Angled Intersections</a>.
- **Sponsored research:** Contributed proposals, technical reports, sponsor reviews, and system engineering across ~$30M in research funded by NSF, DARPA, AFOSR, and Con Edison, plus NYC Pilot City grants and compute support from NVIDIA and EmpireAI.
- **Teaching and mentorship:** Taught graduate deep learning courses at Columbia (2024 EE Distinguished Teaching Award), served as main engineering instructor for the <a href="{{ '/teaching/' | relative_url }}">CS3 Research Experience for Teachers</a> (2024&ndash;2026), and mentored Master's, undergraduate, and high school researchers, six of whom went on to Ph.D. programs at Princeton, Toronto, UC Santa Cruz, and Columbia.

In machine learning systems, my work includes <a href="{{ '/projects/loom/' | relative_url }}">Loom</a>, an analytical neural computer that executes compiled C programs inside a looped transformer, and <a href="https://arxiv.org/abs/2609.30578" target="_blank" rel="noopener noreferrer">TalkMesh</a>, a decentralized mesh of small language models trained with reinforcement learning to decide when and what to communicate. With students I mentored, I have also published on adaptive data collection for distributionally robust learning (ICML 2025), split edge-cloud vision-language models (IEEE PerCom Workshops 2025), edge-cloud and traffic system security (IEEE INFOCOM 2026, USENIX VehicleSec 2026), and robust LLM post-training, building on earlier tools such as <a href="{{ '/projects/gptune/' | relative_url }}">GPTune</a>.

Earlier, I was a postdoctoral researcher at Columbia's <a href="https://www.aidl.ee.columbia.edu/" target="_blank" rel="noopener noreferrer">AIDL Lab</a> and completed my Ph.D. in <a href="https://www.ee.columbia.edu/" target="_blank" rel="noopener noreferrer">Electrical Engineering</a> at Columbia. My doctoral work centered on <a href="{{ '/projects/flybrainlab/' | relative_url }}">FlyBrainLab</a> (<em>eLife</em> 2021), an open platform linking literature, ontologies, and a fruit fly connectome knowledge graph to GPU neural circuit simulation and interactive 3D visualization.

Independently, I build games and films with <a href="https://wisedawn.itch.io/" target="_blank" rel="noopener noreferrer">Wisedawn</a> and <a href="https://www.kedikatstudios.com/" target="_blank" rel="noopener noreferrer">KEDIKAT</a>; real-time engine work from those projects directly informed simulation systems such as <a href="{{ '/projects/boundless/' | relative_url }}">Boundless</a>. KEDIKAT's short film <em>FLEA</em> received four festival accolades in 2026, including Best Storytelling Runner-Up at the <a href="https://www.metamorph-award.com/winners-2026" target="_blank" rel="noopener noreferrer">MetaMorph AI Award</a>.
