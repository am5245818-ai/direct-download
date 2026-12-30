ULTIMATE PRIME ARENA - ARENA AUTH CLIENT
Build 1.8 (Arena Proxy integrated, single-button connect/disconnect; rootless certificate install with Android trust-store filename)
========================================

Requirements
------------
- Windows 10/11 (64-bit)
- ArenaAuth license key or account
- Internet connection
- BlueStacks 5 (Nxt) or MSI App Player running with ADB enabled
  (BlueStacks Settings -> Advanced -> Enable Android Debug Bridge).
  The Root access toggle is NOT required: the loader uses BlueStacks'
  built-in root helper (/system/xbin/bstk/su) to install the certificate,
  so no manual rooting or root setting change is needed.

Quick start
-----------
1. Run the loader (UltimatePrimeArena.exe).
2. ArenaAuth initializes automatically ("Arena Auth online · v1.0").
3. Sign in on the ACCESS screen:
   - LICENSE KEY tab: enter your ArenaAuth license key and press OPEN BYPASS.
   - ACCOUNT tab: enter your ArenaAuth username and password and press OPEN BYPASS.
4. Select Free Fire Max or Free Fire.
5. Press CONNECT (one button, everything is automatic):
   - The live ArenaAuth session is revalidated and a one-time session lease
     is issued for this CONNECT attempt.
   - The loader loads Arena Proxy, generates/loads its local certificate
     authority and starts the Arena Proxy TLS listener on the configured port
     (default 8080).
   - The certificate is checked on the emulator. If it is missing, the loader
     installs it automatically: the certificate is pushed under Android's
     trust-store name (MD5 subject hash <hash>.0) and bind-mounted into
     /system/etc/security/cacerts via BlueStacks' built-in root helper
     (device work folder /data/local/tmp/arena_encryptx). The BlueStacks
     "Root access" toggle is not required.
   - The Android global proxy is set to 10.0.2.2:8080 and the selected game is
     force-stopped and relaunched through ADB so the bypass applies on the
     fresh game process.
   - The in-game login screen appears once: tap LOG IN to enter the lobby.
   - ArenaAuth is the only login shown to the user. The engine's panel login
     and its UI are never shown; its built-in panel identity is applied
     internally by the loader.
   - Any error message is shown in the status area with its detail.
6. Press DISCONNECT (one button):
   - Stops the Arena Proxy listener, clears the Android global proxy, unmounts
     the certificate from /system/etc/security/cacerts and deletes the device
     work folder.
   - A new CONNECT installs the certificate again automatically.

Notes
-----
- Keep the emulator open while playing.
- The original "EncryptX Bypass.exe" is not launched; only the pinned helper
  DLL is loaded in-process by the loader.
- Free Fire restart is confirmed by a new PID; if automatic launch fails, open
  the game manually while the loader shows CONNECTED.
- If the loader is closed while connected, the proxy is stopped and the
  Android proxy is cleared; press DISCONNECT after the next login to remove
  the certificate or simply CONNECT again.

Payload resources
-----------------
- Arena Proxy engine (EncryptX helper DLL):
  - payload\encryptx\encryptx_engine.dll (SHA-256 pinned)
  - Exports used: SetPanelUser, SetPanelPass, EnsureCaGenerated,
    GetAndroidCertHash, StartTlsProxy, GetProxyPort, StopTlsProxy
- Fallback SDK core (staged):
  - payload\OfflineBypassSDK.dll (SHA-256 pinned)
  - payload\uidbypass\libcrypto-3-x64.dll (SHA-256 pinned)
  - payload\uidbypass\libssl-3-x64.dll (SHA-256 pinned)
  - payload\uidbypass\VMProtectSDK64.dll (SHA-256 pinned)

ArenaAuth
---------
- Endpoint: https://ladies-revelation-briefing-statement.trycloudflare.com
- Application: "Arena bypass" (ownerId pa_dev_7cc9cc8f1a13, client 1.0)
- Endpoints: /api/v1/auth/init, /api/v1/auth/license, /api/v1/auth/login,
             /api/v1/auth/check (account heartbeat)
- The session is revalidated before CONNECT and re-checked periodically while
  active.

Security model
--------------
- ArenaAuth requests use HTTPS only, manual redirects disabled. Signed
  responses are verified with HMAC-SHA256 over the raw signed JSON, and all
  responses are validated (success/valid, checksum/signature/timestamp
  freshness when present, expiry, device limits, key/app/owner binding,
  account heartbeat checked against valid=true).
- CONNECT requires a fresh verified session (last validated response < 150 s)
  and a one-time, process-bound, 20-second session lease created after the
  live heartbeat. BypassController::start() refuses to run without consuming a
  valid lease; a used, expired, forged or missing lease fails immediately.
- Payload binaries are SHA-256 pinned before every start and re-verified on
  every active heartbeat; a mismatch ends the session.
- The runtime EXE verifies its build-time RSA-2048 signature (integrity.dat)
  on startup, before sensitive operations and every 2 seconds; the private
  key is never shipped.
- The single-file runtime image is AES-256-CBC encrypted with a fresh random
  per-build key. The key exists only as 32 masked bytes derived from
  SHA-256(archive digest + salt); no plaintext key seed is embedded anywhere.
- The runtime is extracted to %ProgramData%\UltimatePrimeArena\rt\<build-id>
  with an ACL restricted to SYSTEM and Administrators.
- Runtime and launcher are compiled with Control Flow Guard, ASLR and DEP,
  reject debuggers, analysis tools, memory dumpers, Frida, HTTP interceptors,
  suspicious modules/thread names, hooked ntdll stubs and debug flags, and
  hide loader threads from debuggers.
- A failed revalidation, heartbeat, runtime guard or payload check ends the
  session immediately.

Troubleshooting
---------------
- "Arena Auth unreachable": the auth server is down or blocked; check the
  connection and press RETRY.
- "Emulator ADB not reachable": start BlueStacks / MSI App Player, enable ADB
  on 127.0.0.1:5555, wait until the home screen is ready, then retry.
- "Root access is not available in BlueStacks": this build uses BlueStacks'
  built-in root helper (bstk/su), so the Root access toggle is normally not
  needed. If the error still appears, use a BlueStacks 5 Nxt Pie64 instance;
  on very old/custom images enable Root access in the BlueStacks instance
  settings, fully restart the emulator, then press CONNECT again.
- "Arena Proxy could not start on port 8080": another process is using the
  port; close it or change "proxyPort" in config.json.
- "Arena Auth session could not be verified" or "session expired": press
  CONNECT again (each CONNECT needs a fresh heartbeat; a lease is one-time).
- "Arena Proxy engine payload is missing" / "integrity check failed": Windows
  Defender (or another antivirus) may quarantine
  payload\encryptx\encryptx_engine.dll as a false positive. Add an exclusion
  for the loader folder and for %ProgramData%\UltimatePrimeArena, restore the
  file from Defender's protection history, then run the loader again.

Build
-----
cmake -S qt -B qt/build -G "Visual Studio 17 2022" -A x64 ^
  -DCMAKE_PREFIX_PATH="C:/Qt/6.8.2/msvc2022_64"
cmake --build qt/build --config Release
