<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:ff5fa2,50:ffc371,100:5f6dff&text=Julia's%20Launcher&fontColor=ffffff&fontSize=56&fontAlignY=36&desc=GTA%20VI%20on%20your%20PC%20%E2%80%94%20one%20window%2C%20one%20button&descAlignY=58&animation=fadeIn" alt="Julia's Launcher" width="100%"/>

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-ff5fa2?style=for-the-badge" alt="English"/></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-222?style=for-the-badge" alt="Français"/></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-222?style=for-the-badge" alt="Español"/></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-222?style=for-the-badge" alt="Deutsch"/></a>
</p>

<p>
  <a href="https://github.com/felicienradio/cold-project-vi/releases/latest"><img src="https://img.shields.io/github/v/release/felicienradio/cold-project-vi?style=for-the-badge&label=download&color=ff5fa2" alt="Download"/></a>
  <a href="https://vi.felicien.xyz"><img src="https://img.shields.io/badge/community-vi.felicien.xyz-ffc371?style=for-the-badge" alt="Community"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Windows"/>
  <img src="https://img.shields.io/badge/Linux-Proton%20%7C%20Steam%20Deck-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-76B900?style=flat-square" alt="GPU"/>
  <img src="https://img.shields.io/badge/updates-signed%20%26%20automatic-845ec2?style=flat-square" alt="Signed updates"/>
</p>

</div>

**Julia's Launcher** sets up and plays GTA VI on a PC from **your own legally obtained copy** of the game. It picks
the best engine and settings for your PC, starts the game cleanly, keeps itself up to date and brings the players
together: shared screenshots and saves, a live chat, and Discord.

> [!IMPORTANT]
> **No game files here.** You need your own copy of the game. This project is not affiliated with or endorsed by
> Rockstar Games or Take-Two Interactive. This repository only holds the published versions; the launcher is
> developed in a private repository.

## Contents

[Download](#download) · [First start](#first-start) · [Playing](#playing) · [Home](#home) · [Community](#community) ·
[Discord](#discord) · [Settings](#settings) · [Engines](#engines) · [In-game keys](#in-game-keys) ·
[Controller](#controller) · [Saves](#saves) · [Reports](#reports-and-help) · [Updates](#updates-and-safety) ·
[Linux](#linux-and-steam-deck) · [Privacy](#privacy) · [Problems](#common-problems) · [License](#license)

## Download

1. Open the **[latest release](https://github.com/felicienradio/cold-project-vi/releases/latest)**.
2. Take **`VI-Setup-<version>.exe`** (Windows installer), or `Julias-Launcher.exe` alone.
   Linux and Steam Deck: `VIctory-Linux-<version>.AppImage` (or the `.zip` / `.tar.gz`).
3. Run it.

**What you need:** Windows 10 or 11 (64-bit), a DirectX 12 graphics card (NVIDIA, AMD or Intel; 6 GB of video memory
or more is best, 4 GB works on the lightest mode), 16 GB of RAM (8 GB on the lightest mode), and your game folder.

## First start

The launcher walks you through **Setup** once:

- **Game folder**: point it to your copy of the game. It checks that the files it needs are there and names any that
  are missing.
- **Engine**: it downloads the engine for your card and checks it (signed files, SHA-256).
- **Your PC**: a 3-second test of your processor and card picks a preset that fits. You can change everything later.
- **Shaders**: the first game prepares the game's shaders; that first start is slower, the next ones are quick.

## Playing

1. Press **PLAY** on Home.
2. The launcher uses the **right engine for your card** (larp-amd on Radeon, the edupode engine on NVIDIA and Intel)
   unless you picked one yourself.
3. It applies your settings (preset, resolution, FPS cap, frame generation) and starts the game **quietly**: no
   console window, nothing to type.
4. The game opens in a window called **GTA VI**, and your Discord shows **Playing GTA VI · In game**.
5. After the game, the launcher keeps that game's log: if something went wrong, one click sends it (see
   [Reports](#reports-and-help)).

## Home

- A big **PLAY** button with the state of your setup ("Ready", or the next step to do).
- A **slideshow of GTA VI pictures** with slow zoom and crossfades, chosen by the portal's team.
- **How many players are online** right now and how many are in game, and news from the portal.
- The **official trailers**, what's new in this version, and a short summary of your PC.

## Community

The **Community** page (the people icon in the rail) and the website **[vi.felicien.xyz](https://vi.felicien.xyz)**:

- **Screens**: share your GTA VI screenshots (pick a picture, give it a title), browse everyone's by newest or most
  liked, open them full size, like them, save them.
- **Saves**: share your save with a title and a note; **import someone else's in one click**. The game must be closed,
  and your own saves are copied aside first, so "Restore a backup" always brings them back.
- **Chat**: a live chat with the other players; new messages show within a second.
- **Account**: sign in with **Discord** to share, like and write. Reading needs no account. Sign out at any time.
- **Moderation**: each screen and save has a **Report** button. A post reported by three players is hidden until a
  moderator looks at it. You can delete your own posts.

## Discord

- **Rich Presence**: while the launcher is open Discord shows "In the launcher"; while you play, **Playing GTA VI ·
  In game**, the engine and how long you've been playing, with a button to the community.
- The game's window is named **GTA VI** (not "Americas"), so the taskbar, Alt+Tab and Discord show the right name.
- The **Discord** button at the bottom of the rail opens our server.

## Settings

All settings are under **Settings**, in tabs. Nothing needs a file to be edited.

| Tab | What it holds |
|---|---|
| **Graphics** | larp-amd's picture: quick preset, console profile (Series X sharper / Series S faster), AMD FSR and its quality, frame generation, FPS cap, textures, anti-freeze, mouse and keyboard. |
| **Game & presets** | The modes, each in two versions (1: the most FPS, 2: smoother): **Fastest, Ultra Low, Modest PC, Beefy PC mode, Sharp, Classic cgbj, Custom**; the resolution (1080p to 4K, 8K experimental); 60 FPS; Advanced Tweaks (people and traffic, the engine's switches, each explained). |
| **Performance** | Frame generation (Automatic, NVIDIA Smooth Motion, DLSS Frame Generation, AMD FSR 3, VIctory frame generation, AMD Fluid Motion Frames, Lossless Scaling), the FPS cap, lighter game detail. |
| **Engine & hardware** | The engine, your card and driver checks, your hardware ID, the players' average FPS by card, the save editor. |
| **Shaders** | Prepare shaders, the shader cache (old entries are cleaned by themselves). |
| **Setup** | Game folder, engine download, checks. |

The rail also has **Controller**, **Updates** and **Help**, and at the bottom **Discord**, **Report**, **Language**
(English, Português, Français, Español, Deutsch, Italiano, Русский) and **Theme** (Leonida, Plum, Midnight, Vice,
Graphite, Daylight, Console).

## Engines

| Engine | For | Notes |
|---|---|---|
| **edupode engine** | NVIDIA and Intel (default) | Our own engine based on VIctory. DLSS, frame generation, the F1 menu, the F8 cheats and mods. |
| **larp-amd** (by iceboerg00) | Radeon RX 6000 / 7000 / 9000 (default) | FSR and frame generation; F10 graphics menu, F9 FPS. Downloaded as its official release (checked). |
| **Belobug's engine** | Alternative | Kept for players who choose it. |

The launcher picks the best one for your card. If you pick one yourself in Settings, it keeps your choice.

## In-game keys

| Key | edupode engine | larp-amd |
|---|---|---|
| **F1** | Settings menu (applied at the next PLAY) | |
| **F2** | Controls list | |
| **F3** | Stats panel (FPS, graphs, CPU, memory) | |
| **F4** | Free the mouse (for menus) | |
| **F5 / F6** | Help with controls / FAQ | |
| **F7** | Hide or show the key list | |
| **F8** | Cheats menu (Xbox Game Trainer by edupode) | |
| **F9 / F10** | | FPS / graphics menu |
| **Numpad 1-9** (or Alt + 1-9) | Mark a problem and take a picture for your report | |

Driving with the keyboard: turn **Caps Lock** on.

## Controller

Xbox and PlayStation (PS4 / PS5) controllers work out of the box, with the right button icons. Mouse and keyboard
work too, QWERTY and AZERTY. The **Controller** page shows every control.

## Saves

- **Save library**: your saves with backups before every change, and "Restore a backup".
- **Save editor** (Engine & hardware > Edit saves, Xbox Game Trainer by edupode): money, characters, weapons, cars,
  progress, and every value of a save explained, in six languages.
- **Share my save** / **import a shared save** from [Community](#community).

## Reports and help

- **Report** (bottom of the rail): sends the logs of your last games, your marks (Numpad 1-9) and up to 3 pictures to
  the team.
- **Help**: answers to the common problems, and a link to our Discord.

## Updates and safety

- The launcher **updates itself** within 5 minutes of a new version, while the game is closed. Updates swap all files
  at once and roll back if anything fails.
- Every update is **signed**: the launcher refuses any file whose signature or SHA-256 does not match
  (`SHA256SUMS.txt` is in each release). The programs are built by GitHub Actions.
  More in [docs/SAFETY.md](docs/SAFETY.md).

## Linux and Steam Deck

The Linux package (AppImage, zip or tar.gz) holds Julia's Launcher for Linux, which finds **Proton** (Steam's, GE,
CachyOS) or **Wine**, keeps its own prefix and starts the same engine with the mode you pick.

## Privacy

The launcher talks to our own server, **vi.felicien.xyz**:

- once a minute, that it is open and whether a game is running (to count players online), with a random install ID;
- reports, only when you press Report;
- your hardware and FPS, only if hardware sharing is on (for the players' averages).

**No name and no IP address are kept.** Discord sign-in is only used to show your name and avatar on what you share,
and can be removed by signing out.

## Common problems

- **Windows Defender says it is a threat (Wacatac)**: a false report on new unsigned programs. Windows Security >
  Protection history > Allow on device.
- **"A file of the game is missing"**: the launcher names it; your game folder is incomplete.
- **The first start is slow**: the shaders are being prepared; the next starts are fast.
- **W does not drive**: turn Caps Lock on. **F5** in the game helps with controls.
- Anything else: **Report** in the rail, and tell us on Discord.

## License

Julia's Launcher and the engine are released under the **GPL-3.0-or-later** ([LICENSE](LICENSE)); the launcher's
source is in each release (`launcher-source.zip`). Legal notes: [LEGAL.md](LEGAL.md). Thanks to edupode, the VIctory
authors and everyone whose work the engine builds on.
