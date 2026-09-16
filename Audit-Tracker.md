# Audit Tracker

The project tracker for this repository — **the only one**. It lists open and blocked work and
nothing else. A closed item is removed from this page when it is fixed; its record is the git
history, where every fix is a commit whose message begins `audit(#id):`, and `CHANGELOG.md` for the
user-visible ones.

Updated 2026-09-16 · open **0** · blocked **1**

Severity: S0 go-live blocker · S1 high · S2 medium · S3 low. A blocked item names its owner and the reason it cannot move.

## Open S0 / S1

_none_

## Blocked (owner: repository maintainer unless stated)

| id | sev | module | file:line | title | status | reason / options |
|---|---|---|---|---|---|---|
| #0160 | S3 | repo/CI | .github/workflows/ci.yml + repository CodeQL default setup | Re-enable CodeQL for Swift once its runner image ships Swift 6.4 | BLOCKED | Blocked on GitHub: the CodeQL default-setup Swift autobuild runner ships Swift 6.3.3 and cannot parse a swift-tools-version 6.4 manifest. Options: (1) re-check the default image in a few weeks and re-add `swift`; (2) switch CodeQL to advanced setup with a macOS 27 / xcode-27 runner now; (3) leave Swift out of CodeQL and rely on the repository's own Swift analysis (semgrep, swiftlint, warnings-as-errors builds). |

## Open S2 / S3

_none_

## Deferred

_none_
