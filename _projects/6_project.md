---
layout: project
title: FlyBrainLab
seo_title: "FlyBrainLab: Exploring and Simulating Fruit Fly Brain Circuits"
permalink: /projects/flybrainlab/
description: Open-source graph database, retrieval, simulation, and visualization platform for connectome-scale neuroscience.
img: assets/img/project_media/flybrainlab.svg
img_alt: "The NeuroMynerva workspace in JupyterLab with NeuroNLP, NeuroGFX, and notebook windows; the FlyBrainLab Client linked through the FFBO Processor to the NeuroArch, NeuroNLP, and Neurokernel servers; and four fly brain circuits built with English queries, each beside its connectivity matrix"
img_width: 1600
img_height: 900
img_caption: "FlyBrainLab's NeuroMynerva workspace reaches the FFBO servers through the FlyBrainLab Client and the FFBO Processor, a Crossbar.io router. Bottom: four circuits built with English queries, with their connectivity matrices, from Figure 3 of the eLife paper."
thumb: assets/img/project_thumbnails/flybrainlab.webp
og_image: assets/img/og/flybrainlab.jpg
importance: 16
category: open platforms
topic: research platform
github: https://github.com/FlyBrainLab/FlyBrainLab
related_publications: lazar2021accelerating, lazar2022programmable
facts:
  - label: Role
    value: Lead author
  - label: Published
    value: eLife, 2021; Frontiers in Neuroinformatics, 2022
links:
  - label: GitHub
    url: https://github.com/FlyBrainLab/FlyBrainLab
    icon: github
  - label: Platform
    url: https://flybrainlab.fruitflybrain.org/
    icon: website
  - label: eLife paper
    url: https://doi.org/10.7554/eLife.62362
    icon: paper
  - label: Programmable ontology paper
    url: https://doi.org/10.3389/fninf.2022.853098
    icon: paper
keywords:
  - TypeScript/JupyterLab front-end development
  - OrientDB graph databases
  - NeuroArch APIs
  - Large-scale graph querying
  - Ontology retrieval
  - Dense passage retrieval
  - Domain-specific QA
  - GPU simulation
  - 3D visualization
---

FlyBrainLab is an open-source computational neuroscience platform for querying, visualizing, and simulating *Drosophila* brain circuits at connectome and synaptome scale (*eLife* 2021; *Frontiers in Neuroinformatics* 2022).

## Architecture

- **NeuroMynerva and FFBO Processor.** A TypeScript/JupyterLab workspace (`NeuroMynerva`) couples 3D morphology rendering (`NeuroNLP`), interactive circuit diagrams (`NeuroGFX`), and Python notebooks to backend servers over Crossbar.io WAMP RPCs (`FFBO Processor`).
- **NeuroArch, NeuroNLP++, and Neurokernel.** Connectomic, genetic, and electrophysiology datasets (Hemibrain, FlyCircuit, Larva L1EM, Medulla 7 Column, FlyLight, DoOR) live in an OrientDB graph database (`NeuroArch`). `NeuroNLP++` translates free-form English queries into executable graph queries over programmable ontologies, literature links, dense passage retrieval, and biomedical BERT QA; retrieved circuits compile directly to GPU execution via `Neurokernel`.

As documented in the <a href="https://elifesciences.org/articles/62362" target="_blank" rel="noopener noreferrer"><em>eLife</em></a> and <a href="https://www.frontiersin.org/journals/neuroinformatics/articles/10.3389/fninf.2022.853098/full" target="_blank" rel="noopener noreferrer"><em>Frontiers</em></a> author contribution statements, I co-conceived FlyBrainLab's architecture and developed the core platform, user and utility libraries, validation workflows, visualizations, comparative circuit models, NeuroNLP++, and the FeedbackCircuits library.
