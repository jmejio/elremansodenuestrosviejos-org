## Parent PRD

`issues/prd.md` (Phase 2, donation path)

## What to build

The Wompi link id (`REEMPLAZAR-ID`) and the WhatsApp number (`REEMPLAZAR-CELULAR`) are not defined, so eight links go nowhere. Make the page safe to publish in that state with one small script: while a link's `href` still contains `REEMPLAZAR-`, WhatsApp buttons fall back to the foundation's real contact (`tel:+573136525841`, already on the page) and donate buttons scroll to `#contactenos`; the floating WhatsApp button is hidden. Keep the HTML comments that explain how to set the real values, and make the fallback disappear by itself once the placeholders are replaced.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] No visible link leads to a URL that contains `REEMPLAZAR-`
- [x] Replacing the two placeholders in the HTML is still the only step needed to turn the real links on
- [x] The fallback is explained in an HTML comment and in `CLAUDE.md`
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 2

## Outcome

All placeholder links go to `#contactenos`, including the WhatsApp buttons (the issue first said `tel:`, which does little on a computer). The floating WhatsApp button is hidden. With JavaScript off the links are still dead: the first criterion holds only with scripts on.
