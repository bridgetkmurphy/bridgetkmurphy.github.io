---
layout: default
title: Blog
permalink: /blog/
---
<section class="page-heading">
  <p class="eyebrow">FIELD NOTES · PLANT PHYSIOLOGY · ACADEMIC LIFE</p>
  <h1>Blog</h1>
  <p class="section-intro">Research updates, plant physiology, methods, and notes from an early career researcher.</p>
</section>
<section class="blog-list">
  {% assign posts = site.posts %}
  {% if posts.size > 0 %}
    {% for post in posts %}
      <article class="blog-card">
        {% if post.image %}<a href="{{ post.url | relative_url }}"><img src="{{ post.image | relative_url }}" alt="{{ post.image_alt | default: post.title | escape }}"></a>{% endif %}
        <div class="blog-card-content">
          <p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}{% if post.categories.size > 0 %} · {{ post.categories | join: ", " | replace: "-", " " }}{% endif %}</p>
          <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
          <p>{{ post.excerpt | strip_html | truncate: 240 }}</p>
          <a class="text-link" href="{{ post.url | relative_url }}">Read more →</a>
        </div>
      </article>
    {% endfor %}
  {% else %}
    <div class="empty-blog">
      <h2>More soon.</h2>
      <p>I'll be sharing research updates, explanations of plant physiology, methods, and occasional notes from academic life here.</p>
    </div>
  {% endif %}
</section>
