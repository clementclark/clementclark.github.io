---
title: Publications
subtitle: Papers, manuscripts, theses and talks
description: Publications of Clement Amisi Fataki on explainable AI and network intrusion detection, with BibTeX, PDF and code links.
---

{%- assign pubs = site.data.publications %}
{%- assign papers_pub = pubs | where: "status", "published" %}
{%- assign papers_pre = pubs | where: "status", "preprint" %}
{%- assign papers_rev = pubs | where: "status", "under_review" %}
{%- assign papers = papers_rev | concat: papers_pre | concat: papers_pub %}
{%- assign prep = pubs | where: "status", "in_prep" %}
{%- assign theses = pubs | where: "status", "thesis" %}
{%- assign talks = pubs | where: "status", "talk" %}

## Journal articles and preprints

{% for p in papers %}{% include pub.html pub=p tldr=true %}{% endfor %}

## In preparation

{% for p in prep %}{% include pub.html pub=p tldr=true %}{% endfor %}

## Theses

{% for p in theses %}{% include pub.html pub=p %}{% endfor %}

## Talks

{% for p in talks %}{% include pub.html pub=p %}{% endfor %}

{% if site.social.scholar != "" %}
<p class="muted small">See also my <a href="{{ site.social.scholar }}">Google Scholar profile</a>.</p>
{% endif %}
