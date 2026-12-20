---
name: anti-slop
description: "Anti-slop design method that asks for a direction first (editorial, neutral, playful, dark tool, obsidian, or brutal), then builds and audits product interfaces in five stages: Frame, Form, Finish, Feel, Proof. Use when building, redesigning, or reviewing a screen, dashboard, feed, form, settings page, or app shell. Covers framing, hierarchy, type, color, spacing, surfaces, component states, motion, keyboard behavior, responsive layout, and an evidence-based audit. Not for backend-only tasks."
version: 2.1.0
license: MIT
---

# Superskill

Five stages: Frame, Form, Finish, Feel, Proof. Work them in order. Most interface work fails at Frame or Feel, and no amount of CSS rescues either.

Use this when a screen has to be built or fixed and "looks fine" is not the bar.

## Stage 0: Ask

Do not pick a direction in silence. Ask four questions in one short message, then wait:

1. What is it, and who uses it? One sentence.
2. Which direction? Name one of six:
   - Neutral: one sans, chalk or white, one cool accent.
   - Playful: heavy grotesk, rounded shapes, two bright accents.
   - Dark tool: sans plus mono labels, graphite, one signal accent.
   - Obsidian: near-black canvas, tight white sans, pill buttons, one indigo accent, soft glow.
   - Brutal: grotesk or mono, huge type, black and white plus one electric accent.
   - Editorial: serif display, paper surface, one ink accent.
3. Density: airy, standard, or dense.
4. Anything fixed: brand colour, typeface, platform, existing components.

If the answer is "you decide", propose three directions in one line each, choose one, and say why. With no answer at all, default to Neutral, standard density, one accent.

Never mix two directions. A serif belongs to Editorial, a dark panel to Dark tool. Pick one and commit.

## Stage 1: Frame

Write five lines at the top of the file before touching markup:

```
direction: <editorial | neutral | playful | dark tool | obsidian | brutal>
who:     <the person using this, and how often>
job:     <the single task this screen exists for>
surface: <list | table | board | form | reading page | canvas>
limits:  <brand, platform, density, data volume>
```

Rules:

- One screen, one job. If the job needs a sentence with "and" in it, you are building two screens.
- Use the brand you were given. With no brand, use a neutral system and one functional accent. Do not invent a client, and do not decorate to make up for a missing decision.
- Pick the cheapest surface that holds the content. A feed is a list. Comparison is a table. State is a board. Input is a form. A card is a container, not a layout.
- The direction is settled. Do not drift into a different one halfway through styling.
- If the thing is a tool, it should look like something a person uses for eight hours without noticing it.

Redesign if three of these are true:

- A gradient is carrying the identity.
- One sans at one size and weight, with no scale or rhythm.
- Centered hero, three cards, quote, call to action, in that order.
- Frosted glass, glow, or blobs standing in for depth.
- Emoji used where an icon set belongs.
- A tracked grey eyebrow above every block.
- Every section fading up as it scrolls in.
- The same padding, radius, and shadow on every card.
- Every list has exactly three items.
- Copy built from "empower", "next-generation", "game-changing".

## Stage 2: Form

Build the skeleton before the skin.

- Write the reading order: first, second, third. If the answer is "everything", cut until it isn't.
- One primary action. Secondary actions are quieter. Destructive actions live apart from both.
- Design the 390px column first. Decide what stacks, what folds, what becomes a sheet or a bottom bar.
- Every data screen needs four states: empty, loading, failed, and full of ugly data. Design the ugly one.
- Tables get fixed layout, explicit column widths, and right-aligned numbers. Lists get one row height and at most one line of secondary text.
- One `h1`. Group with `h2`, label with `h3`. Do not skip a level to get a size.
- Real names are long and words run on. User content wraps; your copy does not get to assume otherwise.

## Stage 3: Finish

Set tokens before styling anything: background, surface, surface-2, ink, muted, line, accent, radius, shadow. After that block, no raw colours.

Type:

- One text family, two weights. A second face earns its place only if the product is editorial.
- Body 15 to 16px, line height 1.45 to 1.6, measure 45 to 75 characters.
- Negative tracking on large sizes only. `text-wrap: balance` on headings, `pretty` on paragraphs.
- Any number that changes gets `font-variant-numeric: tabular-nums`.

Space:

- Scale: 4, 8, 12, 16, 24, 32, 48. Four of those are enough for one product.
- Density is a decision. Lists sit at 44 to 56px rows, toolbars at 36 to 44.
- Group with space first. Add a box only when space has failed.

Surface:

- Two radii, nested: inner = outer minus the padding.
- Three shadow layers, one light source: a 1px ring, a 2px contact, a wide ambient tinted to the surface.
- In dense UI, a 1px border at 8 to 14 percent ink does more than a shadow.
- Dark mode is a second token set, not a filter and not an inversion.

Optical:

- Align icons to cap height rather than the line box. Half a pixel matters.
- Round shapes overshoot their box by one or two percent or they look small.
- Trim the trailing space beside an icon.
- Strikethrough: one pixel, half-strength colour.

## Stage 4: Feel

States are the interface. Every control gets default, hover, focus, active, disabled, and pending if it can fail.

Time budget:

- 100ms for colour and hover.
- 150ms for a toggle or another small state change.
- 200ms for a popover or dialog.
- 240ms for a sheet or a panel.
- Exits run at three quarters of the entrance.

Curves:

- Arrive: `cubic-bezier(.2, .8, .2, 1)`.
- Reversible change: `cubic-bezier(.4, 0, .2, 1)`.
- Leave: `ease-in`.

Rules:

- Animate transform and opacity. Animate height only with a measured collapse.
- Press: 0.97 on buttons, 0.9 on icon-only controls. Never scale a text card.
- Popovers grow from the trigger corner. Dialogs from the centre. Sheets from the bottom edge.
- Transitions for anything reversible. Keyframes for one-shot entrances. Never replay an entrance on re-render.
- One inserted row: 160ms, 4px rise, no stagger. Eight rows: 30ms apart, 240ms total cap.
- Every click answers inside 100ms, with a state, a count, or a toast.
- Reduced motion removes movement, not meaning. Keep the state change, drop the travel.

Keyboard:

- `n` new, `/` search, `Esc` close, `Enter` submit in single-line fields.
- Shortcuts pause while an input, textarea, or select has focus.
- A shortcut hint is a promise. Do not draw one for a key that does nothing.

Perceived speed:

- Update optimistically, reconcile after.
- Reserve width for counters and labels so rows never jump.
- Skeletons after 300ms. Spinners only for actions under a second.
- While a submit is pending, disable it and change the label. Do not change the width.

## Stage 5: Proof

Do not ship on "looks right". Produce evidence.

1. Contrast: 4.5:1 for body, 3:1 for large text and control edges, in both themes. Muted text on a tinted surface is the usual failure.
2. Focus: tab the whole screen. Every stop visible, 2px ring, 2px offset. `outline: none` is a bug unless something replaces it.
3. Targets: 44px preferred. 24px plus 8px spacing is the floor.
4. Semantics: `nav`, `main`, `article`, one `h1`, labels on fields, buttons for actions, links for navigation.
5. Dialogs: native `<dialog>`, `aria-labelledby`, Esc, click outside.
6. States: force empty, loading, failed, disabled, and pending. Look at all five.
7. Widths: 390, 768, 1024, 1440. No sideways scroll, no clipped controls.
8. Motion: turn on reduced motion and use the app for a minute.
9. Console: zero errors, zero failed requests.
10. Two passes: one keyboard only, one trackpad only.

Frequent audit hits and the fix:

- An `aria-label` that leaves out the visible text. Include the visible label in the name.
- Timestamp or icon links under 24px. Pad the hit area; do not move the text.
- Muted labels at 3.1:1. Darken the token, not the font.
- A control that only works with a mouse. Make it a button.
- A count that shifts the row when it grows. Tabular figures plus a reserved width.
- A focus ring that disappears on a dark surface. It needs its own colour token.

## When to stop

Ship when the screen answers three questions in one glance: what is this, what matters, what do I do next. If it needs a caption to explain itself, the layout is not finished.

## Files

- `references/directions.md`: type, palette, shape, and motion recipes for the five directions.
- `references/states.md`: every component state, plus empty, loading, and failed.
- `references/type-and-color.md`: tokens, scale, contrast pairs, dark mode.
- `references/proof.md`: the audit procedure, console snippets, and severity.

## Credits

This is an original synthesis written for this project. It draws on public thinking about interface craft from:

- Emil Kowalski, `emilkowalski/skills` (MIT), https://github.com/emilkowalski/skills
- Jakub Krehel, `make-interfaces-feel-better` (MIT), https://github.com/jakubkrehel/make-interfaces-feel-better
- Vercel, Web Interface Guidelines (MIT), https://github.com/vercel-labs/web-interface-guidelines

The techniques and ideas are theirs. The wording and structure here are new, and no text or code from those projects is reproduced. Keep this note if you republish the skill.
