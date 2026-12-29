---
title: 'Android 17 QPR1 Stable - CP3A.261005.005'
parent: 'Android Enterprise build tracker'
published: '2026-10-28'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr1', 'aebt-stable']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR1 Stable'
---

**Track:** QPR1 Stable | **Predecessor:** [A17 Stable (CP2A.260605.012)](/android/android-enterprise-beta-tracker/a17-stable/) | **Next milestone:** QPR2 stable (December 2026)

This is the first quarterly platform release for Android 17, shipping to Pixel devices with the October 2026 security patch. It represents four months of enterprise development from the initial June stable through the QPR1 beta programme. The headline additions are data leak prevention, Policy Engine V2 infrastructure, and a broad expansion of the policy streamlining initiative.

### Data leak prevention

An entirely new data leak prevention (DLP) framework arrives, giving DPC apps the ability to define rules that control how data moves between apps. Rules match on source app, destination app, and transfer type (data transfer or screen capture), with enforcement actions including block, redact, and report. Nine new framework classes handle rule definition, matching, and enforcement.

This mirrors the DLP capability that Chrome Enterprise already offers on ChromeOS devices, where `DataLeakPreventionRulesList` restricts clipboard, screenshot, printing, and file transfers by URL pattern. The Android implementation works by app rather than by URL, but the enforcement model is the same.

All DLP framework classes are present. Note that in this build the server-side `setDataLeakPreventionRules()` returns immediately and `getDataLeakPreventionRules()` returns null because the controlling `enableDataLeakPrevention` flag is off - the API surface is defined and the implementation exists behind the flag, but rule enforcement is not yet functional.

### Policy Engine V2

Twenty-six new feature flags land the infrastructure for migrating individual policy enforcement areas into a redesigned Policy Engine V2. Each flag gates one policy area - when enabled, that policy switches from legacy enforcement to the new typed resolution mechanism. The master switch is `policyEngineV2`.

Policy areas covered include account management, application visibility, application restrictions, audit logging, common criteria mode, content protection, keyguard features, lock task, password complexity, permission grants, screen capture, security logging, USB data signalling, and user restrictions, among others.

All V2 migration flags are provisional (still `false`). The infrastructure is in place but no individual policy has been switched over yet.

### Policy streamlining expansion

The typed `PolicyIdentifier` system continues its expansion. New policy categories now cover:

- **Connectivity** - physical SIM management, USB file transfer, USB data signalling, network reset, and Wi-Fi tethering minimum security level, each with typed allowed/disallowed values and minimum security level enforcement (WPA through WPA3)
- **Security** - safe boot, untrusted app installs, and app verification can now be managed through typed policies rather than legacy restriction APIs
- **Application management** - app install, app uninstall, and content safety app designation each get their own typed policy identifiers
- **Branding** - lock screen messages move to the typed policy system

Each policy category arrives as a class under `android.app.admin.policy` with strongly typed values and constants. Note that typed `PolicyIdentifier` declarations (APP_INSTALL, AUTO_TIME, SCREEN_CAPTURE, etc.) already existed in the predecessor; this build reorganises them into dedicated category classes and adds new ones.

All policy streamlining flags are provisional.

### Multi-user managed device progress

The `provisionMultiuserManagedUser()` public wrapper is new (delegating to the internal implementation). A new `STATUS_INCOMPATIBLE_OS_BUILD` error code (19) handles the case where the OS build does not support multi-user provisioning.

Both ManagedProvisioning and DevicePolicyPrebuilt (CloudDPC) contain MUM provisioning code paths behind feature gates, though no dedicated MUM-specific activity or intent filter is declared in either manifest.

A new dedicated task user type (`USER_TYPE_FULL_DEDICATED_TASK`, behind the `kioskUser` flag) and admin status change broadcast (`ACTION_USER_ADMIN_STATUS_CHANGED` in UserManager, behind the `userAdminStatusChangedBroadcast` flag) also ship, supporting the multi-user device model.

### Scoped certificate management

Certificate key pair operations `removeKeyPair` and `hasKeyPair` gain a `scope` parameter (the `generateKeyPair` scoped overload pre-existed). The server-side implementations (`removeKeyPairWithScope`, `hasKeyPairWithScope`, `generateKeyPairWithScope`) all throw `UnsupportedOperationException` in this build because the `enableDeviceCertificates` flag is off - the API surface is defined and full KeyChain scope management exists behind the flag, but scoped certificate management is not yet functional.

### Policy transparency callbacks

The `addResolvedDeviceWidePolicyCallback()` API surface is defined for subscribing to resolved policy state changes. The backing flag `policyTransparencyRefactorEnabled` has graduated to `true`, but the server-side subscription methods throw `UnsupportedOperationException` ("Policy streamlining subscriptions is not enabled") - the callback handler infrastructure is in place but subscriptions are not yet functional in this build.

### Graduated flags

Five flags have graduated from `false` to `true`, confirming these features are now live:

- **`policyTransparencyRefactorEnabled`** - the policy transparency callback system is active
- **`addUserInfoInProfileOffDeadlineAlarm`** - user info included in work profile off-deadline alarms
- **`checkPersonalSuspensionForAllProfiles`** - personal app suspension checks all profiles
- **`introduceGenericProvisioningError`** - generic provisioning error codes (including `STATUS_INCOMPATIBLE_OS_BUILD`)
- **`useHardenedFrpActiveCheck`** - hardened factory reset protection verification

These were all rolled back to `false` in the initial A17 stable release (June) but are now confirmed `true` in QPR1 stable.

### ManagedProvisioning manifest changes

The provisioning app receives manifest updates:

- Backups explicitly disabled (`allowBackup="false"`)
- `usesCleartextTraffic="true"` removed from manifest (moved to network security config, which still permits cleartext)
- Explicit network security configuration added (`networkSecurityConfig`)

### Removed flags

Eight flags have been removed entirely, confirming their features are now unconditional or abandoned:

- `associateDisallowGrantAdminWithPermission`, `removeDeviceAdminFeatureChecks`, `unsuspendNotSuspended`, `usePolicyIntersectionForPermittedInputMethods`, `userControlDisabledPackagesSettingsFix` - all previously `true`, now graduated out
- `enterpriseEsimUsingCarrierPrivileges` - replaced by `esimManagementEnabled`/`esimManagementUxEnabled`
- `policyStreamliningTests` - test-only flag, removed
- `wipeDeviceWhenWipedUserIsLastAdmin` - replaced by the broader `wipeDeviceWhenUserCannotBeRemoved`

### AOSP source status

Android 17 base source is available in AOSP (`android17-release` branch). QPR2 source was published in early December 2026 as the `android17-qpr2-release` branch, which includes QPR1 content. All claims in this post have been corroborated against AOSP source - flag-gated behaviour described above is confirmed in the source.
