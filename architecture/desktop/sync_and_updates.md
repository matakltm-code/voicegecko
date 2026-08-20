# Desktop App - Cloud Sync, Version Enforcement & Auto-Updates

This document covers communication between the desktop application and the web backend server, including account state synchronization, desktop version policy enforcement, and the auto-update mechanism.

---

## 1. Web Backend Communication (tRPC Client)

While dictation runs entirely offline, the desktop application connects to the `apps/web` backend via **tRPC** for optional cloud services:

- **Authentication:** Desktop app receives session tokens via deep link URL redirect (`voicegecko://auth/callback?token=...`).
- **Billing Verification:** Queries subscription state to verify if the user is a Supporting member.
- **Dictionary Cloud Backup (Optional):** Syncs user custom dictionary words across devices if logged in.

### Configuration (`apps/desktop/src/trpc.tsx`)
The desktop tRPC client sends custom HTTP headers on every request:
```
x-desktop-version: 2.0.1
x-desktop-platform: windows (or macos / linux)
Authorization: Bearer <session_token>
```

---

## 2. Forced Version Enforcement Policy

To ensure compatibility between the desktop app and server APIs, Voice Gecko enforces a minimum supported version policy.

```
+------------------+                                +-------------------+
|                  | --- 1. tRPC Request -----------> |                   |
|  Desktop App     |     (Header: x-desktop-version)  |  Next.js Server   |
|  (v1.0.0)        |                                |  (apps/web)       |
|                  | <--- 2. HTTP 426 Error -------- |                   |
+--------+---------+     (Upgrade Required)         +-------------------+
         |
         v
+------------------+
| Display Forced   |
| Update Dialog in |
| Desktop App      |
+------------------+
```

### Enforcement Mechanism
1. **Server Policy:** `apps/web` maintains a `MIN_SUPPORTED_DESKTOP_VERSION` environment variable.
2. **Middleware Evaluation:** Server tRPC middleware compares incoming `x-desktop-version` against `MIN_SUPPORTED_DESKTOP_VERSION` using semantic versioning comparison (`semver`).
3. **Response Handling:** If the desktop client version is below the minimum threshold, the server rejects the request with an `HTTP 426 Upgrade Required` error.
4. **Client Action:** When the desktop app receives HTTP 426, it displays a non-dismissible modal instructing the user to update the app before continuing cloud features.

---

## 3. Tauri Auto-Updater Workflow

Desktop application updates are distributed using **Tauri's native update plugin** (`@tauri-apps/plugin-updater`).

```
+-----------------------------------------------------------------+
|                       RELEASE PIPELINE                          |
|                                                                 |
|  1. Developer publishes new release tag on GitHub               |
|  2. GitHub Actions builds signed binaries (.msi, .dmg, .AppImage) |
|  3. Workflow generates update manifest JSON                     |
|  4. Manifest & binaries uploaded to release server              |
+--------------------------------+--------------------------------+
                                 |
                                 v
+-----------------------------------------------------------------+
|                    TAURI DESKTOP CLIENT                         |
|                                                                 |
|  1. App periodically polls /api/updater/latest.json             |
|  2. Compares signature & release version                        |
|  3. Prompts user & downloads update bundle in background        |
|  4. Installs update & restarts app seamlessly                   |
+-----------------------------------------------------------------+
```

### Update Server Manifest Endpoint
Tauri checks for updates by querying `https://www.voicegecko.dev/api/updater/latest.json`.

Example manifest structure:
```json
{
  "version": "2.0.1",
  "notes": "Bug fixes and performance improvements for Whisper sidecar.",
  "pub_date": "2025-02-20T12:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/Lukem121/voicegecko-releases/releases/download/v2.0.1/VoiceGecko_2.0.1_x64-setup.nsis.zip"
    }
  }
}
```

### Security & Signing
- All update archives are cryptographically signed using a private key during CI/CD release workflows.
- The desktop app verifies the signature using the embedded public key before executing any installer binary.
