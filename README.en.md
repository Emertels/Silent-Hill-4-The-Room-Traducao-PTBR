# 🩸 Silent Hill 4: The Room — Brazilian Portuguese Translation (PT-BR) 🇧🇷

<p align="center">
  <a href="README.md">🇧🇷 Português</a> | <b>🇺🇸 English</b>
</p>

![Version](https://img.shields.io/badge/Version-v1.0.0-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Brazilian%20Portuguese-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PC%20%28GOG%20%2F%20Portable%29-5B8DEF?style=for-the-badge)

Canonical and complete Brazilian Portuguese localization for **Silent Hill 4: The Room** on PC (specially tested and optimized for the official **GOG** release), developed by **Emerson Teles** (@Emertels). The ready-to-extract ZIP package is available in the **Releases** section; this page provides project details, technical documentation, and installation instructions.

---

## 📸 Presentation & Localized Title Screen

<p align="center">
  <img src="assets/silent_hill_4_the_room_title_ptbr.jpg" alt="Silent Hill 4: The Room Brazilian Portuguese Title Screen" width="95%">
</p>

---

## 📋 Table of Contents

1. [Presentation & Localized Title Screen](#-presentation--localized-title-screen)
2. [About the Project](#-about-the-project)
3. [Download Version 1.0.0](#-download-version-100)
4. [Translated Content](#-translated-content)
5. [Installation Guide](#-installation-guide)
6. [Restoring Original Files](#-restoring-original-files)
7. [Compatibility & Scope](#-compatibility--scope)
8. [Credits & Authorship](#-credits--authorship)
9. [About the Author](#-about-the-author)

---

## 🌟 About the Project

This project provides the complete Brazilian Portuguese localization for **Silent Hill 4: The Room** in a clean, standalone ZIP package ready to extract into your game directory.

Unlike legacy translations, this release was rebuilt with technical precision:
- **Two-Page Window Memo Fix:** The Room 302 window memo (which suffered from truncated text in older patches) has both pages fully readable and verified in-game.
- **Scrapbook & Memos Formatting:** Accurate line breaks and margins preventing any on-screen text clipping.
- **16-Bit Font Engine Adjustments:** High-resolution font rendering with full support for Brazilian Portuguese diacritics.
- **Localized Title Screen:** High-definition Portuguese graphic asset for `snap_title.bin`.
- **Clean Structure:** Contains exclusively the 12 localized translation files—no modified EXEs or unnecessary 3rd-party binaries.

---

## 📥 Download Version 1.0.0

### [⬇️ Download Silent Hill 4: The Room PT-BR v1.0.0 (.ZIP)](https://github.com/Emertels/Silent-Hill-4-The-Room-Traducao-PTBR/releases/download/v1.0.0/Silent.Hill.4.The.Room.Traducao.PTBR.v1.0.0.zip)

> 🔗 [View full release notes on the Releases page](https://github.com/Emertels/Silent-Hill-4-The-Room-Traducao-PTBR/releases/tag/v1.0.0)

---

## 🎮 Translated Content

The translation localizes all game text, subtitles, menus, items, inventory descriptions, memos, and the title screen through 12 compiled binary files:

| File | Description | Location |
| :--- | :--- | :---: |
| `message_building0_g.bin` | Messages, clues, and dialogues for the Building World | `data/` |
| `message_common_eu.bin` | System text, menus, settings, save screens, and UI | `data/` |
| `message_forest0_g.bin` | Messages, clues, and dialogues for the Forest World | `data/` |
| `message_home0_g.bin` | Messages and puzzles for the Wish House Orphanage | `data/` |
| `message_hospital0_g.bin` | Messages, puzzles, and dialogues for the Hospital World | `data/` |
| `message_item_msg_g.bin` | Names and descriptions for all inventory items and weapons | `data/` |
| `message_last0_g.bin` | Dialogues and messages for the final battle and endings | `data/` |
| `message_memo_msg_g.bin` | All memos, notes, diaries, and newspaper clippings | `data/` |
| `message_room0_g.bin` | Room 302 inspection text, Henry's thoughts, and events | `data/` |
| `message_subway0_g.bin` | Messages, puzzles, and dialogues for the Subway World | `data/` |
| `message_water0_g.bin` | Messages and puzzles for the Water Prison World | `data/` |
| `snap_title.bin` | Localized high-definition title screen graphic | `data/` |

---

## 🛠️ Installation Guide

1. Download [Silent.Hill.4.The.Room.Traducao.PTBR.v1.0.0.zip](https://github.com/Emertels/Silent-Hill-4-The-Room-Traducao-PTBR/releases/download/v1.0.0/Silent.Hill.4.The.Room.Traducao.PTBR.v1.0.0.zip).
2. Open your Silent Hill 4: The Room root installation folder on PC:
   * **GOG Default:** `C:\GOG Games\Silent Hill 4 The Room\`
   * *(Or the folder containing `SILENT HILL 4.exe`)*.
3. Extract the ZIP package.
4. Copy the extracted **`data`** folder and paste it into the game's root directory.
5. When Windows asks whether to overwrite files, select **"Replace the files in the destination"** (Yes to all).
6. Launch the game and enjoy!

---

## 🔄 Restoring Original Files

To restore original English text at any time:
1. Make a backup copy of the 12 `.bin` files in your game's `data/` folder before installing the patch.
2. To restore, paste the original backup files back into `data/`.
3. If using GOG Galaxy, you can also click **Manage Installation > Verify / Repair**.

---

## 📜 Credits & Authorship

- **Translation, Review & Technical Adaptation:** Emerson Teles ([@Emertels](https://github.com/Emertels))
- **Original Game Development:** Team Silent / Konami Computer Entertainment Tokyo (2004)
- **Digital PC Release:** GOG.com

---

## 📄 License

Distributed under the **MIT** license. See [LICENSE](LICENSE) for more details.

---

## 👨‍💻 About the Author

Developed and maintained by **Emerson Teles** (known in the community as **Emertels**).

Technology enthusiast, gamer, system maintenance specialist, and technical software translator/localizer for Brazilian Portuguese (PT-BR). Developer focused on practical utilities, productivity tools, intelligent PowerShell automation, and deep localization projects.

### 🛠️ Projects & Contributions

- [AI-Chat-Vault](https://github.com/Emertels/AI-Chat-Vault) — Portable backup and precision recovery for local chats across 20+ agentic AI assistants.
- [Antigravity — Brazilian Portuguese Translation](https://github.com/Emertels/Antigravity-Traducao-PTBR) — Complete Portuguese localization of Google Antigravity Desktop.
- [Codex Router — Brazilian Portuguese Translation](https://github.com/Emertels/CodexRouter-Traducao-PTBR) — Complete translation and localization of Codex Router Control Center.
- [Cursor AI — Brazilian Portuguese Translation](https://github.com/Emertels/Cursor-Traducao-PTBR) — Deep and comprehensive localization of Cursor AI for Brazilian Portuguese.
- [Devin AI — Brazilian Portuguese Translation](https://github.com/Emertels/Devin-Traducao-PTBR) — Complete localization of Devin AI Desktop for Brazilian Portuguese.
- [GPU Tweak III — Brazilian Portuguese Translation](https://github.com/Emertels/GPU-Tweak-III-Traducao-PTBR) — Brazilian Portuguese localization and automated installer for ASUS GPU Tweak III.
- [ICSee Desktop Viewer](https://github.com/Emertels/ICSee-Desktop-Viewer) — Modern and portable Windows desktop application to view and control ICSee and ONVIF cameras.
- [Microsoft Photos Fix](https://github.com/Emertels/Microsoft-Photos-Fix) — Advanced PowerShell & C# fix restoring fast launch routes and wallpaper setting for Windows Photos app.
- [PSBBN-Translator](https://github.com/Emertels/PSBBN-Translator) — Multilingual localization suite for the PSBBN Definitive Project (PlayStation 2) across 40 languages.
- [Silent Hill 4: The Room — Brazilian Portuguese Translation](https://github.com/Emertels/Silent-Hill-4-The-Room-Traducao-PTBR) — Canonical and complete Brazilian Portuguese translation for PC (GOG).
- [Silent Hill: Homecoming — Brazilian Portuguese Translation](https://github.com/Emertels/Silent-Hill-Homecoming-Traducao-PTBR) — Complete translation and revision of Silent Hill: Homecoming for PC.
- [Silent Hill: Homecoming — Camera Fix](https://github.com/Emertels/Silent-Hill-5-Camera-Fix) — Independent camera sensitivity fix and full controller support.
- [Suite-Emuladores](https://github.com/Emertels/Suite-Emuladores) — Intelligent PowerShell suite for autonomous download and updating of 56 emulators and frontends on Windows.
- [Xbox 360 Controller Calibration Tool](https://github.com/Emertels/Xbox-360-Controller-Calibration-Tool) — Professional open-source calibration suite for Xbox 360 controllers on Windows.
- [ZCode — Brazilian Portuguese Translation](https://github.com/Emertels/ZCode-Traducao-PTBR) — Complete Brazilian Portuguese translation and localization for ZCode Desktop.

### 🌐 Connect with me & Official Communities

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Apoiar%20Projeto-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>
