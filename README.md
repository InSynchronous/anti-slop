# anti-slop

A design method for coding agents that build interfaces. It asks for a direction first, then works in five stages: **Frame, Form, Finish, Feel, Proof**.

It exists because the default output has become predictable. Cream paper, a serif display face, a rust accent, an indigo gradient, glass cards, three feature tiles in a row. Tasteful-looking slop is still slop. This is a set of decisions and an audit that keep a screen from collapsing into whatever the model saw most often.

```sh
npx skills add InSynchronous/anti-slop
```

One command, one `SKILL.md`, four references. No config.


![The two landing pages split diagonally: cream and Instrument Serif on the left, chalk and sans on the right](docs/preview.png)

*The same landing page, built twice: no guidance first, then the five-stage method.*

Serif display becomes sans. Cream stock becomes chalk neutrals with one accent. The stamped "handled" props become a product panel with real state. The copy, the sections, and the interactions stay the same.

Live demo: **https://insynchronous.github.io/anti-slop/**

## What it does

- Asks four questions before any markup: what it is, which direction, how dense, and what is fixed.
- Forces the constraints: who uses it, what job it does, which surface holds the content, and what limits apply.
- Picks structure from the content instead of reaching for a card grid.
- Sets tokens, type, spacing, surfaces, and dark mode with concrete values.
- Specifies component states, motion, and keyboard behavior with real durations and curves.
- Ends with an audit you can run: contrast, focus targets, semantics, widths, reduced motion, console.

## Directions

The first question is direction. Same copy, six treatments:

| Direction | Preview |
| :--- | :--- |
| **Neutral**<br>One sans, chalk surface, one cool accent. For tools, dashboards, SaaS. | ![Neutral specimen](docs/styles/neutral.png) |
| **Playful**<br>Heavy grotesk, rounded shapes, two bright accents. For consumer, education, social. | ![Playful specimen](docs/styles/playful.png) |
| **Dark tool**<br>Sans plus mono labels, graphite, one signal accent. For dev tools, monitoring, trading. | ![Dark tool specimen](docs/styles/dark.png) |
| **Obsidian**<br>Near-black canvas, tight white sans, pill buttons, mono palette, soft white glow. For AI tools, developer products, premium SaaS. | ![Obsidian specimen](docs/styles/obsidian.png) |
| **Brutal**<br>Huge type, black and white, one electric accent. For portfolios, events, manifestos. | ![Brutal specimen](docs/styles/brutal.png) |
| **Editorial**<br>Serif display, paper surface, one ink accent. For publishing, culture, food. | ![Editorial specimen](docs/styles/editorial.png) |

## Install

With the skills CLI (Claude Code, Codex, Cursor, OpenCode):

```sh
npx skills add InSynchronous/anti-slop
```

Manual install:

```sh
# OpenCode
git clone https://github.com/InSynchronous/anti-slop ~/.config/opencode/skills/anti-slop

# Claude Code
git clone https://github.com/InSynchronous/anti-slop ~/.claude/skills/anti-slop

# Codex
git clone https://github.com/InSynchronous/anti-slop ~/.agents/skills/anti-slop
```

Any agent that reads a `SKILL.md` can use it. The file is plain Markdown with no runtime.

## Files

- `SKILL.md` — the method: Ask, Frame, Form, Finish, Feel, Proof, plus the stop condition.
- `references/directions.md` — type, palette, shape, and motion recipes for the six directions.
- `references/states.md` — component states, empty/loading/failed, dark mode.
- `references/type-and-color.md` — tokens, type scale, contrast pairs, dark theme mapping.
- `references/proof.md` — the audit procedure with console snippets and severity levels.

## Use

Name it when you want it, or let it trigger on any build, redesign, or review of product UI. It works on a single component as well as an app shell.

The method is opinionated on purpose. It bans design that exists to signal taste: serif display faces on dashboards, cream paper as a personality, gradients doing the work of a brand, glass standing in for depth.

## Credits

The ideas draw on public writing about interface craft:

- Emil Kowalski, [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT)
- Jakub Krehel, [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) (MIT)
- Vercel, [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) (MIT)

The wording, structure, and audit procedure here are original. No text or code from those projects is reproduced.

## License

MIT. See `LICENSE`.
