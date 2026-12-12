---
layout: page
title: Research
active: projects
permalink: /en/projects/
---
{% include page-hero.html title="Research Projects" subtitle="Computational design of optoelectronic semiconductors, perovskite device interfaces, and software for materials screening and device simulation." %}

<div class="section">
  <div class="container">
    <div class="project-grid">
      {% for p in site.data.projects %}
      {% include project-card.html project=p lang=page.lang %}
      {% endfor %}
    </div>
  </div>
</div>
