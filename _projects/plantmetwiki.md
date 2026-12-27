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

PlantMetWiki represents plant metabolic pathways as a FAIR (Findable, Accessible, Interoperable, Reusable) knowledge graph, so that pathways can be compared across species and queried programmatically.

The build pipeline takes pathway data from PlantCyc, biosynthetic gene clusters from plantiSMASH 2.0 and MIBiG, and taxonomy from NCBITaxon; validates them; converts them to GPML and then to RDF; and loads the result into named graphs in a Virtuoso triple store. Those graphs cover 1,162 pathways and 1,316 reactions across 424 seed taxa, with the pathway graph alone holding over 3.8 million triples. Everything is reachable through a public SPARQL endpoint, a SNORQL browser interface, and a library of worked query examples.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/plantmetwiki-pipeline.jpg" title="The PlantMetWiki pipeline" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  From source databases to a queryable knowledge graph: validation, GPML and RDF creation, metadata, the Virtuoso named graphs, and the public access routes. Figure 1 from the preprint {% cite delpup2026plantmetwiki %}, CC BY 4.0.
</div>

## My contribution

I am the first author of the PlantMetWiki preprint {% cite delpup2026plantmetwiki %} and I led the work. It is developed in the open through the `pathway-lod` organisation, and was supported by the 4TU.ResearchData FAIR Data Fund 2024.

## Links

- Preprint: [10.64898/2026.07.22.733699](https://doi.org/10.64898/2026.07.22.733699)
- Web service: [plantmetwiki.bioinformatics.nl](https://plantmetwiki.bioinformatics.nl/)
- Organisation: [github.com/pathway-lod](https://github.com/pathway-lod)
- Linked open data: [lod-pathways-community](https://github.com/pathway-lod/lod-pathways-community)
- SPARQL examples: [sparql-examples-pmw](https://github.com/pathway-lod/sparql-examples-pmw) · [tutorials](https://github.com/pathway-lod/SPARQLTutorials)
- Ontology: [intome](https://github.com/pathway-lod/intome)
- Funding: [4TU.ResearchData FAIR Data Fund 2024](https://community.data.4tu.nl/2025/11/04/fair-data-fund-use-case-catalyzing-plant-natural-product-discovery-with-a-community-driven-knowledge-base/)
