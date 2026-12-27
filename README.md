# atlas-107-glottis-tts

Formant speech synthesizer built in Rust (dual Apache-2.0/MIT)

## Background

Built from [rommix0/glottis-tts](https://github.com/rommix0/glottis-tts) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-107-glottis-tts/releases) page:

- **Linux (`x86_64`)**: `atlas-107-glottis-tts-linux-x86_64.clap.tar.gz` — extract `atlas-107-glottis-tts.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-107-glottis-tts-macos-arm64.clap.tar.gz` — extract `atlas-107-glottis-tts.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=107 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_107_glottis_tts.so` to `atlas-107-glottis-tts.clap`.
On macOS, package `target/release/libatlas_107_glottis_tts.dylib` into `atlas-107-glottis-tts.clap/Contents/MacOS/atlas-107-glottis-tts`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
