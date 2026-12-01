# LumaBeat

A lightweight Windows desktop music overlay, spatial control dock, and audio-reactive 360° edge visualizer. LumaBeat sits quietly on your desktop, follows your active music player, and stays completely out of your way until you need it.

<!-- Upload screenshot ke repo lalu hapus tanda komentar di bawah -->
<!-- ![LumaBeat Preview](preview.png) -->

## Download

Get the latest Windows release from the **[Releases](https://github.com/fadlll/LumaBeat-Releases/releases/latest)** page:

- **Installer (Recommended):** `LumaBeat_0.1.0_x64-setup.exe`
- **Portable (No install):** `lumabeat.exe`

> **Windows SmartScreen Note:** Because LumaBeat is an independent app without a paid code-signing certificate, Windows Defender SmartScreen may show a *"Windows protected your PC"* warning on first launch. Click **More info** → **Run anyway** to proceed.

## Features

- **360° Audio-Reactive Edge Glow**  
  Subtle, album-art-colored screen-edge visualizer powered by real-time Windows audio capture (WASAPI). Automatically dims when you focus on other apps and goes completely idle (0% GPU) when music is paused.
- **Desktop-Pinned Spatial Overlay**  
  Stays pinned to your desktop layer like a Rainmeter widget with selective click-through—empty space never blocks your desktop icons or mouse clicks.
- **Multi-Source Playback**  
  Works seamlessly with **Spotify**, **Apple Music**, and other Windows media players, plus includes a **built-in YouTube Music player** with live queue sync.
- **Visual Modes**  
  Switch between a **3D Cover Flow** carousel, **Continue Playing** queue panel, and **Kinetic Synced Lyrics** powered by LRCLIB.
- **Lightweight by Design**  
  Built with Tauri v2 and Rust for low memory footprint and minimal background resource usage.

## Controls & Shortcuts

| Action | Shortcut / Input |
| --- | --- |
| Show / Hide Overlay | `Alt + H` |
| Show / Hide Overlay | Left-click System Tray icon |
| Tray Menu (Toggle Widget, Toggle Edge-Glow, Quit) | Right-click System Tray icon |
| Navigate Cover Flow | `←` / `→` arrow keys or mouse scroll |

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on Windows 10/11)

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Open an issue in the **[Issues](https://github.com/fadlll/LumaBeat-Releases/issues)** tab.

## License

Copyright © 2026 Fadhlul Hadi. All rights reserved. See [LICENSE](LICENSE) for details.
