---
layout: page
title: Immigration Framing in News Chyrons
description: A data-driven investigation of how cable news networks frame immigration.
img: /assets/img/immigration-crime.png
importance: 2
category: visualizations
related_publications: false
---

# Immigration Framing in News Chyrons

**How do Fox News, CNN, and MS NOW frame immigration on screen?**
An analysis of 76,918 immigration-related chyrons, January 2018 to February 2026.

| | |
|---|---|
| **Role** | Data cleaning and preparation, computational analysis, data visualization |
| **Team** | Carolyn Cullen and Meghan Levitt |
| **Context** | SI 699 Big Data Analytics Capstone, University of Michigan School of Information (feedback from Dr. Elle O'Brien) |
| **Recognition** | First place, Democracy and Civic Empowerment, 2026 UMSI Student Project Exposition |
| **Tools** | Python, BeautifulSoup, NLTK, skrub, OpenAI API, pysentimento (BERTweet), SciPy |
| **Links** | [Interactive project](https://immigration-chyrons.my.canva.site/si-699-capstone-website) · [Methods and results report](https://cacullen23.github.io/SI-699-Project/immigration_chyron_methods_results.pdf) |

## Summary

Chyrons, the captions in the lower third of the screen, usually appear for only
5 to 10 seconds, yet they compress complex issues into a few words. We analyzed
76,918 immigration-related chyrons from Fox News, CNN, and MS NOW (formerly
MSNBC) to compare what each network emphasized, how that changed over time, and
how coverage differed by country.

All three networks used mostly negative-sentiment language when chyrons with no
clear sentiment are set aside, but the shape of that negativity differed. Fox
linked immigration to crime far more often and had the highest rates of chyrons
flagged as aggressive or hateful. CNN and MS NOW placed more emphasis on
victims and exclusion (deportation).

## Data and methods

1. **Collection.** We downloaded roughly 2,800 daily files from the Internet
   Archive's Third Eye project, which uses OCR to extract on-screen text from
   Fox News, CNN, and MS NOW broadcasts. Data runs from January 1, 2018 to
   February 28, 2026, with a gap from March 16 to August 9, 2021.
2. **Filtering.** We dropped very short-duration records, which were mostly OCR
   noise, then identified immigration-related chyrons with a keyword dictionary
   adapted from Card et al. (2022).
3. **Cleaning.** We removed exact duplicates, merged near-duplicates caused by
   OCR variation with skrub, and used an OpenAI API to correct leftover OCR
   errors and remove off-topic chyrons (for example, "ICE" vs. frozen water).
4. **Analysis.** We measured:
   - sentiment, emotion, and hate speech with pysentimento (BERTweet), using
     judgment-based thresholds for "aggressive" (>0.7) and "hateful" (>0.95)
   - countries and regions named, using dictionary matching
   - 14 framing categories (for example, crime, legality, victims, exclusion)
     and 6 dehumanizing-metaphor categories, using term dictionaries
   - a chi-square test for differences in dehumanizing language across networks

## Key findings

- **Volume.** Fox ran 38,298 immigration chyrons, compared with 22,069 for CNN
  and 16,551 for MS NOW. All three dipped in 2020 and rose sharply in 2025.
- **Sentiment.** Negative language outnumbered positive about ten to one on
  every network. Negative sentiment was highest on CNN (48.5%) and lowest on
  Fox (38.7%) as a share of chyrons, so overall negativity did not separate the
  networks. The difference was in what the negativity was about.
- **Crime framing.** Fox linked immigration to crime much more often, peaking
  near 225 crime-framed chyrons in a single month in spring 2025.
- **Framing profiles.** Fox's profile was dominated by crime ([~20]% of chyrons,
  compared with [~5]% on CNN and MS NOW). CNN and MS NOW placed more weight on
  victims and exclusion. Legality was prominent on all three.
- **Countries.** Mexico was named most often (1,961 mentions across networks),
  followed by Haiti and Poland. Canada and Poland drew the least negative
  language but were still not framed positively overall. Country comparisons
  rest on small counts, so treat them as exploratory.
- **Aggressive and hateful language.** Rates were low overall, but Fox peaked
  near 6% for [aggressive] language, well above CNN and MS NOW.
- **Dehumanizing language.** We found no statistically significant difference
  between networks (chi-square p = 0.158).

## Selected graphics

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/immigration-total-chyrons.png' | relative_url }}" alt="Line charts of immigration-related chyron counts per year for CNN, Fox News, and MS NOW, 2018 to early 2026" loading="lazy">
  <figcaption class="figure-caption">Fox ran the most immigration chyrons. All three networks dipped in 2020 and surged in 2025 (2026 covers only January and February).</figcaption>
</figure>

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/immigration-crime.png' | relative_url }}" alt="Line chart of crime-framed immigration chyrons per month for CNN, Fox News, and MS NOW, with a data gap in 2021 and a spike in 2025" loading="lazy">
  <figcaption class="figure-caption">Fox's crime-framed chyrons peaked at about 225 in a single month in spring 2025, far above CNN and MS NOW.</figcaption>
</figure>

<figure class="figure">
  <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/immigration-framing-radar.png' | relative_url }}" alt="Radar charts comparing immigration framing profiles across CNN, Fox News, and MS NOW" loading="lazy">
  <figcaption class="figure-caption">Fox's profile is dominated by crime and legality. CNN and MS NOW lean toward victims and exclusion.</figcaption>
</figure>

<div class="row">
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/immigration-el-salvador' | relative_url }}" alt="Positive and negative sentiment of immigration chyrons mentioning El Salvador, by network" loading="lazy">
      <figcaption class="figure-caption">El Salvador is among the countries with the most negative language. [Add the network difference.]</figcaption>
    </figure>
  </div>
  <div class="col-md-6 mb-3">
    <figure class="figure">
      <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/immigration-poland' | relative_url }}" alt="Positive and negative sentiment of immigration chyrons mentioning Poland, by network" loading="lazy">
      <figcaption class="figure-caption">Poland drew some of the least negative language, but was still not framed positively overall.</figcaption>
    </figure>
  </div>
</div>

## My contribution

I cleaned and prepared the dataset, built the analysis pipeline, and designed the
graphics.
