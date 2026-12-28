# droidstation

**One desktop app for Android app security testing.**

![droidstation start page with the test steps as buttons](images/home.png)

## What is droidstation?

Testing an Android app needs about ten separate tools. droidstation puts them in one window and shows every command it runs, so you can learn it and run it by hand.

**Made with:** Python, Qt, Frida

## Features

- Pull an app from a phone and read its code, manifest and secrets
- Make an automatic report with MobSF
- Watch the app's network traffic with mitmproxy or Burp
- Hook functions with Frida, also on a phone without root
- Collect findings and export a report

## How to use it

1. Connect a phone by USB, or start an emulator.
2. Pick the app and pull its APK.
3. Follow the buttons from top to bottom: read, scan, watch, hook.
4. Export the report.

## Good to know

Only for apps and devices you own or have written permission to test.

---

[← All tools](../README.md)
