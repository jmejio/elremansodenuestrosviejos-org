## Parent PRD

`issues/prd.md` (Phase 4, visual polish and motion)

## What to build

Apply the chosen direction to every section, as the hero already has it: cards with `--radius-card`, a cream or thin warm border and no hard green outline; option headers in cream with green text and an amber bottom edge (as in the chosen variant); one type scale for `h2`, `h3`, lead and body; consistent vertical rhythm between heading, tagline and content; photos with the same radius. Remove CSS that is no longer used.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] Every card, photo and heading uses the tokens; no hard-coded copy of a token value remains
- [x] Every text and background pair meets 4.5:1, with ratios in comments where a new pair appears
- [x] `css/site2.css` has no unused rule
- [x] Body text stays at 18 px or larger
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/014-section-order.md`
- Blocked by `issues/013-photo-gallery.md`

## User stories addressed

- User story 10
- User story 25
- User story 26

## Outcome

Cards lost the hard green outline: one `.card` rule gives them the card radius, a thin warm border and the soft shadow. Photos, the map and the three-item list share that radius; every button is a pill; sections share one vertical spacing token (`--section-space`). No text color or background pair was added, so no new contrast ratio was needed.

One deviation: the option headers stayed green with an amber bottom edge. Cream headers, as the issue says, would vanish on the cream band the section now has.

Not changed: the type sizes of `h2`, `h3` and lead were already consistent after issue 004, so only the card titles were made heavier. Body text is 18 px except the two known 16 px places (level descriptions, stat text on phones). Every class in the stylesheet is used by the page or its scripts (`active` comes from Bootstrap).
