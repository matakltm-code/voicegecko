# Desktop App - Overview, Tauri & UI Layer

This document describes the structure, process model, and frontend UI architecture of the Voice Gecko desktop application (`apps/desktop`).

---

## Technical Stack & Frameworks

- **Desktop Shell:** Tauri v2 (Rust backend)
- **Frontend Framework:** React 19 + TypeScript
- **Build Tool / Bundler:** Vite (`vite.config.ts`)
- **Router:** TanStack Router (`@tanstack/react-router`)
- **Styling:** Tailwind CSS v4 + Shadcn UI (from `@acme/ui`)
- **Plugins:** Tauri Global Shortcut, Clipboard Manager, Autostart, Store, Updater, Deep Link

---

## Process Architecture & Tauri Integration

Tauri provides a multi-process architecture consisting of a **Core Process** (Rust) and one or more **WebView Processes** (React frontend):

```
+-------------------------------------------------------------------+
|                        Tauri Core Process (Rust)                  |
|  - Global Hotkey Listener                                         |
|  - Native Audio Recorder                                          |
|  - System Tray Management                                         |
|  - Sidecar Manager (Spawns .NET Whisper process)                  |
|  - Text Injector (OS Focus & Clipboard)                           |
+---------------------------------+---------------------------------+
                                  |
                                  | Tauri IPC / Events (`tauri.invoke`)
                                  v
+-------------------------------------------------------------------+
|                     WebView Frontend (React + Vite)               |
|  - Overlay UI (Active dictation popup bar)                        |
|  - History & Transcripts Viewer                                   |
|  - Custom Word Dictionary Editor                                  |
|  - App Settings & Audio Input Selector                            |
+-------------------------------------------------------------------+
```

---

## Directory Layout

```
apps/desktop/
├── src/                        # React Frontend Source
│   ├── components/            # UI components (dictation overlay, settings)
│   ├── features/              # Feature modules (dictation, dictionary, history)
│   ├── hooks/                 # Custom React hooks & Tauri event listeners
│   ├── lib/                   # Tauri IPC wrappers & helper functions
│   ├── routes/                # TanStack Router route definitions (`__root.tsx`, `index.tsx`, `history.tsx`, `settings.tsx`)
│   ├── services/              # Local storage & backend API communication
│   ├── stores/                # Client state management (Zustand / React Context)
│   ├── main.tsx               # Entry point mounting React DOM
│   └── trpc.tsx               # tRPC client configuration
└── src-tauri/                 # Rust Backend Source
    ├── src/
    │   ├── audio/             # Native microphone audio capture & PCM encoding
    │   ├── context/           # Application state & runtime configuration
    │   ├── db/                # SQLite local database connection & migrations
    │   ├── dictation/         # Dictation state machine
    │   ├── inject/            # Text injection logic (OS keystrokes & clipboard)
    │   ├── modules/           # Native OS integrations (tray, shortcuts, updater)
    │   ├── speech/            # Sidecar management & IPC communication
    │   ├── lib.rs             # Main Tauri application setup and command handlers
    │   └── main.rs            # Application main entrypoint
    ├── Cargo.toml             # Rust dependencies
    └── tauri.conf.json        # Tauri configuration file (capabilities, bundle settings)
```

---

## Core Desktop Sub-Systems

### 1. Global Keyboard Shortcut Listener
- Uses `@tauri-apps/plugin-global-shortcut`.
- Registers user-configured hotkeys (e.g., `Ctrl+Space` or `Option+Space`).
- Supports both **Press-to-Hold** (record while key is depressed) and **Toggle** modes.
- When activated, triggers the Rust audio capture engine without requiring the main application window to be focused.

### 2. System Tray & Window Overlay
- The application runs primarily in the background system tray.
- When dictation starts, a lightweight, frameless overlay window pops up showing an animated audio waveform.
- Once transcription completes, the overlay disappears automatically to avoid interrupting the user's workflow.

### 3. TanStack Router & Routing Strategy
- Client-side routing in the React webview is managed by **TanStack Router**.
- File-based route definitions generate code-safe routes via `routeTree.gen.ts`.
- Screen views include:
  - `/`: Main dictation status dashboard.
  - `/history`: Searchable history of past local transcripts.
  - `/dictionary`: Custom words, domain jargon, and phonetic spellings.
  - `/settings`: Hotkey configuration, model selection, and audio input device setup.
