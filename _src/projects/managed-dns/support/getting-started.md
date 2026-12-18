---
title: MANAGED DNS getting started
parent: MANAGED DNS support
published: '2026-12-17'
status: publish
author: 'Jason Bayton'
excerpt: 'Sign up for BAYTON Managed DNS, configure the Android app through your EMM, and deploy strict Private DNS.'
type: project-docs
tags:
    - 'Managed DNS'
    - 'bayton-projects'
categories:
    - Managed DNS Setup
layout: base.njk
eleventyNavigation:
    order: 0
    title: Getting started
---

BAYTON Managed DNS provides DNS filtering for fully managed Android devices through your existing EMM. Devices use Android Private DNS to send lookups to the service over DNS-over-TLS.

You configure the companion app and its filtering policy through managed configuration in your EMM. The app enrols devices, reports their policy and checks whether filtering is working. The Dashboard handles tenant administration, including device access and credential rotation.

This guide covers sign-up, app configuration, Private DNS and deployment. The examples use Android Management API (AMAPI) policy fields. Your EMM may present these settings differently or support a different set of controls.

## What you're deploying

Deploy and configure the app before applying Private DNS:

- **The companion app** (org.bayton.manageddns) receives its managed configuration, enrols the device, reports its policy, and checks the resolver.
- **Strict Private DNS** sends system DNS lookups to your profile's hostname for filtering. Android validates the resolver before accepting the specified-host setting, so wait for the app to enrol first. Installing the app alone does not enable DNS filtering.

Specified-host Private DNS requires fully managed devices running Android 10 or later. It isn't supported for work profiles ([policy reference](<https://developers.google.com/android/management/reference/rest/v1/enterprises.policies#PrivateDnsMode>)).

## Signing up

Open the [sign-up form](<https://app.dns.mobile.management/signup/>) and enter your name, organisation, work email, approximate device count and intended use. Include enough detail to explain the deployment you're planning.

You'll receive a six-digit verification code by email, valid for about 15 minutes. Enter it to create your tenant. If it doesn't arrive, check spam or request another code after the roughly one-minute wait. The result page shows:

- **Tenant ID** - the ten-character identifier for your organisation.
- **Private DNS hostname** - the address your devices use, in the form `<profile>-<tenant>.dns.mobile.management`. You pick the profile name; the tenant and zone are fixed and shown to you here.
- **Enrolment key** - the secret the app uses to enrol devices, in the form `dg1_<tenant>_<secret>`. It goes into managed configuration.
- **Management code** - used to administer the tenant through the Dashboard. Keep it out of device configuration.

Save the enrolment key and management code in a password manager before leaving the page. They're shown once and can't be retrieved afterwards. If you lose the enrolment key, rotate it and update the managed configuration used for enrolment.

## Setting up your devices

Deploy the app with its managed configuration, confirm enrolment, then set Private DNS. The enrolment_key is required. Set dns_hostname explicitly for this deployment, even though the app can infer it in most circumstances, it’s better to allow the DNS app to verify.

### Install the app and set managed configuration

Install org.bayton.manageddns on your fully managed devices and configure these keys:

| Key | What it is |
| --- | --- |
| enrolment_key | Your tenant's enrolment key, `dg1_<tenant>_<secret>`. Treat it as a secret. |
| dns_hostname | The Private DNS hostname for the profile these devices belong to. |

Set dns_hostname explicitly so the intended profile is clear in your EMM and when troubleshooting.

In AMAPI, the minimum [application policy](<https://developers.google.com/android/management/reference/rest/v1/enterprises.policies#ApplicationPolicy>) looks like this:

```json
{
  "applications": [
    {
      "packageName": "org.bayton.manageddns",
      "installType": "FORCE_INSTALLED",
      "managedConfiguration": {
        "enrolment_key": "YOUR_ENROLMENT_KEY",
        "dns_hostname": "kiosks-k3mxq2xv7a.dns.mobile.management"
      }
    }
  ]
}
```

Replace YOUR_ENROLMENT_KEY with your tenant's key and the example hostname with your profile's hostname. Add this entry to your existing applications list, preserving the other apps and any existing settings for this app.

Confirm that the app has enrolled before applying Private DNS. On the pilot devices, open the app and check Details for IT.

Devices sharing a profile should receive identical filtering configuration. Use a separate profile name for each policy, for example staff handsets and customer-facing kiosks. The profile name is the part before the tenant ID in the hostname.

The following policy settings are optional. Defaults apply when a key is absent.

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| mode | choice | blocklist | blocklist (block the listed names, allow the rest) or allowlist (allow only the listed names). |
| blocked_domains | string | empty | Domains to block. |
| allowed_domains | string | empty | Allowed names in allowlist mode, or exceptions to the blocklist in blocklist mode. An empty allowlist produces a warning. |
| upstream | choice | default | default, cloudflare, google or quad9. Default and Cloudflare use the standard pool; Google and Quad9 need the operator to activate upstream choice first. |
| block_response | choice | nxdomain | nxdomain or null_ip. What a blocked name resolves to. |
| allow_management_domains | boolean | true | Include the service's device-management allowances. Leave enabled unless you've confirmed that your management services remain reachable without them. |
| block_doh_bypass | boolean | true | Ask the resolver to block known public encrypted-DNS services by name. It won't catch everything. |

Separate domain rules with newlines, commas or whitespace. A # starts a comment to the end of the line, and hosts-file IP literals are ignored. example.com covers the domain and its subdomains, =example.com matches only that domain, and *.example.com is accepted as the domain-and-subdomains form. Invalid rules are dropped and reported. The app refuses the entire policy above 10,000 combined normalised rules or 256 KiB of encoded policy.

For overlapping rules, the server selects the most specific match. An allow wins at equal specificity. Allowing example.com does _not_ override a block for ads.example.com.

### Set Private DNS

Once the app has its configuration and has enrolled, point Private DNS at your hostname. In AMAPI:

```json
{
  "deviceConnectivityManagement": {
    "privateDnsSettings": {
      "privateDnsMode": "PRIVATE_DNS_SPECIFIED_HOST",
      "privateDnsHost": "kiosks-k3mxq2xv7a.dns.mobile.management"
    }
  }
}
```

Replace the example with your profile's hostname, matching dns_hostname in the app configuration. Specified-host mode prevents users changing the Private DNS setting.

### Keep the app and the setting in place

On Android 11 and later, disable user control to prevent users force-stopping the app or clearing its data, and to reduce App Standby deferral. In AMAPI, add this field to the app's existing policy entry. Keep its installType and managedConfiguration fields:

```json
{
  "applications": [
    {
      "packageName": "org.bayton.manageddns",
      "userControlSettings": "USER_CONTROL_DISALLOWED"
    }
  ]
}
```

Where your EMM supports application roles, SYSTEM_HEALTH_MONITORING provides power and background-execution exemptions on Android 14 and later. These can help the app continue its background checks. Check your EMM's role support and signing-certificate requirements before assigning it. Neither the role nor disabled user control guarantees a policy-update deadline ([UserControlSettings](<https://developers.google.com/android/management/reference/rest/v1/enterprises.policies#UserControlSettings>), [RoleType](<https://developers.google.com/android/management/reference/rest/v1/enterprises.policies#RoleType>)).

Android enforces Private DNS independently of the companion app. Stopping the app does not switch filtering off. Use the resolver checks to confirm protection on the current network.

## Rolling it out

Start with a small pilot group. The resolver must be reachable over TCP 853, and the device clock must be sufficiently accurate for TLS validation. If the resolver is unreachable, strict Private DNS can leave the device without working DNS.

A device without working DNS may also lose contact with your EMM, preventing it from receiving a policy change to recover. Test your networks, device models and EMM before deploying across the estate. Include a recovery test so you know how to restore connectivity if the resolver cannot be reached.

If a tenant is suspended or deactivated, the resolver continues to allow Google's Android-management and connectivity services for devices using that tenant's hostname. Other lookups are refused until the tenant is restored or Private DNS is changed. If your EMM relies on its own domains, [get in touch](<https://bayton.org/contact/>) before deployment to arrange the tenant's recovery allowances. These allowances require the resolver to remain reachable.

### How policy takes effect

The app reports each device's configuration to the server. By default, a profile adopts a policy once enough eligible devices report it: 10% of the eligible devices, rounded up, with a minimum of 3 and a maximum of 10, capped at the number of eligible devices. Among policies meeting that threshold, the newest qualifying transition wins. Routine heartbeats and the time of your latest EMM update do not by themselves determine which policy takes effect. If no policy reaches the threshold, the profile has no effective policy yet and the service's configured pre-policy behaviour applies.

A one-device profile needs that device's vote. A two-device profile needs both devices to agree. In larger profiles, a policy can qualify with support from a minority of devices. Keep each profile to devices receiving the same managed configuration, and investigate a divergent state in the EMM. The operator can change the consensus mode and threshold settings, so confirm the settings used by your tenant.

The background worker is scheduled every 15 minutes when connected. Doze, standby, network availability and server backoff can delay it, so there is no guaranteed maximum propagation time. After a change, the app may make further checks within the same sync to confirm the effective policy.

## Checking a device

Open the app and it shows one of:

- **Protected** - filtering confirmed on the current network.
- **Updating** - settings are being applied or checked; the previous policy may still be live.
- **Not protected** - it can't confirm protection, or there's a configuration problem.
- **Needs attention** - an issue such as failed registration needs investigation, while filtering may still be working.
- **Offline** - no network to check against.

If a device isn't **Protected**, open **Details for IT**. It shows the actual Private DNS configuration, filtering state, configured upstream, device ID, last report and app version. The upstream is the device's requested provider, which may differ from the profile's effective policy. Include these details when asking for help.

If your EMM supports keyed app states, it receives sync (registration and policy result), enforcement (whether strict Private DNS is active for the expected hostname), check (the resolver observation) and policy (requested mode, upstream, rule count, fingerprint and configuration problems). Feedback delivery is asynchronous and best effort. It can help you monitor the estate, but may lag behind the device.

## What DNS filtering does and doesn't cover

Forced Private DNS governs the device's _system_ resolver. It covers apps and browsers that use the operating system to resolve names. It cannot enforce filtering on every connection an app makes.

Apps can bypass Private DNS by using their own resolver, sending DNS-over-HTTPS (DoH) or DNS-over-TLS (DoT) to another service, or connecting directly to a hard-coded IP address. Previously cached answers can also remain usable. **Protected** confirms filtering through the system resolver on the current network.

A few practical consequences:

- **Browsers can use their own encrypted DNS.** Where your managed browser exposes [DnsOverHttpsMode](<https://chromium.googlesource.com/chromium/src/+/main/components/policy/resources/templates/policy_definitions/Miscellaneous/DnsOverHttpsMode.yaml>), set it to off and check the effective policy on the device. In Chrome, use [chrome://policy](<https://support.google.com/chrome/answer/9281740?co=GENIE.Platform%3DAndroid&hl=en>). Confirm support for the browser version and EMM you're deploying, and test other browsers before allowing them. block_doh_bypass requests blocking of known public encrypted-DNS services by name, but cannot cover every service or connections made directly to IP addresses.
- **There's no block page.** A blocked name returns NXDOMAIN by default, or null addresses when block_response is set to null_ip. The browser displays its own connection error. Serving a branded block page over HTTPS would require TLS interception and a certificate trusted by the device.
- **To cover an app's own DNS,** you need a control that handles its traffic, such as an always-on VPN in lockdown mode with filtering. Assess that separately if the requirement extends beyond system DNS.

Test the apps you intend to deploy before deciding whether DNS filtering meets your requirements, especially where users can install their own apps.

## Managing the tenant afterwards

Use managed configuration in your EMM for device filtering policy. Use the [Dashboard](<https://app.dns.mobile.management/dashboard>) to view devices and profiles, revoke or block devices, rotate credentials, change tenant-wide policy settings or delete the tenant. Sign in with your **tenant ID and management code**, then enter the six-digit login code sent to your sign-up email address.

If you lose the management code, [get in touch](<https://bayton.org/contact/>) about recovery. I'll need to verify your authority to administer the tenant before resetting it.

## Before wider deployment

Confirm enrolment on the pilot devices, apply Private DNS and check that the app reports Protected. Test the apps and domains your organisation needs, including access to your EMM, then test recovery from a connectivity problem. Roll out to the rest of the estate once you're satisfied with the results.

If you need help, [get in touch](<https://bayton.org/contact/>) with the name of your EMM, the Android version and the information shown under **Details for IT**. Please leave the enrolment key and management code out of the request.
