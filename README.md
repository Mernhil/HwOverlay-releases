# HwOverlay releases

Installers and updates for **HwOverlay**, a Windows hardware monitor with a click-through overlay.
This repo holds the built installers only; the source code is kept in a private repo.

## Install

1. Install the PawnIO driver from https://pawnio.eu (needed for CPU and motherboard sensors).
2. Download **HwOverlay-win-Setup.exe** from the [latest release](https://github.com/Mernhil/HwOverlay-releases/releases/latest) and run it.
   The installer isn't code-signed, so Windows SmartScreen may warn: choose "More info", then "Run anyway".
3. HwOverlay asks for administrator rights when it starts (the sensors need them) and then runs in the system tray.

Updates install from inside the app: Settings, Updates.