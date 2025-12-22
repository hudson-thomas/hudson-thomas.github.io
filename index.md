---
layout: default
title: Home
---

# Welcome to My Homelab & Learning Log

This is where I document my homelab experiences, tech experiments, and the lessons I learn along the way. When something breaks, I fix it and write about it here.

## What You'll Find Here

- **Homelab builds**
- **Debugging**
- **Tech experiments**
- **Quick references**

---

## Recent Posts

<ul>
  {% for post in site.posts %}
    <li>
      <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
      <h3>
        <a class="post-link" href="{{ post.url | relative_url }}">
          {{ post.title | escape }}
        </a>
      </h3>
      {% if post.excerpt %}
        {{ post.excerpt }}
      {% endif %}
    </li>
  {% endfor %}
</ul>
