# Karaoke Studio — KaraRender parity roadmap

This project is an independent implementation inspired by the workflows and feature categories visible in the user's saved KaraRender reference. It does not copy KaraRender's proprietary source code, branding, private APIs, account system, paid-gating logic, or remote assets.

## Product target

A self-contained browser karaoke editor with a practical end-to-end workflow:
1. Create/open a project.
2. Import media (audio, video, still images).
3. Prepare lyrics and assign singer/line metadata.
4. Time words and phrases against playback/waveform.
5. Edit a multi-track timeline.
6. Design lyric typography, title cards, backgrounds and visual effects.
7. Preview the composition.
8. Render and export a finished video and subtitle files.

## Reference feature inventory

- Project/library: new project, save, import/export project, autosave, project metadata.
- Media: audio import, background video import, image import, media replacement/removal, playback and seeking.
- Lyrics: raw lyrics, line breaks, word splitting, singer tags (male/female/duet), line/word editing, enhanced LRC.
- Timing: word timestamp capture, undo/reset, precise start/end editing, playback rate, waveform-assisted timing.
- Timeline: ruler, playhead, zoom, multi-track lanes, clip selection, move/trim/split/duplicate/delete, snapping, multi-select, image sequencing and transitions.
- Composition: preview canvas, aspect ratios including landscape/portrait, lyric placement, title cards, scrolling text, countdown, logo/watermark.
- Typography: Vietnamese-capable fonts, size, spacing, fill, outline, shadow, per-singer palettes.
- Effects: word-level karaoke styles, kinetic typography, transitions, particle overlays, water reflection, audio visualizer and beat-reactive motion.
- Audio tools: volume, playback rate, EQ and optional vocal separation integration.
- Export: subtitle formats, video presets, frame rate/resolution, hardware/software encoding where browser support allows.
- Account/backend features in the reference are not part of the local-first parity target unless explicitly requested; no third-party account/payment system is copied.

## Delivery phases

### Phase 0 — Stability and project foundation
- [x] Keep existing word marker/editor operational.
- [x] Portable JSON project export/import for lyrics, word timing and editor settings.
- [x] Local autosave and draft restore.
- [ ] Automated browser smoke tests for core interactions.
- [ ] Versioned project schema migration and media relinking UI.

### Phase 1 — Media and lyric workflow
- [ ] Separate audio and video media sources.
- [ ] Still-image background import and ordered image sequence.
- [ ] Multiple lyric lines remain distinct, including duplicate text.
- [ ] Singer labels and enhanced LRC import/export.
- [ ] Keyboard-first timing, pause/resume, playback speed and safe focus handling.

### Phase 2 — Real timeline editor
- [ ] Independent start/end model for every word/phrase/clip.
- [ ] Actual decoded audio waveform with fallback for unsupported local decoding.
- [ ] Video thumbnail strip and separate video/audio/lyrics/image lanes.
- [ ] Stable drag, trim, snap, multi-select, split, duplicate, delete.
- [ ] Shared undo/redo history and playhead/preview synchronization.

### Phase 3 — Composition and effects
- [ ] Per-singer style presets and Vietnamese font library.
- [ ] Title cards, scrolling text, countdown, logo and background controls.
- [ ] Reusable transition and word-animation engine shared by preview and renderer.
- [ ] Particle/visualizer/beat-reactive effects with performance controls.
- [ ] Aspect-ratio-aware safe areas and layout.

### Phase 4 — Rendering and project library
- [ ] Robust render queue, progress, cancel and error recovery.
- [ ] MP4 export where supported by an available encoder; WebM fallback.
- [ ] Resolution/FPS presets and audio muxing.
- [ ] Project library, duplicate, rename, delete and restore.

## Quality gates

Every phase must pass:
- JavaScript syntax validation.
- No uncaught startup errors.
- Core UI controls remain clickable.
- Duplicate lyric lines preserve their own line IDs and ordering.
- Preview and export use the same timing/effect calculations where possible.
- Existing project data remains readable after schema changes.
- Test the deployed production URL before calling a feature complete.

## Current implementation note

The first project-portability layer stores editor data in a versioned JSON document and browser localStorage. It intentionally does not embed large media files in JSON; imported projects prompt the user to relink media. The reference HTML is a saved front-end page and does not include its private backend services or all remote assets, so backend-dependent features must be independently implemented or integrated through legitimate public interfaces.
