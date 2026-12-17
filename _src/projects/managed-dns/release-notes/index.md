---
title: MANAGED DNS release notes
parent: MANAGED DNS
published: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'Release notes for the BAYTON Managed DNS Android app and service.'
type: project-docs
tags:
    - 'Managed DNS'
    - 'bayton-projects'
layout: base.njk
eleventyNavigation:
    title: Release notes
    order: 2
    releaseNotesOverview: true
---

Changes to the Android app and the service are listed separately. For installation and configuration, see [getting started](/projects/managed-dns/support/getting-started/).

<div class="grid grid-column-2 grid-column-mobile-1 grid-gap-h-20 grid-gap-mobile-h-0">
<div class="grid-left">

## Android app

App updates cover device enrolment, status checks, background behaviour and EMM integration.

<div class="support-list">
  <ul>
  {% set appNotes = collections['mdns-release-notes'] | sort(attribute='data.versionCode') | reverse %}
  {% for post in appNotes %}
  {% if loop.index <= 5 %}
  <li><a href="{{ post.url | url }}">{{ post.data.eleventyNavigation.title }}</a> - {{ post.data.published | dateFull }}</li>
  {% endif %}
  {% endfor %}
  </ul>
  <p><a href="/projects/managed-dns/release-notes/app/">View all Android app release notes</a></p>
</div>

</div>
<div class="grid-right">

## Service

Service updates cover filtering, the Dashboard, sign-up and reliability. Dates shown here are server software release dates.

<div class="support-list">
  <ul>
  {% set serviceNotes = collections['mdns-service-release-notes'] | sort(attribute='data.releaseOrder') | reverse %}
  {% for post in serviceNotes %}
  {% if loop.index <= 5 %}
  <li><a href="{{ post.url | url }}">{{ post.data.eleventyNavigation.title }}</a> - server released {{ post.data.published | dateFull }}</li>
  {% endif %}
  {% endfor %}
  </ul>
  <p><a href="/projects/managed-dns/release-notes/service/">View all service release notes</a></p>
</div>

</div>
</div>
