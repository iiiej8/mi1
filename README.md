<div align="center">

# r61 by rd

**PS4 Jailbreak Web Loader — Tested & Working on Firmware 14.04**

[![Firmware](https://img.shields.io/badge/PS4%20Firmware-14.04-e11d38?style=for-the-badge&logo=playstation&logoColor=white)](#supported-firmware)
[![Status](https://img.shields.io/badge/Status-Tested%20%26%20Working-00ff88?style=for-the-badge)](#overview)
[![Payloads](https://img.shields.io/badge/Payloads-GoldHEN%20%7C%20HEN-ff2e4c?style=for-the-badge)](#usage)
[![Theme](https://img.shields.io/badge/UI-Red%20%26%20Black%20Stars-050507?style=for-the-badge)](#features)

<br>

<!-- استبدل الرابط التالي برابط شعار المشروع المرفوع في مستودعك على GitHub -->
<img src="./assets/logo.png" alt="r61 by rd Logo" width="160" />

</div>

---

## Overview

**r61 by rd** is a clean, fast web-based jailbreak interface built for **PlayStation 4** with a **red and black** aesthetic and **falling white stars** in the background. It includes firmware detection, offline cache support (`cache.appcache`), controller-friendly navigation, and payload selection (**GoldHEN** or **HEN**), verified and working on **PS4 Firmware 14.04**.

---

## Screenshots & Preview

> **Note:** Replace the image paths below with your actual screenshots inside your GitHub repository (for example `./assets/home.png` and `./assets/loading.png`).

| Main Interface (`index.html`) | Jailbreak Loader (`load.html`) |
| :---: | :---: |
| <img src="./assets/home-preview.png" alt="Main Interface Preview" width="380" /> | <img src="./assets/load-preview.png" alt="Loader Screen Preview" width="380" /> |
| Firmware check, cache status & payload picker | Live jailbreak execution & status feedback |

---

## Features

- **Tested on 14.04:** Configured and verified for PS4 firmware `14.04` with automated parameter handling before `./js/jb.js` starts.
- **GoldHEN & HEN Support:** Quick payload choice with keyboard / PS4 D-pad navigation (`ArrowLeft` / `ArrowRight` / `X`).
- **Offline Cache Ready:** Uses `manifest="cache.appcache"` with cache status and update notifications.
- **Red & Black Starfield UI:** High-contrast dark & crimson theme with animated falling white stars across pages.
- **Optional 14.04 Log Capture:** Supports optional query parameters for debugging and log collection on `14.04`.

---

## Supported Firmware

| Firmware Range | Kernel / Loader Path | Status |
| :--- | :--- | :--- |
| **14.04** | `afunix` (`./js/jb.js` / loader chain) | **Tested & Working** |
| **10.01 – 14.02** | Included in firmware detection table | Supported by loader table |

---

## Project Structure

```text
.
├── index.html          # Main landing page, firmware check & payload selector
├── load.html           # Jailbreak execution & status/log screen
├── cache.appcache      # Offline application cache manifest
├── js/
│   └── jb.js           # Core jailbreak & exploit modules
└── assets/             # Put your README images & logo here
    ├── logo.png
    ├── home-preview.png
    └── load-preview.png
```

---

## How to Host & Use on PS4

1. **Host the Files:** Upload `index.html`, `load.html`, `cache.appcache`, and your `js/` folder to GitHub Pages, a local HTTP server, or your hosting server.
2. **Open PS4 Browser:** Launch the **Internet Browser** on your PS4 (`14.04`) and navigate to your hosted URL.
3. **Wait for Cache:** Let the page finish caching for offline use if `cache.appcache` is enabled.
4. **Select Payload:** Choose **GoldHEN** or **HEN** using the controller and press **X**.
5. **Wait for Completion:** Wait until the jailbreak finishes and displays the success state.

---

## Troubleshooting

- **Loader files unavailable:** Reconnect to Wi-Fi and reload `index.html` so the browser refreshes the cached files.
- **Jailbreak fails or console freezes:** Restart your PS4 console cleanly, open the browser again, and retry without running background apps first.
- **Images not showing on GitHub:** Make sure the image paths in `README.md` match the exact filenames and letter casing inside your repository (e.g., `./assets/home-preview.png`).

---

## Disclaimer

This project is provided for educational, research, and personal homebrew use on consoles you own. Use it at your own risk.

---

<div align="center">

Made with **r61 by rd**

</div>