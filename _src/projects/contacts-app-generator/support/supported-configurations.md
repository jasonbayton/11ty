---
title: CONTACTS APP GENERATOR configurations
parent: CONTACTS APP GENERATOR support
published: '2026-06-15'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: project-docs
tags: ['Contacts App Generator', 'bayton-projects']
categories: ['Contacts App Generator Configuration']
layout: base.njk
eleventyNavigation:
    order: 2
    title: Supported configurations
---

<div class="callout callout-orange">
<div class="callout-heading">Default behaviour heads-up</div>

The generated app writes contacts under an app-owned Android account using Android's Contacts Provider. It does not host contacts. Built-in files are embedded into the APK; URL source definitions are bundled into the app config and fetched by the generated app at runtime.

</div>

<div class="callout callout-orange">
<div class="callout-heading">Contact file requirements changed in 1.8.0</div>

This page describes version 1.8.0 and later, which reads VCF, CSV and JSON files against the standard for each. Files that work with an earlier version still work today, but that compatibility will be dropped in a future update. Please check your files against the [requirements for each format](#requirements-for-each-format) before then.

</div>

## Identity and appearance

| Field | Description | Values / default |
|-------|-------------|------------------|
| App name | Android app label | Required |
| App icon | Launcher icon | Optional. PNG or JPEG, up to 5 MiB and 4,096 x 4,096 pixels |
| Theme colour | Splash/system-bar colour | `#ffffff` |
| Accent colour | In-app list tint | `#E8552B` |
| List layout | Contact list density | `cards` or `dense`; default `cards` |
| Grouping | Contact grouping | `source` or `A-Z`; default `source` |
| Avatar style | Contact avatar rendering | `monogram`, `photo`, or `icon`; default `monogram` |
| Theme mode | Initial app theme | `light`, `dark`, or `auto`; default `auto` |

Photo avatars come from images embedded in VCF or JSContact sources. The app doesn't download photo URLs, and CSV files and CAG's own JSON format can't hold an image.

List layout, grouping, avatar style, and theme mode follow a three-layer display preference model: an EMM-pushed `branding_*` value locks the option, otherwise the user's in-app choice wins, otherwise the baked build default is used. Accent colour is EMM-configurable with the flat `branding_accent` key, and can also be changed through full `config_json`.

## Sources

Each source is one contact file. CAG supports:

- Built-in VCF, CSV, or JSON files embedded into the APK.
- URL-backed VCF, CSV, or JSON sources fetched at runtime.
- From 1.9.0, [JSON sent by your EMM](#send-contacts-from-your-emm) in managed configuration.

| Field | Description | Notes |
|-------|-------------|-------|
| Source name | Admin-visible source label | Required, unique |
| Type | Built-in file or URL source | Built-in sources need an uploaded file; URL sources need a URL |
| Format | Contact file format | `vcf`, `csv`, or `json` |
| URL | Runtime source URL | HTTPS unless HTTP was enabled at build time. A URL on the local network needs [local network access](/projects/contacts-app-generator/support/troubleshooting/#sources-on-the-local-network-fail-on-android-17) on Android 17 and later |
| Source enabled | Whether the source participates in sync | Default true |
| Source accent | Optional per-source tint | Inherits global accent when empty. A [built-in file picked by name](#use-a-builtin-file-from-your-emm) keeps its accent from the build |
| CSV mapping | JSON object mapping CAG fields to CSV headers | Optional |

### What each contact needs

Each contact needs at least one of: a name, nickname, organisation, phone number or email address. It is listed under the first of those it has, in that order, whichever format you use. A contact with none of them is skipped, and the check that runs when you attach a built-in file tells you how many.

### Requirements for each format

| Format | Standard | What your file needs |
|--------|----------|----------------------|
| VCF | vCard [3.0](https://www.rfc-editor.org/rfc/rfc2426.html) or [4.0](https://www.rfc-editor.org/rfc/rfc6350.html) | `BEGIN:VCARD`, `VERSION`, `FN` and `END:VCARD` for every contact. vCard 3.0 also needs `N` |
| CSV | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html) | A header row, then one contact per row, with commas between columns. Put double quotes around any value containing a comma, a double quote or a line break. Save it as UTF-8 |
| JSON | [JSContact](https://www.rfc-editor.org/rfc/rfc9553.html), or CAG's own format | For JSContact, `@type`, `version` and `uid` for every contact. For CAG's own format, follow the JSON sample below |

Give every contact a stable, unique ID as well: `UID` in a vCard, an `id` column in a CSV, `id` in CAG's JSON format or `uid` in JSContact.

CAG is more forgiving than this today. A vCard with no `FN` is still read, for example, if it has something else to be listed under. That will change in a future update.

JSON has one exception, and it's staying. JSContact allows a contact with no name at all, but Android needs something to show in the list, so every contact still has to meet [the rule above](#what-each-contact-needs).

Download a starter file, edit it, and use it as your source:

- [CSV sample](https://gen.bayton.org/contacts/samples/contacts-sample.csv)
- [JSON sample](https://gen.bayton.org/contacts/samples/contacts-sample.json)
- [JSContact sample](https://gen.bayton.org/contacts/samples/contacts-sample-jscontact.json)

### CSV columns

Common CSV headings are detected automatically, including `First Name`, `E-mail Address`, `Mobile Phone` and the numbered phone and email columns used by Google Contacts. Use a CSV mapping only for unusual headings, for example:

```json
{"display_name":"Contact","phone_mobile":"Handset"}
```

Built-in files are validated before build and are embedded under `assets/contacts/`. The exported `contacts_config.json` stores their asset path and metadata, not the binary file, so built-in files must be re-attached when rebuilding from an imported config.

## Behaviour and network

| Field | Description | Values / default |
|-------|-------------|------------------|
| Contacts account name | Android account holding managed contacts | Required |
| Sync interval | Background refresh cadence | Minimum 15 minutes; default 60 |
| Sync on config change | Best-effort sync after EMM config changes | Default true |
| Sync on network available | Best-effort catch-up sync when connectivity returns | Default true |
| Wi-Fi only | Wait for an unmetered network before downloading in the background | Default false |
| Remove missing contacts | Remove contacts no longer present in source | Default true |
| Fetch timeout | URL fetch timeout | Default 30 seconds |
| Allow plain HTTP | Permit `http://` sources | Default false; build-time network-security setting |
| Verbose logging | Extra sync logging | Default false |

The generated app syncs with Android WorkManager and also re-checks config on resume. If your EMM sends something the app can't accept, it keeps the last configuration it did accept and reports the problem to the EMM. From 1.12.0, if it has never accepted one, it uses the settings it was built with. Earlier versions stop syncing until you fix it, and so can a device that updates to 1.12.0 while its configuration is being rejected.

## Managed configuration

Generated apps read baked defaults first, then Android managed configuration. If `config_json` is set, it is the full override. A blank one is rejected, so leave the setting out altogether if you aren't using it. Without it, structured keys are applied over the configuration the app was built with. Stop sending a key and the app goes back to the built-in value at its next sync. Before 1.12.0, it kept the last configuration it accepted, so taking a key out did nothing. From 1.9.1 the settings start with the values you built the app with. The main keys are:

| Key | Description |
|-----|-------------|
| `config_json` | Full `contacts_config.json` override |
| `account_name` | Contacts account name |
| `sources` | Bundle array replacing source list |
| `sync_interval_minutes`, `sync_on_config_change`, `sync_on_network_available`, `sync_wifi_only` | Sync policy |
| `contacts_delete_missing` | Contact reconciliation policy |
| `network_allow_http`, `network_timeout_seconds` | Network policy |
| `logging_verbose` | Diagnostic logging |
| `branding_accent` | In-app accent colour, as `#rrggbb` |
| `branding_theme_mode`, `branding_list_layout`, `branding_grouping`, `branding_avatar` | Lockable display options |

From 1.12.0, if your EMM sets `restrictions_pending`, the app keeps using the configuration it has until the rest arrives.

Plain HTTP still requires a build that allowed cleartext traffic. Pushing `network_allow_http=true` later cannot enable HTTP on a build generated with cleartext disabled.

The `sources` bundle array replaces the generated source list. An empty array removes every contact the app has added (it's rejected if `contacts_delete_missing` is off), so leave `sources` out if you want to keep the generated list. Source entries support `name`, `type`, `url`, `content`, `enabled`, `asset`, `format`, `accent_hex`, and `csv_mapping`. It replaces the whole list, so a file built into the app needs an entry of its own to stay.

### Use a built-in file from your EMM

Add a source, set its type to **Built into app** (`embedded`), and give it the same name the source had when you built the app. From 1.10.0 that's all it needs. The app finds the file and its format, and uses the CSV column mapping and source accent from the build unless you send your own. The name has to match exactly, including capitals. If it doesn't match a built-in file, the app rejects the configuration and tells the EMM with `source_asset_missing`.

To use a different name, or for apps built before 1.10.0, also set `asset` to the path shown in `contacts_config.json` and `format` to `vcf`, `csv` or `json`.

### Rebuild an app your EMM already configures

If you add a source in a rebuild, what happens next depends on what your EMM sends:

- **It sends a source list.** Add the new source to that list. A built-in file only needs its name. Files the list already picks by name follow the rebuild, even if you've swapped the file for one with a different filename or format.
- **It sends other settings, but no source list.** From 1.12.0, the app uses the sources in the new build. Earlier versions keep the list they were using, so they won't pick up new or changed sources. Send the full source list from your EMM to replace it. If you're only updating the contents of a built-in file, upload it with the same filename and format as before and you don't need to send anything.

Devices that haven't updated yet don't have a new built-in file, so they'll reject a configuration that names it and carry on with the one they have until they update.

### Send contacts from your EMM

From 1.9.0, a source can carry its contacts in managed configuration, with no file to host and nothing to download. Add a source, set its type to **Inline JSON** (`inline`), and paste a JSON array of contacts into `content`:

```json
[
  {
    "id": "reception",
    "display_name": "Reception",
    "phone_work": "+44 20 7946 0000"
  },
  {
    "id": "it-helpdesk",
    "display_name": "IT Helpdesk",
    "phone_work": "+44 20 7946 0001",
    "email_work": "helpdesk@example.com"
  }
]
```

Contacts can be in CAG's own format, as above, or JSContact cards. Both [JSON samples](#requirements-for-each-format) can be pasted in as they are.

- Give each contact an `id` (`uid` in JSContact), so that a later change updates the contact already on the device.
- An empty array, `[]`, empties the source. Its contacts are then removed, unless **Remove missing contacts** is off.
- If the JSON is missing, invalid, followed by anything else, or has no usable contact in it, the app rejects the whole configuration, keeps the last valid one, and tells the EMM which setting was at fault.
- The Android Management API limits a managed configuration string to [65,535 characters](https://googleapis.dev/dotnet/Google.Apis.AndroidManagement.v1/latest/api/Google.Apis.AndroidManagement.v1.Data.ApplicationPolicy.html), and your EMM may have a lower limit. Use a URL source for a larger directory.

Inline contacts don't wait for a network, or for Wi-Fi when **Wi-Fi only** is on. If the app is running when the configuration arrives, they're applied straight away. Android doesn't tell a closed app about a change, so in that case it's picked up at the next background sync or when the app is opened. If the app only had URL sources before, that sync still follows the old settings. With **Wi-Fi only** on, it waits for an unmetered network.

`config_json` uses the exported `contacts_config.json` shape, including `branding.accent_hex`, per-source `accent_hex`, and the nested `sync`, `contacts`, `network`, and `branding` objects. An inline source's `content` can be a string, as it is in the source list, or the JSON itself. If it's the JSON itself, the whole of `config_json` has to be valid JSON from 1.10.2, or the app rejects it. Remove the `update_code` line before you paste it into your EMM, along with the comma at the end of the line before it. Files from builds before 1.9.0 can be [rejected as incomplete](/projects/contacts-app-generator/support/troubleshooting/#config_json-is-rejected).

## Generated app behaviour

The generated app:

- Creates an app-owned Android account for managed contacts.
- Writes contacts into Android system contacts so native apps can use them where profile policy allows.
- Provides an in-app Contacts, Status, Settings, Troubleshooting, and About experience.
- Reports whether its configuration was accepted, and whether role activation worked, through keyed app states where the EMM supports Android app feedback.
- Targets API 37 and requires Android 9/API 28 or later to install.

Changing `account_name` is a destructive account move. The app removes old app-owned contacts for the previous account and recreates the managed set under the new account on sync.

## Signing and output

| Field | Description |
|-------|-------------|
| Output format | APK or AAB |
| Sign mode | Debug, Release signed (Bayton's certificate), or Self signed (your own keystore) |
| Keystore inputs | Only needed for Self signed |
| Update code | Reuses the original Android package name on rebuild. The signing key has to stay the same as well |
