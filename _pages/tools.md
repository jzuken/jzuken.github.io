---
layout: archive
title: "Datasets, benchmarks, & tools"
seo_title: 'Datasets, benchmarks, & tools for software engineering'
description: 'Open datasets, benchmarks, and tools from JetBrains Research, including Long Code Arena, Kotlin ML Pack, CommitChronicle, and plugins for JetBrains IDEs.'
permalink: /datasets_and_tools/
redirect_from:
  - /tools/
  - /tool/
  - /datasets/
  - /dataset/
author_profile: true
---

{% include base_path %}

<div class="site-highlights site-highlights--three">
  <div class="site-highlight">{% include highlight-icon.html name="code" %}<span class="site-highlight__label">Benchmark / AI for Coding</span><span class="site-highlight__text"><a href="{{ base_path }}/datasets/long-code-arena">Long Code Arena</a>: six benchmarks for long-context code models</span></div>
  <div class="site-highlight">{% include highlight-icon.html name="scale" %}<span class="site-highlight__label">Datasets / Kotlin</span><span class="site-highlight__text"><a href="{{ base_path }}/datasets/kotlin-ml-pack">Kotlin ML Pack</a>: data and a benchmark for Kotlin language models</span></div>
  <div class="site-highlight">{% include highlight-icon.html name="ide" %}<span class="site-highlight__label">Tool / Refactoring</span><span class="site-highlight__text"><a href="{{ base_path }}/tools/refactorinsight">Refactor<wbr>Insight</a>: a plugin that shows refactorings in code changes</span></div>
</div>

<nav class="site-chips" aria-label="Sections">
  <a href="#datasets">Datasets & Benchmarks</a>
  <a href="#tools">Tools</a>
</nav>

<h2 id="datasets">Datasets & Benchmarks</h2>

<p class="site-muted">Many of our papers at JetBrains Research come with open data. This section lists the main datasets and benchmarks
that were published together with my papers.</p>

{% for post in site.datasets %}
{% include archive-single.html %}
{% endfor %}

<h2 id="tools">Tools</h2>

<p class="site-muted">JetBrains Research develops a lot of useful practical tools for various software engineering purposes.
Some of these tools support research, some are meant for the end-users. This section aims to list all of our main tools.</p>

{% for post in site.tools %}
{% include archive-single.html %}
{% endfor %}
