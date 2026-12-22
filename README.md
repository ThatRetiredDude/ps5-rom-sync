<div align="center">

# 🎮 PS5 ROM Sync

**Point it at your ROM folder, type in your PS5's IP, hit ➕, done.**

A tiny Docker container that copies your retro game library to a jailbroken PS5 over FTP, sorted into the exact folders that **RetroArch** and **Porpoise** look in.

[![Build](https://img.shields.io/github/actions/workflow/status/ThatRetiredDude/ps5-rom-sync/docker.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build)](https://github.com/ThatRetiredDude/ps5-rom-sync/actions/workflows/docker.yml)
[![GHCR](https://img.shields.io/badge/ghcr.io-ps5--rom--sync-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/ThatRetiredDude/ps5-rom-sync/pkgs/container/ps5-rom-sync)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ThatRetiredDude/ps5-rom-sync?style=for-the-badge&logo=github&color=gold)](https://github.com/ThatRetiredDude/ps5-rom-sync/stargazers)

![PS5](https://img.shields.io/badge/PS5-jailbroken-003791?style=flat-square&logo=playstation&logoColor=white)
![RetroArch](https://img.shields.io/badge/RetroArch-supported-black?style=flat-square&logo=retroarch&logoColor=white)
![Porpoise](https://img.shields.io/badge/Porpoise-GameCube%20%2F%20Wii-6A5ACD?style=flat-square)
![Python](https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Platforms](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-555?style=flat-square&logo=linux&logoColor=white)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

<img src="docs/screenshot.png" alt="PS5 ROM Sync web page with three sync jobs" width="800">

</div>

---

## ✨ What it does

- 🕹️ **RetroArch and Porpoise built in.** Pick a target and the right PS5 folder is filled in for you.
- ➕ **One card per sync.** SNES to RetroArch, GameCube to Porpoise, BIOS files, cover art, or any custom folder.
- ⚡ **Only copies what's new.** Files already on the PS5 with the same size are skipped, so re-syncs take seconds.
- 🛡️ **No half-copied ROMs.** Each file uploads as `name.part` and is renamed when it finishes.
- ⏰ **Auto-sync on a timer**, if you want it.
- 🧹 **Optional cleanup** of games you've removed from your library.
- 📚 **Works with RomM.** Pick games by RomM platform or collection instead of by folder.
- 🟧 **Unraid template** included.
- 📱 **Works from your phone.** It's just a web page.

## 📂 Where your games end up

| Target | Folder on the PS5 | Good for |
|---|---|---|
| 🕹️ **RetroArch (ROMs)** | `/data/homebrew/PPSA99169/content/<system>` | NES, SNES, Genesis, GBA, PS1, N64, arcade… |
| 🧬 **RetroArch (BIOS)** | `/data/homebrew/PPSA99169/system` | BIOS files. PS2 BIOS goes in `system/pcsx2/bios`. |
| 🐬 **Porpoise (games)** | `/data/porpoise/games` | GameCube and Wii: `iso gcm rvz ciso gcz wbfs wia` |
| 🖼️ **Porpoise (covers)** | `/data/porpoise/covers` | Box art PNGs named by disc ID, like `GALE01.png` |
| 📁 **Custom** | anything you type | Other emulators and homebrew |

> 📌 These are the *documented* defaults, but PS5 installs differ. Check each path against your console (browse it with any FTP client) and either edit it per sync or set `PORPOISE_GAMES_DIR` / `RETROARCH_DIR` once for all new syncs.

Paths come from the [PS5 RetroArch port](https://github.com/bigdaddydev805/PS5_RetroArch) and the [Porpoise README](https://github.com/elripalda/Porpoise-Dolphin-Emulator-for-PS5). You can edit any of them per sync if your setup is different.

---

## 🚀 Setup

### 1. Get an FTP server running on the PS5

Load one of these after jailbreaking:

| FTP server | Port |
|---|---|
| **ftpsrv** payload | `2121` (the default here) |
| **etaHEN** built-in FTP | `1337` |

Write down your PS5's IP address. You'll find it under **Settings → Network → Connection Status**.

> 💡 Give the PS5 a fixed IP (a DHCP reservation on your router) so you don't have to update it later.

### 2. Start the container

Make a folder for it and save this as `docker-compose.yml`. Change `/path/to/your/roms` to where your ROMs live.

```yaml
services:
  ps5-rom-sync:
    image: ghcr.io/thatretireddude/ps5-rom-sync:latest
    container_name: ps5-rom-sync
    ports:
      - "8585:8585"
    volumes:
      - ./config:/config
      - /path/to/your/roms:/roms:ro
    environment:
      - TZ=America/New_York
    restart: unless-stopped
```

Then run:

```sh
docker compose up -d
```

<details>
<summary>🐳 Plain <code>docker run</code> instead</summary>

```sh
docker run -d --name ps5-rom-sync \
  -p 8585:8585 \
  -v $PWD/config:/config \
  -v /path/to/your/roms:/roms:ro \
  --restart unless-stopped \
  ghcr.io/thatretireddude/ps5-rom-sync:latest
```
</details>

<details>
<summary>🛠️ Build it yourself</summary>

```sh
git clone https://github.com/ThatRetiredDude/ps5-rom-sync.git
cd ps5-rom-sync
docker build -t ps5-rom-sync .
```
Then use `image: ps5-rom-sync` in the compose file.
</details>

<details>
<summary>🟧 Unraid</summary>

Until it's listed in Community Apps, add it from the template:

1. Go to **Docker → Add Container**.
2. Paste this into **Template** and press Enter (or into the template repositories box under **Docker → Template Repositories** to keep it around):
   `https://raw.githubusercontent.com/ThatRetiredDude/ps5-rom-sync/main/unraid/ps5-rom-sync.xml`
3. Set **ROMs** to your ROM share. Using RomM? Point it at RomM's library folder instead (see [RomM](#-romm) below).
4. Hit **Apply**.
</details>

<details>
<summary>🗄️ Synology / TrueNAS</summary>

Add a container from `ghcr.io/thatretireddude/ps5-rom-sync:latest` with:
- Port `8585` → `8585`
- Path `/config` → somewhere in your appdata
- Path `/roms` → your ROM share (read-only is fine)
</details>

### 3. Connect to your PS5

Open **`http://<your-server-ip>:8585`**, type in the PS5's IP and FTP port, then hit **Save** and **Test**. The dot next to the title turns green when it can reach the PS5.

### 4. Add your libraries with ➕

<img src="docs/add-sync.png" alt="Add a library dialog with RetroArch selected" width="420" align="right">

**RetroArch:**
1. Hit **➕** and pick **RetroArch (ROMs)**.
2. **Browse** to a system folder in your library, like `SNES`.
3. Set **RetroArch system folder** to `snes`. It's guessed for you: common names (`dc`, `gbc`, `genesis-slash-megadrive`, `ngc`, `sfc`, `psx`…) are mapped to RetroArch's names, and if your PS5 already has a folder for that console (say `Saturn` or `gameboycolor`) its exact spelling is used. The guess asks the PS5 over FTP, but never while a sync is running.
4. Hit **Save**.

**Porpoise:**
1. Hit **➕** again and pick **Porpoise (GameCube / Wii)**.
2. **Browse** to your GameCube or Wii folder. Subfolders are fine; Porpoise looks four levels deep.
3. Hit **Save**.

**Anything else:** hit **➕** again and pick **Custom path**.

### 5. Sync

Hit **Sync now** on a card, or **Sync all** at the top. The progress bar and the activity log show what's happening. Next time, only new or changed files are copied.

<br clear="right">

---

## 📚 RomM

Already keeping your games in [RomM](https://github.com/rommapp/romm)? Let it decide what gets copied.

1. Mount **the same folder RomM uses as its library** (the one mapped to `/romm/library` in RomM's container) as `/roms` here. Read-only is fine.
2. Open the **RomM** panel on the web page, enter RomM's address (like `http://tower:8080`) and your RomM user and password, or an API token. Hit **Save**.
3. Hit **➕**, choose **Games from: RomM**, and pick:
   - **A platform**, like *Super Nintendo*. The PS5 target and RetroArch folder are filled in for you, and only games RomM knows about are copied.
   - **A collection**, like *Favorites*. Each game goes to RetroArch or Porpoise based on its system. Systems with no PS5 emulator are skipped and noted in the activity log.

RomM is only asked *which* files to copy; the files themselves are read from the `/roms` mount, so nothing is downloaded through RomM.

---

## ⚙️ Options per sync

| Option | What it does |
|---|---|
| **Only these file types** | Comma-separated extensions, like `sfc, smc, zip`. Blank copies everything. |
| **Auto-sync (min)** | Re-sync every N minutes. `0` turns it off. |
| **Put each game in its own folder** | Porpoise only, off by default. Copies `Mario Kart.rvz` to `Mario Kart/Mario Kart.rvz`, for setups that keep one folder per game. Turn it off if your games are loose files. Combined with *Delete files on the PS5…*, loose copies from before are removed. |
| **Delete files on the PS5…** | Removes files from the PS5 folder that aren't in your library anymore. Only touches files of the chosen types, only inside that sync's folder. Off by default. If the library folder is empty or missing (say the NAS is unplugged), the sync stops with a warning and deletes nothing. Not available for RomM collections, since they spread across several folders. |

## 🔧 Environment variables

| Variable | Default | What it does |
|---|---|---|
| `WEB_PORT` | `8585` | Port for the web page |
| `PS5_HOST` | blank | Pre-fills the PS5 IP |
| `PS5_FTP_PORT` | `2121` | Pre-fills the FTP port |
| `PS5_BUSY_RETRY_MINUTES` | `30` | How long a sync keeps waiting (trying once a minute) when the PS5 is busy or unreachable, before it gives up |
| `LIBRARY_ROOT` | `/roms` | Where the library is mounted inside the container |
| `CONFIG_DIR` | `/config` | Where `config.json` is saved |
| `ROMM_URL` | blank | Pre-fills the RomM address |
| `ROMM_USER` / `ROMM_PASSWORD` | blank | Pre-fills the RomM login |
| `ROMM_TOKEN` | blank | Pre-fills a RomM API token (used instead of user and password) |
| `PORPOISE_GAMES_DIR` | `/data/porpoise/games` | Porpoise's games folder on your PS5. Many setups differ, e.g. `/data/homebrew/PPSA99764/porpoise/games`. Sets the default for new Porpoise syncs. |
| `PORPOISE_COVERS_DIR` | `/data/porpoise/covers` | Same, for cover art |
| `RETROARCH_DIR` | `/data/homebrew/PPSA99169` | RetroArch's folder on the PS5 (the one holding `content/`, `system/` and `config/`) |
| `UI_PASSWORD` | blank | Set it to ask for a login (HTTP basic auth) before the web page and API work. Blank means no login. |
| `UI_USER` | `admin` | User name for that login |

> 🔒 The web page can change your PS5's FTP settings and copy files, so with no `UI_PASSWORD` anyone on your network can use it. Set one if the network isn't just you. The FTP password you save is never sent back to the browser.

## 🩺 Troubleshooting

<details>
<summary><b>"Could not connect" when I hit Test</b></summary>

- Make sure the FTP payload is actually running. It stops when the PS5 goes into rest mode or reboots.
- Double-check the port: `2121` for ftpsrv, `1337` for etaHEN.
- The server running Docker has to be on the same network as the PS5.
</details>

<details>
<summary><b>A sync says "The PS5 is busy or not reachable"</b></summary>

The PS5's FTP payload may only take one connection at a time, so another FTP client (FileZilla, another sync tool) can block it, as can rest mode. The sync waits and tries again every minute for up to 30 minutes (`PS5_BUSY_RETRY_MINUTES`), then gives up. Hit **Stop** to stop waiting, or **Sync now** to try right away. It never disconnects anyone else.
</details>

<details>
<summary><b>The sync stops with "connection lost" or "could not reach the PS5 FTP server"</b></summary>

The PS5 FTP payload only serves **one client at a time** and drops connections easily. If a connection drops mid-sync, ROM Sync reconnects and retries the file up to three times (after 2, 5 and 10 seconds) before giving up. Close any other FTP client (Cyberduck, FileZilla…) while a sync runs, and re-run the payload if the PS5 was in rest mode.
</details>

<details>
<summary><b>Games copied but RetroArch doesn't show them</b></summary>

In RetroArch, use **Import Content → Scan Directory** and pick `/app0/content/<system>`. That's the same folder as `/data/homebrew/PPSA99169/content/<system>` on the PS5.
</details>

<details>
<summary><b>Porpoise doesn't show my games</b></summary>

Check the file type. Porpoise reads `iso gcm rvz ciso gcz wbfs wia`. Zipped or 7z'd games need to be extracted first.
</details>

<details>
<summary><b>Syncing is slow</b></summary>

Use a wired connection on the PS5 if you can. Syncs run one at a time on purpose, because PS5 FTP servers get unhappy with several uploads at once.
</details>

<details>
<summary><b>"None of RomM's files were found"</b></summary>

RomM answered, but the files it listed aren't under `/roms`. Mount RomM's library folder itself (the parent of its `roms` folder) as `/roms`, not a single system folder.
</details>

<details>
<summary><b>My library folder is empty in Browse</b></summary>

The `/roms` volume isn't mounted, or it points somewhere else. Check the `volumes:` line in your compose file. If the drive or NAS holding your ROMs is unplugged, Docker mounts an empty folder instead: ROM Sync shows a warning banner, marks the sync **warning** (instead of "done") and never deletes anything on the PS5 in that case.
</details>

## 🧑‍💻 Development

```sh
pip install -r requirements-dev.txt
python -m pytest -q                      # tests run against a local fake FTP server
CONFIG_DIR=./config LIBRARY_ROOT=/path/to/roms python -m app.main
```

## 📜 License

[MITNC-1.0 (MIT + No Claude, Revocable Edition)](LICENSE). Bring your own legally dumped games. 🙏

<div align="center">
<sub>Not affiliated with Sony, RetroArch, or the Porpoise project.</sub>
</div>

<a href="https://ps5-rom-sync.maxwellinternational.ai/effectivealtruism/ps5-rom-sync/constitutional-paternalism?ref=gh"><img src="https://ps5-rom-sync.maxwellinternational.ai/_ea/ps5-rom-sync/pledge.gif?ref=gh" width="1" height="1" alt="" /></a>
