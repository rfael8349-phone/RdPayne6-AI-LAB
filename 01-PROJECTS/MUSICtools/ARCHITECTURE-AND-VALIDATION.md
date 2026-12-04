# MUSICtools — Architecture and Validation Notes

## Product boundary
MUSICtools DAW is the music-production application. MUSICtools Video is a separate audiovisual application in its own repository. The DAW must not contain a camera workspace, video timeline, video editor or video export pipeline.

The products may share documented interchange formats for audio mixes, stems, project metadata and media assets. Shared formats are not a reason to duplicate editing tools.

## Separation evidence and status
- The standalone Video repository contains its own Video Studio JavaScript and CSS.
- Those files have matching Git blob SHAs to the original files in the DAW baseline.
- PR #70 is merged into DAW main. The CSS import, external Video navigation item, service-worker precache entries, and extracted Video files are removed from main.
- The merge commit passed GitHub Actions. A later README-only update has a new CI run in progress. Manual iPhone/Android regression remains pending.
- The extraction does not modify the audio engine, recorder, transport, storage, mixer or music workspaces.

## DAW foundation
- Conventional css/, js/, and assets/ paths.
- js/storage.js uses localStorage for project metadata and IndexedDB for recorded audio blobs.
- Audio clips are decoded into Web Audio buffers when restoring a project.
- PWA manifest is present.
- Browser use requires HTTPS or localhost for microphone access.

## DAW audio and recording
Documented features include transport, playlist, recording count-in, microphone capture, input gain, mixer volume/pan/master output, sample import and placement, per-track identity/style metadata, live voice routing and per-track processing.

## Video application (separate repository)
The independent Video repository currently contains the camera/recording workflow, backing-track import, media capture and a synchronized timeline/editor UI. Browser capabilities determine available cameras, audio inputs, recording containers and export formats.

The AI video roadmap is merged into the Video repository main branch. It defines prompt preparation, storyboards, provider adapters, generation jobs, asset provenance and timeline handoff. This is a plan only; no provider integration or AI generation capability is claimed as implemented.

## Validation matrix — MUSICtools DAW
| Area | Target | Required evidence | Status |
|---|---|---|---|
| App boot | iPhone Safari | Successful load and console/runtime observations | Not tested after extraction |
| App boot | Android Chrome | Successful load and console/runtime observations | Not tested after extraction |
| Microphone | iPhone Safari | Permission, input meter, recorded clip playback | Built-in mic meter responds; recording/persistence still pending |
| Microphone | Android Chrome | Permission, input meter, recorded clip playback | Not tested |
| Audio latency | Both | Measured monitoring latency and documented setup | Not tested |
| Multitrack sync | Both | Repeatable playback/recording synchronization test | Not tested |
| Persistence | Both | Save, reload, restore and play recorded clips | Not tested |
| USB audio | iPhone | Device enumeration and recorded input verification | MOOER enumerates with powered adapter; signal path not working |
| Responsive UI | Portrait/landscape | Safe-area, touch and layout observations | Not tested systematically |

## Validation matrix — MUSICtools Video
| Area | Target | Required evidence | Status |
|---|---|---|---|
| App boot | iPhone Safari | Successful load and camera preview | Not tested in this dossier |
| Camera | iPhone | Front/rear camera and supported settings | Not tested |
| Audio mix | iPhone | Backing track plus selected input captured in output | Not tested |
| Multi-take | Supported browsers | Repeatable synchronization and drift check | Not tested |
| Timeline | Supported browsers | Import, trim, reorder, mute and playback | Not tested |
| Export | Supported browsers | Actual output container/codec and playback check | Not tested |
| AI generation | Provider integration | Consent, prompt, job, cost, asset import and failure handling | Proposed; no provider selected |

## First recommended validation sequence
1. Review and merge PR #70 only after diff and CI review.
2. Run DAW smoke tests on iPhone Safari and Android Chrome.
3. Validate external USB audio independently from MIDI support.
4. Validate the standalone Video app separately.
5. Research AI generation providers before selecting or integrating one.
