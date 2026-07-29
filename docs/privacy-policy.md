---
title: PixelFX Privacy Policy
permalink: /privacy-policy/
---

# PixelFX Privacy Policy

Last updated: July 29, 2026

PixelFX is an Android app by PixelParadiseBangladesh for controlling local LED lighting from microphone audio, playback audio, screen color sampling, WLED devices, HyperHDR Adalight USB devices, and optional ADB/scrcpy capture. It also includes a user-started TV Compatibility Test that helps determine whether specific video content can be captured for Screen Sync.

## Data PixelFX Processes

PixelFX processes the following data only when you use the related feature:

- Microphone audio levels for music-reactive LED effects.
- Playback audio captured through Android MediaProjection for device-audio lighting.
- Screen frames captured through Android MediaProjection for screen-sync lighting.
- Screen frames and locally calculated compatibility results produced while you run the TV Compatibility Test.
- Screen and playback streams from the bundled scrcpy server when you enable Wireless debugging and choose scrcpy ADB capture.
- Local network addresses for user-configured WLED devices.
- USB device metadata and permission state for HyperHDR Adalight devices.
- ADB pairing port, pairing code, ADB TCP port, and pairing status for Wireless debugging setup.
- App settings, saved device addresses, LED layout settings, effect settings, and consent acknowledgements.

## Local Processing

PixelFX processes microphone audio, playback audio, screen frames, compatibility-test results, scrcpy streams, USB details, local network addresses, and ADB pairing data on your device. ADB pairing codes are used only to pair with your own device through Android Wireless debugging. PixelFX does not upload captured audio, screen content, compatibility-test results, or ADB pairing codes to PixelParadiseBangladesh servers.

## TV Compatibility Test and Display Over Other Apps

When you start the optional TV Compatibility Test, PixelFX may request Android's `Display over other apps` permission (`SYSTEM_ALERT_WINDOW`). PixelFX uses this permission only to show a non-interactive test panel over the video app or content you choose to test. The panel displays a local capture preview, test progress, and a result indicating whether the tested content appears capturable, black, protected, or inconclusive.

The overlay does not receive taps or keyboard input, control other apps, inspect installed apps, identify the tested app by name, read account information, or bypass digital rights management (DRM). Protected content may appear black to Android screen capture; PixelFX reports that practical observation but does not defeat or circumvent the protection.

Screen frames and compatibility results are processed locally while the user-started test is running. They are not saved to persistent storage or uploaded to PixelParadiseBangladesh servers. The overlay is removed when the test stops or its service ends. You can deny or revoke `Display over other apps` permission at any time through Android system settings; the compatibility-test overlay will not operate without it.

## Local Device Communication

PixelFX can send LED color data to devices you configure, including WLED controllers over your local network and HyperHDR Adalight devices over USB serial. WLED devices commonly use local HTTP or UDP APIs, so PixelFX permits cleartext traffic for user-configured local device addresses.

## Storage

PixelFX stores app settings on your device, including selected output devices, saved WLED addresses, ADB port settings, LED layout settings, effect settings, and disclosure consent versions. TV Compatibility Test screen frames and results are not saved to persistent storage. Clearing app data removes the saved local settings.

## Third-Party Components

PixelFX includes third-party Android libraries and the scrcpy server component for optional ADB-based capture. Third-party notices are included in the app repository in `THIRD_PARTY_LICENSES.md`.

## Sharing

PixelFX does not sell personal data. PixelFX does not share captured microphone audio, playback audio, screen content, or compatibility-test results with PixelParadiseBangladesh servers or third parties.

## Contact

For privacy questions, contact PixelParadiseBangladesh through the following channels:

- Email: pixelparadisebangladesh@gmail.com
- Public Page: https://www.facebook.com/pixelparadisebangladesh
