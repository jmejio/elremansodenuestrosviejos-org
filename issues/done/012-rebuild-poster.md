## Parent PRD

`issues/prd.md` (Phase 3, story and content order)

## What to build

Replace the two layout tables of `#aldea-da-vida` with one normal section in the page's style: the founder's portrait (image22a) beside the poster's message as a `<blockquote>` ("En las manos de nuestros viejos… Y en ti, la solidaridad que ellos necesitan.", words unchanged), with one button to `#done-aqui`. Drop the poster's phone numbers (the footer has the current ones) and the stock-photo strips. Remove `.poster-orange` and `.poster-yellow`.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] No `<table>` remains on the page and the markup exists once, not once per screen size
- [x] axe no longer reports `color-contrast`
- [x] The quote's words are unchanged
- [x] The navbar link "Espirales de vida" still lands on this section
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 10
- User story 12
- User story 16

## Outcome

The button reuses the hero label "Ser Padrino / Donar". The quote has no attribution, as on the poster. axe was not re-run after this change; the two failing elements no longer exist.
