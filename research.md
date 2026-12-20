---
title: Research
subtitle: Trustworthy AI and security for networks and critical infrastructure
description: Research of Clement Amisi Fataki on reliable explanations for network intrusion detection, training-data poisoning of industrial control system detectors and post-quantum signatures for blockchains.
---

Machine learning and cryptography sit inside the defences of networks, industrial plants and payment systems.
My research asks a simple question with practical consequences: **do these defences still hold when someone
is trying to fool them, or when the environment is constrained?** I study it from three angles, each with a
paper under review and open code: whether analysts can trust the explanations of intrusion detectors, whether
industrial anomaly detectors survive poisoned training data, and what post-quantum security costs blockchain
users on slow, metered networks.

## Are SHAP and LIME reliable for intrusion detection?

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

## Poisoning anomaly detectors in industrial control systems

Anomaly detectors for industrial control systems learn "normal" behaviour from historian data, so an attacker
who can append a little data to that history can teach the detector to miss a planned attack. With Pierre
Kasengedia Motumbe and five co-authors I benchmarked this threat across three testbeds (HAI, SWaT and WADI), seven detectors and
three low-cost defences, and found that robustness on one plant does not carry over to another. Paper under
review at *Computers & Security*; <a href="https://github.com/clementclark/ics-poisoning-benchmark">code</a> (<a href="https://github.com/clementclark/ics-poisoning-benchmark/releases/tag/v1.0">v1.0</a>) released.

## Post-quantum signatures and blockchain full nodes

Replacing elliptic-curve signatures with post-quantum ones multiplies the bytes every blockchain full node
must download, store and relay. With Pierre Kasengedia Motumbe I benchmarked 16 classical and post-quantum
schemes on an ordinary laptop and modelled what each would cost node operators on slow, metered connections
in the DR Congo. Verification speed is not the obstacle; data volume is, and the best scheme depends on how
public keys are handled. Paper under review; <a href="https://github.com/clementclark/pqchain-bench">benchmark kit and data</a> released.

## Directions I want to pursue in a PhD

- **Poisoning-robust detection for critical infrastructure.** Training procedures and data checks that keep
  ICS and network anomaly detectors reliable across plants and when part of their training data is hostile.
- **Affordable post-quantum security.** Signature and key-handling choices that make the post-quantum
  migration of blockchains and payment systems workable on low-bandwidth networks.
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
