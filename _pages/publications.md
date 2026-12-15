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

<style>
html:not([data-theme="dark"]) {
  --global-bg-color: #FCFAF9;
  --global-theme-color: #89596B;
  --global-hover-color: #704353;
  --global-divider-color: #EED4DA;
}

html:not([data-theme="dark"]) body {
  background-color: #FCFAF9 !important;
  color: #333333;
}

html:not([data-theme="dark"]) #navbar {
  background-color: #F5E6EA !important;
}

html:not([data-theme="dark"]) .nav-item.active .nav-link {
  color: #89596B !important;
}

.social .contact-icons {
  font-size: 2.8rem !important;
}

.profile .more-info,
.profile .more-info p {
  font-family: inherit !important;
  font-size: 0.95rem !important;
  line-height: 1.6;
}

html:not([data-theme="dark"]) footer {
  background-color: #F5E6EA !important;
  color: #66545B !important;
}

html:not([data-theme="dark"]) footer a {
  color: #89596B !important;
}
</style>
