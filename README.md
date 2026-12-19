# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: Quick Switch for FF Global (TH normal) V7A + FF MAX V7A (return-false code patch, shortened swap timers/cooldown, weapon move speed scale); includes Rage V2 (BRR AimbotRage port), Global Safe per-shot rate, FF MAX V7A TP Mark offsets + Silent Aim pacing/lag fixes.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29760512 bytes
  - SHA-256: 9BA314DC34127CD3F6BCB69471F01F8BE304258BDF9BFDB9DE86E8C7854FD151
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30166528 bytes
  - SHA-256: 04430865640F43556687290899F90BBD287E6E39DDD2076AD33368D38B51273E
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2, Rage V2 (BRR AimbotRage port).

Quick Switch (Exploits, Global + MAX V7A): patches get_InSwapWeaponCD to return false, shortens switch timers + SwapWeaponCD (default 0.001s), and raises BuffWeaponMoveSpeedScale (default 5.0). Toggle + sliders in the Exploits panel.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
