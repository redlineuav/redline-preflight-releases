# Redline Preflight — releases

Published releases of **Redline Preflight**, an Android application for UAS preflight planning on
ground control station tablets. It calculates the geofence and Operational Volume settings for a
site from the aircraft configuration, conductor height and site geometry.

**This repository holds releases only. There is no source code here.**

Published by **Redline Aerials, LLC**.

---

## What is in a release

| File | What it is |
|---|---|
| `RedlinePreflight-<version>.apk` | The signed installer. |
| `update.json` | The version manifest the app reads on launch to decide whether an update exists. |

The app checks `releases/latest/download/update.json`, compares the version against its own, and offers
the update. It never downloads anything without being told to.

## Verifying what you downloaded

Every release is signed with the same key, and **Android refuses to install an update signed with a
different one.** That check is enforced by the operating system on every install, and it is what
establishes that a build is genuine. A file that is not ours cannot replace an installed copy; the
install simply fails.

To compare a download against a build you already trust, the Android SDK's `apksigner` prints the
signing certificate of each:

```
apksigner verify --print-certs RedlinePreflight-<version>.apk
```

Two files reporting the same certificate came from the same source. **If you need the reference
fingerprint to check a build in isolation, ask Redline for it directly** rather than taking it from a web
page.

Each release's `update.json` also carries the APK's **SHA-256 file hash**, which the app verifies before
handing the file to Android's installer — that catches a download truncated by a poor link.

## Installing

These builds are distributed directly rather than through an app store, so Android will not install one
until you allow the app doing the installing. The permission is called **Install unknown apps** (some
devices say *Install from unknown sources*) and lives under **Special app access** in Settings. The exact
path varies by manufacturer and Android version, so search Settings for "unknown apps".

Grant it to whichever app is doing the installing — your browser for the first install, and Redline
Preflight itself for updates after that. It is a one-time step per device.

**First install:** on the tablet, open the latest release on this page, tap the `.apk`, and install it.
After that, the app offers each new release itself.

## Requirements

- Android 10 (API 29) or later.
- Internet access only for the update check; the calculator works offline.

## Licence

All rights reserved. Released here for use by authorised operators; this is not an open-source release.
