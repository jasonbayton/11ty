---
title: MANAGED DNS Android app release notes
parent: MANAGED DNS release notes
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
    title: Android app
    order: 0
    releaseNotesGroup: true
---

## Android app release notes

These notes cover the Android companion app. Changes to filtering and the Dashboard are covered in the [service release notes](/projects/managed-dns/release-notes/service/).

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
