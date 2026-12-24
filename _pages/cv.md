---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Academic &amp; Research Appointments

<div class="cv-timeline">
  <div class="cv-entry">
    <div class="cv-entry__header">
      <h3>Lecturer–Researcher</h3>
      <span class="cv-entry__date">Present</span>
    </div>
    <p class="cv-entry__org">Faculty of Artificial Intelligence, FPT University · Da Nang, Vietnam</p>
    <ul>
      <li>Conducting research in wireless &amp; edge intelligence, trustworthy/privacy-preserving AI, graph neural networks, and applied machine learning.</li>
      <li>Teaching undergraduate courses and mentoring student research projects in Artificial Intelligence, Machine Learning, Deep Learning, and Data Analytics.</li>
    </ul>
  </div>

  <div class="cv-entry">
    <div class="cv-entry__header">
      <h3>Postdoctoral Researcher</h3>
      <span class="cv-entry__date">2024</span>
    </div>
    <p class="cv-entry__org">AMNIS Lab, Department of Electrical, Electronic, and Computer Engineering, University of Ulsan · Ulsan, South Korea</p>
    <ul>
      <li>Developed predictive task offloading frameworks combining recurrent workload forecasting with evolutionary optimization for mobile edge computing.</li>
      <li>Researched machine learning architectures for financial time-series forecasting, smart trading, and robo-advisory systems.</li>
    </ul>
  </div>

  <div class="cv-entry">
    <div class="cv-entry__header">
      <h3>Ph.D. Researcher</h3>
      <span class="cv-entry__date">Mar 2017 – Feb 2024</span>
    </div>
    <p class="cv-entry__org">AMNIS Lab, Department of Electrical, Electronic, and Computer Engineering, University of Ulsan · Ulsan, South Korea</p>
    <ul>
      <li>Designed deep learning frameworks for human mobility prediction (next-location and companion mobility) and decentralized future contact forecasting.</li>
      <li>Developed context-aware worker recruitment algorithms for budget-constrained Mobile Crowd Sensing (MCS).</li>
      <li>Proposed weighted-cluster and weighted-center loss formulations for imbalanced facial expression recognition, resulting in peer-reviewed publications and a registered Korean patent.</li>
    </ul>
  </div>
</div>

## Education

<div class="cv-timeline">
  <div class="cv-entry">
    <div class="cv-entry__header">
      <h3>Ph.D. in Electrical, Electronic, and Computer Engineering</h3>
      <span class="cv-entry__date">Mar 2017 – Feb 2024</span>
    </div>
    <p class="cv-entry__org">University of Ulsan · Ulsan, South Korea (M.S. &amp; Ph.D. Integrated Program in AI &amp; Computer Engineering)</p>
    <p class="cv-entry__note">Dissertation: <a href="{{ base_path }}/doctoral-dissertation/"><em>Human Mobility Prediction and Application in Mobile Crowd Sensing</em></a></p>
  </div>

  <div class="cv-entry">
    <div class="cv-entry__header">
      <h3>B.E. in Electronics and Telecommunications Engineering</h3>
      <span class="cv-entry__date">Sep 2011 – Jul 2016</span>
    </div>
    <p class="cv-entry__org">Faculty of Advanced Science and Technology (FAST), The University of Danang – University of Science and Technology · Da Nang, Vietnam</p>
  </div>
</div>

## Technical Skills

<div class="skills-grid">
  <div class="skill-group">
    <h4>Machine Learning &amp; AI</h4>
    <div class="skill-tags">
      <span>PyTorch</span><span>TensorFlow</span><span>Keras</span><span>Scikit-learn</span><span>Hugging Face</span><span>PyCaret</span><span>Graph Neural Networks</span><span>Computer Vision</span>
    </div>
  </div>
  <div class="skill-group">
    <h4>Data Science &amp; Analytics</h4>
    <div class="skill-tags">
      <span>Python</span><span>Pandas</span><span>NumPy</span><span>Matplotlib</span><span>Seaborn</span><span>Jupyter</span><span>MATLAB</span>
    </div>
  </div>
  <div class="skill-group">
    <h4>Software &amp; Systems</h4>
    <div class="skill-tags">
      <span>C++</span><span>Flask</span><span>Node.js / Express</span><span>Docker</span><span>Git / GitHub</span><span>NoSQL</span><span>TensorFlow Serving</span>
    </div>
  </div>
</div>

## Publications &amp; Patents

{% assign all_pubs = site.publications | sort: "date" | reverse %}
<ul class="cv-list">
  {% for post in all_pubs %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>

## Teaching Experience

{% assign all_teaching = site.teaching | sort: "date" | reverse %}
<ul class="cv-list">
  {% for post in all_teaching %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>
