ULTIMATE PRIME ARENA - ARENA AUTH CLIENT
Build 1.8 (ADB bypass via the pinned OfflineBypassSDK core; single CONNECT / DISCONNECT)
========================================

Requirements
------------
- Windows 10/11 (64-bit)
- ArenaAuth license key or account
- Internet connection
- BlueStacks 5 (Nxt) or MSI App Player running with ADB enabled
  (BlueStacks Settings -> Advanced -> Enable Android Debug Bridge).
  The Root access toggle is NOT required: the bypass core uses BlueStacks'
  built-in root helper (/system/xbin/bstk/su) internally.

Quick start
-----------
1. Run the loader (UltimatePrimeArena.exe).
2. ArenaAuth initializes automatically ("Arena Auth online - v1.0").
3. Sign in on the ACCESS screen:
   - LICENSE KEY tab: enter your ArenaAuth license key and press OPEN BYPASS.
   - ACCOUNT tab: enter your ArenaAuth username and password and press OPEN BYPASS.
4. Select Free Fire Max or Free Fire.
5. Press CONNECT (one button, everything is automatic):
   - The live ArenaAuth session is revalidated and a one-time session lease
     is issued for this CONNECT attempt.
   - Payload hashes are verified, then OfflineBypassSDK.dll is loaded from
     payload\ next to the loader.
   - The emulator ADB link is verified (127.0.0.1:5555, with emulator-5554
     fallback). The Android global proxy is kept cleared (:0).
   - Offline_Login + Offline_StartAll start the bypass engine. The engine
     runs its own private network bridge and handles the certificate /
     injection pipeline inside the SDK; the loader does not show any second
     login panel.
   - Keep the emulator open while playing. Any error message is shown in the
     status area with its detail.
6. Press DISCONNECT (one button):
   - Offline_StopAll stops the bridge/injection pipeline.
   - The Android global proxy is cleared again (:0).
   - A new CONNECT starts the engine again.

Notes
-----
- ArenaAuth is the only login shown to the user; the vendor key used by the
  core is internal to the loader.
- No EncryptX proxy and no TX999 / libso payload are used or shipped.
- No extra feature switches are exposed; only the ADB bypass is started.
- If the loader is closed while connected, the engine is stopped before exit.

Payload resources
-----------------
- payload\OfflineBypassSDK.dll (19,627,008 bytes)
  SHA-256: FBAA2C038DCABA4ECC55BB90BA29D97217B507BA3CC8AED7BC9C130888658F11
- payload\uidbypass\libcrypto-3-x64.dll
  SHA-256: B2F7CE6DB47A2018F05E9658BCDDDDE35FCB21DA53D514E876FB9350D7AF2318
- payload\uidbypass\libssl-3-x64.dll
  SHA-256: 75EB600E411CD16CEAAACE7D80859DB64AD51B10F520441A75AB748F9F0BC06D
- payload\uidbypass\VMProtectSDK64.dll
  SHA-256: AF82C309ACE1CE81C23AA190C65F4EAA4E2E668E227175E66B0637B56F546796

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
  on 127.0.0.1:5555, wait until the home screen is ready, then press CONNECT.
- "Offline license check failed: System is currently under maintenance for
  new Update. Please try again later.": the vendor bypass backend is updating.
  Wait a few minutes and press CONNECT again.
- "Bypass core payload integrity check failed" / "Bypass dependency integrity
  check failed": Windows Defender (or another antivirus) may quarantine the
  payload DLLs. Add an exclusion for the loader folder and for
  %ProgramData%\UltimatePrimeArena, restore the files, then run the loader
  again.
- "Arena Auth session could not be verified" or "session expired": press
  CONNECT again (each CONNECT needs a fresh heartbeat; a lease is one-time).

Build
-----
cmake -S qt -B qt/build -G "Visual Studio 17 2022" -A x64 ^
  -DCMAKE_PREFIX_PATH="C:/Qt/6.8.2/msvc2022_64"
cmake --build qt/build --config Release
