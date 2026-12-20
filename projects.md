---
title: Projects
subtitle: Open-source research code and initiatives
description: Research software and initiatives by Clement Amisi Fataki, including reproducible code for explainable intrusion detection.
---

<div class="cards">

<div class="card">
  <h3><a href="https://github.com/clementclark/xai-ids-reliability">xai-ids-reliability</a></h3>
  <p>Reproducible benchmark for the reliability of SHAP and LIME explanations in network intrusion detection:
  stability, faithfulness (deletion curves against random baselines), scaffolding and explanation-shifting
  attacks. Three datasets, three detectors, one command per run, no GPU needed.</p>
  <p class="meta">Python · scikit-learn · XGBoost · SHAP · LIME ·
  <a href="{{ '/publications/shap-lime-nids-reliability/' | relative_url }}">Paper</a></p>
</div>

<div class="card">
  <h3><a href="https://github.com/clementclark/pqchain-bench">pqchain-bench</a></h3>
  <p>Open benchmark of 16 classical and post-quantum signature schemes (ML-DSA, Falcon, SLH-DSA, MAYO, SNOVA,
  UOV, CROSS, XMSS and hybrids) and a model of what they cost blockchain full nodes: transaction size,
  throughput, ledger growth, monthly data cost and sync time at DR Congo bandwidths and prices.</p>
  <p class="meta">Python · liboqs · Docker · paper under review</p>
</div>

<div class="card">
  <h3><a href="https://github.com/clementclark/ics-poisoning-benchmark">ics-poisoning-benchmark</a></h3>
  <p>Cross-testbed benchmark of training-data poisoning against anomaly detectors for industrial control
  systems: HAI, SWaT and WADI, seven detectors (PCA to LSTM autoencoders), four attacks including an adaptive
  one, budgets of 1–10% of training rows and three low-cost defences.</p>
  <p class="meta">Python · ICS/OT security · adversarial ML ·
  <a href="https://github.com/clementclark/ics-poisoning-benchmark/releases/tag/v1.0">Release v1.0</a> · paper under review at <em>Computers &amp; Security</em></p>
</div>

<div class="card">
  <h3><a href="https://github.com/clementclark/ml-basics-for-networks">ml-basics-for-networks</a></h3>
  <p>Machine-learning analysis of 5G radio KPIs (RSRP, SINR, CQI, packet loss) to anticipate handovers
  before link quality degrades.</p>
  <p class="meta">Python · 5G · time-series ML</p>
</div>

<div class="card">
  <h3>CICRA, Congolese Institute for Cybersecurity Research and Advisory</h3>
  <p>Co-founded in 2019. A research and advisory initiative that runs training and research on cyber risk
  governance and promotes interdisciplinary work on AI, security and digital resilience in the DR Congo.</p>
  <p class="meta">Co-founder · 2019–present</p>
</div>

</div>

## Ongoing research

<div class="cards">

<div class="card">
  <h3>MeshScribe: Learning Explainable MUD Profiles and Lightweight Anomaly Detection for MeshGuard-Protected Thread Networks <span class="badge">Ongoing</span></h3>
  <p>An extension of MeshGuard, which enforces IETF Manufacturer Usage Description (MUD) allow-lists in
  multi-border-router Thread (802.15.4) mesh networks. MeshScribe closes two gaps. First, most constrained
  devices ship without a MUD file, so MeshScribe learns each device's normal behaviour during a bounded
  enrollment window and compiles it into a standards-compliant, human-readable MUD profile. A Good–Turing
  coverage estimate decides when enough traffic has been seen. Second, an allow-list cannot catch abuse inside
  allowed flows or against Thread's own control protocols, so MeshScribe adds an explainable per-device anomaly
  detector at the border router, built on flows and Thread mesh metadata, that can trigger quarantine through
  MeshGuard's SDN path. Every generated rule carries an evidence record.</p>
  <p class="meta">IoT security · Thread/802.15.4 · IETF MUD · OpenThread simulation, CMU Thread dataset, nRF52840 ·
  experiments in progress, no results yet</p>
</div>

</div>
