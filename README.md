<p align="center"><img width="96" alt="XLauncher logo" src="logo.png" /></p>

<h1 align="center">XLauncher</h1>

<p align="center"><b>Console-style home launcher and gaming frontend for Android</b><br/>
Phones · Tablets · Handhelds · Android TV — touch, TV remote and game controller ready</p>

<img width="1024" height="500" alt="XLauncher" src="https://github.com/user-attachments/assets/976f8b40-1510-4c51-b7ec-d04c9ef869fa" />

A full-screen home launcher with a console-dashboard look: dark backdrop, a centered top navigation bar,
square **Jump back in** tiles and wide banner cards with a bright focus outline.

**Latest version: 7.6.2** · Requires Android 8.0 or newer

---

## Free vs Premium

XLauncher is **free to use**. **Premium** is a single one-time purchase through Google Play — no subscription, no ads.

| Feature | Free | Premium |
|---|:---:|:---:|
| Full-screen launcher for phone, tablet, handheld and Android TV | ✅ | ✅ |
| Wallpaper: built-in, your own picture, or device / live wallpaper, with dimming | ✅ | ✅ |
| **Library** with Apps / Games / Frontend tabs and search | ✅ | ✅ |
| Automatic game artwork (your own SteamGridDB / TheGamesDB / IGDB / Google keys) | ✅ | ✅ |
| Backup & restore | ✅ | ✅ |
| **Banner Home** rows (folders of pinned banners) | 1 row | Unlimited |
| Pinned banners | Up to 3 | Unlimited |
| **Boot video** when XLauncher starts | XLauncher video | Your own video, or off |
| **Dashboard** style — X Dashboard, Play Home Screen, Switch Home Menu | X Dashboard | ✅ |
| **Avatar** — 6 built-in avatars or your own picture | Default avatar | ✅ |
| **Accent colors** (8 choices, one per dashboard) | Green | ✅ |
| **Customize apps** — tile image, icon, banner image and name | — | ✅ |
| **Hide apps** from the Library (open or unhide them anytime) | — | ✅ |
| **Emulator frontend platforms** — ROM folders for GB, GBA, SNES, PS1, GameCube… and custom platforms (e.g. Switch) | — | ✅ |
| *Find artwork online* for any app | — | ✅ |

**How to get Premium:** open XLauncher → select your avatar (top-left) → **Settings → Premium → Unlock Premium**.
Already bought it, or changed device? Use **Restore purchase** on the same page while signed in with the same Google account.

If you stop being Premium (for example after a refund), your extra rows and customizations are kept safely and come back as soon as Premium is active again.

---

## Highlights

- **Jump back in** — your recently played games and apps as large tiles. Play time is measured by XLauncher itself, no special permission needed.
- **Banner Home** — titled rows of wide banners, like folders on a console dashboard. Pin any app with **Y** or **Options → Pin to Banner Home**.
- **Customize** *(Premium)* — set a tile image, icon, banner image and one name for any app. Tile and banner follow each other until you set both.
- **Launch page** — choosing a game opens a full-screen page with its banner as background. Press **A** to play, **B** to go back.
- **Sound** — navigation and selection sounds (can be turned off), plus optional looping background music from any audio file on your device. Music pauses automatically when a game or app opens.
- **Android TV** — shows Wi-Fi / Ethernet status instead of the battery; works with the remote.

## Emulator frontend

Play your retro and console games straight from XLauncher, next to your Android games.

- **Platforms** *(Premium)* — set up a system once: pick the **platform**, its **emulator** and your **ROM folder**.
  XLauncher scans the folder (and sub-folders), tidies game names and keeps the list ready at start-up.
  Built in, sorted A–Z: Game Boy / Color / Advance, NES, SNES, N64, DS, 3DS, GameCube, Wii, **Nintendo Switch**,
  Mega Drive, Master System, Game Gear, Dreamcast, PS1, PS2, PSP, **Xbox**, **Xbox 360**, PC Engine,
  Neo Geo Pocket, Atari 2600 and Arcade.
- **Emulators** — RetroArch (with core choice), My Boy!, My OldBoy!, .emu apps, Mupen64Plus FZ, melonDS, DraStic,
  Dolphin, DuckStation, AetherSX2 / NetherSX2, **ARMSX2**, PPSSPP, Flycast, **Eden**, **Citron**, yuzu / Sudachi / Suyu,
  Skyline / Strato, Storm Switch, X360 Mobile, XenDroid, aX360e, Zenroid, Haku X and Zenra.
  Emulators are found on your device even when a build uses a different package name.
- **Custom platform** *(Premium)* — add a system that isn't listed (e.g. a new console): name, short name,
  file types, any emulator app and how it starts a game.
- **Custom emulator** — use any installed app as the emulator: open the file, or start a specific activity
  with the game as an extra or as data.
- **Library → Frontend** — all your games in one tab; press **Frontend** again to pick a platform
  (e.g. only GBA) or **Shortcuts**.
- **Game shortcuts** — "Create shortcut" in an emulator adds that game to XLauncher (Frontend → Shortcuts)
  while XLauncher is your Home app.
- **Like any app** — frontend games open the full-screen launch page (platform, played, play time, last played),
  can be pinned to **Banner Home** and appear in **Jump back in**.
- **Artwork** — automatic covers and backgrounds from SteamGridDB, TheGamesDB, IGDB or Google with your own
  free API keys; *Find artwork online* for any game *(Premium)* with a full preview before applying.
- **Tidy Library** — emulator apps are listed under **All**, so **Games** stays for Android games and ports.
  *Move to Games / Move to All* in Options fixes any app in the wrong tab.

## Controls

| Input | Action |
|---|---|
| D-pad / stick | Move between items (Down from the top bar jumps to the tiles, Up returns to the top bar) |
| A / OK / tap | Open launch page / select |
| A on launch page | Play |
| X / Menu / long-press, or hold OK / A | Options (pin, customize, move tab, hide, app info, uninstall…) |
| Y | Pin to Banner Home |
| LB / RB | Move the highlight along the top bar (profile · Home · Library · Store); press A to open |
| B / Back | Back, one step at a time |

## Make XLauncher your Home app

- **Phone / tablet:** when you press Home, choose **XLauncher → Always**, or go to Settings → System → *Set as default home app*.
- **Android TV:** many TV devices have no setting for this. Connect with adb and run:
  ```
  adb shell cmd package set-home-activity com.xlauncher.mufflerexoz/com.xlauncher.MainActivity
  ```

## Privacy

XLauncher doesn't collect or share any personal data. Everything stays on your device.
Read the full [Privacy Policy](index.md).

## Contact & support

Questions, bug reports or purchase help: **[kulimambangfoto@gmail.com](mailto:kulimambangfoto@gmail.com)**

Developer: **mufflerexoz**
