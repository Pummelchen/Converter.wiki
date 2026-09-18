# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/Converter/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #0160 | Re-enable CodeQL analysis for Swift once its runner image ships Swift 6.4. | Chore | CI | M | Blocked | upstream | GitHub's CodeQL default-setup Swift image still ships Swift 6.3.3 and cannot parse a `swift-tools-version: 6.4` manifest, so the job was removed from [`ci.yml`](https://github.com/Pummelchen/Converter/blob/main/.github/workflows/ci.yml). Re-check the default image, or switch CodeQL to advanced setup on a macOS 27 / xcode-27 runner. |
