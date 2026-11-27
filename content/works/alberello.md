---
title: 'Alberello'
layout: work
slug: alberello
tags:
- Rust
- Procedural Generation
- LiDAR
- Geospatial
- WebGL
- Three.js
- glTF
client_name: "Alberello (Studio R&D)"
pictures_credit: "Velvet Frustum · Laser scans: FOR-species20K (Puliti et al. 2025) & Weiser et al. 2022"
myrole: 'Algorithm design, graphics programming, geospatial pipeline development'
year: '2026'
order: 2
thumbclass: 'grid l6-12'
cover: "/img/works/alberello/cover.webp"
description: 'Alberello is a deterministic 3D tree generator we built in Rust to turn real-world forestry measurements and laser scans into lightweight, species-calibrated geometry for real-time maps, simulations and web applications. Calibrated against open terrestrial laser scan datasets, it models structural differences between open-grown and forest-grown trees as well as natural variation within a species. Depending on what data is available, a tree can be reconstructed from a full point cloud, from measured height and crown radius, or from a single dimension completed with biometric priors. Every generated specimen exports four levels of detail alongside a 56-triangle impostor ready for WebGL, Three.js and native rendering engines. Available for custom species calibration, batch processing pipelines and integration into spatial software. Interactive Three.js demo in preparation.'

---

{{< img-cell src="/img/works/alberello/1_open_vs_forest_beech.png" width="l6-12">}}
{{< img-cell src="/img/works/alberello/2_variation_scots_pine.png" width="l6-12">}}

{{< img-cell src="/img/works/alberello/3_four_inputs_beech.png" width="l6-12">}}
{{< img-cell src="/img/works/alberello/4_lods_and_impostor.png" width="l6-12">}}
