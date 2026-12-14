# SnapToWindow

A cross-platform (windows, macOS) window management application inspired by [Rectangle](https://rectangleapp.com/). Snap windows to predefined positions using keyboard shortcuts.

Built with **Tauri**, **Rust**, and **TypeScript** for native performance and a small footprint.

## Features

- **Window Snapping**: Snap windows to halves, quarters, thirds, and more
- **Keyboard Shortcuts**: Customizable hotkeys for all window actions
- **System Tray**: Runs quietly in the background with a system tray icon
- **Cross-Platform**: Works on Windows and macOS (Linux support planned)
- **Lightweight**: Minimal resource usage thanks to Tauri
- **Auto-Update**: Seamless background updates with Tauri's updater plugin
- **Launch at Login**: Optional auto-start when your computer boots

## Supported Window Positions

| Action | Windows | macOS |
|--------|---------|-------|
| Left Half | `Ctrl + Alt + Left` | `⌃ + ⌥ + Left` |
| Right Half | `Ctrl + Alt + Right` | `⌃ + ⌥ + Right` |
| Top Half | `Ctrl + Alt + Up` | `⌃ + ⌥ + Up` |
| Bottom Half | `Ctrl + Alt + Down` | `⌃ + ⌥ + Down` |
| Top Left Quarter | `Ctrl + Alt + U` | `⌃ + ⌥ + U` |
| Top Right Quarter | `Ctrl + Alt + I` | `⌃ + ⌥ + I` |
| Bottom Left Quarter | `Ctrl + Alt + J` | `⌃ + ⌥ + J` |
| Bottom Right Quarter | `Ctrl + Alt + K` | `⌃ + ⌥ + K` |
| Left Third | `Ctrl + Alt + D` | `⌃ + ⌥ + D` |
| Center Third | `Ctrl + Alt + F` | `⌃ + ⌥ + F` |
| Right Third | `Ctrl + Alt + G` | `⌃ + ⌥ + G` |
| Top Third | `Ctrl + Alt + Y` | `⌃ + ⌥ + Y` |
| Bottom Third | `Ctrl + Alt + N` | `⌃ + ⌥ + N` |
| Left Two Thirds | `Ctrl + Alt + E` | `⌃ + ⌥ + E` |
| Right Two Thirds | `Ctrl + Alt + R` | `⌃ + ⌥ + R` |
| Top Two Thirds | `Ctrl + Alt + T` | `⌃ + ⌥ + T` |
| Bottom Two Thirds | `Ctrl + Alt + B` | `⌃ + ⌥ + B` |
| Center | `Ctrl + Alt + C` | `⌃ + ⌥ + C` |
| Maximize | `Ctrl + Alt + Enter` | `⌃ + ⌥ + Enter` |
| Next Display | `Ctrl + Alt + ]` | `⌃ + ⌥ + ]` |
| Previous Display | `Ctrl + Alt + [` | `⌃ + ⌥ + [` |

> **Note:** ⌃ = Control, ⌥ = Option

## Architecture

### Cross-Platform Design

The application uses Rust traits to abstract platform-specific window management APIs:

```
src-tauri/
├── src/
│   ├── main.rs              # Application entry point
│   ├── lib.rs               # Library exports & plugin initialization
│   ├── commands.rs          # Tauri commands (IPC)
│   ├── hotkeys.rs           # Global hotkey registration
│   ├── tray.rs              # System tray management
│   ├── config.rs            # User configuration & shortcuts
│   └── window_manager/
│       ├── mod.rs           # WindowManager trait definition
│       ├── types.rs         # Rect, Window, Display, SnapPosition types
│       ├── windows.rs       # Windows implementation (Win32 API)
│       ├── macos.rs         # macOS implementation (Accessibility API)
│       └── linux.rs         # Linux implementation (X11/Wayland) [stub]
```

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | TypeScript, React, Tailwind CSS |
| Backend | Rust, Tauri 2.0 |
| Windows API | windows-rs (Win32) |
| macOS API | core-foundation, core-graphics, objc2, objc2-foundation, objc2-app-kit |
| Build | Cargo, npm, Vite |

## Development

### Prerequisites

- [Rust](https://rustup.rs/) (1.75+)
- [Node.js](https://nodejs.org/) (20+)
- Platform-specific requirements:
  - **Windows**: Visual Studio Build Tools 2022
  - **macOS**: Xcode Command Line Tools
  - **Linux**: To be confirmed

### Setup

```bash
# Clone the repository
git clone https://github.com/chitaoling/snaptowindow.git
cd snaptowindow

# Install dependencies
npm install

# Run in development mode
npm run tauri dev
```

### Building

```bash
# Build for production
npm run tauri build
```

Binaries will be output to `src-tauri/target/release/bundle/`.

## Configuration

Configuration is stored in:
- **Windows**: `%APPDATA%\snaptowindow\config.json`
- **macOS**: `~/Library/Application Support/snaptowindow/config.json`
- **Linux**: `~/.config/snaptowindow/config.json`

## Platform Notes

### macOS

Requires Accessibility permissions. On first launch, you'll be prompted to grant access in **System Preferences > Privacy & Security > Accessibility**.

### Windows

No special permissions required. Works out of the box.

### Linux (Planned)

Will support both X11 and Wayland compositors through conditional compilation.

## Roadmap

- [x] Project setup
- [x] Core window management trait
- [x] macOS implementation (Accessibility API)
- [x] Windows implementation (Win32 API)
- [x] Global hotkey registration
- [x] System tray integration
- [x] Multi-monitor support
- [x] Settings UI
- [ ] Linux support (X11)
- [ ] Linux support (Wayland)
- [ ] Custom shortcut configuration UI
- [x] Automatic updates
- [x] Launch at Login

## Changelog

### v0.1.25
- Added Top Third and Bottom Third snap positions (`Ctrl+Alt+Y` / `Ctrl+Alt+N`)
- Added Top Two Thirds and Bottom Two Thirds snap positions (`Ctrl+Alt+T` / `Ctrl+Alt+B`)
- Security: updated cookie to 0.18.4 (RUSTSEC-2026-0594), serde_json to 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659) and url to 2.5.9 (RUSTSEC-2026-0592), and replaced yanked serde 1.0.229 and pin-project-lite 0.2.17

### v0.1.24
- Fixed keyboard shortcuts firing twice (on key press and again on release) — moving a window to the next or previous display sent it back to the original monitor on Windows and caused a brief flash on macOS (#3)

### v0.1.23
- Fixed windows jumping back to the previous monitor on macOS after moving a Desktop (Space) to another display — the current display is now the one the window overlaps most, falling back to the nearest, instead of whichever contains the window centre or else the primary display
- Security: updated the auto-updater's zip extraction to zip 9 (RUSTSEC-2026-0367, RUSTSEC-2026-0368, RUSTSEC-2026-0369), plus rustls 0.23.46, rustls-webpki 0.103.16, webpki-root-certs 1.0.11 and tokio 1.54.1
- Security: updated Vite to 8.3.5 and source-map-js to 1.2.2 (dev tooling only)
- Upgraded Tauri to 2.12 and all Tauri plugins, with the npm packages kept in step with the Rust crates
- Upgraded TypeScript 7, React 19.3, windows-rs 0.62, core-graphics 0.25, thiserror 2 and dirs 7

### v0.1.22
- Security: updated rustls to 0.23.45 (RUSTSEC-2026-0285), used by the auto-updater's HTTPS connections

### v0.1.21
- Fixed snapped windows landing inset from screen edges on Windows — the invisible resize border is now measured per window and compensated for, so halves and quarters sit flush and share no gutter
- Cross-monitor moves stay correct when the border width or DPI changes between displays

### v0.1.20
- Dependency and CI maintenance: npm/Cargo audit fixes, GitHub Actions upgraded for Node.js 24

### v0.1.19
- Upgraded React 19, Tailwind CSS 4, Vite 8, and TypeScript 6

### v0.1.18
- Added move window to next/previous display (`Ctrl+Alt+]` / `Ctrl+Alt+[`)
- Windows are maximized on the target display
- Displays cycle in left-to-right, top-to-bottom order

### v0.1.17
- Added "Launch at Login" toggle in system tray menu
- Uses native checkmark indicator for toggle state
- Syncs with system autostart settings (macOS Login Items, Windows Startup)

## Contributing

Contributions are welcome!

## License

Licensed under either of:

- Apache License, Version 2.0
- MIT license

at your option.

## Acknowledgments

- [Rectangle](https://rectangleapp.com/) - The inspiration for this project
- [Tauri](https://tauri.app/) - The framework making this possible
