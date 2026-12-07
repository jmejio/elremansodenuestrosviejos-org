## Parent PRD

`issues/prd.md` (Phase 2, donation path)

## What to build

Put proof next to the ask. Move the legal data (`#marco-legal`) so it sits with the donate card: from `lg` the donate card and a compact "Transparencia" block side by side, stacked below. Keep the `<dl>` and its client copy, the hidden RUT button and its comment. Add one line of reassurance under the hero buttons that reuses existing copy ("Entidad sin ánimo de lucro" and the NIT). Write the NIT the same way everywhere (`800.056.695-1`).

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] The legal data is visible without scrolling away from the donate card at 1280 px and directly after it at 390 px
- [x] The page still has a heading or label for every section and the backgrounds still alternate
- [x] The NIT is written identically in the hero line, the transparency block and the footer
- [x] No new copy was written
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 5
- User story 16

## Outcome

`#marco-legal` is now a block inside `#donar-wompi`, not a section. To keep backgrounds alternating, `#done-aqui` became cream, `#donar-wompi` white, and the donate card cream.
