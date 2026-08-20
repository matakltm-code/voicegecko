# Desktop Application Architecture

This directory documents the architecture of the **Voice Gecko Desktop Application** (`apps/desktop`).

The desktop application is a cross-platform (Windows, macOS, Linux) voice dictation client that runs locally on the user's computer. It records audio, runs local speech-to-text inference via a sidecar process, formats text with custom dictionary rules, and automatically types the result into any focused desktop application.

---

## Documentation Index

- 📑 **[Overview, Tauri & UI Layer](./overview.md)**
  - Tauri v2 framework integration, Rust backend architecture, React + TanStack Router frontend overlay, system tray, and global keyboard shortcuts.
- 🎙️ **[Audio Pipeline, Speech Inference & Text Injection](./audio_and_speech.md)**
  - Microphone audio capture, `.NET 8 Whisper Sidecar` IPC communication, local SQLite transcript storage, and simulated keystroke text injection.
- 🔄 **[Cloud Sync, Version Enforcement & Auto-Updates](./sync_and_updates.md)**
  - tRPC client connection to web backend, desktop version enforcement handling (`HTTP 426`), and Tauri auto-updater release flow.

---

## Architecture Diagram

```
+-----------------------------------------------------------------------------------+
|                            DESKTOP APPLICATION (apps/desktop)                     |
|                                                                                   |
|  +-------------------------------------+   +-----------------------------------+  |
|  |           React Frontend            |   |           Rust Backend            |  |
|  |  (TanStack Router + Vite + UI)      |   |        (Tauri v2 Core App)       |  |
|  +------------------+------------------+   +-----------------+-----------------+  |
|                     |                                        |                    |
|                     | Tauri IPC Commands                     | Native Audio       |
|                     v                                        v                    |
|  +-----------------------------------------------------------+-----------------+  |
|  |                          Local System Services                              |  |
|  |                                                                             |  |
|  |  +-------------------+  +-------------------+  +-------------------------+  |  |
|  |  | .NET 8 Sidecar    |  | SQLite Local DB   |  | OS Text Injection       |  |  |
|  |  | (Whisper.net STT) |  | (Transcripts/Dict)|  | (Enigo / Clipboard)     |  |  |
|  |  +-------------------+  +-------------------+  +-------------------------+  |  |
|  +-----------------------------------------------------------------------------+  |
+------------------------------------------+----------------------------------------+
                                           |
                                           | tRPC / HTTP
                                           v
                             +---------------------------+
                             |   Next.js Web Backend     |
                             |   (Account / Billing)     |
                             +---------------------------+
```

### Key Highlights

1. **Zero Cloud Audio Exposure:** Voice recordings are transcribed locally on-device using bundled speech models (Parakeet, Moonshine, Whisper). Transcripts never leave the user's machine.
2. **Instant Text Injection:** Replaces or pastes recognized text immediately into whichever target desktop application (e.g., Chrome, Slack, VS Code, Word) currently holds system focus.
3. **Resilient Offline Design:** The app functions completely offline without requiring an active internet connection or cloud account.
