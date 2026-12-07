## Parent PRD

`issues/prd.md` (Phase 3, story and content order)

## What to build

The founder's story is told in `#quienes-somos` and again in `#historia`. Merge them: `#quienes-somos` keeps its short version, and the four Historia paragraphs go behind a native `<details>` there (summary: "Leer nuestra historia", the only new label). Keep the text quirks ("1.988", "Gerontólog@s"). The group photo (image5) moves into Quiénes Somos or the gallery. Remove the `#historia` section.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] All four Historia paragraphs are still on the page, word for word, inside `<details>`
- [x] The summary is at least 44 px tall, keyboard operable, and shows a clear open and closed state
- [x] Backgrounds still alternate after the section is removed
- [x] The 70 versus 50 residents question is listed in `CLAUDE.md` as waiting for the client, not resolved by guessing
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 16
- User story 17

## Outcome

The `<details>` sits between the intro row and the three cards and holds the four paragraphs and image5. Keyboard use was not checked by hand (native `<details>` behavior is relied on).
