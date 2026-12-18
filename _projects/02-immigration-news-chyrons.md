---
layout: page
title: Immigration Framing in News Chyrons
description: A data-driven investigation of how cable news networks frame immigration.
img: 
importance: 2
category: work
related_publications: false
---

## Overview

In this project, developed with Meghan Levitt for the SI 699 Big Data Analytics Capstone, we examined how immigration was framed in television news chyrons across Fox News, CNN, and MSNOW (formerly MSNBC). Chyrons are the short captions displayed on screen during broadcasts. Because they distill a story into a few words, they can influence which aspects of an issue are made most prominent to viewers.

The project uses immigration-related chyrons from 2018 through early 2026 to compare how the three networks described immigration, how those patterns changed over time, and how coverage differed when particular countries were mentioned. We designed the work as an interactive, news-style presentation so readers could explore the findings through the graphics.

## Data and methodology

We collected chyron text using optical character recognition (OCR), identified immigration-related captions with a keyword-based filter, and cleaned the resulting dataset. This included correcting OCR errors, removing duplicate or unusable records, and standardizing network labels. We then analyzed the chyrons for sentiment, emotion, dehumanizing language, and metaphorical or thematic framing. Results were aggregated by network and over time.

## Selected graphics

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/projects/immigration-total-chyrons.png' | relative_url }}" alt="Visualization of immigration-related news chyron volume across networks" loading="lazy">
  <figcaption class="figure-caption">Immigration-related chyron volume across the networks and study period.</figcaption>
</figure>

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/projects/immigration-crime.png' | relative_url }}" alt="Visualization comparing crime-related framing of immigration in cable news" loading="lazy">
  <figcaption class="figure-caption">Crime-related framing over time and across networks.</figcaption>
</figure>

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/projects/immigration-framing-radar.png' | relative_url }}" alt="Radar chart comparing immigration framing profiles across news networks" loading="lazy">
  <figcaption class="figure-caption">Comparing framing profiles across Fox News, CNN, and MSNOW.</figcaption>
</figure>

<div class="row">
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/projects/immigration-el-salvador' | relative_url }}" alt="Country-specific immigration chyron analysis focused on El Salvador" loading="lazy">
      <figcaption class="figure-caption">Country-specific coverage: El Salvador.</figcaption>
    </figure>
  </div>
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/projects/immigration-poland' | relative_url }}" alt="Country-specific immigration chyron analysis focused on Poland" loading="lazy">
      <figcaption class="figure-caption">Country-specific coverage: Poland.</figcaption>
    </figure>
  </div>
</div>

## Findings

Crime and legality were much more prominent in Fox's immigration framing. In the analyzed dataset, Fox accounted for 79% of all crime-framed immigration chyrons and averaged 47 such chyrons per month, compared with 7 for CNN and 5 for MSNOW. Crime or legality made up 40.7% of Fox's framing profile, compared with approximately 22% for CNN and MSNOW.

The country-focused graphics provide another way to examine how immigration coverage varies depending on which country is mentioned. Together, the visualizations let readers compare overall volume, changes over time, network framing profiles, and selected country-specific coverage.

## My contribution

I worked on the data collection and preparation, computational analysis, and visual presentation of the project. The work involved turning noisy OCR output into a structured dataset and translating the resulting comparisons into graphics intended for a general audience.

## Tools and methods

Python, OCR, text cleaning, keyword-based filtering, computational content analysis, sentiment and framing analysis, data visualization

## Explore the project

[View the interactive project](https://immigration-chyrons.my.canva.site/)

<!-- Add screenshots of the article and its interactive graphics here. -->
