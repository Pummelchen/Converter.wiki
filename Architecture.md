# Architecture

`converter` is a local macOS CLI for media production. It coordinates external media tools and project-specific validation around a Swift runtime core. There is no server, API, or database — it is a single-user local pipeline. CI (GitHub Actions) runs the Swift build and full test suite for pushes and PRs to `main`.

## Startup flow

1. `Main.swift` computes the project root (`CONVERTER_ROOT` override supported) and enriches `PATH` with common Homebrew/system directories
2. `CLIOptions.parse` maps flags to an `Action` (no arguments = help)
3. `DependencyBootstrapper.ensureRuntimeDependencies` verifies `ffmpeg`/`ffprobe`/`magick`/`awk`/`sed` for operational actions, optionally auto-installing missing Homebrew formulae (`CONVERTER_AUTO_INSTALL_DEPS=0` disables this; `help`/`list`/`matrix` skip bootstrap)
4. `ProjectConfig.load` applies profile overlay, `config.txt`, environment, and CLI overrides, then validates
5. `ConverterTool.initializeForExecution()` ensures directories, removes orphaned `.converter-tmp.*` files from dead processes, and checks per-action executables
6. The selected action step runs; temp files are cleaned up on exit

## Module layout (`Sources/converter/`)

| File | Responsibility |
|---|---|
| `Main.swift` | `@main` entrypoint, startup, exit codes |
| `CLI.swift` | `Action` enum, argument parsing, help/list/matrix text, action-argument specs |
| `Config.swift` | Defaults, supported keys, profile overlays, env/file overrides, validation |
| `DependencyBootstrap.swift` | Tool detection and optional Homebrew install |
| `ProcessRunner.swift` | External process boundary: array-based arguments, PATH resolution, stdout/stderr capture, exit-code enforcement, producer/consumer pipelines |
| `Support.swift` | `AppError`, `Logger`, semaphores/scheduler, parsing specs, formatting helpers |
| `PipelineCore.swift` | `ConverterTool` state, temp registry, probe/QC caches, path containment, ffprobe/magick probes, publish/cleanup |
| `Actions.swift` | Action workflows and dispatch (`stepFull`, `stepAlbum`, `stepShort`, `stepNFTToShort`, batch helpers) |
| `ImagePipeline.swift` | PNG/JPG conversions, 8K/4K variants, NFT/square PNGs, sized JPG exports |
| `AudioPipeline.swift` | Conversions, loudness, bass, fade, silence/noise, hashing, album builds |
| `LosslessAudioPipeline.swift` | Internal RF64 WAV staging, lossless/archive encode arguments |
| `VideoPipeline.swift` | Main/short MP4 rendering with encoder fallback ladders |
| `ValidationPipeline.swift` | Media identity, preflight, output verification, duration/loudness equivalence |
| `QualityReporting.swift` | `AudioQCPolicy`, `AudioQCMetrics`, `AudioQCResult` |
| `Diagnostics.swift` | ffmpeg encoder/filter capability probing, encoder-ladder checks |

## Native bridge

`Sources/BW64Bridge/` is a C++17 target wrapping vendored `Sources/ThirdParty/libbw64/` for in-process BW64 writing, imported by Swift via `import BW64Bridge`.

## Safety invariants

- Explicit input/output paths must resolve directly inside the configured source/output directories (no subfolders)
- Source discovery is non-recursive and skips hidden files
- Media writes go through hidden run-scoped temp files (`.converter-tmp.<pid>.<token>.*`), verified before publishing
- Publishing backs up an existing destination instead of deleting it and restores it on failure
- External commands always run through `ProcessRunner` with array arguments
- Standard short outputs are hard-capped at 58 seconds, with a full-length `_FullSong` companion rendered when the source audio is longer; short output stems never repeat `_Short`/`_8K_Short` suffixes

## Media flow

```text
inputs in Output/ (auto-discovered)
  -> preflight + media identity checks
  -> internal RF64 WAV staging (audio) / ImageMagick transforms (image)
  -> delivery encodes (ALAC M4A, MP3, MP4 renders with encoder fallback)
  -> QC verification (loudness, dimensions, codec, color metadata, duration)
  -> archival companions (RF64/BW64 flac+wav)
  -> publish deliverables to OUT_DIR
```
