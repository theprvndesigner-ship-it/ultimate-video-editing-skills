---
name: color-grading
description: Correct exposure and white balance, match shots, and develop a consistent creative look with controlled color management.
---

# Color Correction & Grading

## When to use
Use for commercial, documentary, social, narrative, product, and mixed-camera footage that needs a consistent, intentional image.

## Inputs
- Camera/source formats and available metadata
- Target output platform and color space
- Reference stills or a defined look
- Lighting conditions and shot groups
- Any client requirements for brand colors or product accuracy

## Workflow

### 1. Confirm color pipeline
- Identify source color spaces, transfer functions, log profiles, and bit depth when known.
- Choose a working color-managed pipeline appropriate to the application and output.
- Avoid applying multiple transforms that double-convert footage.
- Confirm monitoring and display assumptions.

### 2. Normalize and correct
- Set exposure and contrast with scopes and visual judgment.
- Correct white balance and unwanted casts.
- Protect highlights and shadow detail.
- Match skin tones and neutral objects across related shots.
- Use waveform, RGB parade, vectorscope, and histogram as diagnostic tools, not substitutes for visual judgment.

### 3. Match shots
- Group shots by scene, lighting, camera, and subject.
- Match exposure, white balance, contrast, saturation, and skin tone before creative looks.
- Check cuts in motion, not only still frames.
- Pay special attention to mixed lighting and camera changes.

### 4. Develop the look
- Apply a creative look after technical correction.
- Shape contrast and color separation according to the brief.
- Keep skin, products, food, and brand colors believable unless stylization is explicitly requested.
- Avoid crushing blacks, clipping highlights, or pushing saturation without a deliberate reason.

### 5. Validate output
- Check the timeline and exported file for shifts.
- Inspect gradients for banding and noise in shadows.
- Confirm data levels, HDR/SDR handling, and output color space.
- Review on a calibrated display when available and a typical phone display for social content.

## QC checklist
- [ ] No unintended exposure jumps across cuts.
- [ ] White balance and skin tones are consistent.
- [ ] Highlights and shadows retain intended detail.
- [ ] Product and brand colors remain accurate.
- [ ] No obvious clipping, banding, or excessive noise.
- [ ] Export color matches the approved reference within the known viewing pipeline.

## Common mistakes
- **Washed-out export:** verify input/output transforms and levels.
- **Oversaturated image:** check gamut, source transform, and display conditions.
- **Inconsistent skin:** compare shots in context and correct mixed lighting before look development.
- **Crushed shadows:** inspect scopes and noise before lifting; avoid revealing unusable artifacts.

## Deliverables
Provide the graded master, requested platform encodes, still reference if requested, and project/color-pipeline notes when handoff requires them.
