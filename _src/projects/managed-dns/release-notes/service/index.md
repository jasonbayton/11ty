---
title: MANAGED DNS service release notes
parent: MANAGED DNS release notes
published: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'Customer-facing changes to BAYTON Managed DNS filtering, Dashboard, sign-up and service reliability.'
type: project-docs
tags:
    - 'Managed DNS'
    - 'bayton-projects'
layout: base.njk
eleventyNavigation:
    title: Service
    order: 1
    releaseNotesGroup: true
---

## Service release notes

These notes summarise server changes that affect organisations using Managed DNS. Dates identify server software releases, including releases from before the hosted service launched. They do not describe when a particular hosted instance was upgraded.

Packaging-only updates and changes confined to operator logging are omitted. Android app updates have their [own release notes](/projects/managed-dns/release-notes/app/).

<div class="release-list">
{% set releaseNotes = collections['mdns-service-release-notes'] | sort(attribute='data.releaseOrder') | reverse %}
{% for post in releaseNotes %}

<details{% if loop.first %} open{% endif %}>
<summary><h3><a href="{{ post.url }}">{{ post.data.eleventyNavigation.title }}</a></h3> - server released {{ post.data.published | dateFull }}</summary>

<div class="release-content">
{{ post.templateContent | safe }}
</div>
</details>

{% endfor %}
</div>
