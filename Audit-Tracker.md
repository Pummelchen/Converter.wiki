# Audit Tracker

Project task and open-bug tracker for the pre-production audit. Mirrors `AUDIT/ledger.md` on the `audit/2026-09-13` branch (the ledger is the source of truth; this page is generated from it by `AUDIT/tools/render_wiki.py`). Baseline commit `4bb136a`.

Updated 2026-09-13 · known-total **6** · done **3** · open **3** · blocked **0**

Severity: S0 go-live blocker · S1 high · S2 medium · S3 low. Status flow: START → PROGRESS → TEST → AUDIT → DONE, or BLOCKED (with owner).

## Open S0 / S1

| id | sev | module | file:line | title | status |
|---|---|---|---|---|---|
| #0006 | S0 | repo | node1 (fresh clone) | Phase E: independent verification from a fresh clone on node1 | START |
| #0004 | S1 | converter/BW64Bridge | Sources/ | Phase A: sanitizer baseline — test suite under ASan, UBSan, TSan | PROGRESS |
| #0005 | S1 | repo | wiki | Create and maintain the wiki audit tracker page mirroring the ledger (§9) | START |

## Blocked (owner: repository maintainer unless stated)

_none_

## Open S2 / S3

_none_

## Deferred

_none_

## Changelog of completed audit tasks

| id | sev | title | fix | commit |
|---|---|---|---|---|
| #0001 | S2 | Phase A: scope inventory, dependency graph, trust boundaries, blast radius | Wrote AUDIT/inventory.md covering §2.1–§2.4 against what exists; N/A rows justified. | 5fa6546 |
| #0002 | S2 | Phase A: environment record and audit tooling install (§1/§1b) | brew install swiftlint periphery gitleaks trufflehog semgrep cppcheck; recorded versions, hosts, fleet state, reproducible commands. | 5fa6546 |
| #0003 | S2 | Phase A: baseline metrics at 4bb136a (§3) | Captured build (0 warnings), tests (159/159), coverage (79.57 % lines), swiftlint (533), periphery (21), semgrep/gitleaks/trufflehog (0), cppcheck/clang-tidy, strict-C++ failure. | 2184906 |

