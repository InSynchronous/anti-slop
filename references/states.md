# States

An interface is a set of states that happen to share a layout. Design the states, then the layout.

## The six

Every interactive element answers these, even if the answer is "unchanged":

| State | What changes | What must not change |
|---|---|---|
| Default | nothing | layout |
| Hover | background, border, or colour (pick one) | size, position |
| Focus | a 2px ring, offset 2px, its own colour | size, position |
| Active | a small transform, 0.97 or 0.9 | text position in a card |
| Disabled | 40 percent opacity, no hover, no shadow | contrast of the label below 3:1 |
| Pending | label text, a small indicator, width locked | the button's width |

Precedence: disabled beats everything. Active beats focus. Focus beats hover. Hover never fires
on touch, so nothing important may live there only.

## Recipes

**Button.** Hover shifts background one step. Press scales to 0.97 over 100ms. Focus ring outside
the border, not on it. Disabled removes hover and press. Pending swaps the label for a short verb
("Saving") and keeps the box the same width.

**Icon button.** Same as a button, press goes to 0.9. The hit area is 44px even when the glyph is
18px. If the glyph is the only content, it needs a label.

**Text field.** Hover raises the border one step. Focus changes the border colour and adds a 3px
soft ring, not a hard outline. Error state changes border and message colour, and the message sits
under the field, tied with `aria-describedby`. Never signal error with red alone.

**Select.** Same states as a field, plus an open state where the trigger keeps its ring and the
chevron rotates 180 degrees. The menu is a listbox, not a div of spans.

**Checkbox.** 120ms fill, 160ms check draw using `stroke-dasharray`. Indeterminate is a third
visual state, not a checked box.

**Switch.** 140ms knob travel, 120ms track colour. The whole label is the target, not the 36px
track alone.

**Row.** Hover changes the background only. Focus puts the ring inside the row so it does not
collide with neighbours. Selected keeps a left marker plus a tint, not colour alone.

**Card.** Hover may raise the border and 1 to 2px of shadow. Do not lift a card that contains a
text input; the movement competes with the caret.

**Tab.** Rest is muted. Hover is ink. Selected is ink plus a 2px underline or a filled pill, and
gets `aria-selected`. The underline is a transform, not a border that changes row height.

**Menu item.** Hover and keyboard focus share one visual state. Disabled items stay in the list and
keep their position. Destructive items are separated by a divider, not by red text alone.

**Dialog.** Opens in 200ms, closes in 150. Backdrop fades, panel scales from 0.99 and rises 6px.
Focus moves into the dialog; Esc closes; focus returns to the trigger. The page behind does not
scroll.

**Toast.** Arrives 180ms, leaves 120. One at a time, or a stack of three with the newest on top.
It never covers the primary action. It is announced through `role="status"`, not focus.

## Empty, loading, failed

- **Empty:** a simple mark, one sentence about what belongs here, one action. No illustration of a
  person looking at a box.
- **Loading:** a skeleton with the final shape, or nothing under 300ms. Spinners are for actions,
  not for pages.
- **Failed:** say what happened, what it means, and what to do. Retry sits next to the message, not
  in a toast that disappears.
- **Ugly data:** one extremely long name, a zero, a negative number, a missing avatar, 10,000 rows.
  Design with those on screen before you call it done.

## Dark mode

- Raise the surface, lower the text to about 90 percent white, and keep the accent saturated but
  darker.
- Rings and borders need more alpha on dark than on light to read as the same weight.
- Shadows mostly vanish. Use a 1px light ring at 6 to 8 percent white instead.
- Recheck contrast in both themes. A pair that passes on white often fails on the dark surface.
