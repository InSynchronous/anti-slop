# Type and colour

## Tokens

Start here, then replace the values with the product's own. Ten tokens cover most product UI.

```css
:root {
  --bg: #f4f5f7;
  --surface: #ffffff;
  --surface-2: #eef0f3;
  --ink: #171a1e;
  --muted: #5d646e;
  --line: rgba(23, 26, 30, .12);
  --accent: #0f6b62;
  --accent-ink: #ffffff;
  --radius: 10px;
  --shadow: 0 0 0 1px rgba(23,26,30,.05),
            0 1px 2px rgba(23,26,30,.05),
            0 14px 34px -22px rgba(23,26,30,.32);
}

[data-theme="dark"] {
  --bg: #101316;
  --surface: #171b1f;
  --surface-2: #1f2429;
  --ink: #e8ecef;
  --muted: #9aa3ad;
  --line: rgba(232, 236, 239, .16);
  --accent: #6fc9bd;
  --accent-ink: #0b1513;
  --shadow: 0 0 0 1px rgba(255,255,255,.06),
            0 14px 34px -22px rgba(0,0,0,.8);
}
```

## Colour

- One accent, used on roughly a tenth of the surface. It marks action and state, not sections.
- Pick a neutral temperature and stay inside it. Warm greys beside cool greys look like a mistake
  even when the values are correct.
- Body copy is ink, never the accent. Links get the accent plus an underline.
- Placeholder text is a hint, not a label. If it carries meaning, it needs 4.5:1 and a visible label.
- Disabled controls drop to 40 percent opacity. Do not recolour them into something that looks
  clickable.
- Charts get one accent and two tints of the same hue. Six unrelated colours is a legend problem.

Contrast pairs to check, in both themes:

| Pair | Minimum |
|---|---|
| ink on bg, ink on surface | 4.5:1 |
| muted on bg, muted on surface | 4.5:1 |
| accent on bg (link text) | 4.5:1 |
| accent-ink on accent (button label) | 4.5:1 |
| line on surface (control boundary) | 3:1 |
| focus ring on both surfaces | 3:1 |
| disabled label | 3:1 |

Muted text on a tinted surface is the pair that fails most often. Sample the actual rendered colour,
not the token you intended.

## Type

Scale: 12, 13, 14, 16, 20, 24, 32, 44. Four of them carry a product screen.

| Role | Size | Weight | Tracking | Line height |
|---|---|---|---|---|
| Micro label | 11 to 12 | 500 | .02em | 1.3 |
| Body | 15 to 16 | 400 | 0 | 1.5 |
| Body strong | 15 to 16 | 600 | 0 | 1.5 |
| Section title | 20 to 24 | 600 | -.01em | 1.25 |
| Page title | 28 to 34 | 650 | -.02em | 1.15 |
| Display | 40 to 64 | 650 | -.03em | 1.02 |

- Two weights are enough. A third is a decoration.
- Negative tracking belongs to large sizes. At 14px it makes text look smeared.
- Body text never goes below 14px in a tool, and 16px on a phone input to avoid the zoom.
- Uppercase only for labels of one to three words, with .06 to .08em tracking. Never a sentence.
- `text-wrap: balance` on headings of six lines or fewer, `pretty` on paragraphs.
- Numbers that update or compare: `font-variant-numeric: tabular-nums`. Prices, counts, timers,
  scores, anything in a column.

## Icons

- One family, one grid (16, 20, or 24), one stroke weight between 1.5 and 1.75.
- Outline at rest, filled only for a selected state, and never mixed in the same row.
- Icons inherit `currentColor`. A hard-coded icon colour is a dark mode bug waiting to happen.
- An icon alone in a button needs a name. An icon beside a label is decoration and gets
  `aria-hidden`.

## Dark mode

- Do not invert. Re-pick the surfaces so the darkest layer is still a surface, not a void.
- Raise text to about 90 percent white. Pure white on near-black vibrates at small sizes.
- Increase border and ring alpha. The same 12 percent that works on white disappears on charcoal.
- Keep the accent lighter or more saturated than its light-mode value. Dark backgrounds swallow
  mid-tone colour.
- Shadows stop reading as elevation. A 1px light inset ring does the job.
