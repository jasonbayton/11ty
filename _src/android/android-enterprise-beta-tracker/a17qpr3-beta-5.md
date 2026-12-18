---
title: 'Android 17 QPR3 Beta 5 - DP11.261109.008'
parent: 'Android Enterprise build tracker'
published: '2026-12-07'
status: publish
author: 'Jason Bayton'
excerpt: ''
type: documentation
tags: ['Android Enterprise build tracker', 'Android', 'aebt-release-notes', 'aebt-android-17', 'aebt-qpr3', 'aebt-beta']
categories: ['Android Enterprise build tracker']
layout: base.njk
eleventyNavigation:
    title: 'Android 17 QPR3 Beta 5'
---

**Track:** QPR3 Beta | **Predecessor:** [QPR3 Beta 4](/android/android-enterprise-beta-tracker/a17qpr3-beta-4/) | **Milestone:** March 2027 stable

QPR3 Beta 5 brings managed secondary user provisioning scaffolding, per-user resource customisation APIs, three-tier security log redaction, and an AI enterprise content filtering flag. One flag graduates to true, one graduates out of the codebase, and significant server-side refactoring decouples logging from the main device policy service.

### Managed secondary user provisioning (provisional)

A new `createManagedSecondaryUser` flag gates support for provisioning managed secondary users - not just work profiles. `CreateManagedUserParams` gains `USER_TYPE_FULL_SECONDARY` and a `leaveAllSystemAppsEnabled` option. This is a significant expansion of multi-user management, potentially allowing DPC apps to create and manage full secondary users on shared devices. The app layer (ManagedProvisioning) does not yet expose a matching entry point.

### Per-user resource customisation (provisional)

Four new `@SystemApi` methods on `DevicePolicyResourcesManager` allow admins to set and reset drawable and string resources on a per-user basis:

- `setDrawablesForUser(Set)` / `resetDrawablesForUser(Set)`
- `setStringsForUser(Set)` / `resetStringsForUser(Set)`

Previously, enterprise resource overrides (custom icons, branded strings) applied globally. The server-side `DeviceManagementResourcesProvider` has been fully refactored to support per-user storage with global fallback. Gated by `enableUserScopedResources` (provisional).

### Security log three-tier redaction

`SecurityLog.redact()` now accepts an integer access level instead of a boolean:

- `DEVICE_WIDE_EVENT_ACCESS_NONE` (0) - no device-wide events
- `DEVICE_WIDE_EVENT_ACCESS_REDACTED` (1) - redacted device-wide events
- `DEVICE_WIDE_EVENT_ACCESS_UNREDACTED` (2) - full access

This replaces the binary redacted/unredacted model. Partially-affiliated admins can now receive redacted device-wide security events rather than nothing, improving security visibility for organisations with complex user affiliation structures.

### AI enterprise content filtering flag (provisional)

A new `ailEnterpriseFiltering` flag (returning `false`) signals that Google is building enterprise-aware content filtering for AI and LLM features on Android. No corresponding API surface exists yet.

### Flag graduations

- **`pushDpcPackagesToSystemServices`** graduates from `false` to `true` (shipped). DPC package information is now unconditionally available to system services.
- **`checkPersonalSuspensionForAllProfiles`** removed from codebase (shipped). Personal app suspension for all profiles is now unconditional.
- **`setAutoTimeZoneEnabledCoexistence`** flag gate removed. `setAutoTimeZoneEnabled()` now unconditionally routes through the policy engine.

### Server-side refactoring

Major architectural changes decouple logging from `DevicePolicyManagerService`:

- **New `LoggingManager` class** (572 lines) handles all security logging, audit logging, and network logging. The audit log callback API is fully implemented server-side.
- **`SecurityLogMonitor`** decoupled from DPMS via a `Delegate` interface. New affiliation-aware batch tracking.
- **`NetworkLogger`** decoupled from DPMS.
- **`ProvisioningManager`** refactored to use `CallerIdentity` throughout, with `setProfileOwnerFromSystemCaller` replacing direct owner-setting methods.

### DLP enforcement UX improvements

Data Leak Prevention enforcement actions now support a `detailedHelpTitle` and rich-text `detailedHelpMessage` with clickable links and styled text (bold, italic). DLP field naming corrected from `userAffiliatedStates` to `userAffiliationStates`.

### Profile switcher education

New SystemUI resource strings for profile switcher education tooltips suggest upcoming UX improvements for work profile switching in app headers.

### Other changes

- `isDeviceManaged()` now additionally gated by `unifiedManagedDeviceApis` - signals broader unification of management detection APIs
- `ManagedProvisioning` removes `setOverrideActivity` and simplifies shared preferences
- 6 new binder transactions in `IDevicePolicyManager` for per-user resource operations
