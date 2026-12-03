# Hexstrike: game downloads

Finished builds of **Hexstrike**, a low-poly first-person arena shooter for Windows. This repo holds only the game files, not the source code.

## Install (first time)
1. Download the newest `hexstrike-vX.exe` (or the zip) from [`builds/`](builds/). The newest version is listed in [`latest.txt`](latest.txt).
2. Put it in its own folder (unzip the zip, if you took that). The game is portable, so no installer is needed.
3. Run `hexstrike.exe`.

Windows SmartScreen may warn about the downloaded `.exe`. Click **More info**, then **Run anyway**.

## Updates
`hexstrike.exe` checks this repo when it starts and asks if you want to update. It shows the download progress and replaces itself. Your name, skin and controls are kept.

## Is this safe?
Hexstrike is a small hobby game, so Windows doesn't know it yet. That is why SmartScreen and some antivirus programs warn about it: the `.exe` is new and not signed with a paid certificate, not because anything bad was found in it.

- **Only download from this repo** ([github.com/M1kelis/Hexstrike-releases](https://github.com/M1kelis/Hexstrike-releases)) or from the link on the official website. A copy from anywhere else may have been changed.
- **Check the file** against [`SHA256SUMS.txt`](SHA256SUMS.txt). In PowerShell, in your Downloads folder:
  ```
  Get-FileHash .\hexstrike-v0.7.2.exe -Algorithm SHA256
  ```
  The `Hash` it prints must match the line for that file in `SHA256SUMS.txt` (letters may be upper or lower case). If it doesn't match, delete the file and download it again from here.
- The game only connects to the game server you join and to this repo (to check for updates). It never asks for passwords or payment.

## Files in the game folder
```
hexstrike.exe              the whole game: game, updater, server and online setup in one file
game\version.txt           installed version
```
Your name, skin, controls and stats are saved next to it, so you can move the folder anywhere.

## What's new in 0.7.2
- **PLAY ONLINE** on the main menu, with how many people are playing right now
- **Bots fill online matches** until friends join, and matches **start by themselves**
- **Join codes** for games hosted on your Wi-Fi, instead of typing an IP address
- **LAST STANDING** mode: 3 lives, the lava rises, last one alive wins
- **Dash** (C), **frag grenade** (G) and **shove grenade** (V)
- **Map events**: wind gusts, a volcano eruption, zero gravity on the Moon Base
- **Levels, XP and 3 daily challenges**, with new hats, gun finishes, titles and a kill effect
- **Match highlights**, and **ping, knock-offs and lives** on the Tab scoreboard
- Download checksums (see *Is this safe?*)
