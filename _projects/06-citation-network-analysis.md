---
layout: page
title: Citation Network Analysis
description: Connecting large-scale scholarly citation relationships across disciplines before, during, and after the COVID-19 pandemic.
img: /assets/img/network-medicine.png
importance: 6
category: visualizations
related_publications: false
---

## Overview

This project uses network visualization to examine relationships among scholarly publications across academic fields. I constructed and analyzed citation networks to investigate how patterns of citation and disciplinary connection changed before, during, and after the COVID-19 pandemic.

The network views make it possible to examine both the broader structure of connections across research fields and the structure of a specific field. The two graphics below show the cross-field view and a closer look at Medicine.

<div class="row">
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/network-fields.png' | relative_url }}" alt="Citation network visualization across academic fields" loading="lazy">
      <figcaption class="figure-caption">Citation network across research fields.</figcaption>
    </figure>
  </div>
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/network-medicine.png' | relative_url }}" alt="Citation network visualization focused on Medicine" loading="lazy">
      <figcaption class="figure-caption">A closer look at the Medicine network.</figcaption>
    </figure>
  </div>
</div>

## Approach

I used network analysis to represent citation relationships and examine how connections were distributed across disciplines. The project considered changes across three periods: before, during, and after the COVID-19 pandemic. Network measures and Python-based visualization tools supported the analysis of disciplinary relationships, citation patterns, and research diffusion.

## Tools

Python, NetworkX, network analysis, data visualization
