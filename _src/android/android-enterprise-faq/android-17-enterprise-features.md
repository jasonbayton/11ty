---
title: "What enterprise features are new in Android 17?"
published: '2026-06-21'
status: publish
author: 'Jason Bayton'
excerpt: "A summary of enterprise-relevant features and behaviour changes in Android 17 (API level 37), released June 2026."
type: documentation
tags:
    - FAQ
categories:
    - General
layout: base.njk
eleventyNavigation:
  parent: 'Android Enterprise FAQ'
  order: 43000
sources:
  - https://developer.android.com/work/versions/android-17
  - https://developer.android.com/about/versions/17/behavior-changes-all
  - https://developer.android.com/about/versions/17/behavior-changes-17
  - https://developer.android.com/about/versions/17/features
  - https://www.androidenterprise.community/product-updates/android-17-brings-intelligent-experiences-and-advanced-safeguards-for-enterprise-2705
---
Android 17 (API level 37) was released to Pixel devices on June 16, 2026. Samsung launched the Galaxy Z Fold 8 and Z Flip 8 with One UI 9 (Android 17) in July 2026, and is rolling out One UI 9 to existing flagships through Q3-Q4 2026. vivo launched the OriginOS 7 (Android 17) global beta on September 21, 2026, initially covering the X300 Pro and iQOO 15. Motorola has stable releases on select Signature and Edge 2025 devices. Nothing announced OS 5.0 (Android 17) on August 25, 2026, with an open beta on the Phone (3) from August 26. The stable release began rolling out to the Phone (3) on October 12, 2026, with the Phone (4a) and Phone (4a) Pro expected in early November, Phone (2a) series in mid-November, Phone (3a) Lite in late December, and Phone (4b) and CMF Phone 2 Pro in mid-January 2027. Other OEMs including Xiaomi (HyperOS 4), OPPO/OnePlus (ColorOS 17), and Honor (MagicOS 11) are in beta programmes with stable rollouts expected from Q4 2026 onward. Apps submitted to Google Play will be required to target API 37 from mid-2027 (exact date TBC).

### AI and automation controls

- **Agentic automation policy** - administrators can disable AI agent automation on fully managed devices and the personal profile of COPE devices using `DevicePolicyManager.setNearbyAppStreamingPolicy()`. Automation is blocked inside work profiles by default
- **Device state for LLMs** - authorised assistant apps can consume device-level data via the [App Functions framework](https://developer.android.com/ai/appfunctions) for context-aware responses. Work profile data is excluded. Administrators can disable this entirely using `DevicePolicyManager.setAppFunctionsPolicy(APP_FUNCTIONS_DISABLED)`

### Security and data protection

- **Cross-profile loopback traffic blocked** - apps can no longer use localhost (127.0.0.1) to communicate across profiles. This applies to all apps on Android 17 regardless of target API. There is no opt-out
- **Certificate Transparency enabled by default** - apps targeting API 37 must include Signed Certificate Timestamps (SCTs) in TLS connections. Internal enterprise CAs that do not publish to CT logs will need exemptions via [network security configuration](https://developer.android.com/privacy-and-security/security-config)
- **HID access gated** - direct access to raw Human Interface Device (HID) datastreams now requires the dangerous-level `ACCESS_HID` permission. Administrators can implicitly block this using `DevicePolicyManager.setUsbDataSignalingEnabled(false)`
- **Theft protection on by default** - Theft Detection Lock and Remote Lock are enabled by default on new, reset, and upgraded devices. Mark as Lost now requires biometric authentication to unlock
- **Advanced Protection enterprise management confirmed** - Google confirmed at I/O 2026 that enterprise policy enforcement of Advanced Protection Mode is coming later in 2026. See [What is Advanced Protection, and can it be managed?](/android/android-enterprise-faq/what-is-advanced-protection-mode/)

### Network and connectivity

- **Local network permission** - `ACCESS_LOCAL_NETWORK` becomes mandatory for apps targeting API 37. Apps accessing local printers, IoT devices, casting targets, or on-premises services must request this permission. IT administrators can pre-grant it using `DevicePolicyManager.setPermissionGrantState()`
- **USB4 and Thunderbolt support** - high-speed PCIe tunnelling is supported but respects `setUsbDataSignalingEnabled()`. If USB data access is restricted, high-speed tunnels are blocked
- **Encrypted Client Hello (ECH)** - TLS connections opportunistically encrypt the SNI field. Enterprises using transparent TLS inspection proxies that rely on SNI should evaluate compatibility
- **VPN app exclusion** - a new `ACTION_VPN_APP_EXCLUSION_SETTINGS` intent allows VPN apps to offer a system UI for per-app exclusion. Administrators should check with their VPN vendor on adoption plans

### App and platform behaviour changes

- **Desktop windowing in kiosk mode** - devices in kiosk (lock task) mode are limited to display mirroring when connected to an external display. The extended desktop windowing mode available on non-kiosk devices does not apply; kiosk devices mirror the internal display only
- **Large screen orientation mandatory** - Android 17 removes the opt-out for fixed orientation on displays 600dp or wider (introduced as optional in Android 16). All apps targeting API 37 must support free-form orientation on large screens
- **SMS OTP three-hour delay** - programmatic access to SMS messages containing OTPs is delayed by three hours for most apps. Apps using [SMS Retriever API](https://developers.google.com/identity/sms-retriever/overview) are unaffected. This applies to all apps on Android 17 regardless of target API
- **Cleartext traffic changes** - `android:usesCleartextTraffic` is planned for deprecation in a future release. Apps targeting API 37 default to blocking cleartext traffic; those relying on HTTP should migrate to network security configuration
- **Contacts Picker enhancement** - the system Contacts Picker now supports full-fidelity contact records across profile boundaries via secure one-by-one selection. Cross-profile visibility remains governed by `setCrossProfileContactsSearchDisabled()`

### Post-quantum cryptography

- **Keystore ML-DSA support** - Android Keystore now supports ML-DSA (Module-Lattice-Based Digital Signature Algorithm) on supported devices. Hybrid post-quantum APK signing pairs classical keys with ML-DSA. No immediate action required for most deployments

### Quarterly Platform Releases

**QPR1** (stable September 15, 2026) is a bug-fix and polish release with no new enterprise APIs. It is the final update for Pixel 6 and Pixel 6 Pro. Eligible devices: Pixel 6 through Pixel 10.

**QPR2** (stable November 28, 2026 - a month earlier than the typical December QPR cadence) includes significant enterprise API additions. The `policyStreamlining` master flag is now enabled, activating the typed policy namespace aligned with AMAPI. Eight flags graduated to shipped status, including `dpmSecurityLevelWpaOnly`, the enforcing-admin flags, `increaseWatchStrongAuthTimeout` (extending the Wear OS strong auth timeout from 3 to 14 days), `managedEsimOutgoingTransferPolicy`, `secureAdbRoleBypassing`, and `setTimeCoexistence`. DLP rules, streaming network logs, and several other features remain provisional. The enterprise API surface was frozen at Beta 4.

**QPR3** (Beta 5 available December 1, stable expected March 2027) continues the policy streamlining buildout. Beta 4 added 19 new feature flags, complex-type policies for Wi-Fi SSID restriction and granular USB device access, content safety fallback behaviour controls, and five new flags gating work-profile support for assistant and search experiences. Beta 5 adds managed secondary user provisioning scaffolding (`createManagedSecondaryUser`), per-user resource customisation APIs, three-tier security log redaction (replacing the binary redacted/unredacted model), and an AI enterprise content filtering flag. One flag graduates to true in Beta 5 (`pushDpcPackagesToSystemServices`). Beta 5 also fixes WPA-Enterprise Wi-Fi connections that failed during PEAP authentication. See the [build tracker](/android/android-enterprise-beta-tracker/a17qpr3-beta-5/) for details.

For a full list of enterprise changes, refer to [What's new for enterprise in Android 17](https://developer.android.com/work/versions/android-17) on the Android Developers site.
