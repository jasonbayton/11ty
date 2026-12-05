---
title: 'Android 17 QPR3 Beta 4 - DP11.261030.003'
parent: 'Android Enterprise build tracker'
published: '2026-11-16'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr3', 'aebt-beta']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR3 Beta 4'
---

**Track:** QPR3 Beta | **Predecessor:** [QPR3 Beta 3](/android/android-enterprise-beta-tracker/a17qpr3-beta-3/) | **Milestone:** March 2027 stable

QPR3 Beta 4 expands the enterprise surface with 19 new feature flags, new complex-type policies for Wi-Fi SSID and USB device access, and continued policy streamlining buildout. Five of the new flags specifically gate work-profile support for assistant and search experiences. No flags graduate to true in this build.

### Work profile feature gates for assistant and search (provisional)

Five new flags gate work-profile support for assistant and search experiences:

- `bonoboWorkProfileSupportEnabled` - Google assistant work profile support (provisional)
- `circleToSearchWorkProfileSupportEnabled` - Circle to Search in work profiles (provisional)
- `floatyWorkProfileSupportEnabled` - floating windows work profile support (provisional)
- `appFunctionsWorkProfileSupportEnabled` - app functions in work profiles (provisional)
- `workProfileAssistantCapabilitiesEnabled` - work profile assistant capabilities (provisional)

All return `false`. These signal that enterprise is a first-class consideration for the next generation of on-device AI and search features.

### Wi-Fi SSID restriction complex policy (provisional)

New `WifiSsidRestriction` policy type with allowlist/denylist enforcement. Admins can restrict which Wi-Fi SSIDs are available, with mutual exclusion (cannot set both allowlist and denylist). Backed by `WifiSsidRestrictionTransport` parcelling and `WIFI_SSID_RESTRICTION_METADATA`. Gated by `policyStreamliningWifiSsidPolicy` (false).

### USB device access complex policy (provisional)

Full `USB_DEVICE_ACCESS` complex-type policy with granular device matching: `vendorId` (-1 to 65535), `productId` (-1 to 65535), `classCode` (-1 to 255), `subclassCode` (-1 to 255), `protocolCode` (-1 to 255), where -1 means unspecified/wildcard. This allows fine-grained USB device allowlisting rather than the existing binary USB on/off approach. +354 lines in `DeviceConnectivityManagementPolicies.java`.

### Content safety fallback behaviour (provisional)

New `CONTENT_SAFETY_FALLBACK_BEHAVIOR` PolicyIdentifier with ALLOWED (2) / BLOCKED (1) values and `@ContentSafetyFallbackBehavior` annotation. Paired with `MANAGE_DEVICE_POLICY_CONTENT_SAFETY_FALLBACK_BEHAVIOR` permission in PermissionController (gated by `contentRestrictionApiV2`).

### Policy callback invoke-on-register pattern

Policy callback registration methods renamed from `addResolved*PolicyCallback` to `addAndInvokeResolved*PolicyCallback`. The binder layer now returns `PolicyValueTransport` containing the current value at registration time, eliminating a race condition. However, the server implementation (`StreamlinedPolicies`) unconditionally throws `UnsupportedOperationException` in this build - this is API scaffolding, not a functional feature yet.

### Network event type-safe parcelling

The binder-layer `IDevicePolicyManager.retrieveNetworkLogs()` return type changed to `ParceledListSlice<NetworkEvent.ParcelWrapper>` (the public `DevicePolicyManager` API still returns `List<NetworkEvent>`, unwrapping internally). New inner class `NetworkEvent.ParcelWrapper` added for type-safe parcelling across the binder boundary. `NetworkLoggingHandler` refactored for multi-callback invocation.

### UserManager type extensibility

New `USER_BASE_TYPE_PROFILE` constant (`@SystemApi`), `getPossibleUserTypes(boolean)` method, and `isValidUserTypeNameFormat(String)` validation. Foundation for an extensible user-type framework that could support additional user types beyond the current fixed set.

### New DPM methods

- `hasDevicePolicyPermissionGlobally(int, String, String)` - `@SystemApi` MODULE_LIBRARIES global permission check
- `hasDevicePolicyPermissionForUser(int, String, String, UserHandle)` - `@SystemApi` MODULE_LIBRARIES per-user permission check

### Server-side changes

- **StreamlinedPolicies `Delegate` interface formalised** - six methods (`getDpcType`, `getEnforcingAdmin`, `getEnforcingAdminsForResolvedPolicy`, `getPermissionChecker`, `getProfileParentId`, `isProfileUser`) with `PolicyHandlerDelegate` wrapper routing through `DevicePolicyEngine`
- **`ProvisioningErrorFormatter`** (120 lines) - structured provisioning error message generation
- **`PrinterConfigurationsResolution`** (57 lines) and **`PrintingPolicies`** (177 lines) - printing policy infrastructure
- **`PolicyDefinitionFactory`** (+98 lines) - new `GENERIC_CONTENT_SAFETY_APP` definition and registrations for `USB_DEVICE_ACCESS`, `WIFI_SSID`, `PRINTER_CONFIGURATIONS` (`CONTENT_SAFETY_APPS` and `AUDIT_LOGGING` pre-existed)
- **`ProvisioningPreconditionChecker`** (+136 lines) - `IncompatibleAccountsTracker` integration

### Other changes

- **19 new flags** (all gated) including `disallowAdbSideloading`, `keyguardDisableQsTiles`, `multiUserPolicyEnabled`, `unifiedManagedDeviceApis`, `userTypePolicyEnabled`, `decoupleWifiEnterprise`, `enablePersonalContextWorkProfile`, `enableUserScopedResources`, `policyStreamliningPinnedLauncherItems`, `forceNewEsidCalculation`, `reapplyPermissionGrantOnPackageInstall`, `allowDedicatedTaskUserLogoutOnHsum`, `deviceManagementPrivacyDisclosure`
- **2 flags removed** - `policyStreamliningBluetoothSharing` and `policyStreamliningScreenCaptureApi` (never graduated, deleted)
- **4 new role-grant permissions** in GooglePermissionController's `roles.xml`: printing, content safety fallback, pinned launcher items (manage + read). `MANAGE_DEVICE_POLICY_PHYSICAL_SIM` pre-existed
- **GooglePermissionController** `DeviceStateAppFunctionService` (pre-existing) gains an enabled-resource condition; `FeatureFlagsImpl` reads `decouple_wifi_enterprise` and `unified_managed_device_apis` flags from aconfig
- **ManagedProvisioning** gains `OBSERVE_ROLE_HOLDERS` permission and `DefaultUnprivilegedOnboardingTaskManager` task lifecycle. `RoleGranter` signature updated (interface pre-existed)
- **NexusLauncherRelease** adds work profile footer dimension resources. Note: `msg_disabled_by_admin`, work profile education strings and quiet-mode layout pre-existed; `home_missing_work_profile_support` belongs to GooglePermissionController
