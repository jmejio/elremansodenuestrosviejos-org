## Parent PRD

`issues/prd.md` (Phase 2, donation path)

## What to build

Make the four Plan Padrino levels look and work as choices: each level is its own tappable row or small card with the name, the amount and what it pays for, and its own link. Until the client supplies one Wompi fixed-amount link per level, each level opens WhatsApp with the level named in the prefilled message; leave an HTML comment showing where a Wompi link per level goes. At `lg`, cards B and C have a large empty area because card A is much longer: fix the layout (for example Plan Padrino full width on top, B and C side by side below).

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] Each of the four levels is a separate link at least 44 px tall with an accessible name that includes the level and amount
- [x] The prefilled WhatsApp message of each level names that level; the wording follows the client's existing Plan Padrino message
- [x] At 1280 px no card has an empty area taller than about 100 px
- [x] On a phone the section is shorter than before (it was about 3,000 px)
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/008-no-dead-links.md`

## User stories addressed

- User story 4
- User story 6
- User story 7

## Outcome

Each level is a link card with a WhatsApp icon in its corner; the general "Vincularme al Plan Padrino" button stays below them. The ending of each prefilled message, which names the level, was written here and is unconfirmed by the client. Plan Padrino is full width with B and C below it, so no card has an empty area. Hover and focus were not checked by hand.

## Correction (same day)

The owner asked for the three options back in three columns at the same level, so visitors can compare them. Plan Padrino is no longer full width; its levels stack one per row inside the card from `lg`. The empty space in cards B and C is back and accepted.

## Second correction (same day)

The owner asked for a more compact choice. The four level cards became one native `<select>`; the chosen level shows what it pays for in a line below and is named in the WhatsApp message of the "Vincularme al Plan Padrino" button.

## Third correction (same day)

The owner and client agreed that visitors must see all four levels at once. The `<select>` was removed; the levels are four compact link rows in one box, each opening WhatsApp with its level named.

## Fourth correction (same day)

Final form: the four levels are a single choice (radio buttons drawn as a round check mark), all visible, with Padrino Amor picked to start. The picked level is named in the WhatsApp message of the "Vincularme al Plan Padrino" button.
