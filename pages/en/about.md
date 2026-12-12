---
layout: page
title: About
active: about
permalink: /en/about/
---
{% assign ui = site.data.ui[page.lang] %}
{% include page-hero.html title="About Us" subtitle="ADIWANG Team — a research subgroup of Prof. Lijun Zhang's group at Jilin University, focusing on AI-assisted design and innovation of optoelectronic materials." %}

<div class="section section-alt">
  <div class="container">
    <div class="section-head">
      <h2 class="section-title">Who We Are</h2>
    </div>
    <div class="prose">
      <p>ADIWANG Team is a computational materials subgroup within Prof. Lijun Zhang’s group at Jilin University, led by <a href="/en/xiaoyu-wang/">Dr. Xiaoyu Wang</a>. We study electronic structure, defects and interfaces in halide perovskites and other optoelectronic semiconductors, working with experimental collaborators to test materials and device designs.</p>
      <p>Our work spans first-principles calculations, machine learning for materials screening and photovoltaic device modeling. Examples include two-dimensional perovskite interlayers for tandem contacts, defect passivation by self-assembled molecules and high-throughput searches for new semiconductor candidates. <a href="/en/projects/">Explore research projects and platforms</a>.</p>
    </div>

    <div class="stats-row">
      <div class="stat-card">
        <div class="stat-num"><span>{{ site.data.publications | size }}</span></div>
        <div class="stat-label">Listed Publications</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>2871</span></div>
        <div class="stat-label" title="Google Scholar · 2026-12-12">Total Citations</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>14</span></div>
        <div class="stat-label" title="Google Scholar · 2026-12-12">h-index</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>7</span></div>
        <div class="stat-label">Nature Family &amp; Science</div>
      </div>
    </div>
  </div>
</div>

<div class="section">
  <div class="container">
    <div class="section-head">
      <h2 class="section-title">{{ ui.home.section_directions_title }}</h2>
      <p class="section-desc">{{ ui.home.section_directions_desc }}</p>
    </div>
    <div class="direction-grid">
      {% for d in site.data.directions %}
      <div class="direction-card">
        <div class="direction-icon">{% include icon.html name=d.icon %}</div>
        <h3>{{ d.title_en }}</h3>
        <p>{{ d.desc_en }}</p>
      </div>
      {% endfor %}
    </div>
  </div>
</div>
