<p align="center">
  <img src="icon.png" width="112" alt="Ramune logo: one big bubble and two small ones">
</p>

<h1 align="center">Ramune</h1>

<p align="center">
  A cozy, fast anime tracker for Windows.<br>
  It sees what you're watching, keeps your AniList or MyAnimeList up to date, and shows it on Discord.
</p>

<p align="center">
  <a href="https://github.com/DimitrovN21/Ramune/releases/latest"><b>Download the latest version</b></a>
  ·
  <a href="https://github.com/DimitrovN21/Ramune/issues">Report a bug</a>
</p>

> [!NOTE]
> **Ramune is in alpha.** Thanks for testing! Things will change and some things will break. If something looks wrong, please [open an issue](https://github.com/DimitrovN21/Ramune/issues). Every report helps.

## What it does

- **Your list, synced.** Sign in with AniList or MyAnimeList and your list comes over. Changes go both ways, right away and every 10 minutes, and Ramune works offline too.
- **Tracks what you watch.** Play an episode in **mpv**, **VLC** or **MPC-HC/BE** (other players work too, with less detail), or on **Netflix** and **Crunchyroll** in your browser. When you've watched most of it, Ramune moves your progress up, or asks first if you prefer.
- **Discord status.** Shows the show, episode, cover and time left under your name.
- **Extra presences** *(experimental)*. Show what you watch on **YouTube**, **YouTube Music**, **Nebula**, **Viaplay** and **Netflix** (films and shows that aren't anime) on Discord too. Only on Discord: nothing gets added to your list. Each site starts off; turn on the ones you want.
- **Custom status** *(experimental)*. Put something of your own on Discord, like a Nintendo Switch game you're playing.
- **Your anime folders.** Ramune finds the episodes on your disk, matches them to your list and shows what's next to watch.
- **New episodes.** Optional torrent feeds show new releases of what you're watching; Ramune hands them to your own torrent client.
- **Lives in the tray.** Close the window and it keeps tracking in the background. It can start with Windows too.

## Install

1. Go to the [latest release](https://github.com/DimitrovN21/Ramune/releases/latest) and download **`Ramune_…_x64-setup.exe`** (under *Assets*).
2. Run it. It installs just for you, so no admin rights are needed.
3. **Windows may warn you** with *"Windows protected your PC"*. That's because this alpha isn't code-signed yet (a certificate costs money), not because something is wrong. Click **More info → Run anyway**.
4. Ramune opens and walks you through setup: your account, your anime folders, your players and how it looks. Everything can be changed later in **Settings**.

**Needs:** Windows 10 or 11, 64-bit.

## Updates

Ramune checks for a new version when it starts and every few hours. When there is one, a note on **Home** offers **Update and restart** (with **What's new**), and the tray icon's menu offers it too. You can also check by hand under **Settings → About**. Updating takes a moment and Ramune restarts by itself.

## Netflix, Crunchyroll and the other sites

Ramune follows Netflix and Crunchyroll (and YouTube, YouTube Music, Nebula and Viaplay for Extra presences) through a small browser extension that comes with it. It works in Chrome, Edge, Brave and Opera GX.

1. In Ramune, open **Settings → Now playing → Browsers**. It shows the steps for your browser.
2. Open your browser's extensions page (for example `chrome://extensions`), turn on **Developer mode**, click **Load unpacked** and pick the folder Ramune shows you.
3. Play something. Within half a minute, the Browsers page shows your browser as connected.

Only shows in your **Watching** list are tracked. Anything else gets a quiet note on Home, with a button to add it.

When a new version changes the extension, press **reload** on it in your browser's extensions page (or restart the browser).

## Your data

- Your list and settings are stored on your own computer. Ramune talks to **AniList** or **MyAnimeList** (your list), **Discord** (through the Discord app on your PC), the torrent feeds you add yourself, and GitHub for public lists that help match episode numbers.
- Only for the features you turn on, it also asks public pages without signing in: **YouTube**, **Nebula** and **Viaplay** for a video's title and pictures (Extra presences), **Nintendo**'s game search (Custom status), and the image service **wsrv.nl**, which fits some pictures to Discord's square. Nothing about you is sent, only what's playing.
- The browser extension only talks to Ramune on your own computer.
- Signing in happens on AniList's or MyAnimeList's own website, so Ramune never sees your password.

## Found a bug? Have an idea?

[Open an issue](https://github.com/DimitrovN21/Ramune/issues). It helps a lot to include:

- your Ramune version (**Settings → About**)
- what you did, what you expected and what happened instead
- a screenshot, if it's something you can see
- Ramune's log, if something failed without showing why: **Settings → About → Log → Show log**, then attach `ramune.log`

## Uninstall

Remove it like any app: **Windows Settings → Apps → Installed apps → Ramune → Uninstall**. Your list and settings stay in `%APPDATA%\app.ramune.desktop` in case you come back; delete that folder to remove them too. If you installed the browser extension, remove it from your browser's extensions page.

---

<p align="center"><sub>Ramune isn't affiliated with AniList, MyAnimeList, Discord, Netflix, Crunchyroll, YouTube, Nebula, Viaplay or Nintendo. The source code isn't public; this repository holds the releases.</sub></p>
