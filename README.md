# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: Silent Aim hit-rate fix; includes Global Safe 32-bit guest weapon/fire-component pointer fix, Rage + Visible v2 aimbot modes, Quick Switch for FF Global (TH normal) V7A + FF MAX V7A, Global Safe per-shot rate, FF MAX V7A TP Mark offsets + Silent Aim pacing/lag fixes.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29762560 bytes
  - SHA-256: 2027EDE6CD3EF487477593AC19591C1B5458BD8A72E0F5E21801464C729BEC9F
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30168576 bytes
  - SHA-256: 2967FB03E0BEB26C831C97AF2829F307ADEF561B0545CD6873091C1B915D02BC
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2.

Silent Aim hit-rate fix: live 8 ms bone/chest refresh (was up to 33 ms stale), visible-enemy preference, sticky target lock, velocity lead in Global Safe, chest body aim instead of hip edge, double bullet-delta write, LMB pre-fire aim, high-resolution 1 ms pacing, and fire-tick shot pattern. Global Safe now keeps head/body per-shot split while hitting moving targets.

Quick Switch (Exploits, Global + MAX V7A): patches get_InSwapWeaponCD to return false, shortens switch timers + SwapWeaponCD (default 0.001s), and raises BuffWeaponMoveSpeedScale (default 5.0). Toggle + sliders in the Exploits panel.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
