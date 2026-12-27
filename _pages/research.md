---
layout: page
permalink: /research/
title: research
description: Publications.
nav: true
nav_order: 2
---

<div class="research-index">
  {% for paper in site.research %}
  <ul>
    <li><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a></li>
  </ul>
  {% else %}
  <p>TODO: No research papers have been added yet.</p>
  {% endfor %}
</div>
