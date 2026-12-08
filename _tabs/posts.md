---
layout: page
title: Posts
icon: fas fa-stream
order: 1
permalink: /posts/
---

<!-- pin: true 글을 맨 위에 고정 -->
{% assign pinned_posts = site.posts | where: 'pin', true %}
{% assign normal_posts = site.posts | where_exp: 'item', 'item.pin != true' %}
{% assign ordered_posts = pinned_posts | concat: normal_posts %}

<div id="post-list" class="flex-grow-1 px-xl-1">
{% for post in ordered_posts %}
  <article class="card profile-box mb-4">
    <div class="card-body">
      <h1 class="card-title my-2">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h1>
      <div class="post-meta text-muted small my-2">
        {% if post.pin %}
          <span class="me-3">
            <i class="fas fa-thumbtack fa-fw me-1"></i>
            Pinned
          </span>
        {% endif %}
        <span>
          <i class="far fa-calendar fa-fw me-1"></i>
          {{ post.date | date: "%Y-%m-%d" }}
        </span>
        {% if post.categories.size > 0 %}
          <span class="ms-3">
            <i class="far fa-folder fa-fw me-1"></i>
            {{ post.categories | join: ', ' }}
          </span>
        {% endif %}
      </div>
      <div class="card-text content mt-3">
        {% assign preview = post.excerpt | strip_html | strip %}
        {% if preview == '' %}
          {% assign preview = post.content | strip_html | strip %}
        {% endif %}
        <p>{{ preview | truncate: 150 }}</p>
      </div>
    </div>
  </article>
{% endfor %}
</div>
