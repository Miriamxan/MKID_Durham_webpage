---
layout: page
title: News
permalink: /news/
description: "News from the MKID Durham Group at the Centre for Advanced Instrumentation, Durham University."
---

<div class="news-list">
{%- for post in site.posts %}
  <a class="news-card" href="{{ post.url | relative_url }}">
    {%- if post.thumbnail-img %}
    <img src="{{ post.thumbnail-img | relative_url }}" alt="" loading="lazy">
    {%- endif %}
    <div class="news-card-body">
      <span class="news-date">{{ post.date | date: "%-d %B %Y" }}</span>
      <h2>{{ post.title }}</h2>
      {%- if post.subtitle %}<p>{{ post.subtitle }}</p>{% endif %}
    </div>
  </a>
{%- endfor %}
</div>

<p class="news-follow">For shorter updates, follow us on <a href="https://bsky.app/profile/mkidgroup.bsky.social">Bluesky</a>.</p>
