# MUSICtools — Project Brief

## Identity
- Project: MUSICtools DAW
- Canonical repository: https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2
- Branch inspected for this baseline: main
- Source inspected: README.md
- README blob SHA at inspection: 05e69c8fdec5e59aa40d3fbff0a275f46419f950
- Inspection date: 2026-12-04

## Product direction
A mobile-first web DAW intended to work across phones and larger devices, with a professional music-production workflow. The wider product direction includes recording, mixing, instruments, creative tools, and future video capabilities. The standalone MUSICtools Video project is tracked separately.

## README-documented capabilities
The inspected README documents:
- Playlist and transport.
- Microphone recording with count-in.
- Mixer track volume and pan, recording input gain, and master output level.
- Audio sample import, preview, and placement.
- Instrument and genre/style metadata.
- Performance pads and sequencer MIDI clip export.
- Live voice routing and per-track processing including EQ, compressor, and effects.
- A recording studio workspace.
- Drum-kit profiles and regional groove selections.
- A first synchronized Video Studio implementation in the DAW branch.
- Workspace density and track-header sizing controls.

These are README claims, not independently verified runtime results.

## Explicitly documented limitations / validation needs
- MIDI piano roll, programmable drum machine, effects, video capture, and export workflows are described as subsequent development stages in the README's current-scope section; later sections document some subsequent additions, so reconcile the exact current implementation by inspecting source and branch history before planning.
- Physical-device verification is still required on iOS Safari and Android Chrome.
- Microphone permissions, monitoring latency, multitrack synchronization, IndexedDB restoration, external sample hosting, offline cache, camera permissions, USB audio input visibility, MediaRecorder format support, and long-take stability require testing.
- iOS may not expose every USB audio interface; native AVFoundation/Core Audio may be needed for guaranteed USB routing and MP4 export.

## Non-negotiable working constraints
- Preserve the existing audio engine and working workflows.
- Do not redesign or rewrite broad areas without an approved task.
- Separate DAW and standalone Video app concerns.
- Treat iPhone Safari behavior as a first-class validation target.
- Keep portrait and landscape usability in scope when touching UI.

## Baseline status
Planned / baseline documentation captured. No code change or device test is claimed by this dossier.
