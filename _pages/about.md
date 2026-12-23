---
permalink: /
title: "Gwangho Kim"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a second-year MS student in Computer Science at Hanyang University, advised by [Sungyoon Lee](https://sites.google.com/view/sungyoon-lee/home). 

My research centers on the theoretical understanding of deep learning and generative models. Currently, I focus on memorization and generalization in diffusion models—specifically, how they learn from finite training data and generalize beyond the samples they have seen. Building on this understanding, I aim to develop reliable, efficient, and high-performance generative models across a range of domains.

I am also interested in the following areas: Reward Alignment / Inference-Time Scaling / Reinforcement Learning / Diffusion Language Models / One-Step Generation / Optimal Transport / Reasoning / Multimodal Generation

**I am actively looking for PhD positions for Fall 2027.**

**Email:** [25ghkim@gmail.com](mailto:25ghkim@gmail.com) / [ggh1999@hanyang.ac.kr](mailto:ggh1999@hanyang.ac.kr)

## Selected Publications & Preprints

<div class="publication-list">
{% for post in site.publications reversed %}
{% if post.selected %}
{% include publication-card.html paper=post %}
{% endif %}
{% endfor %}
</div>

## Education

- **M.S.** in Computer Science, Hanyang University, March 2025 – Present
- **B.S.** in Computer Science & Mathematics, Hanyang University, 2018 – September 2024

