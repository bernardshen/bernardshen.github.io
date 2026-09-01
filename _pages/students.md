---
layout: archive
title: "Students"
permalink: /students/
author_profile: true
---

{% for group in site.data.students %}
## {{ group.title }}

{% for s in group.students %}<div style="margin-bottom: 0.9em;">
  <strong>{% if s.url %}<a href="{{ s.url }}">{{ s.name }}</a>{% else %}{{ s.name }}{% endif %}</strong> <span style="color: gray; font-size: 0.9em;">({% if s.status %}{{ s.status }}{% else %}{{ s.start }} –{% if s.end %} {{ s.end }}{% endif %}{% endif %}{% if s.cosupervisor %} | Co-supervised with {{ s.cosupervisor }}{% endif %})</span>{% if s.next %} → {{ s.next }}{% endif %}
  {% if s.topic or s.publications %}<span style="display: block; margin-left: 1.2em; font-size: 0.95em;">{% if s.topic %}{{ s.topic }}{% endif %}{% if s.publications %}{% if s.topic %}: {% endif %}{% for p in s.publications %}<a href="{{ p.url }}">{{ p.name }}</a> ({{ p.venue }}){% unless forloop.last %}, {% endunless %}{% endfor %}{% endif %}</span>{% endif %}
</div>
{% endfor %}{% endfor %}
