---
title: Troubleshooting issues with WEB APP GENERATOR
parent: WEB APP GENERATOR support
published: '2026-05-21'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: project-docs
tags:
    - 'Web App Generator'
    - 'bayton-projects'
categories:
    - Web App Generator Troubleshooting
layout: base.njk
eleventyNavigation:
    order: 4
    title: Troubleshooting issues
---

If you're having issues building, deploying or running a WEB APP GENERATOR build, the guidance below may help. If not, feel free to contact [project-support@bayton.org](mailto:project-support@bayton.org) or join the [BAYTON Discord](https://discord.gg/YUY7jAjayr).

## Build-time errors

**Invalid keystore**
: The uploaded keystore is not a recognisable JKS or PKCS12. Confirm the file extension matches the actual format (a `.pem` renamed to `.jks` won't work), and that the file isn't corrupt. `keytool -list -keystore <file>` will refuse to read a non-keystore.

**Key alias not found**
: The alias entered on the form doesn't exist inside the supplied keystore. `keytool -list -keystore <file>` shows the available aliases.

**Wrong password**
: Either the store password or the key password is incorrect. These are independent values; many keystores reuse the same value for both, but if yours doesn't, both must be supplied separately.

**Build failed; check server logs for details**
: The build failed for a reason the generator doesn't recognise. If it does recognise it, such as an icon it can't read or a wrong key password, you'll see that instead. [Get in touch](#reporting-an-issue) with the name of the app and when you built it so the failure can be traced.

**The build appears stuck in the queue**
: Build jobs run through a shared queue. The result panel reports the number of jobs ahead and an estimated wait based on recent build times. If the position is not changing after several minutes, wait before resubmitting; identical in-flight builds are deduplicated so repeated clicks usually return the same job.

**This URL was refused: the site is not permitted by this generator**
: The site, or a domain it belongs to, is on the [blocked domains list](https://gen.bayton.org/assets/blocked_domains.json). If you think that's a mistake, email [project-support@bayton.org](mailto:project-support@bayton.org).

**Imported config fails validation**
: `web_app_config.json` is strict. Check for hand-edited typos, unknown keys, unsupported enum values, and a missing or unsupported `version` field. Icons and keystores are intentionally not included in the export, so upload those again when rebuilding.

## Runtime issues

**App opens to a white screen**
: The target URL returned a non-2xx status or failed to load. Open the URL in a desktop browser to confirm it loads. If it does, check whether any same-host resources (scripts, images, fonts) are blocked by CSP or by the wrapper's cleartext rules (cross-host HTTP resources are blocked when the target is HTTPS).

**App shows "Site blocked"**
: The site has been added to the [blocked domains list](https://gen.bayton.org/assets/blocked_domains.json) since the app was built. Apps built with 2.10.0 or later check it once a day. If you think it's a mistake, email [project-support@bayton.org](mailto:project-support@bayton.org). Once the site is removed from the list, the app opens it again by itself. That takes up to about 15 minutes with the app open.

**App shows "Site unavailable"**
: The URL is HTTP and plaintext HTTP is off. If your EMM sends a URL, change it to HTTPS, or check it isn't also sending `allow_http` as off. Your EMM can't turn plaintext HTTP on for an app built without it, so if the site is HTTP only you'll need to rebuild with **Allow plaintext HTTP** enabled.

**Something on the local network won't load on Android 17**
: Android 17 stops apps reaching the local network unless they've been given access. The app asks the first time a page needs it, then reloads the page. Tap **Allow**, or grant `android.permission.ACCESS_LOCAL_NETWORK` from your EMM if nobody's there to tap it. Apps built before 2.12.0 never ask, so rebuild those with your update code first. Addresses on the internet, or reached over mobile data or a VPN, aren't affected.

**App crashes on launch**
: Rare. Usually caused by a malformed icon or an unsupported theme colour. Rebuild without the optional fields to confirm.

**Page loads, but `getUserMedia` or Geolocation fails**
: The corresponding permission toggle was off at build time. Permissions are baked into the manifest and cannot be flipped on after the build. Rebuild with the toggle enabled. If the toggle was on and the call still fails, confirm the user granted the runtime permission when prompted (App info > Permissions on the device), and that the site is served over HTTPS (modern WebViews refuse `getUserMedia` over insecure origins).

**External links are blocked**
: This is the default. WAG keeps navigation pinned to the registered host unless **Allow external links** is on. If the wrapped site genuinely needs to navigate across domains inside the WebView, turn it on with `allow_external_links` in [managed configuration](/projects/web-app-generator/support/supported-configurations/#managed-configuration), or rebuild with the toggle on. For links that should open a native app, use a main-frame user tap and a supported scheme such as `tel:`, `mailto:`, `sms:` or `geo:`.

**An `intent://` or custom-scheme link doesn't open**
: `intent://` URIs and arbitrary custom schemes are blocked. This prevents a wrapped website from launching external apps or privileged flows unexpectedly. If the workflow depends on a native integration, WAG is likely not the right runtime for that site.

**Login session is forgotten between launches**
: The wrapper has its own cookie jar, isolated from Chrome's. If the site uses session cookies (no `Expires` or `Max-Age` set), they're lost when the app process is killed. Switch to persistent cookies or longer-lived auth tokens (OAuth refresh tokens, JWTs).

**File downloads don't trigger**
: WAG handles standard `<a download>` and `Content-Disposition: attachment` responses via Android's `DownloadManager`. `blob:` and `data:` downloads aren't supported, because `DownloadManager` can't fetch them. Link to the file directly instead.

**File upload picker doesn't show the expected location**
: File uploads are handed to Android's system document picker. WAG cannot force a particular file provider or profile location to appear. Confirm the file is visible to the user/profile running the wrapper and that the site uses a standard `<input type="file">`.

**`tel:`, `mailto:`, `sms:`, `geo:` links don't open**
: These do work, but only when a real user gesture taps them in the main frame. Sub-frame and script-initiated openings are blocked silently. Other custom schemes (`intent://`, custom URIs) are blocked entirely. This is intentional and prevents wrapped sites from launching external apps without user action.

## Known limitations

**Web push notifications**

WAG does not bridge web push to FCM. Push notifications sent by the wrapped site will not arrive. If push is required, run a native companion app alongside the wrapper.

**Custom user-installed CA certificates**

By default, WAG honours the user CA store via the **Trust user CAs** toggle. If your enterprise MITM CA isn't being trusted, confirm that toggle is on and that the CA is installed in the user trust store on the device, not just on a different profile.

**Cookies are isolated from Chrome**

WAG uses its own WebView cookie jar. It does not share Chrome's session state, and separate generated wrappers do not share each other's cookies. This is useful for managed app isolation, but it means single sign-on flows that assume an existing Chrome session may require a fresh login.

**Screenshot blocking is not a data-loss-prevention control**

The Block screenshots option applies Android's `FLAG_SECURE`. It prevents OS-level screenshots, screen recordings and app-switcher previews. It cannot prevent another camera being pointed at the display, and it does not add controls inside the website itself.

**Update code rejected when rebuilding**

The update code is a one-time-issued, hashed-and-stored secret. Paste rather than retype to avoid whitespace contamination. Confirm you're using a WAG-minted code (KAG codes are intentionally rejected by WAG and vice versa). If the original package name has been removed from the registry, raise a support request with the package name of the original build.

**Source rebuilds may be unsigned**

The source archive intentionally excludes signing credentials. A local `assembleRelease` without `signing.properties` can produce an unsigned APK. That is expected Android Gradle behaviour; configure `signing.properties` from the included template, or sign the APK later with `apksigner`.

## Reporting an issue

Include in your support request:

- The **name of the file** you downloaded. It has the package name, the start of the job ID and the generator version in it. If the build failed, send the app name and the time instead.
- A short reproduction: target URL, display mode, permissions enabled, Android version of the test device.

Send it to [project-support@bayton.org](mailto:project-support@bayton.org).
