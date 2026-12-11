---
layout: page
title: Our Team
permalink: /people/
description: "Members of the MKID Durham Group at the Centre for Advanced Instrumentation, Durham University."
---

{%- comment -%}
  To show a group photo, upload it as /assets/img/team/group-photo.jpg
  and it will appear here automatically.
{%- endcomment -%}
{%- assign group_photo = site.static_files | where: "path", "/assets/img/team/group-photo.jpg" | first -%}
{%- if group_photo %}
<figure class="team-photo">
  <img src="{{ group_photo.path | relative_url }}" alt="The MKID Durham Group">
  <figcaption>The MKID Durham Group</figcaption>
</figure>
{%- endif %}

<ul class="team-jump">
{%- for g in site.data.members.groups %}
  {%- if g.people.size > 0 %}
  <li><a href="#{{ g.id }}">{{ g.heading }}</a></li>
  {%- endif %}
{%- endfor %}
  <li><a href="{{ '/people/alumni/' | relative_url }}">Former Members</a></li>
</ul>

{% include member-group.html ids="leader,staff,postdocs,phd" %}

<p class="team-join"><a class="home-btn home-btn--primary" href="{{ '/contact/' | relative_url }}">Join us</a></p>
