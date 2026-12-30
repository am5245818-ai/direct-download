ARENA AUTH SDK CLIENT DEMO (Win32 Native, C++ single file)
==========================================================

Direct download:
https://raw.githubusercontent.com/am5245818-ai/direct-download/main/arena-sdk/ArenaAuthDemo.exe

Version : 1.0.0
Size    : 308736 bytes
SHA-256 : 996B6136449BB04ADB8E5AABE4E9EB7D3D32B5D91BC7539D9B446F17DF957045

Guide (raw):
https://raw.githubusercontent.com/am5245818-ai/direct-download/main/arena-sdk/README.txt

WHAT IS INCLUDED
----------------
1) ArenaAuth SDK (Win32 native)
   - MachineGuid HWID + WinINet JSON POST
   - Init / Login (username + password) / License (license key)
   - App: "Arena bypass" v1.0

2) Auto Update
   - Checks update manifest on every launch (before login screen):
     https://raw.githubusercontent.com/am5245818-ai/direct-download/main/arena-sdk/update.json
   - If latestVersion > current version:
       download -> SHA-256 verify -> replace running exe -> relaunch new version
   - SHA-256 mismatch = update rejected, current version keeps running.
   - Menu [3] = manual "Check for Updates".
   - Startup flags: --skip-update (skip check), --updated (internal, after update).
   - Run the exe from a writable folder (Desktop / Downloads) so it can replace itself.

3) Discord Rich Presence (no external DLLs / no discord-rpc lib needed)
   - Raw Discord IPC pipe: \\.\pipe\discord-ipc-0..9
   - Application ID: 1510250554482364466
   - Live presence states:
       Starting up... / Connecting to ArenaAuth... / Login screen | Online
       Signing in... / Checking license... / Access granted | Bypass active
       Login failed | At login screen / License failed | At login screen
   - If Discord is not running at launch, RPC reconnects automatically on later actions.
   - Activity update rejected (e.g. asset issue) -> automatically retries without assets.

USAGE
-----
1. Download ArenaAuthDemo.exe and run it.
2. App auto-checks update, connects Discord RPC and ArenaAuth.
3. Choose:
     [1] Login with Username & Password
     [2] Login with License Key
     [3] Check for Updates
     [0] Exit

AUTO UPDATE MANIFEST FORMAT (arena-sdk/update.json)
---------------------------------------------------
{
  "latestVersion": "1.0.0",
  "downloadUrl": "https://raw.githubusercontent.com/am5245818-ai/direct-download/main/arena-sdk/ArenaAuthDemo.exe",
  "sha256": "<lowercase sha256 of ArenaAuthDemo.exe>",
  "mandatory": false,
  "releaseNotes": "What changed in this version"
}

HOW TO PUBLISH A NEW VERSION
----------------------------
1. Edit main.cpp / app.rc: bump version (e.g. 1.0.1), build with build.bat.
2. Replace arena-sdk/ArenaAuthDemo.exe in the repo with the new exe.
3. Update arena-sdk/update.json: latestVersion + sha256 + releaseNotes.
4. Commit + push. Every old exe updates itself on next launch.

BUILD FROM SOURCE (MSVC x64)
----------------------------
build.bat  (uses cl /std:c++17 /EHsc /O2 /MT /utf-8 + rc version resource)
Links: wininet.lib advapi32.lib bcrypt.lib
Output: build\ArenaAuthDemo.exe
