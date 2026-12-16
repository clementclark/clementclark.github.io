---
title: "How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection?"
h1: "How Reliable Are SHAP and LIME Explanations for Network Intrusion Detection? Stability, Faithfulness and Manipulability"
permalink: /publications/shap-lime-nids-reliability/
citation: fataki2026reliable
image: /assets/img/papers/shap-lime-deletion-curves.png
description: >-
  A reliability audit of SHAP and LIME explanations for network intrusion detection: stability,
  faithfulness and manipulability on CIC-IDS2017, CSE-CIC-IDS2018 and UNSW-NB15.
---
{%- assign p = site.data.publications | where: "id", page.citation | first -%}

<a class="back" href="{{ '/publications/' | relative_url }}">← All publications</a>

<p class="pub-authors" style="font-size:17px"><strong>Clement Amisi Fataki</strong> and Pierre Kasengedia Motumbe</p>
<p class="pub-venue" style="font-size:16px">University of Kinshasa and CICRA · Submitted to <em>Computers &amp; Security</em>, December 2026 · <a href="https://arxiv.org/abs/2612.24426">arXiv:2612.24426</a> [cs.CR] <span class="badge">Under review</span></p>
<div class="pub-links" style="margin:14px 0 8px">
  {%- if p.links.pdf != "" %}<a class="chip" href="{{ p.links.pdf }}">PDF</a>{% endif %}
  {%- if p.links.arxiv != "" %}<a class="chip" href="{{ p.links.arxiv }}">arXiv</a>{% else %}<span class="chip chip-muted">arXiv (soon)</span>{% endif %}
  <a class="chip" href="{{ p.links.code }}">Code</a>
  <a class="chip" href="#cite">Cite</a>
</div>

## Abstract

<div class="abstract" markdown="1">
Security analysts increasingly receive SHAP or LIME explanations next to each intrusion alert, yet whether
those explanations can be trusted is rarely checked. We present a reliability audit of post-hoc explanations
for flow-based network intrusion detection systems (NIDS) along three axes: *stability* (to explainer
randomness, small input jitter and model retraining), *faithfulness* (whether the highlighted features
actually drive the detector) and *manipulability* (whether an adversary can make explanations lie). We
evaluate TreeSHAP, KernelSHAP and LIME on Random Forest, XGBoost and MLP detectors trained on CIC-IDS2017,
CSE-CIC-IDS2018 and UNSW-NB15. We introduce two NIDS-specific manipulation experiments: a scaffolding attack
in which a dishonest detector hides the features it truly relies on from auditors, and an
explanation-shifting attack in which an attacker applies bounded, increase-only changes to its own traffic
so that the alert is still raised but its explanation points the analyst elsewhere. LIME's top-5 features
changed between two runs with different seeds on 87–100% of alerts, and SHAP–LIME top-5 agreement was only
J = 0.12–0.47. A scaffolded detector kept exactly the original macro-F1 while its hidden features appeared in
the top-3 of at most 1% of LIME and 64% of KernelSHAP explanations (nine detector–dataset pairs), and
increase-only traffic changes shifted the TreeSHAP explanation of up to 47% of still-detected XGBoost alerts.
We release code and a reporting protocol (seed repeats, random-order faithfulness baselines and manipulation
checks) that any NIDS study using SHAP or LIME can adopt.
</div>

## Key findings

- **Unstable:** LIME's top-5 features change between seeds on 87–100% of alerts.
- **Inconsistent:** SHAP and LIME agree poorly, with top-5 Jaccard of 0.12–0.47 on the same alerts.
- **Unfaithful:** LIME is the least faithful explainer in all nine detector–dataset pairs.
- **Hideable:** a scaffolded detector hides its key features from LIME at no cost in macro-F1.
- **Steerable:** increase-only traffic changes shift TreeSHAP explanations of up to 47% of XGBoost alerts.

<figure style="margin:28px 0">
  <img src="{{ '/assets/img/papers/shap-lime-deletion-curves.png' | relative_url }}" width="1400" height="1067" loading="lazy"
       alt="Deletion curves for nine detector and dataset pairs: P(attack) drops fastest when features are removed in TreeSHAP or KernelSHAP order, slower in LIME order, and slowest in random order."
       style="background:#fff;border:1px solid var(--line);border-radius:8px;padding:8px">
  <figcaption class="muted small">Deletion curves: probability of "attack" as the highest-attributed features are replaced
  by the benign median, against a random order (dashed). Lower is more faithful. LIME (green) trails both SHAP
  variants everywhere.</figcaption>
</figure>

## Reproduce

Everything runs on a laptop without a GPU. The repository has a step-by-step guide for Windows and Linux,
the exact library versions and the run logs: [github.com/clementclark/xai-ids-reliability](https://github.com/clementclark/xai-ids-reliability).

<h2 id="cite">Cite</h2>

<div class="bib-box">
  <button type="button" class="copy" data-copy="bib-page">Copy</button>
  <pre id="bib-page" class="bibpre">{{ p.bibtex | strip | escape }}</pre>
</div>
