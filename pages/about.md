---
layout: page
title: 关于我们
active: about
permalink: /about/
---
{% assign ui = site.data.ui[page.lang] %}
{% include page-hero.html title="关于我们" subtitle="ADIWANG Team —— 吉林大学张立军教授团队下属研究小组，聚焦人工智能辅助的光电材料设计与创新。" %}

<div class="section section-alt">
  <div class="container">
    <div class="section-head">
      <h2 class="section-title">课题组简介</h2>
    </div>
    <div class="prose">
      <p>ADIWANG Team 是吉林大学张立军教授团队下属的计算材料研究小组，由<a href="/xiaoyu-wang/">王啸宇博士</a>担任小组组长。我们研究卤化物钙钛矿和其他光电半导体，从电子结构、缺陷和界面出发解释材料与器件性能，并与实验团队共同验证设计方案。</p>
      <p>小组将第一性原理计算、面向材料筛选的机器学习和光伏器件模拟用于不同尺度的研究。典型工作包括用二维钙钛矿插层调控叠层电池的接触界面、解析自组装分子的钝化作用，以及通过高通量计算预测新的半导体候选。<a href="/projects/">查看研究项目与平台</a>。</p>
    </div>

    <div class="stats-row">
      <div class="stat-card">
        <div class="stat-num"><span>{{ site.data.publications | size }}</span></div>
        <div class="stat-label">本站收录论文</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>2871</span></div>
        <div class="stat-label" title="Google Scholar · 2026-12-12">总被引</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>14</span></div>
        <div class="stat-label" title="Google Scholar · 2026-12-12">h 指数</div>
      </div>
      <div class="stat-card">
        <div class="stat-num"><span>7</span></div>
        <div class="stat-label">Nature 家族 &amp; Science 论文</div>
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
        <h3>{{ d.title_zh }}</h3>
        <p>{{ d.desc_zh }}</p>
      </div>
      {% endfor %}
    </div>
  </div>
</div>
