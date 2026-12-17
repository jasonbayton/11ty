---
title: MANAGED DNS release notes
parent: MANAGED DNS
published: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'Version history and release notes for the BAYTON Managed DNS Android app.'
type: project-docs
tags:
    - 'Managed DNS'
    - 'bayton-projects'
layout: base.njk
eleventyNavigation:
    title: Release notes
    order: 2
---

## Release notes

These notes cover the Android companion app. For installation and configuration, see [getting started](/projects/managed-dns/support/getting-started/).

<div class="release-list">
{% set releaseNotes = collections['mdns-release-notes'] | sort(attribute='data.versionCode') | reverse %}
{% for post in releaseNotes %}

<details{% if loop.first %} open{% endif %}>
<summary><h3><a href="{{ post.url }}">{{ post.data.eleventyNavigation.title }}</a></h3> - {{ post.data.published | dateFull }}</summary>

<div class="release-content">
{{ post.templateContent | safe }}
</div>
</details>

{% endfor %}
</div>
