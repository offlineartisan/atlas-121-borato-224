# atlas-121-borato-224

**Early cloud** · Modulate early reflections and a diffuse tail.

![Atlas 121 Early cloud CLAP editor with Room, Motion, Diffuse and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [filipeborato/borato-224](https://github.com/filipeborato/borato-224) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Lexicon 224 digital reverb emulation modeling classic early-digital algorithms

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-121-borato-224/releases) page:

- **Linux (`x86_64`)**: `atlas-121-borato-224-linux-x86_64.clap.tar.gz` — extract `atlas-121-borato-224.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-121-borato-224-macos-arm64.clap.tar.gz` — extract `atlas-121-borato-224.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=121 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_121_borato_224.so` to `atlas-121-borato-224.clap`.
On macOS, package `target/release/libatlas_121_borato_224.dylib` into `atlas-121-borato-224.clap/Contents/MacOS/atlas-121-borato-224`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
