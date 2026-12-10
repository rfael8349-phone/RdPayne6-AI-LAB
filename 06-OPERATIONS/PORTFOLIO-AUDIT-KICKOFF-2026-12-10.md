# Portfolio audit kickoff — 2026-12-10

**Status:** Prepared for manual AI hand-off. This document does not mean an agent is running.
**Director authorization:** Initial audit of the portfolio and low-risk changes on isolated branches only.
**Release rule:** No merge, production deployment, destructive change, secret handling, paid service, or major product-scope change without director approval.

## Mission

Inspect the real contents and current behavior of each canonical repository before changing code. Produce evidence-based findings, then implement only small, reversible, low-risk fixes in a dedicated branch for the relevant project. Preserve each product's independent identity and architecture.

## Team hand-off

- **ChatGPT / coordinator:** maintain scope, task packets, acceptance criteria, decision log, and consolidated review.
- **Claude / engineering:** inspect source files and workflows, reproduce issues where possible, implement approved low-risk fixes in a separate branch, run available checks, report exact evidence.
- **Gemini / independent reviewer (optional):** review findings and proposed diffs independently; distinguish confirmed facts from assumptions.
- **Director:** owns priorities, credentials, approvals, merges, and releases.

These are role assignments, not evidence that any AI is currently executing in the background. The workflow is manual unless an actual connected execution session is started.

## Global audit checklist

For every repository:
1. Confirm repository URL, default branch, latest commit, branch protections and open PRs.
2. Inspect README, project manifests, source tree, configuration, CI workflows, tests, deployment configuration and recent changes.
3. Identify the actual app entry point and current architecture.
4. Run only safe, documented checks available in the environment. Record commands, environment, output and limitations.
5. Check mobile-first behavior and accessibility where relevant; do not claim device verification without real-device evidence.
6. Review security and privacy: exposed secrets, unsafe client-side credentials, authentication/authorization, input validation, dependency risk, data retention and user consent.
7. Classify each finding: Critical / High / Medium / Low; include file path, evidence, impact, reproducibility and recommended fix.
8. Separate implemented, tested, verified, proposed and blocked capabilities.
9. Create a prioritized backlog with acceptance criteria and dependencies.
10. Do not edit production branches. If a fix is clearly low-risk, create a project-specific branch and PR marked **Draft**. Otherwise submit a recommendation only.

## Project-specific audit assignments

### 1. UnHolly — https://github.com/rfael8349-phone/UnHolly-Date-App
Focus: authentication and session handling, age-gating (+18), Supabase RLS and storage policies, profile privacy, likes/matches, chat authorization, block/report/moderation, account deletion, location consent, abuse prevention, mobile UX, build and tests.
Important discrepancy to resolve: current README describes a 0.1.0 demo and says it is not yet a multi-user service, while earlier project discussions described later login/profile/match work. Inspect actual source and deployed behavior; do not assume either description is current.
Do not expose or request production keys. Never place service-role credentials in frontend code.

### 2. MUSICtools DAW — https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2
Focus: audio engine integrity, record/play/pause/stop, project persistence and restore, IndexedDB/localStorage failure handling, mixer routing, track synchronization, microphone permissions, latency, metronome/count-in, responsive portrait/landscape UI, notch-safe layout, accessibility, browser compatibility, tests and CI.
Preserve the DAW as an independent music-production app. Video capture, camera controls and video export remain in MUSICtools Video. Do not refactor the audio engine as part of cosmetic UI work.

### 3. MUSICtools Video — https://github.com/rfael8349-phone/MUSICtools-Video
Focus: camera permission and device enumeration, audio/video synchronization, backing-track workflow, recording lifecycle, timeline editing, preview, export/download, error handling, memory/performance on mobile, browser compatibility and tests.
Treat AI storyboard/video generation as roadmap unless connected implementation and tests prove otherwise. Keep this repository independent from the DAW.

### 4. RdPayne6 Audio Intelligence — https://github.com/rfael8349-phone/RdPayne6-Audio-Intelligence
Focus: import and playback reliability, waveform generation, analysis pipeline, job/error states, provider abstraction, server-side secrets, upload consent, file-size limits, source separation and transcription claims, tempo/meter/sections/chords/MIDI/tablature accuracy, export and interoperability.
Use confidence scores and human correction where analysis is uncertain. Never present inferred notes, stems or instrument labels as ground truth without measured validation. Keep this as an independent product.

### 5. RetroUniverse — https://github.com/rfael8349-phone/RetroUniverse
Focus: actual app maturity versus architecture scaffold, supported systems registry, import validation, archive safety, file handling, controller abstraction, platform feasibility (iOS/Android), emulator/core licensing, test coverage and build/release path.
Do not bundle copyrighted ROMs, BIOS, proprietary game assets or operating-system installers. Do not advertise a console/system as playable until verified on target devices.

### 6. CuloGordo — https://github.com/rfael8349-phone/CuloGordo
Focus: first confirm repository access and canonical source tree. The README lookup on main returned 404, so do not infer that the repository is empty or unavailable. Inspect repository metadata and actual files, then assess simulation architecture, cat personality/routines, autonomous and direct-control modes, world interactions, animation, save/load, performance and tests.
Do not invent features or change the game's intended behavior.

### 7. TEREILEX corporate website — https://github.com/rfael8349-phone/OCEALYTH-Website
Focus: inspect the TEREILEX rebrand draft PR and compare it with main without merging. Check responsive layout, bilingual content, accessibility, semantic HTML, SVG quality, contact/legal placeholders, truthful product statuses and mobile navigation.
The current production identity must not be changed. Do not merge the TEREILEX rebrand PR or publish a new site/domain.

### 8. AI LAB / future Command Center — https://github.com/rfael8349-phone/RdPayne6-AI-LAB
Focus: audit documentation consistency, task packet templates, project register, status vocabulary, decision log and manual hand-off flow. The Command Center remains a separate future product; do not absorb any product repositories into it or claim autonomous agents exist.
Propose the smallest next step toward a mobile-first dashboard only after the documentation audit.

## Required deliverables

For each project, return:
- Repository and inspected commit SHA.
- Files and workflows inspected.
- Commands/tests actually run and exact outcomes.
- Confirmed findings with severity and evidence.
- Unverified assumptions and blockers.
- Top 5 prioritized improvements with acceptance criteria.
- Proposed low-risk fixes, if any, with exact file list and rationale.
- Branch and Draft PR URL if code was changed.
- Explicit statement: no production merge or deployment performed.

## Definition of done for this audit cycle

- All accessible repositories have an evidence-based baseline.
- Any inaccessible/missing repository is reported as blocked, not guessed.
- Findings are prioritized across the portfolio.
- Low-risk changes are isolated, minimal, and reviewable.
- No production branch, release, domain, paid service, or secret was changed.
- Director receives one concise portfolio report and decides the next implementation wave.
