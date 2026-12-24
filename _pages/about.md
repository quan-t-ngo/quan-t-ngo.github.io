---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

I am **Quan T. Ngo**, a **Lecturer–Researcher** at the Faculty of Artificial Intelligence, **FPT University**, Da Nang, Vietnam.

I earned my **Ph.D. in Electrical, Electronic, and Computer Engineering** (M.S.–Ph.D. Integrated Program) from the **University of Ulsan**, South Korea (2024), where I conducted research at AMNIS Lab and subsequently served as a Postdoctoral Researcher. Prior to that, I received my **B.E. in Electronics and Telecommunications Engineering** from the Faculty of Advanced Science and Technology (FAST), **The University of Danang – University of Science and Technology**, Vietnam (2016).

My research bridges deep learning and intelligent networked systems, with publications across venues including *Scientific Reports*, *IEEE Transactions on Mobile Computing*, *IEEE Access*, *Sensors*, and *Journal of Risk and Financial Management*, along with a registered Korean patent.

## Research Interests

<div class="interest-grid">
  <div class="interest-card">
    <div class="interest-card__icon"><i class="fas fa-network-wired" aria-hidden="true"></i></div>
    <h3>Distributed, Edge &amp; Wireless Intelligence</h3>
    <p>Proactive task offloading, cluster workload modeling, and deep-learning cooperative spectrum sensing using CNN, GNN, and Transformer architectures.</p>
  </div>
  <div class="interest-card">
    <div class="interest-card__icon"><i class="fas fa-shield-alt" aria-hidden="true"></i></div>
    <h3>Trustworthy &amp; Privacy-Preserving AI</h3>
    <p>Privacy threats and defenses in distributed machine learning, including model inversion and gradient leakage attacks in federated learning.</p>
  </div>
  <div class="interest-card">
    <div class="interest-card__icon"><i class="fas fa-route" aria-hidden="true"></i></div>
    <h3>Human Mobility &amp; Mobile Crowd Sensing</h3>
    <p>Next-location prediction, companion mobility modeling, decentralized contact forecasting, and context-aware worker recruitment.</p>
  </div>
  <div class="interest-card">
    <div class="interest-card__icon"><i class="fas fa-chart-line" aria-hidden="true"></i></div>
    <h3>Applied Deep Learning &amp; FinTech AI</h3>
    <p>Multimodal financial forecasting via graph diffusion and sentiment fusion, computer vision (facial expression recognition, object detection), and intelligent decision systems.</p>
  </div>
</div>

## Recent Highlights

<ul class="news-list">
  <li><span class="news-date">2026</span> Paper <em>"A Multi-Branch Network for Cooperative Spectrum Sensing via Attention-Based and CNN Feature Fusion"</em> published in <strong>Scientific Reports</strong>.</li>
  <li><span class="news-date">2025</span> Conference paper <em>"Hierarchical Deep Learning for Multi-PU Cooperative Spectrum Sensing"</em> published in <strong>NCIC 2025</strong> (Springer LNEE).</li>
  <li><span class="news-date">2025</span> Paper <em>"DASF-Net: A Multimodal Framework for Stock Price Forecasting with Diffusion-Based Graph Learning and Optimized Sentiment Fusion"</em> published in <strong>Journal of Risk and Financial Management</strong>.</li>
  <li><span class="news-date">2024</span> Paper <em>"Efficient Task Offloading Decision Based on Task Size Prediction Model and Genetic Algorithm"</em> published in <strong>IJIBC</strong>.</li>
  <li><span class="news-date">2024</span> Conferred Ph.D. in Electrical, Electronic, and Computer Engineering from the <strong>University of Ulsan</strong>, South Korea.</li>
</ul>

## Selected Recent Publications

{% assign recent_pubs = site.publications | sort: "date" | reverse %}
{% for post in recent_pubs limit:4 %}
  {% include archive-single.html %}
{% endfor %}

<p class="view-all-link"><a class="pill-btn pill-btn--primary" href="{{ base_path }}/publications/">View All Publications &amp; Patents &rarr;</a></p>

## Collaboration &amp; Mentoring

I welcome collaborations with researchers, industry partners, and motivated students interested in **Artificial Intelligence, Deep Learning, Wireless/Edge Intelligence, Trustworthy ML, and Applied Data Science**. Feel free to explore my work on [Google Scholar]({{ site.author.googlescholar }}), [ORCID]({{ site.author.orcid }}), and [GitHub](https://github.com/{{ site.author.github }}).
