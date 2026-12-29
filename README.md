# atlas-048-ti-revive

**Unison bridge** · Spread a stack of detuned unison voices.

![Atlas 048 Unison bridge CLAP editor with Unison, Detune, Cutoff and Resonance controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [derpsn/ti-revive](https://github.com/derpsn/ti-revive) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Native Access Virus TI total-integration plugin & driver

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-048-ti-revive/releases) page:

- **Linux (`x86_64`)**: `atlas-048-ti-revive-linux-x86_64.clap.tar.gz` — extract `atlas-048-ti-revive.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-048-ti-revive-macos-arm64.clap.tar.gz` — extract `atlas-048-ti-revive.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=48 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_048_ti_revive.so` to `atlas-048-ti-revive.clap`.
On macOS, package `target/release/libatlas_048_ti_revive.dylib` into `atlas-048-ti-revive.clap/Contents/MacOS/atlas-048-ti-revive`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
