# Audit Tracker

The project tracker for this repository — **the only one**. It lists open and blocked work and
nothing else; the in-repo audit ledger and its tooling were removed when the audit closed, so this
page is maintained by hand. A closed item leaves this page and lives on in the git history: its fix
is a commit whose message begins `audit(#id):`, and the user-visible ones are described in
`CHANGELOG.md`.

Updated 2026-09-16 · audited total **162** (ids `#0001`–`#0162`) · done **161** · open **0** · blocked **1**

Severity: S0 go-live blocker · S1 high · S2 medium · S3 low. Status flow: START → PROGRESS → TEST → AUDIT → DONE, or BLOCKED (with owner).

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

## Closed

Not listed here. All 161 completed tasks — the two pre-production audits and the account-wide
Swift 6.4 conversion among them — are recorded in the git history of
[`Pummelchen/Converter`](https://github.com/Pummelchen/Converter/commits/main), and this page is the
tracker for what is still open.
