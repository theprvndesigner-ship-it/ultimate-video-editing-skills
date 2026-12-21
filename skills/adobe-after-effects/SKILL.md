---
name: adobe-after-effects
description: Use Adobe After Effects for motion design, title animation, compositing, tracking, keying, and render-ready graphics.
---

# Adobe After Effects Workflow

## When to use
Use this skill for motion graphics, typography, logo animation, compositing, cleanup, tracking, keying, product animation, and visual effects.

## Project setup
- Confirm frame size, frame rate, duration, pixel aspect ratio, color settings, and alpha requirements.
- Organize footage, audio, images, solids, precompositions, and renders.
- Name compositions and layers descriptively.
- Save versioned project files and avoid overwriting approved versions.
- Confirm fonts, plugins, expressions, and dependencies are available on the delivery system.

## Design and animation
1. Establish the visual hierarchy and static keyframes.
2. Confirm timing against the edit, voice-over, and music.
3. Animate key properties with deliberate easing and clear staging.
4. Use parenting, nulls, shape layers, mattes, and precompositions to keep the rig understandable.
5. Use expressions when they improve consistency and maintainability; document non-obvious expressions.
6. Use motion blur, depth, and effects only when they support the intended design.
7. Check typography at final playback size and ensure sufficient reading time.

## Compositing
- Match camera perspective, scale, lighting, contrast, color, grain, focus, and motion blur.
- Track reliable features and inspect tracking through the entire shot.
- Refine mattes and masks around difficult edges.
- Check contact shadows, reflections, occlusion, and edge contamination.
- Avoid excessive sharpening, glow, noise reduction, and artificial depth effects.

## Performance
- Use preview resolution, region of interest, proxies, pre-renders, and caching appropriately.
- Keep heavy compositions modular.
- Test representative frames and short sections before a long render.
- Check the final render for missing fonts, missing effects, dropped frames, and unexpected alpha or color behavior.

## Export and handoff
- Render to the requested codec/container and color settings.
- Use an intermediate master when downstream editing or compositing requires it.
- Verify alpha interpretation and premultiplication when delivering transparency.
- Include dependencies and project notes when required.
- Reopen the project and verify linked assets before handoff.

## Quality checklist
- [ ] Composition matches final dimensions and frame rate.
- [ ] No layer pops, unintended clipping, or off-screen collisions.
- [ ] Tracking and roto remain stable across the shot.
- [ ] Typography is readable and brand assets are undistorted.
- [ ] No flicker, banding, edge halos, or unexpected artifacts.
- [ ] Final render matches the approved preview.
