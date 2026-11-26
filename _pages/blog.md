---
layout: default
permalink: /blog/
title: Blog
nav: true
nav_order: 3
# This page lists the posts in _posts/, newest first, under the year they were
# written in. For each post it shows the first of its `categories`, its `title`,
# its `author` and its `description`. The styles are in _sass/_blog.scss.
container_class: container-blog
google_fonts: "https://fonts.googleapis.com/css2?family=Architects+Daughter&display=swap"
---

{% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% capture site_author %}{{ site.first_name }} {{ site.last_name }}{% endcapture %}

<div class="blog-page">
  <div class="container blog-column">
    {% for year in posts_by_year %}
      <div class="blog-row {% if forloop.first %}blog-masthead{% else %}blog-year-break{% endif %}">
        {% if forloop.first %}
          <h1 class="post-title blog-title">{{ page.title }}</h1>
        {% endif %}
        <div class="blog-gutter blog-year">
          <span class="blog-year-label">
            {{- year.name -}}
            <svg aria-hidden="true" viewBox="0 0 120 52" preserveAspectRatio="none"><path d="M 14 30 C 10 14, 44 5, 72 6 C 100 7, 114 18, 110 30 C 106 44, 70 49, 42 46 C 20 44, 8 36, 16 22 C 22 12, 44 7, 64 7"></path></svg>
          </span>
        </div>
      </div>
      <div class="blog-posts">
        {% for post in year.items %}
          {% assign minutes = post.content | number_of_words | divided_by: 200 | plus: 1 %}
          <article class="blog-row blog-post">
            <div class="blog-gutter">
              <time class="blog-date" datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: '%-d %b' }}</time>
              <span class="blog-read-time">{{ minutes }} min read</span>
            </div>
            <div class="blog-post-body">
              {% if post.categories.first %}
                <div class="blog-kicker">{{ post.categories.first }}</div>
              {% endif %}
              <h2 class="blog-post-title">
                <a href="{{ post.url | relative_url }}"><span class="blog-hl">{{ post.title | smartify }}</span></a>
              </h2>
              <p class="blog-author">{{ post.author | default: site_author }}</p>
              {% if post.description %}
                <p class="blog-description">{{ post.description | smartify }}</p>
              {% endif %}
              <a class="blog-more" href="{{ post.url | relative_url }}" aria-label="Read the post: {{ post.title | escape }}">Read the post →</a>
            </div>
          </article>
        {% endfor %}
      </div>
    {% endfor %}
  </div>
</div>
