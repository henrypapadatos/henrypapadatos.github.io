---
layout: default
title: Media
permalink: /media/
nav: true
nav_order: 4
# The articles, logos and podcasts on this page are listed in _data/media.yml:
# that is the file to edit to add one. The styles are in _sass/_media.scss.
container_class: container-media
google_fonts: "https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300..700&family=Newsreader:opsz,wght@6..72,300..500&display=swap"
---

{% assign media = site.data.media %}

<div class="media-page">
  <div class="media-masthead">
    <h1>{{ page.title }}</h1>
  </div>
  <section id="written" class="media-opeds" aria-labelledby="written-h">
    <h2 id="written-h" class="media-heading">My op-eds</h2>
    <div class="media-opeds-grid">
      {% for item in media.opeds %}
        <article class="media-oped">
          {% include media/meta.liquid item=item %}
          <h3 class="media-oped-title">
            <a href="{{ item.url }}" target="_blank" rel="noopener"><span class="media-hl">{{ item.title }}</span></a>
          </h3>
          <p class="media-oped-summary">{{ item.summary }}</p>
          <p class="media-oped-byline">By {{ item.byline }}</p>
        </article>
      {% endfor %}
    </div>
  </section>
  <div class="media-lower">
    <div class="media-lower-row">
      <div class="media-lower-main">
        <section id="featured" aria-labelledby="featured-h">
          <h2 id="featured-h" class="media-heading">Work featured in</h2>
          {% include media/list.liquid items=media.featured %}
        </section>
        <section id="quoted" aria-labelledby="quoted-h">
          <h2 id="quoted-h" class="media-heading">Quoted in</h2>
          {% include media/list.liquid items=media.quoted %}
        </section>
      </div>
      <aside id="on-air" class="media-onair" aria-labelledby="on-air-h">
        <h2 id="on-air-h" class="media-heading">On air</h2>
        <div class="media-onair-grid">
          {% for item in media.on_air %}
            <article class="media-entry">
              <a href="{{ item.url }}" target="_blank" rel="noopener">
                <div class="media-cover">
                  <img src="{{ item.image | prepend: '/assets/img/media/' | relative_url }}" alt="" loading="lazy">
                  {% if item.caption %}
                    <div class="media-cover-caption" {% if item.lang %}lang="{{ item.lang }}"{% endif %}>
                      <span class="media-cover-kicker">{{ item.caption.kicker }}</span>
                      <span class="media-cover-title">{{ item.caption.title }}</span>
                    </div>
                  {% endif %}
                </div>
                <div class="media-kicker">
                  {{ item.kind }}
                  {%- if item.lang %} · In {{ media.languages[item.lang] }}{% endif %}
                </div>
                <h3 class="media-entry-title media-hl" {% if item.lang %}lang="{{ item.lang }}"{% endif %}>{{ item.title }}</h3>
              </a>
            </article>
          {% endfor %}
        </div>
      </aside>
    </div>
  </div>
</div>
