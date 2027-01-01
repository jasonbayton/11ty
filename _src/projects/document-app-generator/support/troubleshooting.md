---
title: DOCUMENT APP GENERATOR troubleshooting
parent: DOCUMENT APP GENERATOR support
published: '2026-06-15'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: project-docs
tags: ['Document App Generator', 'bayton-projects']
categories: ['Document App Generator Troubleshooting']
layout: base.njk
eleventyNavigation:
    order: 3
    title: Troubleshooting
---

## Documents do not appear

Confirm at least one source is enabled. Built-in documents are copied from APK assets into private app storage; URL documents need a successful sync before they appear offline.

If folders are configured, remember folder membership is set on each document. Empty folders are hidden.

Removing a source from configuration removes its stored document on the next reconciliation. Disabled sources are ignored.

## URL documents fail to sync

Confirm the URL is reachable from the device. VPN, private DNS, captive portals, and certificate trust often differ from an admin workstation.

DAG uses HTTPS by default. If the source URL is `http://`, the app must have been built with **Allow plain HTTP** enabled. Android cleartext policy is baked into the app at build time; managed configuration cannot enable HTTP later for an HTTPS-only build.

URLs with embedded credentials are rejected. Use a managed network boundary or tokenised URL path instead.

## Documents on the local network fail on Android 17

Android 17 stops apps reaching the local network unless they've been given access. From 1.11.0 the app asks when it's opened, if one of its documents is there. Tap **Allow**, or grant `android.permission.ACCESS_LOCAL_NETWORK` from your EMM, which you'll want to do for unattended devices because a background sync can't ask. Until then, those documents fail with "Local network access has not been allowed for this app". Apps built before 1.11.0 never ask, so rebuild those with your update code.

Addresses on the internet, or reached over mobile data or a VPN, aren't affected.

## A document opens with the wrong viewer or fails validation

DAG derives the document type from the uploaded file or URL extension where possible. Extensionless URL sources are resolved at fetch time from the server `Content-Type`, then by file sniffing where supported.

Supported formats include PDF, EPUB, MP4, WebM, PNG, JPEG, WebP, GIF, BMP, HEIC, HEIF, plain text, markdown, HTML, JSON, XML, CSV, and common source-code files.

## HEIC or HEIF files do not render

HEIC and HEIF support depends on the device's HEVC decoder. DAG accepts and stores the files, but rendering is best-effort on devices that provide the codec.

## Large documents fail

Documents built into the app share a limit of 90 MB between them. Put anything bigger behind a URL, where a video can be up to 2 GiB and a PDF or EPUB up to 150 MiB. Other types are capped at 32 MiB because their viewers read the content into memory.

For URL documents, confirm the server supports stable delivery and does not return an HTML error page with a document-like URL.

Large URL downloads stream to disk. Interrupted downloads can resume only when the server provides a validator such as ETag or Last-Modified and the validator still matches the partial download.

## Built-in files disappear after import

`docs_config.json` stores configuration, not uploaded file binaries. When rebuilding from an imported config, re-attach built-in document files before submitting.

The same applies to a custom app icon.

## Sync diagnostics

The **Status** tab shows sync health, and has a button to sync by hand. Compatible EMMs can also receive keyed app-state feedback for sync and configuration status.

From 1.12.0, the **Status** tab turns red if a sync fails or the app rejects its configuration. It also says which configuration the app is using, and **Diagnostics** has the reason it was rejected.

For detailed logs, use:

```sh
adb logcat -s ManagedDocsSync
```

The app also reports PII-free sync and configuration status through keyed app states where the EMM supports Android app feedback.

## Managed config does not change HTTP behaviour

`network_allow_http` is visible in managed configuration, but it can only work if the original build enabled cleartext support. If a build was created with HTTP disabled, rebuild with **Allow plain HTTP** enabled.

You can turn HTTP off without a rebuild. Set `network_allow_http` to false, or `network.allow_http` if you send `config_json`. From 1.12.0, sources with an `http://` address fail at the next sync, and documents already on the device stay there.

## A folder exists in config but is not visible

Folders are navigation metadata. A folder appears only when at least one enabled document references that folder id. There is no folder-side membership list in the generated app.
