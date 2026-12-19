# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: Rage V2 (BRR AimbotRage port) in Aimbot Mode, Global Safe follows Headshot Rate per shot, FF MAX V7A TP Mark offsets (BigMap 0x25C, MiniMap 0x218) + Silent Aim pacing/lag fixes.

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29757440 bytes
  - SHA-256: A3507521D2FAB35027EB041FC032DE56E9736AAD47AD2D997B930942966692F0
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30163456 bytes
  - SHA-256: 37BFAEEF9A1A53B260E4D56A82524D7984221B34473802A18AC0734FA859CCC6
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2, Rage V2 (BRR AimbotRage port).

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
