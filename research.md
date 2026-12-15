---
title: Research
subtitle: Trustworthy machine learning for network defence
description: Research of Clement Amisi Fataki on the reliability of explainable AI for network intrusion detection, attack detection in 5G/6G networks and secure distributed systems.
---

Machine learning now sits inside many network defences, and security analysts are increasingly shown
an *explanation* next to each alert. My research asks a simple question with practical consequences:
**can these detectors and their explanations be trusted, including when someone is trying to fool them?**

## Current work: are SHAP and LIME reliable for intrusion detection?

<div class="card">
  <p>With Pierre Kasengedia Motumbe, I audited TreeSHAP, KernelSHAP and LIME on Random Forest, XGBoost and
  MLP detectors trained on CIC-IDS2017, CSE-CIC-IDS2018 and UNSW-NB15, along three axes:
  <strong>stability</strong>, <strong>faithfulness</strong> and <strong>manipulability</strong>.</p>
  <ul class="findings">
    <li>LIME's top-5 features change between two random seeds on <strong>87–100%</strong> of alerts.</li>
    <li>SHAP and LIME rarely agree: top-5 Jaccard similarity of only <strong>0.12–0.47</strong>.</li>
    <li>LIME is the least faithful explainer in all nine detector–dataset pairs.</li>
    <li>A dishonest ("scaffolded") detector hides its real features from LIME with no loss in macro-F1.</li>
    <li>Increase-only changes to an attacker's own traffic shift the TreeSHAP explanation of up to <strong>47%</strong> of still-detected XGBoost alerts.</li>
  </ul>
  <p class="meta" style="margin-top:12px">Submitted to <em>Computers &amp; Security</em>, December 2026 ·
  <a href="{{ '/publications/shap-lime-nids-reliability/' | relative_url }}">Paper page</a> ·
  <a href="https://github.com/clementclark/xai-ids-reliability">Code</a></p>
</div>

## Directions I want to pursue in a PhD

- **Manipulation-resistant explanations for NIDS.** Explanation methods and audit protocols that an
  attacker, or a dishonest model provider, cannot easily steer.
- **Attack detection for 5G/6G and cloud-native networks.** Detectors for NFV and microservice
  infrastructures, where traffic is encrypted, virtualised and constantly changing.
- **Neuro-symbolic intrusion detection.** Combining learned detectors with symbolic knowledge (attack
  semantics, protocol rules) so that alerts come with explanations that can be checked, not only trusted.

## Earlier work

**Privacy-preserving authentication for vehicular fog services** (M.Eng., Beijing Jiaotong University,
2017–2019, supervised by Prof. Xiaolin Chang). Authentication and trust for vehicles that offload services
to fog nodes, with attention to privacy and attack surfaces in distributed, virtualised networks.

**Wireless network connectivity and security** (B.Sc. thesis, University of Kinshasa, 2012).

## Practice

From October 2020 to March 2026 I was a Mobile Money Specialist and Team Lead at Vodacom DRC, running the M-Pesa platforms of a
national-scale mobile-money system and integrating more than 500 partner payment APIs. Since April 2026 I have been a
Business Analyst, Manager at Equity BCDC Bank, working on digital banking transformation.
This keeps my research grounded in what defenders actually see.
