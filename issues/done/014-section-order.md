## Parent PRD

`issues/prd.md` (Phase 3, story and content order)

## What to build

Put the sections in the order of the PRD: hero, cifras, a short "cómo ayudar" teaser (three links to the three options, reusing their titles), quiénes somos, nuestra sede, the founder's message, cómo ayudar in full, donar with transparencia, contacto. Make the fourth stat card consistent with the other three (it has words where the others have a number; restyle, do not rewrite). On phones show the stats two per row so the dark band is not a full screen tall. Add the donate button and the menu links to the footer. Re-check that backgrounds alternate and that the navbar links follow page order.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: HITL (the owner approves the order)

## Acceptance criteria

- [ ] The owner approved the order from a full-page screenshot
- [x] On a phone, a way to help is visible within the first three screens
- [x] No two neighboring sections share a background
- [x] Navbar and footer links follow page order and every anchor lands correctly
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/011-merge-historia.md`
- Blocked by `issues/012-rebuild-poster.md`
- Blocked by `issues/010-transparency-beside-donate.md`

## User stories addressed

- User story 1
- User story 7
- User story 18

## Outcome

The sections were already in the PRD order after issues 010 to 012, so nothing was moved. Added: the "ways to help" strip after the stats (`#formas-de-ayudar`), ids on the three option cards, the footer menu and donate button. The fourth stat card was restyled, not reworded. Stats are two per row on phones. The phone page is about 10,300 px tall (it was about 11,500 at the baseline). The footer donate button, like the others, goes to the contact section while the Wompi id is missing, so there it does nothing visible. Still open: the owner's approval of the order.
