---
layout: default
---

# J. Wesley Borden

Wesley Borden's personal website, hosted on GitHub Pages.

## Posts

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}), {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
