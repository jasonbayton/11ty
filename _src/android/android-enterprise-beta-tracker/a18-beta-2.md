---
title: 'Android 18 Beta 2 - DP21.261204.009'
parent: 'Android Enterprise build tracker'
published: '2026-12-18'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-18', 'aebt-beta']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 18 Beta 2'
---

**Track:** A18 Beta | **Predecessor:** [A18 Beta 1](/android/android-enterprise-beta-tracker/a18-beta-1/) | **Milestone:** 2027 stable

Android 18 Beta 2 (DP21.261204.009) adds new enterprise API declarations, 10 new feature flags, and reworks the data leak prevention (DLP) enforcement model. All new APIs are gated off or return stubs in this build - nothing is usable by device policy controllers (DPCs) yet. The changes signal what is coming in later betas.

### What is available now

**Two flags graduated to `true`:**
- **`increaseWatchStrongAuthTimeout`** - increases the strong authentication timeout for Wear OS companion management
- **`useRemoveUserWhenPossibleForWipeForegroundUser`** - prefers user removal over full device wipe when a foreground user is wiped

**One flag removed (now default behaviour):** `wipeDeviceWhenUserCannotBeRemoved` was `true` and has been graduated out of the flag system entirely.

**Two flags promoted to runtime delegation:** `managedDeviceDefinitionExtended` and `policyStreamliningModesSync` moved from hardcoded `false` to `FeatureFlagsImpl`, meaning they can now be toggled server-side without a build update.

**Headless system user login query softened:** `UserManager.isHeadlessSystemUserLoginScreen()` now returns `false` instead of crashing when its flag is disabled. Apps that called this method in earlier betas and caught the exception can simplify their error handling.

### What is declared but not yet usable

**AI Assistant role now requestable** - the `AI_ASSISTANT` role gained a label, description and request dialog, changing from hidden and non-requestable to requestable. It remains gated behind `aiAssistantRoleEnabled`. When enabled, this would let DPCs and MDM consoles manage which AI assistant operates in the work profile. Two new flags (`workProfileAiAssistantRoleEnabled`, `workProfileVoiceInteractionEnabled`) indicate further work-profile-scoped AI and voice controls are planned.

**Unified organisation name API** - `getDeviceOrganizationName()` is a new `DevicePolicyManager` method intended to return the enterprise organisation name regardless of management mode (device owner or profile owner). Today, only device owners can set and read the organisation name via `setOrganizationName`/`getDeviceOwnerOrganizationName()`, while profile owners have `getOrganizationName(ComponentName)`. The unified method is gated behind `unifiedManagedDeviceApis` (false) and its server-side implementation returns null in this build.

**Key pair query API** - `getKeyPairs(int)` is wired client-to-server but the server throws `UnsupportedOperationException("Listing key pairs is disabled.")`. When enabled, it would return a typed list of `GrantedKeyInfo` objects, giving DPCs a way to query which managed certificates are installed and to whom they are granted.

**Per-user enterprise resources** - `getResources(UserHandle)` returns a user-specific `DevicePolicyResourcesManager`, intended for different enterprise branding per user on multi-user managed devices. Gated behind `enableUserScopedResources` (false); while off, the method returns the existing singleton manager. The per-user drawable and string customisation methods (`setDrawablesForUser`, `setStringsForUser`) were present in Beta 1 already.

**Device Controller role permissions** - two new permissions added to the Device Policy Management role: `MANAGE_DEVICE_POLICY_MAX_SECONDARY_USER_COUNT` (gated behind `multiUserPolicyEnabled`) and `MANAGE_DEVICE_POLICY_USER_TYPE_RESTRICTIONS` (gated behind `userTypePolicyEnabled`). These point to upcoming multi-user policy controls.

### DLP enforcement rework

The data leak prevention `EnforcementAction` class has been reworked:

- **Removed:** `briefHelpMessage`, `detailedHelpTitle` fields
- **Added:** `hasUpcomingBlockNotice` boolean and a `createAllowWithUpcomingBlockNotice` factory method

This introduces a pattern where an allowed action carries a notice that it will be blocked in future. The DLP service endpoints (`setDataLeakPreventionRules`, `getDataLeakPreventionRules`) remain empty stubs, so the enforcement model is not yet exercisable by DPCs. Additionally, `AppMatcher` now uses typed `AppInfo` objects instead of raw package name strings.

### Accessibility policy streamlining (provisional)

Four new flags for accessibility services under the enterprise policy engine:

- `policyStreamliningAccessibility`
- `policyStreamliningScreenReader`
- `policyStreamliningScreenMagnification`
- `policyStreamliningSelectToSpeak`

All return `false`. These continue the policy-by-policy migration to the typed policy engine. Also new: `policyEngineV2DefaultScopes` for scope management and `policyStreamliningSubscriptionsUserLifetimeEvents` for subscription lifecycle handling.

### Feature flag summary

**New flags (10):** `fixDpmSetDeviceOwnerExceptionHandling`, `organizationNameInAdminRecord`, `policyEngineV2DefaultScopes`, `policyStreamliningAccessibility`, `policyStreamliningScreenMagnification`, `policyStreamliningScreenReader`, `policyStreamliningSelectToSpeak`, `policyStreamliningSubscriptionsUserLifetimeEvents`, `workProfileAiAssistantRoleEnabled`, `workProfileVoiceInteractionEnabled`

### Enterprise app changes

- **SettingsGoogle** - new `app_info_notifications_managed_by_group` string ("Managed by %1$s"). When an app belongs to a device service group and the feature is enabled, the notification preference shows the group title rather than the standard summary. Tapping it opens the group's primary app notification settings
- **ManagedProvisioning** - 2,454 files changed but no new provisioning flows, manifest entry points, or exported components
- **SystemUIGoogle** - mostly R8 synthetic class renaming; the desktop mode `HandleMenu` gains updated profile switcher styling
- **Policy metadata** - `getValidators()` replaced with `getComplexTypes()` across 13 metadata classes, advancing complex-type policy support infrastructure. The runtime still rejects complex types
