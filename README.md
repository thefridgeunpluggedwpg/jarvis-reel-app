# Jarvis Reel (web app)

A private, on-device video and audio editor you can install on your phone or computer.
Published by **Hammer and Pixel Studios**. Based on [OpenReel Video](https://github.com/Augani/openreel-video) by Augustus Otu (MIT).

**Open it: https://thefridgeunpluggedwpg.github.io/jarvis-reel-app/**

## Install
- **Android / Chrome / Edge:** open the link, tap **Install Jarvis Reel** (or the browser menu, then *Install app*).
- **iPhone / iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Privacy
Your video, audio and projects stay on your device (browser storage). No analytics or telemetry. The upstream cloud
(shares, collaboration, template gallery) is switched off. Optional features download open models/libraries from public
CDNs when you first use them (see THIRD-PARTY-NOTICES.txt). The first visit reloads once so the app can enable the
cross-origin isolation its WASM needs (GitHub Pages cannot set those headers).

## Limits
Large editors need a recent phone. Export uses the browser's WebCodecs/WebGPU: it works best in current Chrome/Edge/Safari on
a capable device; very long or 4K projects may be slow or run out of memory on phones.

## What this repo is
This repo holds the **built static site** (the `index.html` + `assets/` you see). The MIT license only requires the
notice, which is in `LICENSE` and `NOTICE`. Every change from upstream is in `JARVIS-CHANGES-vs-upstream.diff`; get the full
upstream source at the link above.

MIT License, Copyright (c) 2024-2026 Augustus Otu and Contributors. See `LICENSE`.
