---
name: animation-slides
description: Create and revise editable 4:3 HTML animation slides for narration videos, explainers, social-media inserts, and approved card-copy decks. Use when Codex needs to turn concise Chinese or mixed Chinese-English copy into sequentially animated slides with JioJioJoy's warm paper-and-orange visual style, persistent per-text editing controls, local save/restore, and clean video-ready playback.
---

# Animation Slides

Build compact narration slides from approved copy. Start from the bundled template instead of recreating the stage, editor, navigation, or persistence system.

## Required resources

- Read `references/design-rules.md` before changing visual structure or copy.
- Read `references/editing-animation.md` before adding slides, editable text, or animation steps.
- Copy `assets/template/` into the user's project with `scripts/create-project.sh <target-directory>`.

## Workflow

1. Locate the user's final card copy and preserve it verbatim except for explicitly requested punctuation removal.
2. List one core message and optional approved auxiliary phrase per slide. Do not invent explanatory copy.
3. Run:

   ```bash
   bash scripts/create-project.sh /absolute/path/to/output
   ```

4. Edit the copied `index.html`; keep `deck_stage.js` beside it.
5. Reuse the existing visual grammar, editor, navigation, localStorage restore, and 1200×900 stage.
6. Give every visible text fragment a unique `data-edit-id` and a human-readable `data-edit-label`.
7. Split mixed-language phrases into independently editable spans. Keep terms such as `Skill`, `Agent`, product names, and numbers separately selectable.
8. Add sequential animation steps with explicit delays. Keep the watermark outside the animation sequence.
9. Render every slide at 1200×900, inspect it visually, and test editing plus persistence before delivery.

## Hard design requirements

- Use a fixed 4:3 canvas: `1200 × 900px`, scaled with letterboxing.
- Place `JioJioJoy` at the bottom-right of every slide unless the user provides another watermark.
- Show the watermark from the first frame; never animate it.
- Remove page headers, slide titles in chrome, counters, and page numbers from the visual canvas.
- Remove punctuation from main display titles unless the user explicitly retains it.
- Use only user-approved copy. Do not add captions, English labels, metrics, or explanations as filler.
- Use a warm ivory paper field, subtle grid, near-black ink, and orange-red accent. Follow exact tokens in `references/design-rules.md`.
- Use editorial Chinese serif display type and restrained sans/mono secondary type.
- Give Chinese display text generous tracking. Keep mixed Chinese-English titles on one line when they are conceptually one phrase.
- Use diagrams only when they clarify the spoken point. Prefer pure typography when no faithful visual metaphor exists.
- Keep one memory point per slide. Every element must earn its place.
- Avoid decorative icons, gradients, generic AI nodes, purple tech styling, and unnecessary rounded-card collections.

## Animation requirements

- Reveal content in narrative order, not all at once.
- Separate major reveals by roughly `0.6–0.9s` so editors can cut on each beat.
- Use restrained rise, pop, line-draw, or package-transfer motion.
- Keep slides fully visible in edit mode by disabling their animations there.
- Keep normal playback clean: the editor launcher must auto-hide after inactivity.

## Editable-mode requirements

Preserve these controls from the template:

- Copy content
- Font size
- Letter spacing
- Line height
- Font weight
- Horizontal and vertical position
- Text alignment
- Save
- Reset selected text
- Save and exit
- Refresh restore via localStorage

Do not merge independently editable title fragments into one text node. Saving or editing `Skill` must not destroy the surrounding Chinese text.

## Verification

For every slide:

1. Confirm exactly one active slide.
2. Confirm no horizontal or vertical overflow.
3. Confirm the main title contains no unintended punctuation.
4. Confirm a bottom-right watermark exists and has opacity `1` at the first frame.
5. Confirm animation delays increase in narrative order.
6. Enter edit mode, select a mixed-language fragment such as `Skill`, modify text and spacing, save, exit, reload, and verify restoration.
7. Confirm no `pageerror` or console-breaking script error.

Deliver the final `index.html` and `deck_stage.js`. Include a montage or representative screenshots when visual review is useful.
