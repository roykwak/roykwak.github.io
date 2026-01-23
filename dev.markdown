---
layout: page
title: 개발 기록
permalink: /dev/
---

최근 개발 기록을 모았습니다.

<ul class="post-list">
  {% for post in site.categories.dev %}
    <li>
      <span class="post-meta">{{ post.date | date: "%Y.%m.%d" }}</span>
      <h3>
        <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      </h3>
      <p>{{ post.excerpt | strip_html | truncate: 120 }}</p>
    </li>
  {% endfor %}
</ul>
