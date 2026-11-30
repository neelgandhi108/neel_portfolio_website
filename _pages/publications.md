---
layout: archive
title: "Publications"
description: "9 peer-reviewed publications by Neel Gandhi across IEEE, Springer, MDPI, and CEUR-WS on federated learning, deep reinforcement learning, explainable AI, healthcare ML, and IoT security, including Best IEEE and Best Springer Paper Awards."
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">
    You can also find my articles on <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>{% if site.author.orcid %} and <a href="{{ site.author.orcid }}" target="_blank" rel="noopener noreferrer">ORCID</a>{% endif %}.
  </div>
{% endif %}

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
