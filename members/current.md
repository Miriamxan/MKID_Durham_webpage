---
layout: page
title: Our Team
subtitle: The people behind the MKID Durham Group at the Centre for Advanced Instrumentation, Durham University
permalink: /people/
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

<p class="team-intro">
The MKID Durham Group is part of the
<a href="https://www.durham.ac.uk/research/institutes-and-centres/advanced-instrumentation/">Centre for Advanced Instrumentation (CfAI)</a>.
We develop and apply <strong>Microwave Kinetic Inductance Detectors (MKIDs)</strong> for next-generation instrumentation in astronomy, microscopy and beyond.
</p>

<ul class="team-jump">
{%- for g in site.data.members.groups %}
  {%- if g.people.size > 0 %}
  <li><a href="#{{ g.id }}">{{ g.heading }}</a></li>
  {%- endif %}
{%- endfor %}
  <li><a href="{{ '/people/alumni/' | relative_url }}">Former Members</a></li>
</ul>

{% include member-group.html ids="leader,staff,postdocs,phd" %}

<div class="team-cta">
  <h2>Join us</h2>
  <p>We are always interested in hearing from motivated students and researchers.
  See <a href="{{ '/members/people/opportunities/' | relative_url }}">current opportunities</a>
  or <a href="{{ '/contact/' | relative_url }}">get in touch</a>.</p>
</div>
