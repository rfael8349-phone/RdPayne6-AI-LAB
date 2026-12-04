# MUSICtools — Architecture and Validation Notes

## Evidence boundary
This document is based on the repository README on main as inspected 2026-12-04. It is not a source-code audit. Verify architecture by inspecting the actual files before implementation.

## README-described foundation
- Conventional css/, js/, and assets/ paths.
- js/storage.js uses localStorage for project metadata and IndexedDB for recorded audio blobs.
- Audio clips are decoded into Web Audio buffers when restoring a project.
- PWA manifest is present.
- Browser use requires HTTPS or localhost for microphone access.

## Audio and recording
Documented features include transport, playlist, recording count-in, microphone capture, input gain, mixer volume/pan/master output, sample import and placement, per-track identity/style metadata, live voice routing, and per-track processing.

## Instruments and rhythm
README describes performance pad banks, sampled instrument voices, sequencer pattern export to MIDI clips, drum kit profiles, and regional groove options. Sample coverage and multisampling are not uniform across every instrument and pitch/velocity.

## Video
README describes a Video Studio implementation inside the DAW workspace that combines camera capture with a Web Audio mix and supports browser-dependent recording formats. This is not equivalent to verified native iOS capture or guaranteed USB interface routing.

## Validation matrix
| Area | Target | Required evidence | Status |
|---|---|---|---|
| App boot | iPhone Safari | Successful load and console/runtime observations | Not tested in this dossier |
| App boot | Android Chrome | Successful load and console/runtime observations | Not tested in this dossier |
| Microphone | iPhone Safari | Permission, input meter, recorded clip playback | Not tested |
| Microphone | Android Chrome | Permission, input meter, recorded clip playback | Not tested |
| Audio latency | Both | Measured monitoring latency and documented setup | Not tested |
| Multitrack sync | Both | Repeatable playback/recording synchronization test | Not tested |
| Persistence | Both | Save, reload, restore and play recorded clips | Not tested |
| USB audio | iPhone | Device enumeration and recorded input verification | Not tested |
| Camera/video | iPhone | Front/rear camera, audio mix, long-take stability | Not tested |
| Export | Supported browsers | Actual output container/codec and playback check | Not tested |
| Responsive UI | Portrait/landscape | Safe-area, touch and layout observations | Not tested |

## First recommended audit
Inspect the current default branch, package/build setup, entry points, audio engine, storage module, recording flow, mixer routing, and tests. Map README claims to concrete source files and identify the smallest high-value pilot task.
