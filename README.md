# Direct Download Assets

FF Normal Global OB56 V7A + FF MAX OB56 (2.136.1) build. Latest: UI cleanup (Rage/Rage v2 hidden; Visible shown as Rage) + FF Normal Neck offset fix (0x4E4).

- cheat.dll: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
  - Size: 29782528 bytes
  - SHA-256: 422D6A6575361D9ABE23D68F10942F32B7A4AED5F139CB4A019514FFFC761A75
- SilentLoader.exe: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
  - Size: 30188544 bytes
  - SHA-256: D30A6BB15A0F6439A5FA9AD1B868549A2EF699B23B3DF534143B79B585D74D31
  - Loader v1.2, DLL embedded inside EXE.
- update.json (auto-update manifest): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/update.json

Aimbot modes (UI): Rage (internal Visible lock), Visible v2.

Auto-update: every SilentLoader launch fetches update.json from GitHub raw, compares its sha256 with the embedded DLL, downloads + verifies cheat.dll only when the hash changes (cached in %LOCALAPPDATA%\SilentLoader\cheat_latest.dll). No tunnel/local server needed for updates.

Publishing a new DLL: replace cheat.dll in this repo, put its lowercase SHA-256 in update.json (bump latestVersion), commit + push. Existing loaders auto-update on next launch.

One-click:
- Loader (recommended): https://raw.githubusercontent.com/am5245818-ai/direct-download/main/SilentLoader.exe
- DLL only: https://raw.githubusercontent.com/am5245818-ai/direct-download/main/cheat.dll
