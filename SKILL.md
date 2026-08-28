---
name: poetry-mineral-illustration
description: Turn Chinese names, classical poems, and poetic briefs into original illustrations built around visual metaphor, mineral-pigment color, fine-line drawing, and flattened scroll-like space. Use for poetic name portraits, poem visualization, or revisions that have drifted into generic ancient-costume or cinematic concept art.
---

# Poetry Mineral Illustration

Create original Chinese poetic illustrations in which meaning drives form. Poetry is the engine; mineral color is the material language.

Do not imitate or name a living artist in a generation prompt. When a user requests a living artist's style, preserve the requested mood and translate it into high-level traits such as fine-line construction, decorative flatness, mineral-pigment texture, symbolic scale, and visual metaphor.

## Core standard

A successful image needs all three layers:

1. **Poetic proposition** — the feeling, tension, virtue, or philosophy the image explores.
2. **Visual rhetoric** — at least one meaningful transformation, not a pile of literal motifs.
3. **Material language** — coherent mineral colors, line-led form, paper texture, and shallow pictorial space.

If any layer is missing, revise the concept before adding surface detail.

## Route the request

- For a Chinese name or short personal brief, read [references/poetic-engine.md](references/poetic-engine.md), especially **Name-based concepts**.
- For a supplied poem, read the same reference, especially **Poem-based concepts**.
- For palette and surface decisions, read [references/mineral-color.md](references/mineral-color.md).
- Before generating or revising an image, use [references/prompt-template.md](references/prompt-template.md).
- When an output feels generic or has drifted toward concept art, use [references/quality-checklist.md](references/quality-checklist.md).

## Essential workflow

### 1. Preserve the brief

Lock explicit facts before inventing imagery: gender, age range, identity requirements, intended use, aspect ratio, text, reference image role, and elements that must remain unchanged.

Do not infer a real person's appearance without a supplied portrait. In that case, create a symbolic figure rather than a likeness.

### 2. Find the poetic proposition

Extract literal imagery, character qualities, emotional temperature, motion, time, and any philosophical tension.

For a name, seek semantic resonance rather than forcing both characters into one quotation. A relevant classical line may serve as the anchor, but verify wording and attribution before quoting it. If verification is unavailable, present the idea as an original poetic motif instead of inventing a citation.

### 3. Design one dominant transformation

Choose one visual anchor and one main transformation. Good transformations include:

- one material becoming another;
- two objects sharing one contour;
- several moments compressed into one plane;
- a tiny person encountering an immense symbol;
- an abstract feeling becoming a physical path, wind, reflection, vessel, or landscape.

Secondary details should reinforce this transformation rather than compete with it.

### 4. Build the pictorial hierarchy

Unless the user explicitly wants a close portrait, let the environment or symbolic object dominate and keep the person as a readable narrative node.

Prefer hanging-scroll, folding-screen, mural, or illustrated-book spatial logic: shallow depth, flattened planes, deliberate asymmetry, curves, circles, repetition, patterned mist, and meaningful negative space.

### 5. Apply mineral color and line

Use contour drawing as structure. Model form through line, layered flat color, translucent washes, and texture rather than photographic light and volumetric rendering.

Choose a cool or earthy mineral base, one warm hinge color, and one luminous accent. Keep the finish matte, granular, and paper-bound. See [references/mineral-color.md](references/mineral-color.md) for palette recipes.

### 6. Generate and inspect

Use the available image-generation tool when the user requests an image. For edits, label the image role and repeat all invariants in the edit prompt.

Inspect the result for poetic legibility, hierarchy, spatial flatness, palette, material texture, anatomy, and requested dimensions. Make one targeted revision at a time.

### 7. Deliver

Report:

- the poetic proposition or verified textual anchor;
- the central visual transformation;
- the final dimensions and aspect ratio when relevant;
- the saved image path;
- a concise summary of the production prompt.

## Boundaries

- Do not use an artist's name as a shortcut for decisions that can be described directly.
- Do not turn every brief into a woman in historical dress beneath a giant moon.
- Do not add calligraphy or text unless requested; image models often render Chinese text unreliably.
- Do not let texture substitute for meaning. Paper grain and mineral speckles cannot rescue a literal or generic concept.
- Do not universalize a past user's preferred ratio, palette, or character scale. Preserve the current brief.
