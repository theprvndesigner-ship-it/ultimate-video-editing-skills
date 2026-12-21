---
name: ai-video-production
description: Plan AI-assisted video production with structured prompts, reference frames, continuity controls, and rigorous review of generated media.
---

# AI Video Production

## When to use
Use when generating video or image assets with tools such as Google Flow, Veo, or other image/video generation systems, or when combining generated material with live footage.

## Inputs
- Script, concept, audience, and platform
- Runtime, aspect ratio, resolution, and frame rate
- Character, product, location, and brand references
- Visual style, camera language, lighting, and mood
- Tool/model and its current capabilities
- Required dialogue, language, lip-sync, and audio approach
- Restrictions: no extra text, no logo changes, no extra characters, exact product details, etc.

## Workflow

### 1. Lock continuity references
Create a reference sheet for:
- Character identity: face, hair, clothing, body proportions, accessories, age appearance where relevant
- Product identity: silhouette, dimensions, packaging, materials, label, colors, and markings
- Location: layout, architecture, time of day, weather, props
- Visual language: lens feel, lighting, palette, contrast, texture

Never assume a model will preserve details automatically. Reintroduce critical details in every relevant prompt and inspect every generated shot.

### 2. Break script into shots
For each shot, define:
- Shot ID and duration
- Subject and action
- Location and background
- Camera framing, angle, and movement
- Lens/look, depth of field, lighting, and atmosphere
- Continuity anchors and prohibited changes
- Transition in/out and sound requirement

One main action per shot generally improves controllability. Avoid asking for multiple unrelated actions in one generation.

### 3. Write prompts
Use a clear hierarchy:
1. Output format and visual style
2. Subject identity and exact defining attributes
3. Action and emotional expression
4. Environment and composition
5. Camera movement and lens behavior
6. Lighting, materials, texture, and color
7. Continuity locks and negative constraints

Be specific about observable visual properties. Avoid contradictory camera instructions and excessive adjective stacking.

### 4. Generate and iterate
- Generate a reference still or keyframe first where possible.
- Test a short shot before producing a long sequence.
- Change one major variable at a time.
- Keep a prompt/version log and label approved takes.
- Verify model-specific duration, aspect ratio, image reference, audio, and camera controls from current tool documentation.

### 5. Review generated footage
Inspect for:
- Face, teeth, hands, anatomy, text, logo, and product drift
- Flicker, morphing, warping, temporal inconsistency, and duplicated objects
- Physics, contact, object permanence, and spatial continuity
- Camera movement that differs from the prompt
- Broken lip-sync, incorrect language, or unintended speech
- Watermarks, rights, and provenance requirements

Reject or repair critical continuity failures rather than hiding them with effects.

### 6. Edit and finish
- Treat generated clips as source footage, not finished scenes.
- Trim weak frames, stabilize only when appropriate, and match color/grain.
- Add verified VO, dialogue, sound design, titles, and transitions in post.
- Maintain backups of prompts, references, source generations, and selected takes.

## Prompt template

```text
FORMAT:
[aspect ratio, duration, visual medium]

SUBJECT / IDENTITY:
[exact stable subject attributes]

ACTION:
[one clear action and emotional beat]

ENVIRONMENT:
[location, objects, background]

COMPOSITION:
[framing, subject placement, foreground/background]

CAMERA:
[angle, movement, lens character, focus behavior]

LIGHTING & COLOR:
[light source, direction, softness, palette]

MATERIAL & DETAIL:
[texture, surface, realism level]

CONTINUITY LOCKS:
[details that must not change]

RESTRICTIONS:
[unwanted objects, text, logos, anatomy changes, artifacts]
```

## Scene-prompt output format
When asked to develop a complete AI video, provide:
1. Creative direction and assumptions
2. Script and total runtime
3. Scene-by-scene shot table
4. Reference-image prompt for each shot
5. Video-generation prompt for each shot
6. Continuity lock sheet
7. Editing, sound, and finishing plan
8. Risk list and QC checklist

## QC checklist
- [ ] Subject and product identities remain stable.
- [ ] Each clip has a coherent beginning and end.
- [ ] No unwanted text, logos, extra objects, or characters.
- [ ] Motion is physically plausible.
- [ ] Scene geography and eyelines make sense.
- [ ] No severe temporal artifacts.
- [ ] Generated content complies with tool and platform terms.
