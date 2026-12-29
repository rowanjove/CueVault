# CueVault · Prompt Library

[简体中文](README.md)

<p align="center">
  <img src="docs/logo.png" alt="CueVault logo" width="128" />
</p>

<p align="center">
  <strong>A small, private, ready-to-use prompt library</strong>
</p>

<p align="center">
  Native Windows desktop and standalone browser modes, with all data stored locally.
</p>

---

## Preview

### Light mode
![CueVault light mode](docs/screenshots/preview-light.png)

### Dark mode
![CueVault dark mode](docs/screenshots/preview-dark.png)

---

## Features

- **Two ways to run it**
  - **Desktop app:** Tauri 2, Rust, and SQLite in a compact native Windows client.
  - **Standalone browser file:** open `提示词管理.html` directly in a modern browser without installing anything.
- **Built-in prompt library:** 52 structured templates across 13 everyday categories, including writing, translation, research, planning, programming, data work, and creative ideation.
- **Variants and tags:** keep several scenario-specific versions on one prompt card and filter by category, tags, favorites, and keywords.
- **Fast editing:** adjust placeholders in place, copy the result, or save the refined version back to the local library.
- **Private local storage:** the desktop app uses a local SQLite database; the browser edition uses `localStorage`. Both support JSON import and export.

## Quick start

### Portable desktop build

Download the latest Windows package from [Releases](https://github.com/rowanjove/CueVault/releases), then extract and launch `CueVault.exe`. It is designed to run without an installer. The desktop build stores its database in `data/prompt-library.db` beside the executable when that location is writable.

### Standalone browser edition

Open [提示词管理.html](提示词管理.html) in Chrome, Edge, Firefox, Safari, or another modern browser. Browser data stays in that browser's local storage and can be backed up as JSON.

## Development and tests

### Requirements

- Node.js 18 or newer (frontend tests)
- Rust stable (desktop build and Rust tests)
- Windows 10/11 with the WebView2 runtime for the native desktop app

Run the frontend tests:

```bash
node --test tests/frontend.test.cjs
```

Run the Rust tests:

```bash
cargo test --manifest-path src-tauri/Cargo.toml
```

Build a release executable locally:

```bash
cargo build --release --manifest-path src-tauri/Cargo.toml
```

The resulting executable is written to `src-tauri/target/release/CueVault.exe` on Windows.

## Related project

[ModelDeck](https://github.com/rowanjove/ModelDeck) is a separate desktop workspace for connecting cloud APIs, Ollama, ComfyUI, and MCP tools. CueVault stays focused on a private, lightweight prompt library.

## License

CueVault is released under the [MIT License](LICENSE).
