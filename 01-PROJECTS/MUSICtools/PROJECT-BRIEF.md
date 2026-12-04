# MUSICtools — Project Brief

## Identity
- Project family: MUSICtools
- Music product: MUSICtools DAW
- Canonical DAW repository: https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2
- Independent audiovisual product: MUSICtools Video
- Canonical Video repository: https://github.com/rfael8349-phone/MUSICtools-Video
- Inspection date: 2026-12-04

## Product direction
MUSICtools DAW is the dedicated music-production environment: recording, arranging, virtual instruments, samples, drums, mixing, hardware connectivity and music learning tools.

MUSICtools Video is a separate audiovisual application: camera capture, backing tracks, multi-take recording, synchronization, video timelines, editing and export. It must not be embedded as a second editor inside the DAW.

The two products may exchange audio mixes, stems, project references and media assets through documented interchange formats. Integration must not duplicate either product's main editing environment.

## Separation work — current status
- The standalone Video repository already contains its own js/video-studio.js and css/video-studio.css.
- Those files have the same Git blob identifiers as the corresponding files in the DAW baseline, confirming the code was copied into the independent repository.
- PR #70 was merged into DAW main on 2026-12-04. The DAW main branch now excludes the Video stylesheet, script, navigation shortcut and service-worker precache entries.
- The source-level extraction is merged. Automated CI passed on merge commit 028551e; a subsequent README-only commit is undergoing CI. Physical-device regression remains outstanding.
- No audio engine, recorder, transport, storage or mixer implementation files are changed by the extraction proposal.

## DAW README/source baseline
The inspected DAW main branch documents:
- Playlist and transport.
- Microphone recording and count-in.
- Mixer track controls and master output.
- Audio sample import and placement.
- Instrument and genre/style metadata.
- Performance pads, sequencer and MIDI clip export.
- Recording workspace, drum-kit profiles and regional grooves.
- Workspace density and track-header sizing controls.

These are README/source claims, not independently verified runtime results.

## Video product direction
The Video repository is the home for:
- Camera and media capture.
- Backing-track recording workflows.
- Multi-take and multi-angle synchronization.
- Independent audio/video editing and timeline assembly.
- Export and media finishing.
- Proposed future AI video and original animation generation from user-approved prompts and storyboards.

The AI generation roadmap is merged into the Video repository main branch and is not implemented yet.

## Non-negotiable working constraints
- Preserve the existing DAW audio engine and working workflows.
- Keep music production and video editing as separate products.
- Do not duplicate a complete editor in the other application.
- Exchange files and project assets through stable, documented interfaces.
- Treat iPhone Safari as a first-class validation target.
- Keep portrait/landscape and safe-area behavior in scope.
- Clearly distinguish Proposed, Implemented, and Verified states.

## Validation status
The baseline audit is documented. iPhone testing is underway: the built-in microphone meter responds; the MOOER Prime M1 appears as an input when the Lightning adapter is externally powered, but its signal does not move the MUSICtools input meter. External USB audio capture remains unresolved.
