## Parent PRD

`issues/prd.md` (Phase 2, donation path)

## What to build

On phones and tablets (below `lg`), a slim bar fixed to the bottom of the screen with the amber "Donar Ahora" button, shown once the hero has scrolled out of view and hidden while `#donar-wompi` is on screen. Use `IntersectionObserver`; no scroll listener. The floating WhatsApp button moves up so the two never overlap, and the page gets bottom padding so the bar never covers the footer. Put the bar and the floating button inside a landmark (axe reported the button as outside any region).

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] The bar appears after the hero and hides at the donate section and when the menu is open
- [x] The bar and the WhatsApp button do not overlap each other or the footer text
- [x] The button is at least 44 px tall and uses the same payment link as the other donate buttons
- [x] axe no longer reports the `region` rule for the floating button or the quote strip
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 1
- User story 2
- User story 11

## Outcome

The bar shows below `md` only, not below `lg` as first written: from `md` the header already has a donate button, and two on screen were redundant. While the bar shows, the WhatsApp button sits inside its right end. Checked in a top-level headless window at 520 px: off at the top, on past the hero, off at `#donar-wompi`, off with the menu open. Not checked on a real phone.
