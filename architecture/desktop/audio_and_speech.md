# Desktop App - Audio Pipeline, Speech Inference & Text Injection

This document describes the end-to-end local dictation pipeline in Voice Gecko, from audio recording through speech-to-text inference to active window text injection.

---

## Dictation Flow Sequence

```
[ User Hotkey ]
       |
       v
1. Rust Audio Engine (CPAL)
   - Opens default / selected microphone
   - Captures raw PCM audio stream
       |
       v
2. Dictation State Machine
   - Updates state to `Recording`
   - Emits audio levels to React Overlay UI
       |
       v
3. Whisper .NET Sidecar Execution
   - Sends audio bytes via Standard Input / IPC
   - Runs Whisper.net C# inference engine
   - Emits raw recognized text output
       |
       v
4. Post-Processing & Custom Dictionary
   - Replaces custom words / acronyms / jargon
   - Formats capitalization and punctuation
       |
       v
5. Text Injection Engine
   - Restores original target window focus
   - Injects text directly into cursor via OS keystrokes or Clipboard
       |
       v
6. Local Storage Persistence
   - Saves transcript record in local SQLite database
```

---

## 1. Native Audio Capture (`src-tauri/src/audio/`)

- **Audio Driver:** Uses native Rust cross-platform audio libraries (e.g., `cpal`).
- **Sample Format:** Captures single-channel (mono) 16kHz 16-bit PCM WAV audio, which is the native input format expected by Whisper speech recognition models.
- **Audio Feedback:** Real-time root-mean-square (RMS) energy levels are calculated and broadcasted over Tauri events (`tauri://event/audio-level`) to animate the UI sound wave.

---

## 2. Speech-to-Text Sidecar Integration (`sidecar/whisper-sidecar/`)

To achieve maximum inference performance without requiring heavyweight Python dependencies, Voice Gecko uses a standalone **.NET 8 Sidecar Executable** running `Whisper.net`.

### Sidecar Details
- **Location:** `sidecar/whisper-sidecar/Program.cs`
- **Output Binary:** `whisper-sidecar` (compiled for `win-x64`, `osx-x64`, `osx-arm64`, `linux-x64`).
- **Execution Lifecycle:**
  1. Tauri Rust backend spawns `whisper-sidecar` as a child sub-process.
  2. Speech model weights (`.bin` files for Whisper/Parakeet/Moonshine) are loaded into CPU/GPU memory.
  3. Audio stream bytes are piped to stdin.
  4. Transcribed text JSON response is read from stdout.

---

## 3. Post-Processing & Custom Word Dictionary

Before text is typed into the focused application, it undergoes text post-processing:

- **Custom Word Replacements:** Users can define custom vocabulary in the app (e.g., brand names like "VoiceGecko", developer terms like "tRPC", or personal names).
- **Phonetic Matching:** Fuzzy matching replaces common misspellings produced by speech models with exact custom dictionary entries.

---

## 4. Text Injection Mechanics (`src-tauri/src/inject/`)

Once transcription text is finalized, the app automatically inserts it into the application that was active when the hotkey was pressed:

1. **Focus Preservation:** When the global shortcut is activated, Rust captures the window handle (`HWND` on Windows, `CGWindowID` on macOS) of the focused application.
2. **Injection Strategies:**
   - **Strategy A - Simulated Keystrokes (Enigo):** Simulates low-level hardware keypress events character-by-character into the active control.
   - **Strategy B - Clipboard Paste (`Ctrl+V` / `Cmd+V`):** Copies the transcript to system clipboard, simulates a paste shortcut, and subsequently restores the user's previous clipboard content.

---

## 5. Local Storage & SQLite (`src-tauri/src/db/`)

- **Database Engine:** Embedded SQLite database located in user's application data directory.
- **Schema:**
  - `transcripts`: Stores `id`, `text`, `duration_ms`, `created_at`, `app_name` (the target application transcribed into).
  - `dictionary_words`: Stores custom vocabulary words, phonetic hints, and replacement rules.
- **Privacy:** SQLite files are strictly local to the device and are never backed up to cloud servers.
