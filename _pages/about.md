---
layout: about
title: About
permalink: /
subtitle: PhD researcher in Bioinformatics, <a href="https://www.wur.nl/en/research-results/chair-groups/plant-sciences/bioinformatics.htm">Wageningen University &amp; Research</a>. Currently visiting the Zamboni Lab, ETH Zurich.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Bioinformatics Group</p>
    <p>Wageningen University &amp; Research</p>
    <p>Wageningen, the Netherlands</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # rendered inline under the bio instead (see below)

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I'm Elena Del Pup, a computational biologist working on how plants make their specialized metabolites. I build open tools and data resources that connect genomes, multi-omics data and biochemical knowledge, including [plantiSMASH 2.0]({{ '/projects/plantismash/' | relative_url }}), the [PlantMetWiki]({{ '/projects/plantmetwiki/' | relative_url }}) knowledge graph and the [PlantMetBench]({{ '/projects/plantmetbench/' | relative_url }}) benchmark.

<div class="highlights">
  <h2>Highlights</h2>
  <ul>
    <li>
      <a href="https://metabolomicssociety.org/awards/student-awards/"><strong>Best Student Talk</strong></a>, Metabolomics Society Conference (2025)
    </li>
    <li>
      <a
        href="https://community.data.4tu.nl/2025/11/04/fair-data-fund-use-case-catalyzing-plant-natural-product-discovery-with-a-community-driven-knowledge-base/"
        ><strong>4TU.ResearchData FAIR Data Fund</strong></a
      >
      grant (2024)
    </li>
    <li><a href="https://forbes.it/classifiche-forbes/under-30/under-30-2024-social-impact/"><strong>Forbes Italy 100 Under 30</strong></a> (2024)</li>
  </ul>
</div>

## Biography

Elena Del Pup is a fourth-year PhD candidate in Bioinformatics at Wageningen University &amp; Research, supervised by Prof. Marnix Medema and Dr. Justin van der Hooft. She holds an MSc in Plant Sciences from Wageningen, where she specialised in Plant Breeding and Genetic Resources and wrote her thesis on genomic prediction in potato. Before that, she earned a BSc in Agricultural Sciences at the University of Pisa in the Honours programme of the Sant'Anna School of Advanced Studies.

During her MSc, she spent a semester in Sue Rhee's lab at the Carnegie Institution for Science at Stanford University. There she studied how chromatin contacts relate to genes in specialised biosynthetic pathways across plant species, and that project drew her into plant natural product discovery. During her PhD, she visited Nicola Zamboni's lab at ETH Zurich, where she links metabolomics to predicted pathways to prioritise candidates for validation.

Her PhD work builds computational tools for this discovery. She built [plantiSMASH 2.0](https://plantismash.bioinformatics.nl/), which detects biosynthetic gene clusters in plant genomes, and developed [PlantMetWiki](https://plantmetwiki.bioinformatics.nl/), a knowledge graph of plant specialised metabolism covering more than 400 species. She also launched [PlantMetBench](https://doi.org/10.26434/chemrxiv.15011165/v2), an open machine-learning benchmark for enzyme–reaction prediction that is built on that graph.

<div class="landing-projects">
  <h2 class="landing-projects-heading">Projects</h2>
  {% assign landing_projects = site.projects | sort: "importance" %}
  {% for project in landing_projects %}
    <a class="landing-project" href="{{ project.url | relative_url }}">
      {% if project.img %}
        <div class="landing-project-media">
          <img src="{{ project.img | relative_url }}" alt="{{ project.title }} logo" loading="lazy" />
        </div>
      {% endif %}
      <div class="landing-project-body">
        <h3>{{ project.title }}</h3>
        <p>{{ project.description }}</p>
      </div>
    </a>
  {% endfor %}
</div>

<div class="book-feature">
  <h2>Book chapter</h2>
  <div class="book-feature-inner">
    <img src="{{ '/assets/img/book_cover.jpg' | relative_url }}" alt="Cover of La scienza al femminile: storie e testimonianze" loading="lazy" />
    <div class="book-feature-body">
      <p>
        I contributed a chapter to <em>La scienza al femminile: storie e testimonianze</em>, edited by Maria Pia Abbracchio and Giacomo Lorenzini
        (FrancoAngeli, 2025, <em>La società / Saggi e studi</em>, 198 pp., ISBN 978-88-351-6383-1). The book collects essays and first-hand accounts on
        women in science, from the pioneers of a field to researchers working in it today.
      </p>
      <p>
        My chapter is <em>Il volontariato giovanile nella scienza: un antidoto contro gli stereotipi</em> — "Youth volunteering in science: an antidote
        to stereotypes".
        <!-- TODO (Elena): two or three sentences in English on what the chapter argues. I have only the title, and I will not invent the content. -->
      </p>
      <p class="book-feature-links">
        <a href="https://www.francoangeli.it/Libro/La-Scienza-al-femminile-Storie-e-testimonianze?Id=29627">Publisher</a>
        <a href="https://www.amazon.it/scienza-femminile-Storie-testimonianze/dp/8835163838">Amazon.it</a>
      </p>
    </div>
  </div>
</div>
