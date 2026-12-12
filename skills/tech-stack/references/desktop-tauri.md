# Desktop (Tauri) Stack Standards

## Core Defaults
- **Framework:** Tauri v2
- **Frontend:** React + Vite + TanStack Router (matches `web.md`)
- **Backend / Core:** Rust
- **IPC:** Typed Tauri commands (`#[tauri::command]`) + events

## Native Feel
- Native window chrome / macOS titlebar integration where appropriate.
- Native keyboard shortcuts and menu bar support.
- Fast startup and low memory footprint.
- <!-- TODO: window state persistence, tray icon, global shortcuts -->

## Storage & Local Data
- **Local DB:** <!-- TODO: SQLite via tauri-plugin-sql or rusqlite -->
- **Settings:** <!-- TODO: tauri-plugin-store -->

## Build & Distribution
- **Targets:** <!-- TODO: macOS Apple Silicon (universal?) / Windows / Linux -->
- **Signing & Updates:** <!-- TODO: tauri-plugin-updater / GitHub Releases -->
