# Windows 11 Workstation Setup

This document describes the steps used to set up a new Windows 11 device for implementation of Configs uploaded to this repo.

## 1. First Boot

* Complete Windows setup
* Run all updates:

  * Windows Update
  * MyASUS → App itself + drivers
  * Armoury Crate
  * NVIDIA App → Game Ready Driver + FrameView
  * NVIDIA Control Panel
* Install **WSL**

## 2. System Tweaks (Run CMD as Administrator)

### Set hardware clock to UTC

```pwsh
reg add "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
```

### Disable web search in Start

```pwsh
reg add "HKCU\Software\Policies\Microsoft\Windows\Explorer" /v DisableSearchBoxSuggestions /t REG_DWORD /d 1 /f
```

### Remove Home / Favourites from Explorer

```pwsh
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer" /v HubMode /t REG_DWORD /d 1 /f
```

## 3. Disable Ads and Telemetry

### Registry

```pwsh
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager" /v SubscribedContent-338388Enabled /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager" /v SubscribedContent-353694Enabled /t REG_DWORD /d 0 /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager" /v SystemPaneSuggestionsEnabled /t REG_DWORD /d 0 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection" /v AllowTelemetry /t REG_DWORD /d 0 /f
```

### Settings

#### Privacy & security → Diagnostics and feedback

* Optional diagnostic data: Off
* Tailored experiences: Off
* Feedback frequency: Never

## 4. Disk Layout

* **C:** 250 GB — Windows and applications
* **D:** Remaining space — files and projects

## 5. Move User Folders to D

Create the following folders on **D:**
`Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos`

For each:

* Right-click folder → Properties → Location → Move → `D:\<folder>`

## 6. Cleanup

* Task Manager → Startup → disable unnecessary entries
* Turn off:

  * BitLocker
  * Enhance pointer precision
  * Game Mode

## 7. Google Login

* Install **Google Chrome**
* Sign in with Google account

## 8. Install Applications

### a) Package managers & shell

* Scoop
* Chocolatey
* PowerShell 7

### b) Core runtimes & compilers

* Python + uv + ruff
* Node.js
* MinGW (C / C++)

### c) CLI / TUI tools

* bat, eza, fd, fzf, ripgrep, jq
* graphviz, ffmpeg, yt-dlp
* fastfetch, starship (+ FiraCode Nerd Font Mono)
* Neovim, GitHub CLI
* doppler, posting, cava

### d) Containers & databases

* Docker Desktop
* MySQL
* MongoDB

### e) Browsers & web

* Brave
* Chrome apps: ChatGPT, Gemini, Grok, GitHub, Google Keep, Canva

### f) Editors & dev tools

* VS Code
* Cursor
* Kiro
* CP Editor
* GitHub Desktop

### g) Notes & AI tools

* Obsidian
* Notion
* Claude
* Perplexity
* Ollama
* Cluely

### h) Communication & media

* WhatsApp
* Telegram
* Discord
* Spotify (+ Spicetify)

### i) Creative & capture

* VLC
* OBS Studio
* DaVinci Resolve
* Affinity
* Dolby Access

### j) Utilities & downloads

* 7-Zip
* Free Download Manager
* JDownloader

### k) Gaming & peripherals

* Logitech G HUB
* Playnite

Set up all the applications and Login where necessary.
For configuration files, see:
[https://github.com/IAnuragMahapatra/userland](https://github.com/IAnuragMahapatra/userland)

## 9. Visual Layer (Ricing)

Install:

* Flow Launcher
* Rainmeter
* Mica For Everyone
* Windhawk
* 7TSP
* UltraUXThemePatcher

Download assets from [userland/windows](https://github.com/IAnuragMahapatra/userland/windows/).

Then follow: [userland/windows/README.md](https://github.com/IAnuragMahapatra/userland/windows/README.md)
