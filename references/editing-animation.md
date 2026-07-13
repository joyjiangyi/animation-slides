# Editing and animation specification

## Slide structure

Keep each slide as a direct child of `<deck-stage>`:

```html
<section class="slide-08" data-screen-label="08 Example">
  <div class="slide-content">
    <main class="main-grid">...</main>
    <footer class="footer">...</footer>
  </div>
</section>
```

Never set `display` on inactive sections. Let `deck_stage.js` control slide visibility.

## Editable fragments

Give every visible text fragment a stable identifier:

```html
<span
  class="editable-text"
  data-edit-id="s08-title-prefix"
  data-edit-label="第08页·标题中文"
>第二次就打包成</span>
&nbsp;
<strong
  class="editable-text"
  data-edit-id="s08-title-skill"
  data-edit-label="第08页·标题 Skill"
>Skill</strong>
```

Rules:

- Make each `data-edit-id` unique across the whole deck.
- Do not place one editable element inside another editable element.
- Keep connecting spaces outside independently editable fragments.
- Preserve the template editor script and its storage key behavior.
- Save only text and inline style overrides; keep structural CSS in the document stylesheet.

## Sequential animation

Use `.step` plus an explicit `--d` delay:

```html
<span class="step editable-text" style="--d:.25s">第一句</span>
<span class="step editable-text" style="--d:1.05s">第二句</span>
<div class="step pop-step" style="--d:1.85s">...</div>
```

Recommended timing:

| Beat | Typical delay |
|---|---:|
| First title line | `0.20–0.30s` |
| Emphasis line | `0.95–1.15s` |
| Auxiliary phrase | `1.70–1.95s` |
| First diagram object | `2.40–2.70s` |
| Connector | `3.15–3.35s` |
| Result object | `3.80–4.20s` |
| Final output | `4.60–5.10s` |

Keep major gaps near `0.6–0.9s`. Do not animate the watermark.

## Editor behavior

- `E`: enter or exit edit mode.
- `Esc`: save and exit.
- In edit mode, disable slide animation and show all `.step` elements.
- Scale and shift the canvas so the editor panel does not cover the design.
- Let the user select mixed-language fragments independently.
- Provide live changes but save explicitly to localStorage.
- Restore saved text and inline style after reload.
- Auto-hide the editor launcher after inactivity so normal recording stays clean.

## Verification sequence

1. Open the file at a `1200 × 900` viewport.
2. Traverse all slides with `goTo(index)` or arrow keys.
3. Check one active slide and zero page errors.
4. Check `scrollWidth <= clientWidth` and `scrollHeight <= clientHeight` per slide.
5. At approximately `60ms`, confirm watermark opacity is `1` while the first `.step` is still hidden.
6. Confirm computed animation delays are monotonically increasing.
7. Enter edit mode, select an English fragment, change text and letter spacing, save and exit.
8. Reload and confirm the text plus inline style were restored.
