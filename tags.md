---
layout: default
title: Tags
permalink: /tags/
---

# Browse by tag

{% assign sorted_tags = site.tags | sort %}
<ul>
{% for tag in sorted_tags %}
  <li><a href="#{{ tag[0] | slugify }}">{{ tag[0] | escape }}</a> ({{ tag[1].size }})</li>
{% endfor %}
</ul>

<hr>

{% for tag in sorted_tags %}
<h2 id="{{ tag[0] | slugify }}">{{ tag[0] | escape }}</h2>
<ul>
  {% for post in tag[1] %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    <small>({{ post.date | date: "%Y-%m-%d" }})</small>
  </li>
  {% endfor %}
</ul>
{% endfor %}
