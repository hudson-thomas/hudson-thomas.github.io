---
layout: default
title: Home
---

# Welcome to My Tech Tips Blog

This is where I share useful tips, tricks, and solutions I've discovered while working with various technologies. Whether it's a quick command-line hack, a configuration workaround, or a lesson learned the hard way, I document it here.

## What You'll Find Here

- **Linux/Windows tips** - Shell commands, system administration tricks
- **Development workflows** - Tools and techniques that boost productivity  
- **Problem solutions** - Fixes for issues I've encountered
- **Quick references** - Cheat sheets and handy snippets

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