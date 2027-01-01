---
title: CONTACTS APP GENERATOR troubleshooting
parent: CONTACTS APP GENERATOR support
published: '2026-06-15'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: project-docs
tags: ['Contacts App Generator', 'bayton-projects']
categories: ['Contacts App Generator Troubleshooting']
layout: base.njk
eleventyNavigation:
    order: 3
    title: Troubleshooting
---

<div class="callout callout-orange">
<div class="callout-heading">Contact file requirements changed in 1.8.0</div>

This page describes version 1.8.0 and later, which reads VCF, CSV and JSON files against the standard for each. Files that work with an earlier version still work today, but that compatibility will be dropped in a future update. Please check your files against the [requirements for each format](/projects/contacts-app-generator/support/supported-configurations/#requirements-for-each-format) before then.

</div>

## Contacts do not appear

Check the generated app has contacts permission. On managed devices, grant this through policy where your EMM supports runtime-permission control.

Then confirm at least one source is enabled and valid. Built-in sources are available immediately; URL sources need the device to reach the URL from its managed network.

In a work profile deployment, contacts are written into the work profile. Personal-profile dialler, caller ID, search, and mail visibility depend on Android Enterprise cross-profile contact policy and OEM behaviour. If contacts appear inside the generated app but not in personal apps, treat that as a profile-policy question before treating it as a sync failure.

## URL sources fail to sync

Confirm the URL is reachable from the device, not just from an admin workstation. VPN, private DNS, captive portals, and certificate trust often differ between the two.

CAG uses HTTPS by default. If the source URL is `http://`, the app must have been built with **Allow plain HTTP** enabled. Android cleartext policy is baked into the app at build time; managed configuration cannot enable HTTP later for an HTTPS-only build.

URLs with embedded credentials are rejected. Use a managed network boundary or tokenised URL path instead.

If a server returns `304 Not Modified`, CAG treats the source as unchanged and keeps existing contacts for that source. That should not delete contacts.

## Sources on the local network fail on Android 17

Android 17 stops apps reaching the local network unless they've been given access. From 1.11.0 the app asks when it's opened, if one of its sources is there. Tap **Allow**, or grant `android.permission.ACCESS_LOCAL_NETWORK` from your EMM, which you'll want to do for unattended devices because a background sync can't ask. Until then, those sources fail with "Local network access has not been allowed for this app". Apps built before 1.11.0 never ask, so rebuild those with your update code.

Addresses on the internet, or reached over mobile data or a VPN, aren't affected.

## CSV imports do not map correctly

CAG detects common CSV headings, with or without spaces and punctuation. If your source uses custom column names, add a CSV mapping JSON object using CAG's canonical field names, for example:

```json
{"display_name":"Contact","phone_mobile":"Handset"}
```

Each contact needs at least one of: a name, nickname, organisation, phone number or email address. A row with none of them is skipped. Apps built before 1.8.0 also skipped rows without a display name, so rebuild the app if some contacts are missing.

If every row shares the same id, the reconciler must disambiguate them. Prefer stable unique ids in the source when possible.

## Built-in files disappear after import

`contacts_config.json` stores configuration, not uploaded file binaries. When rebuilding from an imported config, re-attach built-in VCF, CSV, or JSON files before submitting.

The same applies to a custom app icon.

## A new source doesn't appear after a rebuild

If your EMM sends a source list, a rebuild doesn't add to it. Before 1.12.0, the same went for any app that had accepted a configuration from your EMM, with or without sources. [Send the new source from your EMM](/projects/contacts-app-generator/support/supported-configurations/#rebuild-an-app-your-emm-already-configures) once devices have the updated app.

## config_json is rejected

`config_json` has to be a complete configuration. Before 1.9.0, the `contacts_config.json` supplied with a build left out settings that were turned off, so the app rejected the file if you pushed it back unchanged. Check that yours has all of these, and add any that are missing:

- `wifi_only` in `sync`
- `allow_http` in `network`
- `verbose` in `logging`
- `app_name` in `branding`

The first three are `true` or `false`. Files supplied with builds from 1.9.0 are complete. Remove the `update_code` line from any of them before pushing it. It's the last line, so take out the comma at the end of the one before it as well, or the file isn't valid JSON.

From 1.10.2, if you've written contacts directly in `config_json`, the whole of it has to be valid JSON. A comment, a missing quote or a semicolon where a comma should be is enough for the app to reject it, report `config_json_invalid` to your EMM, and carry on with the configuration it has. Run it through a JSON validator before you push it.

## Managed config does not change HTTP behaviour

`network_allow_http` is visible in managed configuration, but it can only work if the original build enabled cleartext support. If a build was created with HTTP disabled, rebuild with **Allow plain HTTP** enabled.

You can turn HTTP off without a rebuild. Set `network_allow_http` to false, or `network.allow_http` if you send `config_json`. From 1.12.0, sources with an `http://` address fail at the next sync, and contacts already on the device stay there.

The global accent colour is a flat managed-config key: use `branding_accent` with a six-digit `#rrggbb` value. Short colours like `#abc` aren't accepted here. This path was validated through Android's managed-configuration APIs in CAG 1.0.19. If an invalid value is pushed, the app rejects that configuration and carries on with the last one it accepted. If it has never accepted one, it uses the settings it was built with from 1.12.0, and doesn't sync until you fix it on anything earlier. The display options `branding_theme_mode`, `branding_list_layout`, `branding_grouping`, and `branding_avatar` are also flat keys and lock the corresponding user setting when pushed.

## Managed contacts remain after changing account name

Changing the contacts account name is a destructive rebuild of the managed account set. The current generated app is designed to remove the old app-owned account and recreate contacts under the new account on sync. If old contacts remain, check the app has contacts permission and run a manual sync.

## Sync diagnostics

The app exposes status and troubleshooting screens. For detailed logs, enable verbose logging and use:

```sh
adb logcat -s ManagedContactsSync
```

Verbose logging is noisy; disable it after diagnosis.

From 1.12.0, the **Status** tab turns red if a sync fails or the app rejects its configuration. It also says which configuration the app is using, and **Troubleshooting** has the reason it was rejected.

The Status screen is the first place to check. It shows overall health, the result for each source, when the app last tried to sync, when it last succeeded, and how many contacts it manages.

From 1.10.1, **Last successful** only moves when every enabled source syncs. If it looks old, check the list of sources for one that says:

- **Failed** - the app couldn't fetch or read it. Any contacts it already had stay on the device, and for a URL source you can see when they were last fetched.
- **Pending** - the app has no successful fetch on record for this URL. You'll see it for a new or changed source, and after updating from an earlier version. With **Wi-Fi only** on, background syncs wait for an unmetered network.

Compatible EMMs can also receive keyed app states. Those say whether the configuration was accepted, and whether role activation worked. They don't report sync results or contain any contacts.
