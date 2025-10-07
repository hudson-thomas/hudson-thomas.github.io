---
layout: page
title: All Posts
permalink: /posts/
---

{% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

{% for year in postsByYear %}
## {{ year.name }}

{% assign postsByMonth = year.items | group_by_exp: "post", "post.date | date: '%B'" %}
{% for month in postsByMonth %}
### {{ month.name }}

<ul>
{% for post in month.items %}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %-d" }}</span> -
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
  </li>
{% endfor %}
</ul>

{% endfor %}
{% endfor %}
