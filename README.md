# wizget⏬

An Android-focused port of [Prism Download Manager](https://github.com/FortoGraphy/prism-download-manager).

**Status:** Port foundation / engineering in progress. This repository is separate from the upstream Prism project; upstream files and history are not modified.

## Goals

- Preserve Prism's visual identity and adapt its React interface for touch-first Android screens.
- Reuse the upstream Rust download engine and application logic where Android-compatible.
- Provide reliable foreground/background downloads using Android services and notifications.
- Persist download history, settings, queues and resumable state.
- Deliver real, tested functionality rather than UI-only placeholders.

## Android port strategy

The upstream project is a Rust workspace with a React 19 + TypeScript + Vite UI inside a Tauri 2 desktop shell. The Android port will retain that architecture where it is practical, with Android-specific adaptations.

| Upstream capability | Android direction |
|---|---|
| Segmented HTTP(S) downloads, retries and resume | Reuse and validate `prism-engine` on Android targets |
| Download manager, queues, categories and SQLite | Reuse compatible `prism-core` modules; replace desktop-only platform integrations |
| React interface and design tokens | Adapt for compact screens, touch targets, navigation and Android system insets |
| Background downloads | Android foreground service, persistent notification and lifecycle-safe worker coordination |
| File access | Android Storage Access Framework / MediaStore-compatible destinations |
| Video extraction and muxing | Android-compatible yt-dlp/FFmpeg strategy; verify runtime and licensing before enabling |
| BitTorrent | Evaluate `librqbit` Android compatibility and foreground lifecycle |
| Desktop browser extension/native messaging | Replace with Android share intents, clipboard capture and supported browser handoff; no desktop native host |
| Desktop power actions, tray and autostart | Omit or replace with supported Android behaviours |

## Project identity

- App name: **wizget⏬**
- Android application ID: `dev.wizget.manager`
- Upstream source: `FortoGraphy/prism-download-manager`
- Upstream baseline inspected: Prism 1.4.5 (repository main branch at port start)

## Engineering rules

1. Keep upstream Prism unchanged.
2. Preserve upstream attribution and third-party licence notices when source is reused.
3. Keep Android-specific code isolated from portable Rust and UI modules.
4. Do not advertise a feature as supported until it builds and passes a functional test on Android.
5. Validate pause/resume, process death, network loss, storage permissions and notification behaviour before calling background downloads reliable.

## Planned milestones

1. **Source and compatibility audit** — identify portable crates, desktop-only dependencies, UI entry points and Android build requirements.
2. **Android shell** — establish the Android Tauri project, package identity, permissions, app lifecycle and CI build.
3. **Core download path** — one real HTTP(S) download, progress, pause/cancel, persistence and resume.
4. **Mobile UI parity** — adapt the Prism interface for touch and small screens.
5. **Advanced protocols** — FTP, HLS/DASH, video extraction, torrents and queues, enabled only after Android validation.
6. **Release validation** — install and test on a physical Android device, then publish a debug/release APK with checksums and known limitations.

## Build status

The current CI pipeline builds an Android-specific Tauri entry point in the isolated upstream checkout. It starts the real Prism Core and currently exposes only the initial bootstrap, add-URL and clipboard commands; the desktop tray/window shell is deliberately not compiled for Android. This is an **Android compatibility smoke build**, not yet the completed Android port. The full command surface, touch UI integration, foreground download service, storage flow, share/browser handoff and Android-specific feature replacements still require implementation and device testing. The APK must not be treated as feature-complete.
