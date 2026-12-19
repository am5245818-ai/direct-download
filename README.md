# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: Rage V2 removed (Aimbot Mode is now Rage + Visible v2); includes Quick Switch for FF Global (TH normal) V7A + FF MAX V7A, Global Safe per-shot rate, FF MAX V7A TP Mark offsets + Silent Aim pacing/lag fixes.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29755904 bytes
  - SHA-256: DA0E6031B39016BE2C3C57E03F660F9CE48A31BAC3965FF4972AC20D72B131E6
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30161920 bytes
  - SHA-256: 7C0160AE35EFD22E813DFB851D26EFACE2CFDD98EB2EE3C557A5499EFC7F7774
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2.

Quick Switch (Exploits, Global + MAX V7A): patches get_InSwapWeaponCD to return false, shortens switch timers + SwapWeaponCD (default 0.001s), and raises BuffWeaponMoveSpeedScale (default 5.0). Toggle + sliders in the Exploits panel.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
