<p align="center">
  <img src="assets/banner.png" alt="Void Motion — the fast, private motion graphics and video editor for Android" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/niu198-beep/VoidMotion?style=for-the-badge&label=Latest&color=8B5CF6&labelColor=1B1233"></a>
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/niu198-beep/VoidMotion/total?style=for-the-badge&label=Downloads&color=8B5CF6&labelColor=1B1233"></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white&labelColor=1B1233">
  <img alt="Apache 2.0" src="https://img.shields.io/badge/Licence-Apache--2.0-8B5CF6?style=for-the-badge&labelColor=1B1233">
</p>

<p align="center">
  <b>Fast, private motion graphics &amp; video editor for Android.</b><br>
  No ads &nbsp;·&nbsp; No accounts &nbsp;·&nbsp; No tracking &nbsp;·&nbsp; Everything stays on your device
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇&nbsp; Download the latest release</b></a>
</p>

---

## Download

Pick the APK that matches your phone from the [Releases page](../../releases/latest). Every build has the same app id (`app.voidmotion`), version and signing key, so you can switch builds later and keep your projects and updates.

| APK | Phone | Android |
| --- | --- | --- |
| **`VoidMotion-1.7.0-arm64.apk`** | 64-bit ARM (most phones since ~2020) | **13 (API 33) and newer** — Latest build, every feature |
| **`VoidMotion-1.7.0-compat-arm64.apk`** | 64-bit ARM | **8–12 (API 26–32)** — Compatible build |
| **`VoidMotion-1.7.0-compat32-arm.apk`** | 32-bit ARM (Android Go, older phones) | **8 and newer (API 26+)** — Compatible build |

**Installing**

1. Open the release on your phone and tap the APK for your device (or copy it from a PC).
2. If Android asks, allow installing apps from this source.
3. Open Void Motion — no account, no sign-in, no internet needed.

To update, install a newer APK over the old one. Your projects and settings stay.

> **Compatible builds** run on Android 8 and newer. A few features that need Android 13+ are shown locked with a note saying what they need. The app needs Vulkan 1.1 or OpenGL ES 3.0.

---

## What's new in 1.7.0

- **Export presets for any app** — Best quality, Balanced, Small size and Fast export. Each preset adapts to your scene, never upscales, never changes your canvas shape, and keeps your codec, container, audio format and transparency.
- **Redesigned export screen** — Preset cards that show the real result for your scene, a space / size / time summary, grouped video settings and a tidier done screen.
- **App-wide Void interface** — A true-black and violet refresh across home, settings, onboarding, tools, templates, community, themes and the editor chrome.
- **Faster exports** — Export timing no longer blocks every frame, draw-time estimates share a larger cache, and cancelling long ProRes / transparent exports stops on the next frame.
- **Polish** — Bigger touch targets and a visible Backup settings icon.

---

## Features

| | |
| --- | --- |
| 🎬 **Layers & timeline** | Shapes, text, images, video, audio, drawings, groups, 3D models and lights. Trim, split, parent, mask, snap and switch between layers and tracks. |
| ✨ **260+ effects** | Shake, glow, blur, distort, colour grading, VHS, datamosh, glass, 2D bones, audio react, true motion blur, 3D objects, text animators and more — with animated previews. |
| 🔑 **Keyframes that feel right** | Animate any value with cubic Bezier, bounce, elastic, cyclic, random or stepped easing, edited on a graph. |
| 🔄 **Transitions & animations** | One-tap transitions between clips and IN / OUT / LOOP animations for any layer, stored as ordinary editable keyframes. |
| 🤖 **AI tools on-device** | Background removal, captions, smooth slow motion, depth and more — with models sized for your phone and licence-clean sources. |
| 📤 **Export anything** | MP4, MOV, MKV, WebM, GIF, audio-only (WAV, FLAC, M4A, OGG, MP3), image sequences and single frames. Presets do the tuning for you. |
| 🎨 **Shapes, text & drawing** | Vector paths with point editing, rotoscoping masks, SVG import, freehand pen/brush, palettes, 50 built-in fonts and 100+ downloadable fonts. |
| 🎵 **Audio tools** | Mix with EQ, reverb, echo and compressor, mark beats, react effects to sound, and turn text into speech offline. |
| 💾 **Projects that stay safe** | Version history, crash recovery, and backup to a file or your own WebDAV server. |
| 🌍 **32 languages** | A full interface and help pages translated for editors around the world. |

Void Motion also opens Alight Motion scene XML files and `.amproj` packages, and exports scene XML in the same format. Projects save as `.absproj`.

---

## Built for real phones

- **Honest preview** — Full preview never silently drops resolution. Auto lowers quality *before* heavy sections, shows its divisor, and tells you when memory pressure changes it.
- **Device presets** — First install detects your chipset, GPU and RAM (Snapdragon, MediaTek, Exynos, Unisoc) and tunes preview, cache and proxies for Low / Mid / High tiers. Export quality never changes.
- **Exact effects by default** — Glow, blur and feather render at full resolution. Faster soft effects are an explicit opt-in, never a silent downgrade.
- **Smart caches** — Steady layers are reused instead of re-rendered, editing one layer does not throw away the whole project cache, and low-end phones get smaller budgets earlier.
- **Export pipeline without waste** — No per-sample effect-chain reruns, no oversized zoom rasters, no per-frame GPU drains.

---

## Privacy by design

- **No ads, no analytics, no accounts, no telemetry, no crash uploads, no update phone-home.**
- **Nothing is uploaded.** Projects, imported media, exports, backups and crash reports stay on your device.
- **Network features only run when you start them** — optional model / font / community downloads from upstream AbsentMotion hosting (SHA-pinned where applicable), WebDAV backup to *your* server, and Edit from phone / MCP over your own Wi-Fi.
- **Cleartext HTTP is blocked**, and the app has no install-packages or self-update permission.
- **Cloud backup excludes** paired-device keys, all settings, custom-tool data, downloaded models and crash logs.

Read the full [privacy policy](PRIVACY.md).

---

## Credits & licence

Void Motion is a free fork of **[AbsentMotion](https://github.com/Comett1225/AbsentMotion)** with its own identity, interface, performance work and export pipeline.

> **Based on AbsentMotion by the AbsentMotion authors, https://github.com/Comett1225/AbsentMotion**

Released under the **Apache License 2.0**. The licence, required notices and third-party credits are included in this repository:

- [LICENSE](LICENSE) — Apache License 2.0
- [NOTICE](NOTICE) — AbsentMotion attribution
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — every third-party library and its licence

The same licences and credits are shown inside the app under **Settings → About → Open source licences**.

Void Motion is an independent project. It is not affiliated with, endorsed by or sponsored by AbsentMotion, Alight Creative (Alight Motion), ByteDance or CapCut. Alight Motion and CapCut are trademarks of their owners.

---

<p align="center">
  <sub>Built for Android. Your projects never leave your device.</sub>
</p>
