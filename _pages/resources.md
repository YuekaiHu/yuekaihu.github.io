---
layout: archive
title: "Resources"
permalink: /resources/
author_profile: true
---

This page provides datasets, visualization tools, and reproducible resources developed for monitoring China's coastal ecosystems. Each resource will include dataset documentation, spatial and temporal coverage, data-access links, recommended citations, and an interactive Google Earth Engine explorer where available.

<div class="resource-card">
  <div class="resource-card__content">
    <h2>China Coastal Salt Marsh Dynamics (1990–2020)</h2>
    <p>Explore native and invasive salt-marsh area across 11 mapping epochs along mainland China. Choose a province and one or more years to view maps, compare charts, and export the selected area summaries as CSV.</p>
    <ul>
      <li><strong>Published resource:</strong> Derived coastal hexagon summaries and regional Earth Engine decision rules</li>
      <li><strong>Map context:</strong> Annual cloud-filtered Landsat imagery; not used to calculate the areas shown in the App</li>
      <li><strong>Chart scope:</strong> Grid-based provincial estimates, not the paper’s pixel-based totals</li>
    </ul>
    <a class="btn btn--primary" href="https://ee-yuekaihu0108.projects.earthengine.app/view/china-coastal-salt-marsh-explorer">Open the interactive explorer</a>
    <a class="btn" href="https://github.com/YuekaiHu/china-coastal-saltmarsh-dynamics/tree/04db12b1fbaa0b04f5a7b9d32b59950b96409b5f">Data and code</a>
    <a class="btn" href="/research/">Research overview</a>
  </div>
</div>

<div class="resource-card">
  <div class="resource-card__inner">
    <img class="resource-card__image" src="/images/salt-marsh-map.png" alt="Map of the China Coastal Salt Marsh Dataset" loading="lazy">
    <div class="resource-card__content">
      <h2>China Coastal Salt Marsh Dataset</h2>
      <p>A national-scale dataset describing the distribution and dominant vegetation communities of coastal salt marshes in China. It provides a consistent baseline for studying salt-marsh distribution, invasive <em>Spartina alterniflora</em>, native vegetation communities, habitat conservation, and coastal restoration.</p>
      <ul>
        <li><strong>Coverage:</strong> Coastal mainland China</li>
        <li><strong>Reference year:</strong> 2019</li>
        <li><strong>Spatial resolution:</strong> 10 m</li>
        <li><strong>Source:</strong> Sentinel-1 SAR time series</li>
        <li><strong>Classes:</strong> <em>Spartina alterniflora</em>, <em>Phragmites australis</em>, <em>Suaeda</em> spp., and <em>Scirpus</em> spp.</li>
        <li><strong>Overall accuracy:</strong> 87.3%</li>
        <li><strong>Status:</strong> Preparing for release</li>
      </ul>
      <span class="btn btn--inverse">Dataset — Coming Soon</span>
      <span class="btn btn--inverse">GEE Explorer — Coming Soon</span>
      <a class="btn" href="https://doi.org/10.1016/j.isprsjprs.2021.01.003">Related Paper</a>
    </div>
  </div>
</div>

<div class="resource-card">
  <div class="resource-card__inner">
    <img class="resource-card__image" src="/images/tidal-flat-map.png" alt="Map of the China Coastal Tidal Flat Dataset" loading="lazy">
    <div class="resource-card__content">
      <h2>China Coastal Tidal Flat Dataset</h2>
      <p>A multi-temporal dataset for monitoring the distribution and evolution of tidal flats along China's coast. It is designed to support research on tidal-flat loss and expansion, reclamation, salt-marsh encroachment, coastal erosion, habitat change, and regional restoration.</p>
      <ul>
        <li><strong>Coverage:</strong> Coastal mainland China</li>
        <li><strong>Temporal coverage:</strong> 1990–2020</li>
        <li><strong>Temporal interval:</strong> Approximately three years</li>
        <li><strong>Source:</strong> Landsat 5 and Landsat 8</li>
        <li><strong>Reported accuracy:</strong> Above 95%</li>
        <li><strong>Products:</strong> Tidal-flat extent maps and change layers</li>
        <li><strong>Status:</strong> In preparation</li>
      </ul>
      <span class="btn btn--inverse">Dataset — Coming Soon</span>
      <span class="btn btn--inverse">GEE Explorer — Coming Soon</span>
      <a class="btn" href="https://meetingorganizer.copernicus.org/EGU24/EGU24-4146.html">Method / Abstract</a>
    </div>
  </div>
</div>

<div class="resource-card">
  <div class="resource-card__inner">
    <img class="resource-card__image" src="/images/coastline-map.png" alt="Map of the China Coastline Datasets" loading="lazy">
    <div class="resource-card__content">
      <h2>China Coastline Datasets</h2>
      <p>A collection of multi-temporal coastline products designed for analysing shoreline migration, land reclamation, coastal erosion, and interactions among shorelines, tidal flats, and coastal vegetation.</p>
      <ul>
        <li><strong>Coverage:</strong> Coastal mainland China</li>
        <li><strong>Temporal coverage:</strong> To be confirmed</li>
        <li><strong>Products:</strong> Coastline vectors, change rates, and regional subsets</li>
        <li><strong>Planned formats:</strong> Shapefile, GeoJSON, and GEE FeatureCollection</li>
        <li><strong>Status:</strong> Planned release</li>
      </ul>
      <span class="btn btn--inverse">Dataset — Coming Soon</span>
      <span class="btn btn--inverse">GEE Explorer — Coming Soon</span>
      <a class="btn" href="mailto:yuekaihu0108@gmail.com">Contact for Collaboration</a>
    </div>
  </div>
</div>

## Planned Documentation

Each released dataset will include version and release date, licence, recommended citation, DOI or repository link, file size and coordinate system, change log, Google Earth Engine asset ID, and reproducible usage instructions.
