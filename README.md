# 🌅 Afterglow
**A theme manager for AuroraOS** — by ThatGirlLeyley

Preview your themes, play their music, and download 3DS themes from **Themezer** and **ThemePlaza**, converted for Aurora automatically.

> ⚠️ **Afterglow is my first homebrew app, so expect some bugs!** If something breaks, please [open an issue](../../issues) or tell me on the Aurora Discord. A photo of the screen (or the crash QR code) and what you were doing helps a ton.

---

## ✨ Features

- **Your themes, full screen.** See each theme's real pictures on both screens before you pick it.
- **One-button apply.** Press A, then go back to the Home Menu to see it.
- **Theme music.** Press X to hear a theme's song.
- **Get themes.** Browse and search **Themezer** and **ThemePlaza** right on your console.
- **QR scanner.** Point the camera at a theme's QR code to download it straight away.
- **Automatic conversion.** 3DS themes become Aurora themes: the wallpaper (without the 3DS Home Menu icons), the music, and the name and author.
- **Safe delete.** Deleted themes go to `themes/@deleted` instead of being erased.
- **Updates itself.** When a new version is out, Afterglow asks if you want it.

## 📋 Requirements

- **AuroraOS Beta 8** or newer
- A **New 3DS / New 2DS XL** is recommended. Old 3DS should work but hasn't been tested yet.
- **2.4 GHz Wi-Fi** for downloading themes. Aurora doesn't support 5 GHz.

## 📥 Install

1. Download **`Afterglow.bin`** from [Releases](../../releases/latest).
2. Copy it to **`SD:/Aurora/Apps/C/`** on your SD card. Make the `C` folder if it isn't there.
3. Boot Aurora and open **Afterglow**.

## 🎮 Controls

**Your themes**
| Button | Does |
|---|---|
| Up / Down | pick a theme (hold to scroll) |
| A | apply it |
| X | play / stop its song |
| Y | delete it (asks first) |
| SELECT | go back to Aurora's default look |
| L / R | page up / down |
| Right, or tap **Get themes** | download more themes |
| START | quit |

**Get themes**
| Button | Does |
|---|---|
| A | download and install |
| Right | scan a theme's QR code |
| X | switch Themezer ↔ ThemePlaza |
| Y | search |
| SELECT | change the order (Themezer) |
| L / R | previous / next page |
| B | back |

## 🔄 Updating

Afterglow checks for updates when you open **Get themes**. If there's a new version, it asks whether you want to download it. Each update is checked before it's installed, and the previous version is kept as `Afterglow.bin.old` just in case.

## 🛡️ Is it safe?

Afterglow only reads and writes inside **`SD:/Aurora`**: your themes, `theme.txt`, and its own folder. It never touches your console's system storage, Luma, or your regular 3DS games and saves.

## ❓ Known limits

- Moving or animated 3DS backgrounds come over as a still picture.
- 3DS menu sounds and folder/icon styles aren't converted. Pictures, music, name, author and accent colour are.
- Long songs may be shortened to fit Aurora's 5 MB song limit.

## 💜 Credits

- **AuroraOS** by TeamAuroraOS, and thanks to the Aurora Discord
- **Themezer** and **ThemePlaza**, for hosting the themes. All themes belong to their creators.
- **Themezer-3DS** and **3dbrew**, for documenting the 3DS theme and music formats
- **quirc** by Daniel Beer, for reading QR codes
- Afterglow isn't affiliated with Nintendo, Themezer or ThemePlaza.

## 📜
