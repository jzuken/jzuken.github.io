---
layout: archive
title: "Publications"
seo_title: 'Publications on AI and software engineering'
description: 'All papers by Timofey Bryksin and his colleagues from JetBrains Research: AI for coding, refactoring, IDEs, code quality, and programming education.'
permalink: /publications/
author_profile: true
---

{% include base_path %}

{% comment %} Numbers for the highlights come from the publications themselves, so they stay current. {% endcomment %}
{% assign count_a_star = 0 %}
{% assign count_a = 0 %}
{% assign count_q1 = 0 %}
{% for publication in site.publications %}
  {% assign kind = publication.counter_id | slice: 0 %}
  {% comment %} Journal-first papers presented at conferences are journal papers (J), so they only count as journals. {% endcomment %}
  {% if kind == "C" and publication.level == "A*" %}{% assign count_a_star = count_a_star | plus: 1 %}
  {% elsif kind == "C" and publication.level == "A" %}{% assign count_a = count_a | plus: 1 %}
  {% elsif kind == "J" and publication.level == "Q1" %}{% assign count_q1 = count_q1 | plus: 1 %}{% endif %}
{% endfor %}

<div class="site-highlights site-highlights--three">
  <div class="site-highlight">{% include highlight-icon.html name="papers" %}<span class="site-highlight__label">Papers</span><span class="site-highlight__text">{{ count_a_star | plus: count_a }} papers at A*- and A-level conferences, {{ count_q1 }} papers in Q1 journals</span></div>
  <div class="site-highlight">{% include highlight-icon.html name="impact" %}<span class="site-highlight__label">Impact</span><span class="site-highlight__text">Our 2025 <a href="https://arxiv.org/abs/2406.07765">study about the usage of AI assistants</a> has 250+ citations</span></div>
  <a class="site-highlight site-highlight--stat" href="{{ site.author.googlescholar }}">{% include highlight-icon.html name="scholar" %}<span class="site-highlight__label">Google Scholar</span><span class="site-highlight__stat"><span class="site-highlight__number">{% include number.html value=site.data.citations.total %}</span><span class="site-highlight__text"><span class="site-highlight__line">citations<span class="site-highlight__comma">,</span></span> <span class="site-highlight__line">h-index {{ site.data.citations.h_index }}</span></span></span></a>
</div>

{% include publication-timeline.html publications=site.publications %}
