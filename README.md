# LumaBeat

A lightweight Windows desktop music overlay, live wallpaper engine, spatial control dock, and audio-reactive 360° edge visualizer. LumaBeat sits quietly on your desktop, follows your active music player, and stays completely out of your way until you need it.

![LumaBeat Ambient Minimalist](ambient.png)

<details>
  <summary>View Full Immersion Mode Preview</summary>
  <br />
  <img src="immersion.png" alt="LumaBeat Full Immersion" />
</details>

## Download

Get the latest Windows release from the **[Releases](../../releases)** page:

* **Installer (Recommended):** `LumaBeat_<version>_x64-setup.exe` — Standard Windows installer with Start Menu shortcuts (no admin privileges required).
* **Portable (No Install):** `lumabeat.exe` — Standalone executable, run directly without installation.

> **Windows SmartScreen Note:** Because LumaBeat is an independent app without a paid code-signing certificate, Windows Defender SmartScreen may show a *"Windows protected your PC"* warning on first launch. Click **More info → Run anyway** to proceed.

## Features

* **Native Desktop Wallpaper Mode (`WorkerW`):** Turn your desktop into a music-reactive canvas behind your icons with two presets:
  * **Ambient Minimalist:** Album-colored gradient backdrop with a clean **Clock** or **Day** header.
  * **Full Immersion:** Full-screen blurred album atmosphere with synchronized kinetic lyrics.
* **360° Audio-Reactive Edge Glow:** Real-time WASAPI audio-reactive screen-edge visualizer supporting **Album (Duo-Tone)** color blending and smooth **RGB** spectrum mode. Automatically dims when focusing other apps and drops to 0% GPU load when paused.
* **GPU Auto-Pause (Occlusion Detection):** Automatically detects maximized or fullscreen windows and pauses wallpaper animations and WASAPI capture whenever the desktop is covered.
* **Desktop-Pinned Spatial Overlay:** Stays pinned to your desktop layer like a Rainmeter widget with selective click-through—empty space never blocks your desktop icons or clicks.
* **Multi-Source Playback:** Built for Spotify Desktop and a built-in YouTube Music player (with live queue sync), plus native Windows SMTC support for Apple Music and other desktop media players.
* **Visual Modes:** Switch between a 3D Cover Flow carousel, Continue Playing queue panel with live equalizer, and Kinetic Synced Lyrics powered by LRCLIB.
* **Lightweight by Design:** Built with Tauri v2 and Rust for low memory footprint and minimal background resource usage.

## Controls & Shortcuts

| Action | Shortcut / Input |
| :--- | :--- |
| **Show / Hide Widgets** | `Alt + H` or **Eye** button in Control Dock |
| **Show / Hide Widgets (Tray)** | Left-click System Tray icon |
| **Tray Menu (Toggle Widgets, Wallpaper, Edge-Glow, Quit)** | Right-click System Tray icon |
| **Navigate Cover Flow** | `←` / `→` arrow keys or mouse scroll |

## System Requirements

* **OS:** Windows 10 or Windows 11 (64-bit)
* **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on Windows 11)

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Open an issue in the **[Issues](../../issues)** tab.

## License

Copyright © 2026 Fadhlul Hadi. All rights reserved. See [LICENSE](LICENSE) for details.
