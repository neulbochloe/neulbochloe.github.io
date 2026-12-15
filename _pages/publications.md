---
layout: page
permalink: /publications/
title: publications & research
description:
nav: true
nav_order: 2
---

<style>
  .research-publications h2 {
    font-size: 1.65rem;
    font-weight: 500;
    margin-top: 2rem;
    margin-bottom: 1.25rem;
    padding-bottom: 0.6rem;
    border-bottom: 1px solid var(--global-divider-color);
  }

  .research-publications h2.bibliography {
    display: none;
  }

  .research-publications ol.bibliography {
    margin-top: 0;
    margin-bottom: 1.5rem;
  }

  .research-publications ol.bibliography li {
    margin-bottom: 1.5rem;
  }
</style>

<div class="publications research-publications">

<h2>Journal Publications</h2>

{% bibliography --query @article %}

<h2>Research Reports</h2>

{% bibliography --query @techreport %}

<h2>Bachelor's Theses</h2>

{% bibliography --query @thesis %}

</div>
