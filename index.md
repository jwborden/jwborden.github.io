---
layout: default
---

# Supercalifragilistic

A place for notes and projects.

## Posts

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}), {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
