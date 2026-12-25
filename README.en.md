<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="iced-login-demo Logo" />

# iced-login-demo

<p align="center">
  <img src="docs/cover.png" alt="iced-login-demo cover" width="800" />
</p>

**A cross-platform Rust desktop GUI login demo built with Iced — featuring theme switching, embedded CJK fonts, and async authentication.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/iced-login-demo?color=007aff&label=Release)](https://github.com/wangchaozhi/iced-login-demo/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/iced-login-demo?style=flat&color=f59e0b)](https://github.com/wangchaozhi/iced-login-demo/stargazers)

[简体中文](README.md) | **English** | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/iced-login-demo/releases/latest)

</div>

---

A cross-platform Rust desktop GUI application built with the [Iced](https://github.com/iced-rs/iced) framework.

## Features

- 🎨 Dark / Light theme switching (`TokyoNight` / `Light`)
- 👁 Password visibility toggle
- 🌐 Chinese font support (`Noto Sans SC`)
- 😀 Emoji support (`Noto Color Emoji`)
- ⏳ Asynchronous login simulation powered by the Tokio runtime
- 📦 Fonts embedded directly in the binary — works out of the box
- 🪟 Hides the console window in release builds
- 🖥️ Cross-platform (Windows / macOS / Linux) with OS-specific wgpu backend and window strategies

## Tech Stack

| Component | Version |
|-----------|---------|
| Rust | 1.91.0 |
| Iced | 0.14 |
| Tokio | 1.x |

## Running the Project

### Prerequisites

- [Rust](https://rustup.rs/) (recommended via `rustup`)
- **Windows**: No extra dependencies (requires GPU drivers supporting Vulkan or OpenGL; automatically falls back to DX12 if unavailable).
- **macOS**: No extra dependencies; uses the native Metal backend.
- **Linux**: Install graphics and input development libraries, e.g. on Ubuntu/Debian:

  ```bash
  sudo apt-get install -y \
    libxkbcommon-dev libwayland-dev libvulkan-dev libgl1-mesa-dev \
    libx11-dev libxcursor-dev libxrandr-dev libxi-dev libfontconfig1-dev
  ```

### Cross-Platform Behavior

| Platform | wgpu Backend | Window Decorations | Transparent Window | Window Dragging |
|----------|--------------|--------------------|--------------------|-----------------|
| Windows | Vulkan → GL → DX12 | Borderless (custom) | Enabled | Custom (drag anywhere) |
| macOS | Metal | Native (traffic lights) | Disabled | System title bar |
| Linux X11 | Vulkan → GL | Borderless (custom) | Enabled | Custom (drag anywhere) |
| Linux Wayland | Vulkan → GL | Borderless (custom) | Disabled (compositor compatibility) | Custom (requires compositor support) |

To override the wgpu backend manually, use an environment variable:

```bash
WGPU_BACKEND=vulkan cargo run
```

### Development Mode

```bash
cargo run
```

### Release Build

```bash
cargo build --release
```

Release builds enable LTO, maximum optimization, and symbol stripping for a smaller binary size and better performance.

## Project Structure

The project is organized into clean, modular layers:

```text
├── assets/
│   ├── NotoColorEmoji-Regular.ttf   # Emoji font
│   └── NotoSansSC-Regular.otf       # Noto Sans SC (Chinese font)
├── src/
│   ├── main.rs                      # Entry point: Iced app initialization & font loading
│   ├── app.rs                       # LoginApp: state, update logic, view composition
│   ├── message.rs                   # Message / Status type definitions
│   ├── services.rs                  # Async business layer (simulated login, etc.)
│   ├── platform.rs                  # Cross-platform adapter: wgpu backend / decorations / transparency
│   ├── fonts.rs                     # Embedded font constants & default font family name
│   └── views/
│       ├── mod.rs                   # Views module entry
│       └── login.rs                 # Login UI components (top bar / inputs / button / footer)
├── .github/workflows/ci.yml         # Multi-platform CI (Windows / macOS / Ubuntu 22.04)
├── .github/workflows/release.yml    # Tag-triggered automated GitHub Release
├── Cargo.toml
└── Cargo.lock
```

### Module Responsibilities

| Module | Description |
|--------|-------------|
| `main` | Application startup and global window/theme/font configuration |
| `app` | `LoginApp` state and `update` message handling |
| `message` | `Message` enum and `Status` state definitions |
| `services` | Async business APIs (currently `fake_login`, ready for a real backend) |
| `views::login` | Login card UI split into small, maintainable helper functions |
| `platform` | Per-OS selection of wgpu backend, window decorations, and transparency policy |
| `fonts` | Compile-time embedded font bytes and default font family name |

To add a new page, create a module under `views/` and dispatch to it from `app::view`.

## Test Login

Default test credentials:

- Username: `admin`
- Password: `123456`

## Publishing a Release

Two trigger methods are supported; both automatically build artifacts for all three platforms and upload them to GitHub Releases:

**1. Push a Git Tag (Recommended)**

```bash
git tag v0.1.0
git push origin v0.1.0
```

**2. Manual Dispatch**

Go to GitHub Repository → Actions → Release → Run workflow, enter a version tag (e.g. `v0.1.0`), and optionally check pre-release. The workflow will automatically create the tag and publish the Release.

Artifact naming convention:

- `rustgui-v0.1.0-windows-x86_64.zip`
- `rustgui-v0.1.0-macos-aarch64.tar.gz`
- `rustgui-v0.1.0-linux-x86_64.tar.gz`
- `rustgui-v0.1.0-linux-x86_64.AppImage` (built inside an Ubuntu 20.04 container; compatible with distributions using glibc ≥ 2.31)

## License

MIT
