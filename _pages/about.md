---
layout: about
title: about
permalink: /
subtitle: yuhan.cheng AT duke.edu

profile:
  align: right
  image: portrait_CHENGYuhan_cropped.jpg
  image_circular: false # crops the image to make it circular
  # more_info: >
  #   <p>Durham, NC</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
teaching_experience: # shown below selected publications
  - "**Teaching Assistant, ECE 661: Machine Learning and Deep Neural Nets** (Fall 2026) — Duke University"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Ph.D. student in Electrical and Computer Engineering at Duke University, advised by Prof. Yiran Chen and Prof. Hai “Helen” Li. in the CEI Lab. My research interests center on Multi-Agent Systems, AI Alignment, LLM Post-Training, Agentic AI, and Interpretability.

Previously, I received my M.S. and B.E. from Tsinghua University and Sun Yat-sen University, respectively.

<div class="research-interests">
  <h2>Research interests</h2>

  <div class="ri-row">
    <h3>Trustworthy AI Agents</h3>
    <div class="ri-body">
      <p>I study how language models and vision-language models decide what to share and what to withhold, depending on context. This includes training LLM agents to internalize contextual privacy norms, and steering VLMs to disclose location at an appropriate level.</p>
      <p class="ri-links"><a href="https://arxiv.org/abs/2602.13840">PrivAct</a> <a href="https://arxiv.org/abs/2610.27323">Steering VLMs</a> <a href="https://dl.acm.org/doi/full/10.1145/3786335.3813205">Skilled AI Agents</a></p>
    </div>
  </div>

  <div class="ri-row">
    <h3>Looped Language Models</h3>
    <div class="ri-body">
      <p>I study looped language models, which scale inference-time reasoning by reusing a shared core without adding parameters. My work looks at how to serve them efficiently, including phase-dependent loop budgets for prefilling and decoding, and fast long-context decoding that reads the cached context once across loops.</p>
      <p class="ri-links"><span>LoopSCD</span> <a href="https://arxiv.org/abs/2611.07211">LoopDuet</a> <a href="https://arxiv.org/abs/2612.46794">ROLM</a></p>
    </div>
  </div>

  <div class="ri-row">
    <h3>Multi-Agent Systems</h3>
    <div class="ri-body">
      <p>I work on multi-agent systems, from multi-robot collaboration to multi-agent training of language models.</p>
      <p class="ri-links"><a href="https://arxiv.org/abs/2602.13840">PrivAct</a> <a href="https://arxiv.org/abs/2411.06121">SniffySquad</a></p>
    </div>
  </div>
</div>
