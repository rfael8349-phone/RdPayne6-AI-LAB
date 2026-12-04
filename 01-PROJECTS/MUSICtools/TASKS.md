# MUSICtools — Task Backlog

| ID | Task | Priority | Status |
|---|---|---|---|
| MT-001 | Inspect repository tree, default branch, recent commits, and runtime/build entry points. | High | Complete — 2026-12-04 |
| MT-002 | Map README-documented features to source files and identify discrepancies. | High | Complete — mapping only; runtime behavior pending |
| MT-003 | Establish reproducible baseline checks and record current failures. | High | CI green on inspected main; runtime/browser baseline pending |
| MT-004 | Validate iPhone Safari recording and persistence workflow. | High | In progress with user — built-in mic meter works; external MOOER enumerates but meter remains inactive |
| MT-005 | Validate Android Chrome recording and persistence workflow. | Medium | Not tested |
| MT-006 | Test monitoring latency and multitrack synchronization. | High | Not tested |
| MT-007 | Verify USB audio interface behavior and document iOS limitations. | Medium | In progress — MOOER visible only with powered Lightning adapter; external input signal path unresolved |
| MT-008 | Separate Video Studio from the DAW safely on an isolated branch. | High | Draft PR #70 open; main unchanged |
| MT-009 | Review extraction diff and run CI plus DAW regression checks before merge. | High | GitHub Actions passed on PR head; manual device regression still pending |
| MT-010 | Validate DAW on iPhone Safari after extraction: boot, record, playback, save/restore, PWA cache. | High | Blocked until MT-009 merge/review |
| MT-011 | Verify standalone MUSICtools Video baseline and document its independent scope. | Medium | Pending |
| MT-012 | Define AI video/animation generation workflow and provider-neutral architecture. | Medium | Roadmap drafted; draft PR #1 open in Video repository |

## Current repository separation

- DAW extraction branch: [chore/separate-video-product](https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2/tree/chore/separate-video-product)
- DAW draft pull request: [#70 — Extract Video Studio from MUSICtools DAW](https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2/pull/70)
- Standalone Video repository: https://github.com/rfael8349-phone/MUSICtools-Video
- Video AI roadmap draft pull request: [#1](https://github.com/rfael8349-phone/MUSICtools-Video/pull/1)

The extraction changes are isolated on a feature branch. Neither pull request has been merged. Do not describe the DAW main branch as already extracted until PR #70 is merged and regression checks pass.

## First audit result

See [2026-12-04 baseline audit](../../03-REPORTS/2026-12-04-MUSICtools-baseline-audit.md).

## Evidence and safety rules

- A device enumeration result is not proof of working audio capture.
- CI syntax checks are not proof of camera, microphone, USB, MIDI, latency, or persistence behavior.
- Do not delete or rewrite shared audio-engine, transport, recorder, or storage modules as part of the Video extraction.
- Keep AI video generation marked Proposed until a provider is selected, integrated and tested.
