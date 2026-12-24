---
layout: archive
title: "Doctoral Dissertation"
permalink: /doctoral-dissertation/
author_profile: true
---

{% include base_path %}

<div class="dissertation-hero">
  <span class="badge badge--journal">Ph.D. Dissertation · 2023</span>
  <h2>Human Mobility Prediction and Application in Mobile Crowd Sensing</h2>
  <p class="dissertation-hero__meta">
    <strong>Author:</strong> Quan T. Ngo &nbsp;·&nbsp;
    <strong>Institution:</strong> Department of Electrical, Electronic, and Computer Engineering, University of Ulsan, South Korea &nbsp;·&nbsp;
    <strong>Date:</strong> December 2023 (Degree Conferred February 2024)
  </p>
  <div class="pub-card__actions">
    <a class="pill-btn pill-btn--primary" href="https://ulsan.dcollection.net/public_resource/pdf/200000728540_20240327111623.pdf" target="_blank" rel="noopener noreferrer"><i class="fas fa-file-pdf fa-fw" aria-hidden="true"></i> Download Full Dissertation (PDF)</a>
    <a class="pill-btn" href="https://ulsan.dcollection.net/srch/srchDetail/200000728540?searchWhere1=all&insCode=248009&searchKeyWord1=Human+Mobility+Prediction+and+Application+in+Mobile+Crowd+Sensing" target="_blank" rel="noopener noreferrer"><i class="fas fa-university fa-fw" aria-hidden="true"></i> University of Ulsan Repository</a>
  </div>
</div>

## Abstract

This dissertation investigates human mobility prediction and its practical application in Mobile Crowd Sensing (MCS). It addresses two interconnected challenges: designing accurate human mobility forecasting models and leveraging those predictions to optimize worker recruitment under real-world budget constraints.

### Key Contributions

1. **Companion-Assisted Human Location Prediction**  
   Introduces a two-phase prediction framework that models both individual trajectories and companion mobility patterns. Spatial proximity and person-ID embeddings are used to identify mobility companions, a stacked autoencoder reduces high-dimensional representations, and a bidirectional recurrent neural network forecasts future locations.

2. **Context-Aware Worker Recruitment for Mobile Crowd Sensing (CAMP)**  
   Proposes *Context-Aware Worker Recruitment based on a Mobility Prediction Model (CAMP)* to select efficient worker groups for spatial-temporal MCS tasks. CAMP pairs recurrent mobility forecasting with a weighted-utility selection algorithm to maximize task completion within budget constraints.

Evaluated across diverse real-world mobility datasets, both frameworks demonstrate consistently higher predictive accuracy and improved task completion efficiency compared to existing baselines.

## Recommended Citation

<div class="citation-box">
  Quan T. Ngo. (2023). <em>"Human Mobility Prediction and Application in Mobile Crowd Sensing."</em> Doctoral Dissertation, Department of Electrical, Electronic, and Computer Engineering, University of Ulsan, Ulsan, South Korea.
</div>

## Related Publications

- **Companion Mobility to Assist in Future Human Location Prediction** — *IEEE Access*, vol. 10, pp. 68111–68125, 2022. ([Details]({{ base_path }}/publication/2022-06-01-companion-mobility))
- **A Low Cost Decentralized Future Contacts Prediction Model Using Wi-Fi Traces** — *IEEE Transactions on Mobile Computing*, vol. 21, no. 11, pp. 3807–3821, 2022. ([Details]({{ base_path }}/publication/2022-11-01-wifi-traces-prediction))
- **Context-Aware Worker Recruitment for Mobile Crowd Sensing Based on Mobility Prediction** — *IEEE Access*, vol. 11, pp. 92353–92364, 2023. ([Details]({{ base_path }}/publication/2023-08-01-context-aware-worker-recruitment))
