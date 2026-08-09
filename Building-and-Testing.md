# Building and Testing

## Requirements

- macOS 15+ on Apple Silicon (release binary path assumes `arm64-apple-macosx`)
- Swift tools 6.3.3 or newer compatible Xcode command line tools; the package declares Swift language mode 6
- Runtime tools: `ffmpeg` (provides `ffmpeg` + `ffprobe`), ImageMagick (`magick`); macOS system `awk`/`sed`

```bash
brew install ffmpeg imagemagick
```

Operational `converter` commands auto-check these at startup and silently install missing Homebrew formulae (including Homebrew itself if absent). Set `CONVERTER_AUTO_INSTALL_DEPS=0` to fail fast instead.

## Build

The Swift Package lives at `Sources/`, so all SwiftPM commands use `--package-path Sources`:

```bash
swift build --package-path Sources -c release
cp Sources/.build/arm64-apple-macosx/release/converter ./converter
chmod +x ./converter
```

The root `converter` file is a checked-in prebuilt release binary; only replace it intentionally after a release build.

## Test

```bash
swift test --package-path Sources
```

138 XCTest tests: 54 unit tests (`converterTests.swift`) and 84 integration tests (`PipelineIntegrationTests.swift`, using isolated workspaces from `IntegrationTestSupport.swift`). Integration tests perform real media processing and require `ffmpeg`/`ffprobe`/`magick`; the full suite takes roughly 9 minutes on Apple Silicon.

Focused test:

```bash
swift test --package-path Sources --filter converterTests.testNoArgumentsShowHelpInsteadOfFullRun
```

## Useful runtime commands

```bash
./converter -doctor                                   # dependency/toolchain check
CONVERTER_AUTO_INSTALL_DEPS=0 ./converter -doctor     # check without install side effects
./converter -list                                     # list actions
./converter -matrix                                   # conversion matrix
./converter -full                                     # full production run
```

## Lint / format / deployment

CI runs the Swift build and full test suite on GitHub Actions (`macos-26` with Swift 6.3.3, installing `ffmpeg`/`ffprobe` and `magick` first) for pushes and pull requests to `main`. There is no Docker or deployment setup.
