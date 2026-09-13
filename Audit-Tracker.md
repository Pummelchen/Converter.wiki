# Audit Tracker

Project task and open-bug tracker for the pre-production audit. Mirrors `AUDIT/ledger.md` on the `audit/2026-09-13` branch (the ledger is the source of truth; this page is generated from it by `AUDIT/tools/render_wiki.py`). Baseline commit `4bb136a`.

Updated 2026-09-13 · known-total **100** · done **35** · open **64** · blocked **1**

Severity: S0 go-live blocker · S1 high · S2 medium · S3 low. Status flow: START → PROGRESS → TEST → AUDIT → DONE, or BLOCKED (with owner).

## Open S0 / S1

| id | sev | module | file:line | title | status |
|---|---|---|---|---|---|
| #0006 | S0 | repo | node1 (fresh clone) | Phase E: independent verification from a fresh clone on node1 | START |
| #0005 | S1 | repo | wiki | Create and maintain the wiki audit tracker page mirroring the ledger (§9) | PROGRESS |
| #0030 | S1 | repo/docs | README.md:25,59; Sources/converter/CLI.swift:461-481,664-665; CONTRIBUTING.md:59; wiki Home/Full-Run-Contract | README, CLI help, CONTRIBUTING and wiki contradict actual behaviour (source rename, audio alteration, portrait input, --keep-full-name, 58 s, auto-install wording) | START |
| #0037 | S1 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:1138-1167 | loudnessPreservingQCPolicy has no direct test; 'hot' fixture is not hot | TEST |
| #0038 | S1 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:126-146 | Orphan temp cleanup untested against a live foreign PID | TEST |

## Blocked (owner: repository maintainer unless stated)

| id | sev | module | file:line | title | status | reason / options |
|---|---|---|---|---|---|---|
| #0029 | S1 | repo | LICENSE (missing) | Repository has no LICENSE file | BLOCKED | Choosing a licence is the repository owner's legal decision, not an engineering one; the audit must not pick one. Tried: confirmed no LICENSE exists anywhere in history (git log --all --diff-filter=A -- 'LICENSE*' is empty) and that the only licence text in the tree is libbw64's Apache-2.0. Options for the owner: (1) MIT or Apache-2.0 for a permissive tool (Apache-2.0 pairs naturally with the vendored libbw64 and adds an explicit patent grant); (2) GPL-3.0 if derivatives must stay open; (3) keep it proprietary — then state 'All rights reserved' in README and remove the CONTRIBUTING invitation for outside PRs, or add a contributor licence statement. Once decided: add LICENSE at the root, name it in README, and note the inbound=outbound rule in CONTRIBUTING. |

## Open S2 / S3

| id | sev | module | file:line | title | status |
|---|---|---|---|---|---|
| #0039 | S2 | converter/Support | Sources/converter/Support.swift:97-101,141-147 | AsyncSemaphore grants permits to already-cancelled tasks | START |
| #0040 | S2 | converter/ProcessRunner | Sources/converter/ProcessRunner.swift:145; Actions.swift:615-619 | Cancellation does not terminate sibling external processes after a fan-out failure | START |
| #0041 | S2 | converter/DependencyBootstrap | Sources/converter/DependencyBootstrap.swift:216-248 | Installer subprocesses have no timeout and discard diagnostics | START |
| #0042 | S2 | converter/ProcessRunner | Sources/converter/ProcessRunner.swift:112-124 | Child stdin inherited from the terminal | START |
| #0043 | S2 | converter/ValidationPipeline | Sources/converter/ValidationPipeline.swift:683-691,1013-1028 | containsChunk is a 64 KiB substring scan, not a RIFF chunk walk | START |
| #0044 | S2 | converter/Config | Sources/converter/Config.swift:203-205 | archive profile is a no-op placeholder | START |
| #0045 | S2 | converter/Config | Sources/converter/Config.swift:197-200 | youtube_short overlay puts a known-failing encoder first at the default portrait size | START |
| #0046 | S2 | converter/Config | Sources/converter/Config.swift:159-161 | Unknown config keys dropped at debug level only; BOM not stripped | START |
| #0047 | S2 | converter/ValidationPipeline | Sources/converter/ValidationPipeline.swift:16-32,59-63 | Source clip re-rendered and re-analysed for every short variant | START |
| #0050 | S2 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:327-336,367-387,591-600 | Loudness fallback publishes any true-peak breach with a misleading 'closest-safe' label | START |
| #0051 | S2 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:992,1170,1029,508 | Redundant padding verification, uncached ffmpeg -filters, per-file ladder resolution | START |
| #0052 | S2 | converter/ImagePipeline | Sources/converter/ValidationPipeline.swift:391 (preflightImageInput call sites) | Full-decode image preflight of the same master repeated ~10x per run | START |
| #0053 | S2 | converter/Support | Sources/converter/Support.swift:308 | M:SS timecode parsing drops empty components; empty-component guard unreachable | START |
| #0054 | S2 | converter/Actions | Sources/converter/Actions.swift:1254 | -mp4toshort re-ingests the pipeline's own _Short_CenterCut/_FullSong outputs | START |
| #0055 | S2 | converter/ImagePipeline | Sources/converter/ImagePipeline.swift:329-336 | Fitted portrait still double-sharpens derived masters and user Vertical_8K.png | START |
| #0056 | S2 | converter/VideoPipeline | Sources/converter/VideoPipeline.swift:399-404 | shortenMP4 upscales with ffmpeg's default scaler instead of the configured flags | START |
| #0057 | S2 | converter/Actions | Sources/converter/Actions.swift:278-286; PipelineCore.swift:646 | Orientation classification ignores EXIF orientation; square images silently treated as landscape | START |
| #0058 | S2 | repo | converter (binary); docs/KNOWN_GOOD_VERSIONS.md | Checked-in release binary has no verifiable provenance (no SHA-256, adhoc signature, no tag) | START |
| #0059 | S2 | repo/CI | .github/workflows/ci.yml:24,27-32,39-40 | CI not reproducible: unpinned action, latest-Xcode selection, unpinned brew formulae | START |
| #0060 | S2 | repo | album.txt; Sources/converter/AudioPipeline.swift:2063 | Personal track list committed as the production album.txt | START |
| #0061 | S2 | BW64Bridge | Sources/BW64Bridge/bw64_bridge.cpp:125-141,161 | Bridge does not bound channels; libbw64 uint16 blockAlignment wraps to heap overflow (unreachable via config today) | START |
| #0062 | S2 | BW64Bridge/Package | Sources/Package.swift:35-37; ThirdParty/libbw64/bw64/reader.hpp:220,225,227 | Strict C++ flags (-Wall -Wextra -Werror) fail on three benign sign-compare warnings in vendored libbw64 | START |
| #0063 | S2 | converterTests+Config | Sources/Tests/converterTests/converterTests.swift:128-140; Config.swift:400; VideoPipeline.swift:269 | SHORT_MP4_CLIP_SECONDS validated with Double() but consumed via parseFlexibleTimecode; test sets a value validate() rejects | START |
| #0064 | S2 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:1860-1900 | Scheduler-limit test can pass vacuously | START |
| #0065 | S2 | converterTests | Sources/Tests/converterTests/converterTests.swift:1473-1550 | AsyncSemaphore tests rely on sleeps for ordering and hang instead of failing on a leaked permit | START |
| #0066 | S2 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:1627-1637,1738-1748 | Full-pipeline tests require hevc_videotoolbox; fail on hosts without HW HEVC | START |
| #0067 | S2 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:473-491 | Fade-out 'does not enforce delivery QC' test never proves the fixture is out of policy | START |
| #0068 | S2 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:1933-1948 | Mastering fallback test cannot observe which path ran | START |
| #0069 | S2 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:387-392 | Bare XCTAssertThrowsError on garbage MP3 accepts any error | START |
| #0070 | S2 | converterTests | Sources/Tests/converterTests/converterTests.swift:737-749 | LoudnormArgument clamping untested at the exact bounds | START |
| #0071 | S2 | converter/Config+tests | Sources/converter/Config.swift:319-452 | Config validation gaps (ranges, empty strings, zero byte targets, CRC chunk bound, negative message) and only 3 keys tested | START |
| #0072 | S2 | converter/VideoPipeline+tests | Sources/converter/VideoPipeline.swift:284-300,456-458; Actions.swift:875-876 | Short-cap boundary untested and duration thresholds inconsistent between short paths | START |
| #0073 | S2 | converter (lint) | AUDIT/baseline/swiftlint-by-rule-4bb136a.txt | swiftlint baseline 533 (56 error-level): fix the actionable rules; structural rules deferred with rationale | START |
| #0074 | S2 | converter (dead code) | Sources/converter/Actions.swift:114; ImagePipeline.swift:26-27; ProcessRunner.swift:78; ValidationPipeline.swift:857; Tests/IntegrationTestSupport.swift:32 | periphery-flagged unused declarations (6 unused, 15 assign-only) — prove reachability, then remove or retain with reason | START |
| #0075 | S2 | converter (dead code) | Sources/converter/PipelineCore.swift:347,357-362; Actions.swift:105-110,794-808; BW64Bridge/bw64_bridge.cpp:95; LosslessAudioPipeline.swift:9,30,173-174; AudioPipeline.swift:160-162,264,1955 | Dead branches, tautological guards, dead parameters, redundant discards | START |
| #0076 | S3 | converter/Support | Sources/converter/Support.swift:122-126 | cancelledBeforeSuspension can retain a marker for an already-resumed waiter | START |
| #0077 | S3 | converter/DependencyBootstrap | Sources/converter/DependencyBootstrap.swift:77-82 | Post-install failure message lists nothing when a tool is present but non-functional | START |
| #0078 | S3 | converter/PipelineCore | Sources/converter/PipelineCore.swift:372-379 | ensureWritableDirectory accepts a regular file at OUT_DIR | START |
| #0079 | S3 | converter/ProcessRunner | Sources/converter/ProcessRunner.swift:156-160 | Signal deaths reported as ordinary exit codes | START |
| #0080 | S3 | converter/PipelineCore | Sources/converter/PipelineCore.swift:323-344,271 | Orphan-temp detection keys on local PID only; synced directories across hosts | START |
| #0081 | S3 | converter/ValidationPipeline | Sources/converter/ValidationPipeline.swift:203-210 | LUFS rebase widens the tolerance symmetrically | START |
| #0082 | S3 | repo/docs | config.txt; wiki Configuration | PREFLIGHT_SECONDS, DURATION_TOLERANCE_SEC, CRC_CHUNK_BYTES supported but undocumented | START |
| #0083 | S3 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:905 | Noise seed is Int.random; reruns not reproducible | START |
| #0084 | S3 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:53-77 | Derived-media predicates use the first _silence_/_noise_ occurrence | START |
| #0085 | S3 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:1850-1854 | Track-number parse uses Unicode isNumber and can overflow | START |
| #0086 | S3 | converter/AudioPipeline | Sources/converter/AudioPipeline.swift:1378,1694-1706 | Magic bytes-per-sample and missing free-space check on the BW64 path | START |
| #0087 | S3 | converter/CLI | Sources/converter/CLI.swift:231-260 | CLI inconsistencies: --seed 0, unbounded --sharpness, repeated action flags, option values beginning with -- | START |
| #0088 | S3 | converter/Config+VideoPipeline | Sources/converter/VideoPipeline.swift:230,240,244; Config.swift:393,397 | Config colour/scale-filter values spliced into the filter graph with only non-empty validation | START |
| #0089 | S3 | converter/VideoPipeline | Sources/converter/VideoPipeline.swift:334,386,467 | ALAC M4A decoded and re-encoded for every video although stream copy is bit-transparent | START |
| #0090 | S3 | BW64Bridge | Sources/BW64Bridge/include/bw64_bridge.h:14-22 | Easily swappable C ABI parameters (swapped paths would truncate the input) | START |
| #0091 | S3 | repo | .gitignore:2 | Stale .converter_bw64_writer ignore entry | START |
| #0092 | S3 | repo/docs | docs/FORMATS.md | Maintenance commands and -fadeflac alias missing from FORMATS.md | START |
| #0093 | S3 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:30-50 | 10 s wall-clock budget on a 40 000-iteration shell loop | START |
| #0094 | S3 | converterTests | Sources/Tests/converterTests/converterTests.swift:189-230,1297-1309 | Help-text tests couple to prose sentences | START |
| #0095 | S3 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:613-619 | Progress-event count pinned to implementation | START |
| #0096 | S3 | converterTests | Sources/Tests/converterTests/converterTests.swift:108-115 | SchedulerProfile tested via its summary string | START |
| #0097 | S3 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:1902-1911 | -doctor has only a no-throw happy path | START |
| #0098 | S3 | converterTests | Sources/Tests/converterTests/PipelineIntegrationTests.swift:529,534 | Exact ffmpeg bass filter string pinned without a stated reason | START |
| #0100 | S3 | converter/Actions | Sources/converter/Actions.swift (normalizedFullRunSource / resolveFullAudio) | Full-run source is renamed before preflight; a corrupt source loses its original name in the error | START |

## Deferred

_none_

## Changelog of completed audit tasks

| id | sev | title | fix | commit |
|---|---|---|---|---|
| #0001 | S2 | Phase A: scope inventory, dependency graph, trust boundaries, blast radius | Wrote AUDIT/inventory.md covering §2.1–§2.4 against what exists; N/A rows justified. | 5fa6546 |
| #0002 | S2 | Phase A: environment record and audit tooling install (§1/§1b) | brew install swiftlint periphery gitleaks trufflehog semgrep cppcheck; recorded versions, hosts, fleet state, reproducible commands. | 5fa6546 |
| #0003 | S2 | Phase A: baseline metrics at 4bb136a (§3) | Captured build (0 warnings), tests (159/159), coverage (79.57 % lines), swiftlint (533), periphery (21), semgrep/gitleaks/trufflehog (0), cppcheck/clang-tidy, strict-C++ failure. | 2184906 |
| #0004 | S1 | Phase A: sanitizer baseline — test suite under ASan, UBSan, TSan | Running swift test --sanitize=address\|undefined\|thread in separate --scratch-path dirs; results to be recorded in AUDIT/baseline.md. | ce3addc |
| #0007 | S0 | -full with an MP3 source overwrites the user's source file with its own transcode | Full run renames its single source to 1_source.<ext> (never 1.<ext>) and writes every deliverable under the release stem `1`; convertAudioToWAV/M4A/MP3 take an explicit outputStem and refuse (requireDistinctOutput) to publish onto their own source; fullAudioPreparation(sourceAudio:releaseStem:) never modifies the source: a non-standard WAV is converted to a distinct 1.wav (the original stays), an MP3 source is copied byte-for-byte when already standard (fullRunMP3Deliverable) or encoded from the derived WAV otherwise; family grouping strips the _source marker and ranks the preserved original first so reruns resolve the same origin; a rename onto an existing 1_source.<ext> is refused with an actionable error instead of silently falling back. ensureStandardMP3Output and normalizeWAVInPlace are no longer used by the full run. | e71f9dc |
| #0008 | S0 | -album --output-file publishes the main MP4 over the album WAV | --output-file is accepted only by single-output actions (-m4atomp4, -album, -wavtoalbum, -mp3toalbum, -flactoalbum, -visualsubs); every other action rejects it at parse time with the list of actions that accept it. renderM4AToMP4 takes an explicit outputOverride that only stepM4AToMP4 passes; the full and album runs always name the main MP4 <stem>_8K.mp4, so an album run's --output-file binds to the album WAV alone. | a83b7b5 |
| #0009 | S1 | Process timeout sends SIGTERM only; a child ignoring it (or a grandchild holding the pipe) hangs the run forever | ProcessRunner.terminateWithEscalation: SIGTERM, then SIGKILL after a 5 s grace if the child is still running (pid re-checked). PipeCapture appends output under its lock as it arrives and offers a bounded wait, so the timeout path reports the captured stderr tail after at most 2 s instead of blocking on pipe EOF. DependencyBootstrap.isFunctionalTool uses the same escalation and a bounded drain wait. | 69d6f14 |
| #0010 | S1 | Int(Double) traps on large-but-finite user durations (-silence 1e300 etc.) | parseFlexibleTimecode rejects durations above 366 days (maximumTimecodeSeconds) with an explicit message; ffmpegNumber uses Int(exactly:) and falls through to fixed-point formatting for anything else; SilenceSpec.delayMilliseconds saturates to Int.max instead of trapping. | e89447a |
| #0011 | S1 | Homebrew installer fetched from unpinned HEAD URL, piped to bash, no integrity check, no pipefail | Homebrew self-install downloads a PINNED installer (commit fde1410a…, 2026-09-11) to a 0600 temp file with curl (--proto =https,file --tlsv1.2 --max-time 300), verifies SHA-256 (CryptoKit) against an embedded constant, and only then runs /bin/bash <file>; a mismatch removes the download and throws with a manual-install hint. No curl\|bash pipeline remains. | bc60050 |
| #0012 | S1 | parseLoudnormJSON slices from the first '{' in stderr; metadata containing '{' breaks QC on valid files | parseLoudnormJSON locates the loudnorm object from its closing brace backwards to the matching opening brace (depth counted) instead of from the first '{' in the log. | b8e97f9 |
| #0013 | S1 | Stereo-imbalance check fail-open when one channel is digitally silent (-inf RMS dropped) | parseAstatsLevelDB maps '-inf' to -infinity; audioQCAstatsMetrics reports infinite stereo imbalance when exactly one channel is silent (both silent → 0, audibility judged separately). | 672c224 |
| #0014 | S1 | astats-derived QC metrics fail-open on missing/unparseable report; Int(Double) trap on Peak count | New audioQCAstatsMetrics(from:expectedChannels:file:) (AstatsDerivedMetrics) fails closed: channel-block count must equal the probed channel count, every channel needs RMS level dB and DC offset, overall Peak level dB and Peak count must be present and numeric (Int(exactly:) — no trap on nan); audioQCResult uses it. | 672c224 |
| #0015 | S1 | Clipped-samples rebase is not sample-rate invariant (source clip measured at 96 kHz, render at its own rate) | loudnessPreservingQCPolicy takes the render's delivery sample rate and measures the source through the render's own decode chain (renderDomainQCResult: internal WAV staging, then delivery rate); shorts share shortRenderQCPolicy. Clipped ceiling is exact in the render domain (identical counts verified for 44.1/48/96 kHz and MP3 sources). | 3d7ee94 |
| #0016 | S1 | -album concatenates the same track once per format and includes _mastered/_silence_/_noise_ outputs | albumAudioCandidates collapses same-stem families to the best member (flac > wav > mp3, warning names the ignored conversions) and isAlbumDerivedAudio now also excludes _mastered, _silence_<n>s and _noise_<n>s outputs. | 8fac9dc |
| #0017 | S1 | album.txt builds silently skip missing/invalid tracks and publish a shorter album with exit 0 | resolveAlbumFileEntries: an unresolvable or missing album.txt entry throws; with --continue-on-error it is logged, the album is built from the remaining tracks, and the run ends with a summary error naming every failed entry. The old test that asserted silent skipping (testAlbumFileSkipsMissingTracksAndKeepsListedOrder) was replaced by testAlbumFileFailsClosedOnMissingTracksUnlessContinueOnError because it encoded the defect. | 8fac9dc |
| #0018 | S1 | -mp3clean overwrites the source MP3 in place with a lossy LAME re-encode instead of a stream copy | cleanMP3 is an ffmpeg stream copy (-map 0:a:0 -c:a copy -map_metadata -1 -map_chapters -1 -vn -sn -dn -id3v2_version 0) verified by verifyMP3File, duration match and canonical PCM sample equivalence against the source before publishing in place. Two old tests asserting verifyMP3Standard after cleaning were changed to verifyMP3File: a clean keeps the file's own bitrate/rate by design (documented contract change; help text updated under #0030). | ebfaded |
| #0019 | S1 | ensureStandardMP3Output publishes without duration/loudness verification and re-encodes an already-standard MP3 | ensureStandardMP3Output deleted; its verified copy path lives in fullRunMP3Deliverable (#0007). | 3da33d1 |
| #0020 | S1 | -bass can clip the 24-bit staging WAV; nothing verifies true peak/clipping before publish | verifyBassHeadroom: processed vs source clipped-sample count under a headroom-only policy; fails with an actionable message. | ed9bc61 |
| #0021 | S1 | Encoder ladders fall through on encoder-independent failures (publish, ALAC/duration/loudness verify) and the padded-MP4 ladder reports only the last rung | Shared withEncoderLadder + encoderIndependent in VideoPipeline; used by renderVideoWithEncoderLadder and encodeDurationPaddedMP4. | 8298dd8 |
| #0022 | S1 | normalizedFullRunSource renames only the winning family member and orphans siblings/companions, breaking reruns; silent fallback when 1.<ext> exists | Whole family renamed (siblings and _RF64/_BW64 companions) with existence check and rollback; rerun resolves 1_source.<ext>. Preflight-order sub-point split out as #0100. | 7a3f7b7 |
| #0023 | S1 | Non-standard WAV source is rewritten in place; no bit-exact original survives | Full run renames its single source to 1_source.<ext> (never 1.<ext>) and writes every deliverable under the release stem `1`; convertAudioToWAV/M4A/MP3 take an explicit outputStem and refuse (requireDistinctOutput) to publish onto their own source; fullAudioPreparation(sourceAudio:releaseStem:) never modifies the source: a non-standard WAV is converted to a distinct 1.wav (the original stays), an MP3 source is copied byte-for-byte when already standard (fullRunMP3Deliverable) or encoded from the derived WAV otherwise; family grouping strips the _source marker and ranks the preserved original first so reruns resolve the same origin; a rename onto an existing 1_source.<ext> is refused with an actionable error instead of silently falling back. ensureStandardMP3Output and normalizeWAVInPlace are no longer used by the full run. | e71f9dc |
| #0024 | S1 | -aipix/-run_pix/-pngtojpg re-ingest portrait stills and overwrite them with landscape renders | sourceImageFiles(matchingExtensions:) filters isPortraitShortStill; used by stepAIPix, stepRunPix, stepPNGToJPG. | 55aa10e |
| #0025 | S1 | Unknown --options and stray positionals are silently accepted | CLI: a dash-prefixed argument that is not a known option and not a number is an 'Unknown option' error; positional values are accepted only by actions that read them (-bass, -loudness, -fade, -fadecut, -fadeout, -noise, -silence, -visualsubs), every other action rejects stray words with an actionable message. | 58a6826 |
| #0026 | S1 | Disk-write failures undetectable; bridge self-validates against the ds64 size it wrote | requireCompleteDataChunk checks the real file size against data-chunk position + dataBytes before and after finalisation; forceBW64Container closes its stream and checks fail(); RAM-disk truncation test testBW64WriterReportsATruncatedOutput. | f2c97eb |
| #0027 | S1 | SECURITY.md is the unedited GitHub template with fictitious versions | SECURITY.md rewritten: supported = main + checked-in binary; GitHub private vulnerability reporting; 7/30-day expectations; scope notes. | a4203f8 |
| #0028 | S1 | No third-party attribution/provenance for vendored Apache-2.0 libbw64 | UPSTREAM.md for libbw64 (0.10.0 == upstream latest, Apache-2.0, unmodified) and README Third-party section. | a40e56a |
| #0031 | S1 | Integration workspace inherits OUTPUT_DIR/SRC_DIR/OUT_DIR/CONFIG_FILE/DEBUG from the host shell | Test helpers strip OUTPUT_DIR/SRC_DIR/OUT_DIR/CONFIG_FILE/DEBUG and all ProjectConfig.supportedKeys from the inherited environment; IntegrationWorkspace.makeTool always passes --output-dir and --config; IntegrationWorkspace(inheritedEnvironment:) lets tests inject a poisoned environment. Matrix test uses the sanitised environment too. | d047f82 |
| #0032 | S1 | publishTemp restore-on-failure branch has no test | Two unit tests: temp removed after makeTemp (backup made, second move fails) restores the previous version, leaves no backup, rethrows the original error, unregisters the temp; immutable destination (first rename fails) leaves destination and temp intact. Restore-fails branch documented as unreachable without a hook. | f4d018d |
| #0033 | S1 | requireDirectChild never tested with .., symlinks, absolute paths | Three unit tests cover requireDirectChild via resolveOutputPath and resolveExplicitPath: relative escapes, subfolders, symlinked subfolder escaping OUT_DIR, absolute paths inside/outside, OUT_DIR itself a symlink (both spellings accepted). No containment hole found. | 1682212 |
| #0034 | S1 | PipeCapture cap test never reaches the 64 MiB cap | Integration tests cross the 64 MiB capture cap on stdout and stderr (exact size, right byte, exit 0, bounded time) and pin the boundary (exactly-cap kept whole, one byte over trimmed). | 2185827 |
| #0035 | S1 | --continue-on-error batch semantics and summary untested | Four integration tests (a valid / b garbage / c valid) for -wavtomp3 via processBatch and -loudness: with --continue-on-error a and c are produced and the summary is thrown; without it the per-file error propagates and c is never produced. | 7a94113 |
| #0036 | S1 | -clean has no test guarding 'never deletes user files' | Unit tests pin cleanTransients() (exact surviving listing, byte-identical user files) and the -clean entry point including publish-backup recovery and orphan-temp cleanup. | 03bfa6d |
| #0048 | S2 | -master is not idempotent (re-masters its own _mastered outputs) | isMasterDerivedAudio + audioMasterCandidates (excludes _mastered and _loudness_ outputs); stepMaster uses it. | 8fac9dc |
| #0049 | S2 | -flactoalbum concatenates the pipeline's own derived/archival FLACs | flacAlbumCandidates filters isAlbumDerivedAudio before the natural sort; buildAlbumFromFLACDirectory uses it. | 8fac9dc |
| #0099 | S3 | Test target compiles with two warnings (bare 'Error' existential, unused 'wav' binding) | PipelineIntegrationTests.swift: ResultBox<Result<ProcessResult, any Error>>; unused `let wav` binding in testMasterCommandProducesMasteredOutputsWithinPolicy replaced by `_ =`. | 9343977 |

