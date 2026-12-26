---
layout: page
title: plantiSMASH 2.0
description: Detection, annotation and prioritization of plant biosynthetic gene clusters
img: assets/img/plantismash.svg
importance: 1
category: tools
related_publications: true
---

## The problem

Plants build an enormous range of specialized metabolites, and the genes for a given pathway are often grouped together in the genome as a biosynthetic gene cluster (BGC). Finding those clusters across the growing pile of sequenced plant genomes, and deciding which ones are worth chasing in the lab, is the bottleneck between a genome and a new compound.

## What it does

plantiSMASH scans a plant genome and reports candidate biosynthetic gene clusters, annotating the enzyme families involved. Version 2.0 improves cluster **detection**, enriches **annotation**, and adds **prioritization**, so that a user is not just handed a long list of candidate regions but a ranked one.

## My contribution

I am first author on the plantiSMASH 2.0 paper {% cite delpup2026plantismash %}, published in the _Journal of Molecular Biology_.

<!-- TODO: Elena to write 1-3 sentences describing her specific contribution
     (which components she built, what she led). The CV records authorship
     but not a contribution statement, and this should not be guessed. -->

## Links

- Paper: [10.1016/j.jmb.2026.169798](https://doi.org/10.1016/j.jmb.2026.169798)
- Preprint: [bioRxiv 2025.10.28.683968](https://doi.org/10.1101/2025.10.28.683968)
- Code: [github.com/plantismash/plantismash](https://github.com/plantismash/plantismash)

{% comment %}
FIGURE PLACEHOLDER ----------------------------------------------------------
Drop one figure here (e.g. a cluster-detection overview). Save it to
assets/img/ and uncomment. Also set `img:` in the front matter above so
the projects index shows a thumbnail.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/plantismash.png" title="plantiSMASH 2.0" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  TODO: figure caption.
</div>
-------------------------------------------------------------------------------
{% endcomment %}
