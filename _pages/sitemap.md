---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A complete index of pages and collections on this website. An XML sitemap is also available at [sitemap.xml]({{ base_path }}/sitemap.xml).

<h2>Pages</h2>
<ul class="cv-list">
  <li class="cv-list__item"><a href="{{ base_path }}/">About Me</a></li>
  <li class="cv-list__item"><a href="{{ base_path }}/publications/">Publications</a></li>
  <li class="cv-list__item"><a href="{{ base_path }}/projects/">Projects &amp; Open-Source Code</a></li>
  <li class="cv-list__item"><a href="{{ base_path }}/doctoral-dissertation/">Doctoral Dissertation</a></li>
  <li class="cv-list__item"><a href="{{ base_path }}/teaching/">Teaching</a></li>
  <li class="cv-list__item"><a href="{{ base_path }}/cv/">Curriculum Vitae</a></li>
</ul>

<h2>Publications &amp; Patents</h2>
<ul class="cv-list">
  {% assign all_pubs = site.publications | sort: "date" | reverse %}
  {% for post in all_pubs %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>

<h2>Teaching</h2>
<ul class="cv-list">
  {% assign all_teaching = site.teaching | sort: "date" | reverse %}
  {% for post in all_teaching %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>
