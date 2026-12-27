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

plantiSMASH scans a plant genome and reports candidate biosynthetic gene clusters through a rule-based approach, available from both the command line and a web interface. Version 2.0 is a major update on three fronts:

- **Detection.** Revised and additional detection rules, now covering 12 BGC types.
- **Annotation.** Substrate prediction for selected enzyme families, and repeat-motif detection for cyclopeptide clusters.
- **Prioritization.** Regulatory analysis through transcription factor binding site detection, so candidate clusters can be ranked rather than simply listed.

The accompanying database holds 30,423 putative BGCs across 430 plant genomes.

<div class="row justify-content-sm-center">
  <div class="col-sm-11 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/plantismash-features.jpg" title="The three analyses added in plantiSMASH 2.0" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  The three analyses added in version 2.0: enzyme subgroup detection with substrate prediction (A), repeat-motif detection in cyclopeptide clusters (B), and transcription factor binding site detection (C). Figure 1 from the preprint {% cite delpup2026plantismash %}, CC BY 4.0.
</div>

## My contribution

I am the first and corresponding author of the plantiSMASH 2.0 paper {% cite delpup2026plantismash %}, published in the _Journal of Molecular Biology_, and I led the work described above.

## Links

- Paper: [10.1016/j.jmb.2026.169798](https://doi.org/10.1016/j.jmb.2026.169798)
- Preprint: [bioRxiv 2025.10.28.683968](https://doi.org/10.1101/2025.10.28.683968)
- Web server: [plantismash.bioinformatics.nl](https://plantismash.bioinformatics.nl/)
- Code: [github.com/plantismash/plantismash](https://github.com/plantismash/plantismash)
