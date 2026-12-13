# Proof

An audit is a measurement, not an opinion. Every finding needs a location and a number.

## Before you start

Open the build at 1440, both themes, and keep the console open. Have the route to the empty state,
the error state, and a screen full of long data. If those do not exist, that is finding zero.

## A. Structure

Run these in the console:

```js
document.querySelectorAll("h1").length                   // exactly 1
document.querySelectorAll("main").length                 // exactly 1
[...document.querySelectorAll("button")].filter(b => !(b.innerText.trim() || b.getAttribute("aria-label")))
[...document.querySelectorAll("input,select,textarea")].filter(el => !el.labels?.length && !el.getAttribute("aria-label"))
```

Every empty array is a pass. Each element in a non-empty one is a finding with its selector.

## B. Keyboard

Put the mouse away. Tab from the top.

- Every stop is visible. Count them; if a control is skipped, it is not focusable and may be a div.
- The ring is 2px, offset 2px, and survives on every surface it crosses.
- Esc closes the topmost layer, then the next one.
- Focus returns to the trigger when a menu or dialog closes.
- No stop is a dead end, and nothing traps the focus.

## C. Contrast

Sample the rendered pixels, not the token values. Check at least:

- body text on the page background
- muted text on the page and on a raised surface
- button label on the accent
- input text, placeholder, and border
- focus ring against both surfaces
- disabled label

Thresholds: 4.5:1 for body and small text, 3:1 for text at 24px or 19px bold, 3:1 for control
boundaries and icons that carry meaning.

## D. Targets

```js
[...document.querySelectorAll("button,a[href],input,select,textarea")]
  .map(el => ({ el, r: el.getBoundingClientRect() }))
  .filter(({ r }) => r.width > 0 && (r.width < 44 || r.height < 44))
  .map(({ el, r }) => `${el.tagName}.${el.className} ${Math.round(r.width)}x${Math.round(r.height)}`);
```

44 by 44 is the target. A 24 by 24 glyph is acceptable when its padding or a pseudo-element brings
the hit area to 44, and the spacing to its neighbours is at least 8px.

## E. Widths

Check 390, 768, 1024, 1440, and one absurd width like 320.

```js
document.documentElement.scrollWidth > innerWidth   // must be false
```

Then look for clipped controls, controls under 44px, and text that truncates without a title or an
expand path.

## F. Motion

- Enable the OS reduced motion setting. Reload. Nothing should travel, scale, or loop.
- State changes must still be visible without movement.
- No animation blocks input, and no entrance replays when a list re-renders.
- Nothing flashes more than three times per second.

## G. Network and console

- Zero uncaught errors.
- Zero failed requests. A 404 for a font or an icon is still a broken page.
- No mixed content, no layout shift after fonts load.

## Severity

- **Blocker:** fails WCAG A or AA, breaks a primary task, or loses data. Fix before shipping.
- **Fix:** visible defect, inconsistent state, or a target under the floor. Fix in this pass.
- **Note:** polish that can wait, recorded with a location.

## Evidence format

One line per finding:

```
path/to/file.html:214  [blocker]  42x20 target for "12m" timestamp link, needs 44x44
app.css:88             [fix]      muted #8a8f96 on #f7f8fa = 3.2:1, needs 4.5
index.html:302         [note]     icon button lacks pressed state
```

## False positives

- Decorative images do not need alt text if they are marked `aria-hidden`.
- Disabled controls are exempt from contrast, but their labels still need to be readable.
- A visible count inside a button does not have to be in the `aria-label` if the count is also in the
  accessible name. Check the computed name, not the markup.
- Canvas and SVG content need their own fallback, not a text audit.
- A 24px icon inside a 44px padded button passes; the rect is what counts.
