---
title: MANAGED DNS support
parent: MANAGED DNS
published: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'Deployment and configuration guidance for BAYTON Managed DNS on Android Enterprise devices.'
type: project-docs
tags:
    - 'Managed DNS'
    - 'bayton-projects'
layout: base.njk
eleventyNavigation:
    title: Support
    order: 1
---

<div class="grid grid-column-2 grid-column-mobile-1 grid-gap-h-20 grid-gap-mobile-h-0">
<div class="grid-left">

## Getting started

Sign up for a tenant, configure the companion app through your EMM, then deploy strict Private DNS. The guide covers policy settings, pilot deployment, device status and filtering limitations.

<div class="support-list">
  <ul>
  {% for post in collections['Managed DNS'] %}
  {% for category in post.data.categories %}
  {% if category == 'Managed DNS Setup' %}
  <li><a href="{{ post.url | url }}">{{ post.data.eleventyNavigation.title }}</a></li>
  {% endif %}
  {% endfor %}
  {% endfor %}
  </ul>
</div>

## Contact

If you need help, [get in touch](/contact/) with your EMM, Android version and the information under **Details for IT**. Keep the enrolment key and management code out of the request.

</div>
<div class="grid-right">

## Release notes

### Android app

<div class="support-list">
  <ul>
  {% set releaseNotes = collections['mdns-release-notes'] | sort(attribute='data.versionCode') | reverse %}
  {% for post in releaseNotes %}
  {% if loop.index <= 3 %}
  <li><a href="{{ post.url | url }}">{{ post.data.eleventyNavigation.title }}</a> - {{ post.data.published | dateFull }}</li>
  {% endif %}
  {% endfor %}
  </ul>

  <p><a href="/projects/managed-dns/release-notes/app/">View all Android app release notes</a></p>
</div>

### Service

<div class="support-list">
  <ul>
  {% set serviceNotes = collections['mdns-service-release-notes'] | sort(attribute='data.releaseOrder') | reverse %}
  {% for post in serviceNotes %}
  {% if loop.index <= 3 %}
  <li><a href="{{ post.url | url }}">{{ post.data.eleventyNavigation.title }}</a> - server released {{ post.data.published | dateFull }}</li>
  {% endif %}
  {% endfor %}
  </ul>
  <p><a href="/projects/managed-dns/release-notes/service/">View all service release notes</a></p>
</div>

</div>
</div>
