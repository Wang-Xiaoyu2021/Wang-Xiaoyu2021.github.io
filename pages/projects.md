---
layout: page
title: 研究项目
active: projects
permalink: /projects/
---
{% include page-hero.html title="研究项目" subtitle="光电半导体的计算设计、钙钛矿器件界面，以及材料筛选和器件仿真软件。" %}

<div class="section">
  <div class="container">
    <div class="project-grid">
      {% for p in site.data.projects %}
      {% include project-card.html project=p lang=page.lang %}
      {% endfor %}
    </div>
  </div>
</div>
