# isonet

**Run chosen apps in their own network, where the VPN tunnel is the only way out.**

![isonet window with two connected namespaces](images/isonet.png)

## What is isonet?

A normal VPN covers the whole PC, and apps can leak when it stops. isonet puts chosen apps in a separate network. If the tunnel stops, those apps lose internet and the rest of the PC works as usual.

**Made with:** Rust, WireGuard, egui

## Features

- One tunnel for each group of apps
- No tunnel means no internet for these apps, so no IP leak
- Speed limit for each group
- Check, diagnose and repair buttons
- Window and command line

## How to use it

1. Create a network:

   ```bash
   isonet ns add media --accept-tos
   ```
2. Add an app to it:

   ```bash
   isonet app add media stremio -- stremio
   ```
3. Start the app inside:

   ```bash
   isonet run media stremio
   ```

---

[← All tools](../README.md)
