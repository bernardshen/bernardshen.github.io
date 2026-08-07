---
layout: archive
title: "Students"
permalink: /students/
author_profile: true
---

{% for group in site.data.students %}
## {{ group.title }}
{% for s in group.students %}- **{{ s.name }}** <span style="color: gray;">({% if s.status %}{{ s.status }}{% else %}{{ s.start }} –{% if s.end %} {{ s.end }}{% endif %}{% endif %}{% if s.cosupervisor %} &#124; Co-supervised with {{ s.cosupervisor }}{% endif %})</span>
{% if s.topic %}  - <span style="color: rgba(0, 102, 204, 0.72);"><em>Research Topic:</em></span> {{ s.topic }}
{% endif %}{% if s.publications %}  - <span style="color: rgba(128, 82, 180, 0.85);"><em>Publications:</em></span> {% for p in s.publications %}[{{ p.name }}]({{ p.url }}) ({{ p.venue }}){% unless forloop.last %}, {% endunless %}{% endfor %}
{% endif %}{% if s.next %}  - <span style="color: rgba(46, 139, 87, 0.85);"><em>Next:</em></span> {{ s.next }}
{% endif %}{% endfor %}{% endfor %}
