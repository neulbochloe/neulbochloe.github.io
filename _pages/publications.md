---
layout: page
permalink: /publications/
title: publications & research
description:
nav: true
nav_order: 2
---

<div class="publications">

<h2>Journal Publications</h2>

{% bibliography --query @article %}

<h2>Research Reports</h2>

{% bibliography --query @techreport %}

<h2>Bachelor's Theses</h2>

{% bibliography --query @thesis %}

</div>
