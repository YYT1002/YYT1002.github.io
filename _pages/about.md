---
layout: academic
permalink: /
title: "Interpretable AI for Immunology"
eyebrow: "Yang Yang · CUHK-Shenzhen"
description: "Yang Yang is an Assistant Professor at The Chinese University of Hong Kong, Shenzhen, developing interpretable machine learning methods at the intersection of artificial intelligence and immunology."
redirect_from:
  - /about/
---
<div class="intro" markdown="1">
I am **Yang Yang**, an **Assistant Professor at The Chinese University of Hong Kong, Shenzhen (CUHK-Shenzhen)**. My research lies at the intersection of artificial intelligence and immunology, with a particular focus on developing interpretable machine learning methods to understand immune cell heterogeneity, cellular differentiation, immune receptor diversity and gene regulatory mechanisms. My methodological interests include manifold learning, high-dimensional data representation, deep geometric learning, multi-omics integration and scalable computational algorithms.

I received my **PhD in Computer Science from the University of New South Wales in 2019** and my **bachelor’s degree from Northwestern Polytechnical University in 2014**. Before joining CUHK-Shenzhen, I was a Postdoctoral Research Fellow at the Australian National University, and subsequently a Research Fellow and Lecturer at The University of Queensland.

My research has been published in *Nature Computational Science*, *Cell Reports* and *Cell Reports Methods*, and presented at international conferences including ICDE and DASFAA. I have also contributed to collaborative studies published in *Nature*, *Nature Immunology* and *Nature Communications*.

My long-term research goal is to develop interpretable and biologically informed AI methods that advance our understanding of the immune system and bridge computational discovery with experimental validation and clinical application.
</div>
<div class="actions"><a class="primary-link" href="{{ '/publications/' | relative_url }}">Explore publications</a><a class="text-link" href="{{ '/contact/' | relative_url }}">Get in touch</a></div>


<section aria-labelledby="selected-heading">
<div class="section-heading"><h2 id="selected-heading">Selected publications</h2><a href="{{ '/publications/' | relative_url }}">View publication list</a></div>
{% assign papers = site.publications | sort: 'date' | reverse %}
{% for paper in papers %}{% if paper.featured %}{% include publication-row.html paper=paper %}{% endif %}{% endfor %}
</section>
