---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<div class="pub-profile-bar">
  <span>For the most up-to-date citation metrics and complete publication record, see:</span>
  <div class="pub-profile-bar__links">
    {% if site.author.googlescholar %}
      <a class="pill-btn" href="{{ site.author.googlescholar }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar ai-fw"></i> Google Scholar</a>
    {% endif %}
    {% if site.author.orcid %}
      <a class="pill-btn" href="{{ site.author.orcid }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-orcid ai-fw"></i> ORCID</a>
    {% endif %}
    {% if site.author.github %}
      <a class="pill-btn" href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener noreferrer"><i class="fab fa-github fa-fw"></i> GitHub</a>
    {% endif %}
  </div>
</div>

{% assign journals = site.publications | where: "category", "journal" | sort: "date" | reverse %}
{% assign conferences = site.publications | where: "category", "conference" | sort: "date" | reverse %}
{% assign patents = site.publications | where: "category", "patent" | sort: "date" | reverse %}

<h2 class="section-heading">Journal Articles <span class="section-count">{{ journals.size }}</span></h2>
{% for post in journals %}
  {% include archive-single.html %}
{% endfor %}

<h2 class="section-heading">Conference Proceedings <span class="section-count">{{ conferences.size }}</span></h2>
{% for post in conferences %}
  {% include archive-single.html %}
{% endfor %}

<h2 class="section-heading">Patents <span class="section-count">{{ patents.size }}</span></h2>
{% for post in patents %}
  {% include archive-single.html %}
{% endfor %}
