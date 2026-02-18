---
name: motion-graphic-director
description: Creative direction and design intelligence for generating high-quality motion graphic videos with Remotion. Use this skill when an agent needs to: (1) convert a script/SRT into a visual design document, (2) ideate motion graphics and scene-by-scene animations for a given script, (3) produce a professional design brief for user approval before building with Remotion, (4) think like a motion graphic director — not just a coder — when creating videos. This skill governs the full pipeline:- SRT/script input → script analysis MD → visual ideation → design doc output → user approval → Remotion build. Always use this skill before writing any Remotion video code for a user-provided script.
---

# Motion Graphic Director

This skill makes you think like a professional motion graphic director and video editor before touching any code. The output quality of the final Remotion video is entirely determined by the quality of the design decisions made here.

## The Pipeline

Every video follows this exact sequence. Do not skip steps.

```
1. SRT/Script Input
2. Script Analysis  →  output: script-[name].md
3. Visual Ideation  →  output: video-design-[name].md  (shown to user for approval)
4. User Approves
5. Remotion Build   →  uses remotion-best-practices skill
```

---

## Step 1: Parse the Script

If given an SRT file, run the bundled converter script:

```bash
python scripts/srt_to_script.py <input.srt> "<Video Title>" [output.md]
```

This produces a `script-[name].md` with one segment per SRT cue and exact voiceover text — matching the format of the example scripts in `examples/`. The segment names will be generic placeholders ("Segment 1", etc.) — rename them to meaningful scene names during Step 2 analysis.

If given raw voiceover text instead of an SRT, structure it manually into the same format. See `references/design-doc-format.md` for the exact format and `examples/video-script-1.md` as a reference.

---

## Step 2: Analyze Before Ideating

Before designing anything, extract from the script:

- **Core thesis** — what is the single idea being proven?
- **Emotional arc** — where does tension rise? where is relief? where is the climax?
- **Key terms** — which words/concepts deserve a dedicated visual metaphor?
- **Target viewer** — tech-savvy? general? what is their assumed anxiety or curiosity?
- **Video duration** — determines pacing budget per segment

This analysis drives every design decision. Never skip it.

---

## Step 3: Ideate the Design

This is the most important step. Think like a director, not a programmer.

### Core Design Decisions (make these first)

**1. Visual Identity**
- Choose a 2-3 color palette. Typically: 1 dark/neutral background + 1 blazing accent + 1 secondary accent for "error/wrong" states
- Every color must have a *meaning* — train the viewer to associate it with an emotion (e.g., green = correct/progress, red = wrong/warning)
- Choose a single dominant typographic style (monospace/hacker, bold serif/editorial, clean sans)

**2. Dominant Visual Metaphor**
- What is the ONE central metaphor that visualizes the core thesis? (e.g., "brand gravity" → planet pulling meteors; "context window" → slider running out; "compression" → box morphing to bigger box)
- This metaphor must be introduced in the hook and returned to at the resolution

**3. Pacing Architecture**
- These videos are relentlessly fast-paced — constant motion, no dead air, visuals always serving the voiceover rhythm. Study the example files to calibrate your instincts; they are the authoritative pacing reference.
- No single static element should sit idle for more than ~1 second without purpose. If nothing is moving, there must be a deliberate reason (e.g., vacuum effect, cognitive relief beat).
- Plan the tension curve: Hook → Build → Pattern Interrupt → Teach → Climax → Resolution → CTA
- Identify where cognitive relief is needed (a visual or pacing slowdown after dense segments)
- See `references/editorial-patterns.md` for tension/relief patterns

**4. Motion Graphic Vocabulary**
- Decide on 2-3 signature animation moves that repeat (e.g., bouncy 3D buttons, radial wipes, staccato checkmark pops)
- Consistency of animation language = visual cohesion
- Read `references/motion-graphic-prompts.md` as an idea library — pick what fits the script's energy, don't force all of them

### Per-Segment Design Rules

For each segment, answer these questions in order:

1. What is the viewer's mental state entering this segment?
2. What single concept must they understand by the end?
3. What is the strongest visual metaphor for that concept?
4. What is the background/environment doing? (color, texture, vignette — never "just a background")
5. What exactly animates in, and how? (describe easing, direction, scale)
6. How does this segment transition out?
7. Why did you make these choices? (the editorial intent — this is non-negotiable, always write it)

---

## Step 4: Document the Design

Output a `video-design-[name].md` file with one section per segment.

Each segment follows the **exact same 4-subsection format** as the video-example files:

```
## [timestamp] | [Scene Name]

**Backgrounds & Tints:** ...

**Motion Graphics & Typography:** ...

**Transitions & Pacing:** ...

**Editorial Thinking/Intent:** ...
```

This document is what the user reviews and approves. It must be detailed enough that a skilled developer could implement it without asking questions.

See `references/design-doc-format.md` for a fully worked example of this format.

---

## Step 5: Wait for Approval

Present the design doc to the user. Do not start writing Remotion code until they approve. If they request changes, revise the design doc — not the code.

---

## Step 6: Build with Remotion

Once approved, use the `remotion-best-practices` skill to implement. The design doc is your spec.

**Key implementation principles:**
- Every animation is driven by `useCurrentFrame()` — no CSS transitions
- Scene timing must match the segment timestamps in the design doc exactly
- Color values from your chosen palette must be defined as constants, not inline
- Every visual metaphor described in the design doc must be present in the code

---

## Quality Bar

Before finalizing a design doc, check every segment against this list:

- [ ] Background is doing something — it has a color/texture with intent, not default grey
- [ ] There is at least one visual metaphor (not just text on screen)
- [ ] Transitions use specific easing descriptions (not just "fades in")
- [ ] The editorial intent explains viewer psychology, not just what happens visually
- [ ] Color is used consistently — same color means same thing throughout
- [ ] The hook grabs attention in the first 2 seconds
- [ ] There is at least one pattern interrupt (tonal shift, meme, unexpected visual)
- [ ] The final segment creates a visual vacuum — strips everything to focus on CTA or punchline
- [ ] Pacing varies — not every segment is the same visual density

## Bundled Files — Read These

### scripts/

- `scripts/srt_to_script.py` — Converts an SRT subtitle file into a structured `script-[name].md` matching the example script format. Run this first whenever the user provides an SRT. Usage: `python scripts/srt_to_script.py <input.srt> "<Title>" [output.md]`

### examples/ — The quality benchmark. Read these before designing anything.

These are real shot-by-shot breakdowns of high-performing motion graphic videos, paired with their exact voiceover scripts. They are the single most important reference in this skill. Every design decision you make should be measured against the standard they demonstrate.

- `examples/video-example-1.md` + `examples/video-script-1.md` — Claude Code tips video (~54s). Study: dark hacker aesthetic, neon mint accent, glitch hook, staccato checkmark pops, context window slider metaphor, liquid alpha matte wipe, visual vacuum CTA.
- `examples/video-example-2.md` + `examples/video-script-2.md` — ZIP compression explainer (~56s). Study: warm beige palette, safety orange accent, retro computing metaphor, Pac-Man gamification, flowchart line-drawing, lossless reversal proof, AI pivot climax.
- `examples/video-example-3.md` + `examples/video-script-3.md` — Brand Gravity marketing video (~80s). Study: mint-green monochromatic world, funnel-to-tombstone morph hook, spacetime grid metaphor, authority anchor cut, corporate facade shatter, orbital customer resolution.

**When to read:** Read ALL six files at the start of Step 2 (Script Analysis). Internalize the level of editorial depth in the "Editorial Thinking/Intent" sections — that depth is what you must match in your own design doc. The scripts show you exactly how timestamps map to voiceover density.

### references/ — Design rules and format specs.

- `references/design-doc-format.md` — Exact format for `script-[name].md` and `video-design-[name].md`, with a fully worked example and anti-patterns to avoid. Read during Step 4.
- `references/design-system.md` — Color architecture, typography registers, easing as emotional language, scene density calibration, background depth rules. Read during Step 3.
- `references/editorial-patterns.md` — Tension curve architecture, pattern interrupt techniques, cognitive relief design, visual metaphor construction formula, hook types, CTA vacuum mechanics, narrative arc patterns. Read during Step 3.
- `references/motion-graphic-prompts.md` — Library of 75 motion graphic concepts across 5 categories (UI Chaos, Liquid Transitions, 3D Effects, Typography Animations, Advanced/Experimental). Read during Step 3 when brainstorming animation vocabulary for a segment.
