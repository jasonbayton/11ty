---
title: 'Android 17 QPR3 Beta 5a - DP11.261109.008.A1'
parent: 'Android Enterprise build tracker'
published: '2026-12-14'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr3', 'aebt-beta']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR3 Beta 5a'
---

**Track:** QPR3 Beta | **Predecessor:** [QPR3 Beta 5](/android/android-enterprise-beta-tracker/a17qpr3-beta-5/) | **Milestone:** March 2027 stable

QPR3 Beta 5a is a maintenance patch with no enterprise surface changes. All differences from Beta 5 are JADX decompilation artefacts (try/catch/finally restructuring) and embedded library version bumps (gRPC, Compose, Volley, Glide, Lottie, protobuf). No new APIs, flags, restrictions, or enterprise app changes are present.

### What's changed

This is a bug-fix and stability patch. The enterprise surface - DevicePolicyManager methods, UserManager restrictions, feature flags, and enterprise-filtered apps - is identical to [Beta 5](/android/android-enterprise-beta-tracker/a17qpr3-beta-5/).

### For enterprise admins

No action required. All features and provisional flags documented in Beta 5 remain unchanged. Continue testing against the Beta 5 feature set.
