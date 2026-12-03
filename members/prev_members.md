---
layout: page
title: Former Members
subtitle: Previous staff and research students of the MKID Durham Group
permalink: /people/alumni/
---

{%- assign alumni = site.data.members.alumni -%}
{%- if alumni and alumni.size > 0 %}
<table class="alumni-table">
  <thead>
    <tr><th>Name</th><th>Role</th><th>Years</th><th>Now</th></tr>
  </thead>
  <tbody>
  {%- for a in alumni %}
    <tr>
      <td>{% if a.link %}<a href="{{ a.link }}">{{ a.name }}</a>{% else %}{{ a.name }}{% endif %}</td>
      <td>{{ a.role }}</td>
      <td>{{ a.years }}</td>
      <td>{{ a.now }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>
{%- else %}
<p style="text-align:center">This list is being compiled. If you are a former member of the group, we would love to hear from you via our <a href="{{ '/contact/' | relative_url }}">contact page</a>.</p>
{%- endif %}

<p style="text-align:center"><a href="{{ '/people/' | relative_url }}">&larr; Back to the current team</a></p>
