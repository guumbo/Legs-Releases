# Legs

Legs is a GPS tracking app for Android that records your outbound and return trips, so you can see how far you went, how fast you moved, and how much climbing you did along the way. It shows live stats while you ride or walk, and lets you save each trip as a GPX or XML file to share or review later.

## Download

👉 **[⬇ Download com.GuumboWerx.legs.apk (v4.0.0)](https://github.com/guumbo/Legs-Releases/releases/download/v4.0.0/com.GuumboWerx.legs.apk)**

*Or browse all versions on the [Releases page](https://github.com/guumbo/Legs-Releases/releases/)*

## Features

- **Two-leg tracking:** Record an outbound leg and a return leg separately, with totals for the full trip.
- **Live stats:** See current speed, altitude, bearing (as degrees and compass points), distance, and elapsed time.
- **Auto-pause:** Recording pauses automatically when you stop moving, and resumes when you start again.
- **Save your trips:** Export tracks as GPX files for mapping apps, or as XML leg files.
- **Remaining distance and ETA:** Track progress toward your planned distance and estimated arrival time.
- **Adjustable settings:** Tune auto-pause delay, drift and altitude noise thresholds, and the GPS accuracy limit to suit your activity.

## Installing the App (Sideloading)

Sideloading installs an app directly from an APK file instead of from the Google Play Store.

1. **Download the APK.** On your Android device, open the download link above in your browser and tap the file when it finishes downloading.
2. **Allow installs from this source.** If Android blocks the install, you'll see a prompt such as *"For your security, your phone is not allowed to install unknown apps from this source."* Tap **Settings** in that prompt, then turn on **Allow from this source** for your browser or file manager.
   - On some devices, this is found under **Settings > Apps > Special app access > Install unknown apps**.
3. **Return and install.** Go back to the downloaded file and tap **Install**.
4. **Finish setup.** When the install completes, tap **Open**. Grant the location and storage permissions when prompted (see below).
5. **Optional: turn off the source permission.** Once installed, you can turn **Allow from this source** off again.

> Sideloaded apps are not automatically updated. To update, download and install the newer APK.

## Permissions

Legs asks for the following permissions on Android:

| Permission | What it's used for |
|---|---|
| **Precise location** (fine location) | Reads your exact GPS position to record your route, speed, and distance. |
| **Approximate location** (coarse location) | Provides a fallback location when precise location isn't available. |
| **Internet** | Lets the app load map and online services when needed. |
| **Network state** | Checks whether you're connected, so the app knows when online features are available. |
| **Read storage** | Lets the app open files you've saved previously. |
| **Write storage** | Lets the app save your trip files (GPX and XML) to your device. |

Legs does not ask for your contacts, camera, microphone, or messages.

## Feedback

Found a bug or have a feature request? Open an issue on this repository.
