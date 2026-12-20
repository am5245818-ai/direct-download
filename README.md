# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest v1.9: new Exploits - Enemy Pull 360 (replaces old Enemy Pull), Magnet Enemy, Magnet Lite, Freeze Enemy and Ghost Lag. Includes Rage + Visible v2 aimbot modes, Quick Switch for FF Global (TH normal) V7A + FF MAX V7A, Global Safe per-shot rate, FF MAX V7A TP Mark offsets + Silent Aim pacing/lag fixes, and existing config compatibility.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29806592 bytes
  - SHA-256: 10B63F28065CAE1DA40BE4AADB77AE18DFB8FF3C4FB5F8866155F60A384CAE2F
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30355456 bytes
  - SHA-256: E3B1994E1FDE99AD4EF2E70F47FEF9CD52C734FBBA8AB4588CD94E11BCD42EE0
  - Loader v1.3, DLL + WinDivert runtime embedded inside EXE.
- WinDivert.dll (sidecar, optional): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/WinDivert.dll
  - Size: 47616 bytes
  - SHA-256: C1E060EE19444A259B2162F8AF0F3FE8C4428A1C6F694DCE20DE194AC8D7D9A2
- WinDivert64.sys (sidecar, optional): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/WinDivert64.sys
  - Size: 94144 bytes
  - SHA-256: 8DA085332782708D8767BCACE5327A6EC7283C17CFB85E40B03CD2323A90DDC2
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2.

Quick Switch (Exploits, Global + MAX V7A): patches get_InSwapWeaponCD to return false, shortens switch timers + SwapWeaponCD (default 0.001s), and raises BuffWeaponMoveSpeedScale (default 5.0). Toggle + sliders in the Exploits panel.

New Exploits (v1.9):
- Enemy Pull 360: drags the closest enemy's root onto the fire line while firing (FOV, max distance, height offset, tick delay). Configurable in Exploits; old Enemy Pull + its keybind removed.
- Magnet Enemy: hold LMB/RMB to pull the closest in-FOV enemy onto the aim line (FOV, max distance, speed).
- Magnet Lite: per-frame subtle pull for the closest enemy in FOV (FOV, cooldown).
- Freeze Enemy (FakeLag_Freeze) + Ghost Lag (FakeLag_Tele): WinDivert-based UDP 10000-10099 packet hold, with pass-byte cap and ping cap. Requires admin (loader manifest already requests it). WinDivert.dll + WinDivert64.sys are embedded in SilentLoader and extracted to %TEMP%\SilentLoader\ next to cheat.dll, so no extra files are needed.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
