---
layout: home 
permalink: / 
title: Sam Osborne - Theatre, Dance, Immersive Events
links: 
    - link: 'Lighting Designer'
      title: Lighting Designer
    - link: 'Associate'
      title: Associate LD
    - link: 'Lighting Programmer'
      title: Lighting Programmer 
    - link: 'Relighter'
      title: Touring Relighter 
    - link: 'Show Control Programmer'
      title: Immersive Show Control Programmer
---

**Sam Osborne**

<div class="d-flex flex-column">
{% for pagelink in page.links %}
<a href="{{ pagelink.link | datapage_url: '' }}" class="link-role-title-home">{{ pagelink.title }}</a>
{% endfor %}
</div>