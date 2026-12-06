<img width="1845" height="1072" alt="Знімок екрана 2026-12-06 211638" src="https://github.com/user-attachments/assets/3533e20c-db35-4629-87d9-fe71ebcad0a3" />
# Frostyy Optimizer — Windows Optimization & Tweaking Script

![Version](https://img.shields.io/badge/version-v1.2%20BETA-orange?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%20Windows%2011-0078D6?style=flat-square)
![Shell](https://img.shields.io/badge/shell-Batch%20%2B%20PowerShell-2B3137?style=flat-square)
![Winget](https://img.shields.io/badge/package%20manager-winget-512BD4?style=flat-square)

> **v1.2 BETA:** This build is an early beta release. Some actions (such as modifying Windows Defender when Tamper Protection is active, cleaning protected system caches, or auto-fetching external installers) depend on your Windows build, permissions, and service state. Always create a restore point (`[R]`) before changing system services, updates, or security settings.

---

Frostyy Optimizer is an interactive `.bat` utility for cleaning, tuning, diagnosing, and maintaining Windows systems, with persistent completion markers stored in `%ProgramData%\FrostyyOptimizer\done.txt`. It includes one-click quick optimization, temporary and cache cleanup, power and game mode toggles, network diagnostics, `SFC` / `DISM` checks, hardware & GPU reporting, `winget` app/library installers, and guided UWP app removal.

## Features

- **System & Performance:** Quick optimization (`[1]`), temporary files, thumbnail cache, and Recycle Bin cleanup (`[2]`), High Performance power plan (`[3]`), Game Mode (`[4]`), DNS cache flush (`[5]`), disk optimization (`[6]`), startup inspection (`[7]`), `SFC` + `DISM` health repair (`[8]`), and component store cleanup (`[9]`).
- **Tweaks, Memory, Network & Security:** Windows Update & icon cache cleanup (`[A]`), working-set trim & `explorer.exe` restart (`[M]`), network diagnostics & ARP/DNS reset (`[N]`), hibernation and sleep timers (`[P]`), telemetry/WER tweaks (`[S]`), Windows Update service/policy control (`[U]`), and Microsoft Defender controls (`[V]`).
- **Software, Hardware & Recovery:** Hardware & GPU driver summary saved to Desktop (`[G]`), Visual C++ Redistributable & DirectX installation via `winget` (`[L]`), grouped/interactive removal of unwanted Microsoft/third-party apps and games (`[D]`), replacement apps (`[W]`) and utilities (`[T]`) via `winget`, restore point creation (`[R]`), and Balanced power plan restoration (`[B]`).

## Quick Start

1. Save the `.bat` file in **UTF-8 (without BOM)** with **`CRLF`** line endings and run it **as Administrator**.
2. In `cmd.exe`, use **Consolas** or **Lucida Console** so Cyrillic text renders cleanly alongside `chcp 65001`.
3. Select an option (`1`–`9`, `A`–`W`, `R`, `B`, `C` to reset marks, or `0` to exit).

## Screenshots

<!-- Add your screenshots here, e.g.: -->
<!-- ![Main Menu](screenshots/menu.png) -->
