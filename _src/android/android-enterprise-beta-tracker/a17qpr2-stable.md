---
title: 'Android 17 QPR2 Stable - CP4A.261105.040.A1'
parent: 'Android Enterprise build tracker'
published: '2026-11-28'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr2', 'aebt-stable']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR2 Stable'
---

**Track:** QPR2 Stable | **Predecessor:** [QPR1 Stable (CP3A.261005.005)](/android/android-enterprise-beta-tracker/a17qpr1-stable/) | **Next milestone:** QPR3 stable (March 2027)

The second quarterly platform release for Android 17 ships to Pixel devices with the November 2026 security patch, arriving a month earlier than the typical December QPR cadence. This builds on four months of QPR2 beta development. The headline is the graduation of the `policyStreamlining` master flag - the foundation for AMAPI-aligned typed policy management is now enabled on stable builds for the first time. DLP expands into a system service (framework surface present, server implementations flag-gated), network logging gains a streaming API surface, and 29 new feature flags bring the total to 157.

### Policy streamlining goes live (shipped)

The `policyStreamlining` master flag graduates to `true`, activating the AMAPI-aligned typed policy namespace on stable builds. This is the most structurally significant change since the enterprise policy engine was introduced - DPC apps can now set, query, and observe policies through strongly typed `PolicyIdentifier` objects rather than the legacy string-keyed API.

Alongside the master flag, the policy engine has matured substantially:

- The policy handler has been refactored from a thin routing shell into a full handler with set/get/validate/permission-check chains
- All six policy validators (enum, integer, long, string, package, list) now contain real validation logic
- The monolithic `Policies.java` metadata class has been replaced with eight per-namespace supplier classes using lazy loading
- Four new policy namespaces arrive: CrossDevice, Security, SystemPolicies, and DeviceRadioState
- The DeviceConnectivityManagement namespace is restructured into inner classes (Usb, MobileNetworks, Vpn, Wifi) for domain-specific grouping
- Five new policy handlers cover developer options, content capture, Wi-Fi Direct, memory tagging, and task continuity handoff; six existing handlers moved to new namespaces (Bluetooth sharing, USB data signaling, USB file transfer, VPN, factory reset, easter eggs)

All 14 new policy streamlining sub-flags are provisional. The master gate is live, but individual policy areas still need their own flags to graduate before enforcement switches over.

### Data leak prevention becomes a system service (provisional)

The DLP framework, which shipped as a skeleton in QPR1, expands with new classes as a system service. The new `DataLeakPreventionManager` provides:

- URI access checks with verdict-based enforcement (allow/block)
- URI operation checks for content sharing
- Print job DLP enforcement
- UI handling modes (silent, system-owned, caller-owned) for controlling how DLP blocks are presented

New DPC-facing APIs `setDataLeakPreventionRules()` and `getDataLeakPreventionRules()` are present in the client API. In the shipped binary the server-side setter returns immediately and the getter returns null because the controlling `enableDataLeakPrevention` flag is off - full implementations exist behind the flag in AOSP source. The DLP event model has been enriched with timestamps, rule IDs, source/destination tracking, transfer actions, and enforcement verdicts.

This closely mirrors Chrome Enterprise's `DataLeakPreventionRulesList` capability for controlling clipboard, screenshot, printing, and file transfers. The Android implementation works by app rather than by URL, but the enforcement model (allow/block/redact with reporting) is the same.

### Network log streaming (provisional)

A network log streaming API surface arrives alongside the existing batch polling model. `setNetworkLogEventCallback()` and `clearNetworkLogEventCallback()` are present in the client API. In the shipped binary the server implementation is inactive because `networkLogStreamingEnabled` is off (provisional, false) - AOSP source shows a full streaming implementation behind the flag that delegates to the network logging handler. `retrieveNetworkLogs()` batch retrieval remains the functional path.

### Eight graduated flags (shipped)

Eight flags move from provisional to shipped, confirming these features are now live:

- **`policyStreamlining`** - master gate for typed policy namespace (see above)
- **`dpmSecurityLevelWpaOnly`** - WPA-only Wi-Fi security level enforcement. DPC apps can now require WPA or stronger for all Wi-Fi connections
- **`enforcingAdminExtraEnabled`** and **`enforcingAdminGetComponentNameEnabled`** - enforcing admin attribution in policy resolution. Admins can identify which policy enforcer set a given policy
- **`increaseWatchStrongAuthTimeout`** - strong auth timeout on Wear OS devices with managed trust increases from 3 days to 14 days. Graduated between QPR2 final beta and stable
- **`managedEsimOutgoingTransferPolicy`** - eSIM outgoing transfer policy control
- **`secureAdbRoleBypassing`** - secure ADB role bypass check
- **`setTimeCoexistence`** - time-setting coexistence across multiple admins

### New addition at true (1)

**`useRemoveUserWhenPossibleForWipeForegroundUser`** - absent from QPR1, first appears in QPR2 already set to `true` (not a graduation from an earlier `false`). This reworks foreground user wipe to use `removeUserWhenPossible()` with smart user-switching rather than a hardcoded switch to user 0.

### 29 new feature flags (provisional)

The flag count grows from 128 (QPR1 stable) to 157. By category:

**Security and logging (6)** - advanced security logging, real-time network log streaming, package failure event logging, user login attempt and logout tracking, and Extended Detection and Response (XDR) reporting

**Policy streamlining expansion (14)** - application policy, content capture, content protection, developer options, ethernet state, first-use hints, login screen, memory tagging extension, security logging decomposition, short support message, task continuity handoff, feature pack umbrella, Wi-Fi Direct, and Wi-Fi local-only hotspot

**Multi-user and device management (5)** - device controller reboot permission, removing the last non-headless user, add-user restrictions for profile owner multi-user, single-user device management modes, and foreground user wipe via removal

**Other (4)** - extended ESID serial number, device admin race condition fix, ADB role bypass check relocation, and affiliation ID permission management

### New DPM methods

Nine new methods on DevicePolicyManager (one removed):

- **Network logging** - `setNetworkLogEventCallback()` and `clearNetworkLogEventCallback()` for streaming delivery (flag-gated, inactive in shipped binary)
- **DLP** - `setDataLeakPreventionRules()` and `getDataLeakPreventionRules()` for admin-defined data leak prevention rules (flag-gated, inactive in shipped binary)
- **COPE** - `isOrganizationOwnedManagedProfileProvisioningSupported()` for checking COPE provisioning support (throws `UnsupportedOperationException` while `singleUserDeviceManagementModesConfigEnabled` is off)
- **eSIM** - `isOutgoingEsimTransferAllowed()` replaces the old `isOutgoingTransferAllowedForSubscription()` (removed)
- **Security logging** - `reportUserLoginAttempt()` for recording login success/failure (flag-gated, inactive in shipped binary)
- **Policy subscriptions** - `addResolvedPerUserPolicyCallback()` and `removeResolvedPerUserPolicyCallback()` for subscribing to per-user policy changes (throw `UnsupportedOperationException` while `policyStreamliningSubscriptions` is off)

### Multi-user device management progress

The `ProvisioningPreconditionChecker` arrives as a standalone class for validating multi-user managed device provisioning. It checks headless system user mode, permanent admin status, switch-to support, incompatible accounts, and non-default management role holders.

UserManager advances with the "VisibleBackgroundFullUsers" rename (distinguishing full users from profile-type background users), a dedicated task user type check, and headless login screen support - all building toward the ChromeOS/Aluminium shared device model.

### SecurityLogMonitor multi-user infrastructure (provisional)

Security logging gains multi-user awareness with per-user log states, though the feature is currently gated (returns false). The terminology updates from "device owner/profile owner" to "device management app" throughout, reflecting device controller support. The monitor is now injector-based for testability.

### AOSP source status

Android 17 base source is available in AOSP (`android-17.0.0_r1`). QPR2 source was published in early December 2026 as the `android17-qpr2-release` branch. All claims in this post have been corroborated against AOSP source - flag-gated behaviour described above is confirmed in the source (see stub clarifications).
