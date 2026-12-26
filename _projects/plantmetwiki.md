---
layout: page
title: PlantMetWiki
description: A FAIR knowledge graph for plant metabolic pathways across species
img: assets/img/plantmetwiki.png
importance: 2
category: resources
related_publications: true
---

## The problem

Knowledge about plant metabolic pathways is scattered across databases, papers and species-specific resources, each with its own identifiers and its own idea of what a "pathway" is. That makes it hard to compare a pathway in one species with its counterpart in another, and hard for machines to use the knowledge at all.

## What it does

PlantMetWiki represents plant metabolic pathways as a FAIR (Findable, Accessible, Interoperable, Reusable) knowledge graph, so that pathways can be represented and integrated **across species** and queried programmatically, for example with SPARQL.

## My contribution

I am first author on the PlantMetWiki preprint {% cite delpup2026plantmetwiki %}. The work is developed in the open through the `pathway-lod` organisation, and was supported by the 4TU.ResearchData FAIR Data Fund 2024.

<!-- TODO: Elena to write 1-3 sentences describing her specific contribution. -->

## Links

- Preprint: [10.64898/2026.07.22.733699](https://doi.org/10.64898/2026.07.22.733699)
- Organisation: [github.com/pathway-lod](https://github.com/pathway-lod)
- Linked open data: [lod-pathways-community](https://github.com/pathway-lod/lod-pathways-community)
- SPARQL examples: [sparql-examples-pmw](https://github.com/pathway-lod/sparql-examples-pmw) · [tutorials](https://github.com/pathway-lod/SPARQLTutorials)
- Ontology: [intome](https://github.com/pathway-lod/intome)
- Funding: [4TU.ResearchData FAIR Data Fund 2024](https://community.data.4tu.nl/2025/11/04/fair-data-fund-use-case-catalyzing-plant-natural-product-discovery-with-a-community-driven-knowledge-base/)

{% comment %}
FIGURE PLACEHOLDER ----------------------------------------------------------
Drop one figure here (e.g. the knowledge graph schema). Save it to
assets/img/ and uncomment. Also set `img:` in the front matter above.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/plantmetwiki.png" title="PlantMetWiki" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  TODO: figure caption.
</div>
-------------------------------------------------------------------------------
{% endcomment %}
