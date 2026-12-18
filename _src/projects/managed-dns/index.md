---
title: MANAGED DNS
parent: Projects
titleimage: '/img/bayton_logos/managed_dns_hero.svg'
date: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'DNS filtering for fully managed Android estates, configured through your EMM and enforced through Android Private DNS.'
type: page
layout: project.njk
---

**MANAGED DNS provides DNS filtering for fully managed Android estates, with policy configured through your existing EMM.**

## What does MANAGED DNS do?

MANAGED DNS lets organisations control which domain names their managed Android devices can resolve. Devices connect to the BAYTON resolver using Android Private DNS, with DNS lookups encrypted over DNS-over-TLS.

You deploy the companion app, give it its managed configuration, and set Private DNS through your EMM. Different groups of devices can use different filtering profiles, so staff handsets and customer-facing kiosks can each have the policy they need.

The app provides:

- **Allowlist and blocklist policies**, with domain rules and exceptions supplied through managed configuration.
- **Shared profiles** for devices that should receive the same filtering policy.
- **On-device status**, showing whether filtering has been confirmed on the current network.
- **Details for IT**, including the Private DNS configuration, policy status, device ID and last report.
- **EMM feedback** through keyed app states, where your EMM supports them.

## How does it work?

Your organisation signs up for a tenant and receives an enrolment key. You supply that key and a profile hostname to the app through [managed configuration](/android/what-are-managed-configurations/). The app enrols each device and reports its requested policy to the service.

The service selects the effective policy for each profile using its consensus settings. Android Private DNS then sends system DNS lookups to that profile's resolver hostname, where filtering takes place. The app checks the resolver and reports what it observes.

Day-to-day filtering policy stays in your EMM. The [Dashboard](https://app.dns.mobile.management/dashboard) handles tenant administration, including viewing devices and profiles, revoking or blocking devices, and rotating credentials.

## Requirements and scope

MANAGED DNS needs **fully managed Android devices running Android 10 or later**, an EMM that can deliver managed configuration and set specified-host Private DNS, and a network that permits DNS-over-TLS on TCP 853. Specified-host Private DNS isn't supported for work profiles.

<div class="callout callout-blue">
<div class="callout-heading">System DNS filtering</div>

Filtering covers applications that use Android's system resolver. Apps using their own DNS service, direct IP connections or previously cached answers can bypass it. The app's **Protected** status confirms filtering through the system resolver on the current network.

</div>

<div class="callout callout-orange">
<div class="callout-heading">Pilot the deployment and recovery</div>

Strict Private DNS can leave a device without working DNS if it cannot reach the resolver. That can also prevent it reaching your EMM for a recovery policy. Enrol the app before applying Private DNS, start with a small pilot group, and test recovery before deploying across the estate.

</div>

## Get started

[Create your organisation's tenant](https://app.dns.mobile.management/signup/), then follow the [getting-started guide](/projects/managed-dns/support/getting-started/) to configure the app and Private DNS through your EMM.

The companion app is available on Google Play. In your EMM's managed Google Play catalogue, search for **BAYTON MANAGED DNS** or the package name `org.bayton.manageddns`.

<a href="https://play.google.com/store/apps/details?id=org.bayton.manageddns" aria-label="Get BAYTON Managed DNS on Google Play">{% include "_src/_includes/_assets/img/site_media/get_it_on_google.svg" %}</a>

## Help & support

The [support pages](/projects/managed-dns/support/) cover sign-up, deployment, configuration and checking device status. The [release notes](/projects/managed-dns/release-notes/) cover the Android app and the service.

If you need help planning a deployment or investigating a device, [get in touch](/contact/). Include your EMM, Android version and the information shown under **Details for IT**. Please leave the enrolment key and management code out of the request.
