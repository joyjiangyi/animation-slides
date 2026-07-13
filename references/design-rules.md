# Design rules

## Canvas and frame

- Canvas: `1200 × 900px` (`4:3`).
- Background: warm ivory `#F3EFE7`.
- Inner border: one-pixel warm gray at `22px` inset.
- Grid: `36px × 36px`, low-opacity warm gray.
- Outer playback field: near-black `#14120F` with automatic letterboxing.
- Safe content area: approximately `84px` left/right and `70–76px` top/bottom.

## Palette

| Role | Value |
|---|---|
| Paper | `#F3EFE7` |
| Raised paper | `#FAF7F1` |
| Ink | `#1B1814` |
| Muted copy | `#746E65` |
| Hairline | `#CBC2B6` |
| Accent orange | `#FF5A1F` |
| Soft peach | `#FFD4C3` |

Do not introduce purple gradients, blue neon, rainbow accents, or arbitrary extra colors.

## Typography

- Chinese display: `Songti SC`, `STSong`, or available CJK serif fallback.
- Body: `PingFang SC` or restrained CJK sans fallback.
- Small English labels: `SFMono-Regular`, `Menlo`, or mono fallback.
- Main title: normally `58–80px`; use up to `112px` for a short hero phrase.
- Auxiliary text: normally `16–28px`.
- Chinese display tracking: commonly `2.5–4px`; adjust for line length.
- Keep Chinese-English phrases visually continuous. Insert deliberate spacing before English terms and align their baselines.
- Make meaningful fragments separately editable: Chinese prefix, `Agent`, `Skill`, product name, number, or emphasis phrase.

## Composition

- Use one dominant memory point per slide.
- Prefer one of these structures:
  - Two-line editorial title with no diagram.
  - Title above a centered process diagram.
  - Left copy with a right-side diagram only when the diagram carries real meaning.
  - Before/after or input/process/output flow.
- Center complex process graphics below the copy.
- Use offset black shadows, one strong orange block, thin black connectors, and warm paper cards.
- Do not add a right-side illustration merely to balance empty space.
- If a visual metaphor does not faithfully match the copy, remove it and strengthen the typography.

## Copy discipline

- Treat the user's approved card copy as the source of truth.
- Do not add prose, captions, metrics, English translations, or production notes.
- Small labels must come from the approved auxiliary copy.
- Remove punctuation from display titles when requested; do not remove meaningful punctuation from body copy unless instructed.
- Do not put page numbers, section names, dates, or headers into the slide canvas.

## Watermark

- Default text: `JioJioJoy`.
- Position: bottom-right within the safe area.
- Pair with a `13px` orange square.
- Keep it small, muted, and visible from frame zero.
- Never include it in a `.step` animation container.

## Visual integrity

- Use CSS geometry for abstract flows, documents, meters, packages, and code lines.
- Do not fake a real product logo or recognizable UI. Use an official supplied asset or an honest abstract diagram.
- Avoid emoji, ornamental icons, generic AI network art, dense dashboards, and repeated card grids.
- Use no more than the content needs.
