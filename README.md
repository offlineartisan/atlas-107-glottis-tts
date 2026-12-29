# atlas-107-glottis-tts

**Formant speech** · Shape speech sounds with voiced and noisy excitation.

![Atlas 107 Formant speech Kiln Ceramic CLAP editor with Vowel, Fricative, Syllables and Flutter controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [rommix0/glottis-tts](https://github.com/rommix0/glottis-tts) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Kiln Ceramic UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Formant speech synthesizer built in Rust (dual Apache-2.0/MIT)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-107-glottis-tts/releases) page:

- **Linux (`x86_64`)**: `atlas-107-glottis-tts-linux-x86_64.clap.tar.gz` — extract `atlas-107-glottis-tts.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-107-glottis-tts-macos-arm64.clap.tar.gz` — extract `atlas-107-glottis-tts.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Kiln Ceramic** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
