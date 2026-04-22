---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

<p style="font-size: 0.95em; color: #555;">* corresponding author</p>

<h2>Preprints</h2>

{% assign preprints = site.publications | where_exp: "item", "item.preprint == true" | sort: "date" | reverse %}
{% if preprints.size > 0 %}
<ul style="padding-left: 0;">
{% for post in preprints %}
  {% include publication.html %}
{% endfor %}
</ul>
{% else %}
<p style="color: #888; font-style: italic;">No preprints at this time.</p>
{% endif %}

<h2>Conference and Journal Papers</h2>

{% assign papers = site.publications | where_exp: "item", "item.preprint != true" | sort: "date" | reverse %}
<ul style="padding-left: 0;">
{% for post in papers %}
  {% include publication.html %}
{% endfor %}
</ul>
