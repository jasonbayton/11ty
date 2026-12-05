---
title: 'Android 17 QPR3 Beta 3 - DP11.261016.003'
parent: 'Android Enterprise build tracker'
published: '2026-10-30'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr3', 'aebt-beta']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR3 Beta 3'
---

**Track:** QPR3 Beta | **Predecessor:** [QPR3 Beta 2](/android/android-enterprise-beta-tracker/a17qpr3-beta-2/) | **Milestone:** March 2027 stable

QPR3 Beta 3 is a modest same-track update. The main addition is a new `StreamlinedPolicies` server class that implements the generic set/get/resolve policy API backbone for the streamlining initiative. Three new DPM methods land for security log streaming and user logout reporting. Framework-level enterprise packages (DLP, telemetry, metadata, validator) are unchanged from Beta 2 - those subsystems landed in earlier QPR3 betas.

### StreamlinedPolicies server backbone

New `StreamlinedPolicies.java` (210 lines) implements the generic `setPolicy()`, `getPolicy()`, `getResolvedPerUserPolicy()`, and `getResolvedDeviceWidePolicy()` API. Uses `PolicyHandlerFactory` to create handlers per policy identifier with permission checking via `handlerOrThrow`. Subscription callback methods (`addResolvedDeviceWidePolicyCallback` etc.) are present but unconditionally throw `UnsupportedOperationException` - subscriptions are not yet enabled.

### Security log streaming DPM methods

Three new DPM methods:

- `setSecurityLogEventCallback(Executor, Consumer<List<SecurityLog.SecurityEvent>>)` - real-time security log push callback
- `clearSecurityLogEventCallback()` - remove the callback
- `reportUserLogout(UserInfo)` - user logout reporting

### Feature flags (173 to 175)

All `FLAG_*` string constants removed from `Flags.java` (the boolean accessor methods remain unchanged). No value transitions between Beta 2 and Beta 3.

**New (4, all false):** `enableCustomAppSilentInstallWorkProfile`, `enableNullableAdminForAffiliationIds`, `policyStreamliningUsbDeviceAccess`, `wifiTetheringPasswordRequirementEnabled`

**Removed (2):** `deviceTheftImplEnabled` (true, graduated to unconditional), `enableNullableAdminComponent` (true, renamed to `enableNullableAdminForAffiliationIds` which returns false)

### Legacy handler cleanup

Six handler classes deleted: `EnumStoredAsBooleanPolicyHandler`, `EnumStoredAsGlobalAndLocalBooleanPolicyHandler`, `ListOfPackageIdentifierPolicyHandler`, `CameraAccessPolicyHandler`, `TetheringPolicyHandler`, `WifiStatePolicyHandler`. Their functionality is absorbed into the streamlined policy infrastructure.

### PermissionController role changes

2 new role-grant entries in `roles.xml` (not manifest declarations): `MANAGE_DEVICE_POLICY_USB_DEVICE_ACCESS` (gated by `policyStreamliningUsbDeviceAccess`) and `MANAGE_DEVICE_POLICY_BUGREPORT` (gated by `requestBugreportForMum`). 2 existing permissions (`CAMERA`, `PROFILES`) de-flagged from feature-flag gating to `minSdkVersion` gating.

### Other changes

- **SettingsGoogle** newly extracted into canon/ (1,576 files) - pipeline extraction addition
- **Framework enterprise packages unchanged** - DLP (26 files), telemetry (27 files), metadata (25 files), validator (6 files) are identical to Beta 2
- **New policy namespace class** - `UsbDeviceAccess` added to `android.app.admin.policy`
- **PolicyDefinitionFactory** - refactored (37 insertions, 45 deletions, net -8 lines), not expanded
- **DevicePolicyPrebuilt** - not present in either Beta 2 or Beta 3 extractions
- **New DPM constant** - `RESOURCE_PER_PACKAGE = 3`
