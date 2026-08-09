# Converter

Swift-based media converter and YouTube studio production pipeline for macOS Apple Silicon.

`converter` is a command-line tool that coordinates `ffmpeg`, `ffprobe`, and ImageMagick (`magick`) around project-specific media standards: image deliverables (8K/4K PNG, NFT PNGs, sized JPG exports), audio deliverables (RF64 WAV, ALAC M4A, 320 kbps MP3, RF64/BW64 archival companions), and video deliverables (main MP4, portrait short MP4 capped at 58 seconds, and a full-length `_8K_Short_FullSong.mp4` companion with the same portrait graphics when the source audio is longer).

## Quick start

```bash
brew install ffmpeg imagemagick   # runtime tools
swift build --package-path Sources -c release
swift test --package-path Sources
./converter -help
./converter -doctor
./converter -full                 # full production pipeline
```

Place media inputs in the `Output/` directory (the default source and output directory). Discovery is non-recursive; files in subfolders are ignored.

## Highlights

- Swift 6 package (tools 6.3.3, language mode 6, macOS 14+) located at `Sources/`
- Deep media identity checks before processing; verify-before-publish output flow
- Encoder fallback ladders for main and short video rendering
- Loudness preservation by default; optional loudness normalization targets -12 LUFS
- Run-scoped hidden temp files, backup-based publishing, orphaned temp cleanup
- In-process BW64 writing via a bundled C++ bridge
- GitHub Actions CI runs the Swift build and full test suite on every push/PR to `main`
- 138 XCTest tests (54 unit + 84 real-media integration)

## Wiki pages

- [Commands](Commands) — all CLI actions and options
- [Full Run Contract](Full-Run-Contract) — inputs and deliverables for `-full` and `-album`
- [Configuration](Configuration) — `config.txt` keys and profiles
- [Architecture](Architecture) — runtime architecture and pipelines
- [Building and Testing](Building-and-Testing) — build, test, and dependency commands
