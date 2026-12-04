---
layout: page
title: Publications
subtitle: MKID-related journal articles, conference papers and theses by members of the group
permalink: /publications/
---

{%- assign pubs = site.data.publications | sort: "year" | reverse -%}
{%- assign n_journal = pubs | where: "type", "journal" | size -%}
{%- assign n_conf = pubs | where: "type", "conference" | size -%}
{%- assign n_thesis = pubs | where: "type", "thesis" | size -%}

<div class="pub-filters" role="group" aria-label="Filter publications">
  <button type="button" class="pub-filter is-active" data-filter="all">All <span>{{ pubs.size }}</span></button>
  <button type="button" class="pub-filter" data-filter="journal">Journal articles <span>{{ n_journal }}</span></button>
  <button type="button" class="pub-filter" data-filter="conference">Conference papers <span>{{ n_conf }}</span></button>
  <button type="button" class="pub-filter" data-filter="thesis">PhD theses <span>{{ n_thesis }}</span></button>
</div>

<p class="pub-note">Group members are shown in <b>bold</b>.</p>

{%- assign by_year = pubs | group_by: "year" -%}
{%- for y in by_year %}
<section class="pub-year" data-year="{{ y.name }}">
  <h2 class="pub-year-heading">{{ y.name }}</h2>
  <ol class="pub-list">
  {%- for p in y.items %}
    {%- if p.doi -%}
      {%- capture link -%}https://doi.org/{{ p.doi }}{%- endcapture -%}
    {%- elsif p.url -%}
      {%- assign link = p.url -%}
    {%- else -%}
      {%- capture link -%}https://scholar.google.com/scholar?q=%22{{ p.title | url_encode }}%22{%- endcapture -%}
    {%- endif %}
    <li class="pub-item" data-type="{{ p.type }}">
      <span class="pub-badge pub-badge--{{ p.type }}">{% case p.type %}{% when "journal" %}Journal{% when "conference" %}Conference{% when "thesis" %}Thesis{% endcase %}</span>
      <div class="pub-body">
        <a class="pub-title" href="{{ link }}">{{ p.title }}</a>
        <div class="pub-authors">{{ p.authors }}</div>
        <div class="pub-venue">{% if p.venue %}<em>{{ p.venue }}</em> &middot; {% endif %}{{ p.year }}{% if p.doi %} &middot; <a href="https://doi.org/{{ p.doi }}">doi:{{ p.doi }}</a>{% endif %}</div>
      </div>
    </li>
  {%- endfor %}
  </ol>
</section>
{%- endfor %}

<p class="pub-note">For a complete and up-to-date list, see Prof. Kieran O'Brien's <a href="https://scholar.google.com/citations?user=iHJKYjIAAAAJ&hl=en">Google Scholar profile</a>.</p>

<script>
(function () {
  var buttons = document.querySelectorAll('.pub-filter');
  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      var f = btn.getAttribute('data-filter');
      buttons.forEach(function (b) { b.classList.toggle('is-active', b === btn); });
      document.querySelectorAll('.pub-item').forEach(function (li) {
        li.style.display = (f === 'all' || li.getAttribute('data-type') === f) ? '' : 'none';
      });
      document.querySelectorAll('.pub-year').forEach(function (sec) {
        var visible = Array.prototype.some.call(sec.querySelectorAll('.pub-item'), function (li) { return li.style.display !== 'none'; });
        sec.style.display = visible ? '' : 'none';
      });
    });
  });
})();
</script>
