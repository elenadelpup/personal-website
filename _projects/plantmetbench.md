---
layout: page
title: PlantMetBench
description: A multimodal knowledge graph benchmark for biosynthesis prediction
img: assets/img/plantmetbench.png
importance: 3
category: resources
related_publications: true
---

## The problem

Identifying which enzyme catalyses a given biosynthetic reaction is still an open problem in plant metabolism. Existing benchmarks reduce it to isolated enzyme–reaction pairs, throwing away the pathway and metabolite context that decides whether a prediction is biologically plausible — and leaving no standard way to evaluate methods that do use that richer structure.

## What it does

PlantMetBench is a multimodal graph benchmark built on the PlantMetWiki knowledge graph. It frames enzyme–reaction prediction as an **organism-disjoint link prediction task**: given a reaction, rank the proteins that could catalyse it, and ask whether the true enzyme lands in the top 50.

The benchmark graph spans 424 organisms and holds 13,682 proteins, 2,741 genes, 4,577 metabolites and 11,980 experimentally curated enzyme–reaction pairs. It ships with graph-native dataset splits, precomputed multimodal node features and fixed evaluation protocols, so results are comparable between methods.

Evaluating heterogeneous graph neural networks (HeteroSAGE, GAT, HGT, R-GCN, plus residual and jumping-knowledge variants) against non-graph baselines shows that most graph architectures do better, which argues that relational context matters. But performance is far from saturated, and the paper also shows how benchmark design choices — shortcuts, splits and metrics — decide whether an evaluation measures anything biologically meaningful.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/plantmetbench-overview.jpg" title="The PlantMetBench task and results" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  The task, the two tracks and the open challenge: given a reaction, rank the candidate proteins and check whether the true enzyme is in the top 50.
</div>

## My contribution

I am the first author of the PlantMetBench preprint {% cite delpup2026plantmetbench %} and I led the work, which builds directly on [PlantMetWiki]({{ '/projects/plantmetwiki/' | relative_url }}).

## Links

- Preprint: [10.26434/chemrxiv.15011165/v2](https://doi.org/10.26434/chemrxiv.15011165/v2)
- Leaderboard: [codabench.org/competitions/18841](https://www.codabench.org/competitions/18841/)
- Code: [gnn-benchmark-for-biosynthesis-prediction](https://github.com/pathway-lod/gnn-benchmark-for-biosynthesis-prediction)
