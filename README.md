# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: v1.8.2 — Silent Aim V2 (separate toggle: Head / Body / Both with Body-Head Ratio) + new FF MAX Global offset profile (InitBase 0xA27CC8C, manual version selection). Keeps v1.8 behavior, Rage + Visible v2 aimbot modes, Quick Switch for FF Global (TH normal) V7A + FF MAX V7A, Global Safe per-shot rate, FF MAX V7A TP Mark offsets and Silent Aim pacing/lag fixes. Existing configs remain compatible.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29767680 bytes
  - SHA-256: 84261CA0A474F7AA231CCEDEFFCEFD9BF1D09E8B84263619C68744451083AA42
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30173696 bytes
  - SHA-256: 7550A8C363CE3516889C22734B497F20FAAFA4E652DEB0576E6FFC7DA423B71E
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2.

Silent Aim V2 (UI: Silent Aim V2, separate from v1.8 Silent Aim): Head / Body / Both target modes. Body uses the V2 chest point (root + (head - root) * 0.58, +0.03 Y) and Head +0.02 Y, with live-bone refresh, velocity lead and double bullet-delta write. Both alternates head/body per real shot using the Body-Head Ratio slider (0.00 = all body, 1.00 = all head). Turning V2 on disables the old Silent Aim and vice versa.

FF MAX Global offsets profile: new 4th profile "Free Fire MAX Global" (package com.dts.freefiremax, InitBase 0xA27CC8C, MAX Global bones/silent-aim/fly/switch/TP offsets from the attached Offsets.hpp). Because it shares the MAX package, Auto Detect keeps choosing existing FF MAX; pick "FF MAX Global" manually in the header version menu or General -> Game Version, or use the [MAXGlobal] section in C:\PrimeArena_Offsets.ini. Existing Global / India / MAX profiles unchanged.

Silent Aim hit-rate fixes (v1.8.1): live 8 ms bone/chest refresh, visible-enemy preference, sticky target lock, velocity lead in Global Safe, chest body aim, double bullet-delta write, LMB pre-fire aim, high-resolution 1 ms pacing, and fire-tick shot pattern.

Quick Switch (Exploits, Global + MAX V7A): patches get_InSwapWeaponCD to return false, shortens switch timers + SwapWeaponCD (default 0.001s), and raises BuffWeaponMoveSpeedScale (default 5.0). Toggle + sliders in the Exploits panel.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
