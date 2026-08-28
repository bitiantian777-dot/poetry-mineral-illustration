# Production prompt templates

Use these templates as scaffolding. Remove lines that do not affect the current image.

## Name-based portrait

```text
Use case: illustration-story
Asset type: <poster / avatar / book page / gift print>

Primary request: Create an original Chinese poetic illustration for a person named <name>. Do not imitate or name a living artist.

Poetic proposition: <one sentence describing the virtue, tension, or feeling>
Textual anchor: <verified quotation and source, or "original poetic motif">

Central visual metaphor: <one dominant object> transforms into <second state> through <clear action>. Explain what the transformation means.

Subject: <gender and age range if provided>; <full-body / half-body / small narrative figure>; symbolic rather than a likeness unless a portrait reference is supplied.

Scene/backdrop: <two or three shallow pictorial layers, not a cinematic environment>

Style/medium: fine-line construction; flat decorative color; mineral-pigment granulation; translucent watercolor washes; handmade paper texture; hanging-scroll or illustrated-book spatial logic; original refined surrealism.

Composition/framing: <aspect ratio>; <dominant anchor placement>; <person scale>; curves, circles, repetition, and meaningful negative space.

Color palette: <dominant field>; <structural secondary>; <warm hinge>; <luminous accent>.

Lighting/mood: <emotional temperature>; luminous but matte.

Constraints: <gender, identity, text, anatomy, crop, invariants, exact dimensions>

Avoid: artist names; generic ancient-costume portrait; literal noun pile; photographic depth; cinematic concept art; anime; game splash art; 3D rendering; glossy finish; watermark.
```

## Poem illustration

```text
Use case: illustration-story
Asset type: illustrated-book page

Primary request: Visualize <poem and author> as an original poetic illustration.

Poem reading:
- visual anchor: <object or action>
- emotional movement: <from X to Y>
- philosophical tension: <if relevant>

Visual rhetoric: Use <metamorphosis / shared contour / time compression / reflection / scale inversion> so that <specific transformation> makes the poem understandable without text.

Narrative figure: <none / one small figure / group only if the poem requires it>.

Pictorial space: shallow scroll-like plane; patterned mist, water, or ground; deliberate asymmetry; no photographic depth.

Mineral color: <palette recipe and hierarchy>.

Materials: fine ink contour; matte mineral pigment; paper grain; selective translucent wash.

Constraints and avoid list: <task-specific requirements>
```

## Restyle or repair an existing image

```text
Use case: style-transfer
Input image: Image 1 is the edit target.

Primary request: Preserve <subject, identity, anchor, pose, composition facts> while changing the visual language from <observed drift> to an original poetic mineral-color illustration.

Keep unchanged:
- <invariant 1>
- <invariant 2>
- <invariant 3>

Transform:
1. Flatten the space into <scroll / mural / illustrated-book> logic.
2. Make <symbolic object> dominate and reduce <portrait or background detail>.
3. Clarify the visual transformation: <before -> after>.
4. Rebuild the palette with <mineral roles>.
5. Replace photoreal volume with line, flat color, washes, and paper texture.

Canvas constraint: <exact aspect ratio or dimensions>.

Avoid: changing identity or gender; adding people; artist names; generic costume illustration; cinematic depth; glossy rendering; watermark.
```

## Prompt review

Before generation, check that the prompt answers:

- What is the image saying?
- What physically transforms?
- What is the dominant visual anchor?
- Why are these colors used?
- What must remain unchanged?
- What failure mode is most likely?

