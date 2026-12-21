---
name: delivery-qc
description: Prepare, export, inspect, package, and hand off reliable video deliverables for social, web, broadcast, and client workflows.
---

# Delivery & Quality Control

## When to use
Use whenever a video, audio mix, motion graphic, project file, or platform-specific version is being delivered.

## Inputs
- Client/platform technical specification
- Resolution, aspect ratio, frame rate, codec, container, bitrate, audio format
- Caption/subtitle and accessibility requirements
- Required versions, languages, thumbnails, and naming convention
- Project-file and asset handoff requirements

## Workflow

### 1. Confirm delivery specs
Do not assume a universal export preset. Confirm:
- Width and height
- Aspect ratio and orientation
- Frame rate and whether it must be constant
- Codec, profile, bit depth, and container
- Target bitrate or quality setting
- Color space, transfer characteristics, and HDR/SDR intent
- Audio codec, sample rate, channel layout, and loudness
- Caption format, language, and safe areas

If the brief does not specify, recommend a sensible platform-appropriate baseline and label it as a recommendation.

### 2. Prepare the timeline
- Confirm sequence dimensions and frame rate.
- Check in/out points and handles.
- Remove disabled or unintended elements.
- Confirm titles, logos, legal lines, spelling, and CTA.
- Check audio routing and channel mapping.
- Save a new final-version project before export.

### 3. Export
- Use a format and quality appropriate to the destination.
- Use a high-quality master when practical, plus compressed delivery copies.
- Name files consistently with project, version, aspect ratio, and date or revision.
- Export requested variants from a controlled master sequence.
- Avoid repeatedly recompressing an already compressed file.

### 4. Inspect the actual export
- Confirm file opens and duration is correct.
- Watch the full export when feasible.
- Inspect beginning, ending, transitions, fast motion, titles, gradients, and dark scenes.
- Listen for sync, clipping, silence, noise, and channel issues.
- Check captions and text at actual playback size.
- Verify metadata and dimensions with a media inspection tool where available.

### 5. Package and hand off
- Include only agreed deliverables.
- Collect project dependencies if project handoff is part of scope.
- Include fonts or licensed assets only where redistribution is permitted.
- Provide a short delivery note with filenames, formats, and unresolved items.
- Keep a local archive and backup according to project policy.

## QC checklist
- [ ] Correct version and client.
- [ ] Correct dimensions, frame rate, duration, and orientation.
- [ ] Correct codec/container and audio settings.
- [ ] No black frames, missing media, flicker, or render errors.
- [ ] No spelling, logo, brand, or pricing mistakes.
- [ ] Dialogue/music/effects are balanced.
- [ ] Captions and safe areas are correct.
- [ ] All exports play correctly.
- [ ] Filenames and folders are clear.
- [ ] Project and source files are included only as agreed.

## Common mistakes
- **Wrong dimensions:** verify sequence and export settings, not just preview scaling.
- **Washed-out or shifted color:** recheck color management and export transforms.
- **Unexpected audio channels:** inspect track routing and export channel mapping.
- **Missing fonts/media:** collect dependencies and reopen the project on a clean path.
- **Unnoticed export error:** inspect the rendered file itself, never rely only on a successful export notification.

## Handoff template

Project: [name]
Version: [version]
Deliverables:
- [filename] — [resolution / aspect ratio / codec]
- [filename] — [resolution / aspect ratio / codec]

Included: [project file / assets / captions / audio stems]
Open items: [none or explicit list]
