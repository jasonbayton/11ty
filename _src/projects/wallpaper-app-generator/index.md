---
title: WALLPAPER APP GENERATOR
parent: Projects
titleimage: '/img/bayton_logos/app_generator_hero.svg'
date: '2026-12-28'
status: publish
author: 'Jason Bayton'
excerpt: 'Browser-generated Android apps that set and keep the wallpaper on managed devices.'
type: page
layout: project.njk
---

**WALLPAPER APP GENERATOR is a browser-based tool that produces signed Android apps that set the wallpaper on managed devices, and put it back at the next restart if someone changes it.**

## How does it work?

Build an app at [gen.bayton.org/wallpaper](https://gen.bayton.org/wallpaper/), using either Studio or the classic form. Give it an image URL, upload an image to build into the app, or do both and use the built-in image as a fallback. You get back a signed APK or AAB, the source, a config file you can import next time, and an update code for rebuilding the same app. The config doesn't include your image, so keep a copy of that.

Deploy it with your EMM. The app sets the home screen, the lock screen or both. It puts your wallpaper back when the device restarts and is unlocked, and checks your EMM's configuration for a new one on a schedule.

## Changing the wallpaper later

Send a new `wallpaper_url` in managed configuration and the app picks it up at its next check, with no rebuild. Give the new image a new URL: if you replace the file behind the old one, the app won't notice until the device restarts or somebody taps the status line.

These can all be changed from your EMM:

| Key | Description |
|-----|-------------|
| `wallpaper_url` | Direct link to the image. Send it blank to use the one built in, if you added one |
| `apply_to` | `home`, `lock` or `both` |
| `check_interval_minutes` | How often to check for changes, from 15 to 1440 |
| `allow_http` | Turns plain HTTP off, or back on, in an app built with it on. It can't be turned on in an app built without it |

The app also reports back through keyed app states, so you can see from your EMM whether the wallpaper was applied.

From 1.7.0, if your EMM sends something the app can't use, like an `apply_to` it doesn't recognise, it keeps the last good configuration, or tries the one it was built with if there isn't one. `configuration_status` tells you what was wrong. If your EMM sets `restrictions_pending`, the app keeps using the configuration it has until the rest arrives.

## Before you deploy

- Android won't let a newly installed app run until it's been started once. A custom DPC EMM can do that for you. With AMAPI, build the app with role activation turned on and [assign it an application role](/blog/2026/09/waking-app-generator-apps-with-amapi-role-support/). Otherwise, open it once on each device.
- If a download fails, the app uses the last copy it saved, then the built-in image. If the device is just offline, it leaves the wallpaper as it is.
- For an image on your local network, Android 17 and later need `android.permission.ACCESS_LOCAL_NETWORK` granted. The app asks when it's opened, but grant it from your EMM if nobody's going to open it.
- If your EMM blocks wallpaper changes with `DISALLOW_SET_WALLPAPER`, the app can't get around it.
- Apps need Android 9 or later.

## What does it cost?

It's **free**, like the [other generators](https://gen.bayton.org/).

<a class="button" href="https://gen.bayton.org/wallpaper/">Open WALLPAPER APP GENERATOR</a>
<a class="button" href="release-notes/">Release notes</a>
