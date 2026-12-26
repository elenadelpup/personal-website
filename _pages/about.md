---
layout: about
title: about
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
social: true # includes social icons at the bottom of the page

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
