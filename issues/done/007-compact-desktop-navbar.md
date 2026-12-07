## Parent PRD

`issues/prd.md` (Phase 2, donation path)

## What to build

From `lg`, the header is two rows and about 140 px tall. After the visitor scrolls past the hero, reduce it to one row: brand, menu links and the donate button; the quote hides. Back at the top it returns to two rows. No layout jump while it changes, and no animation under `prefers-reduced-motion`. Re-check `scroll-padding-top` for both states.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] At 1280 px the scrolled header is 80 px tall or less and still shows all six links and the donate button
- [x] At 992 px the links still fit on one row, or the header stays in two rows there
- [x] Anchored sections are not hidden under the header in either state
- [x] The phone menu still closes after a link is tapped
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 18
- User story 19

## Outcome

Compact from `xl` (1200 px): about 68 px tall with all six links and the donate button, checked at 1200 and 1280 px. From 992 to 1199 px the header stays in two rows. The change is instant (no animation). A link clicked while the header is still tall lands about 4 rem lower than needed, because the browser reads `scroll-padding-top` at the start of the jump; nothing is hidden.
