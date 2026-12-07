## Parent PRD

`issues/prd.md` (Phase 4, visual polish and motion)

## What to build

Calm motion and clear states. Sections fade in once as they enter the screen (`IntersectionObserver`, about 400 ms, content visible if scripts fail, off under `prefers-reduced-motion`). The navbar highlights the current section with Bootstrap scrollspy. Cards and buttons get hover and focus states; every focusable element has a visible focus ring with 3:1 contrast on cream, white and dark green. Replace the emoji heart with an inline SVG `<symbol>` so it looks the same on every device.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] With JavaScript off, all content is visible
- [x] With reduced motion on, nothing moves
- [x] Nothing animates in a loop or for longer than 5 s
- [ ] Tabbing through the page shows a visible focus ring on every stop
- [x] The current section's navbar link is marked visually and with `aria-current`
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/015-visual-polish.md`

## User stories addressed

- User story 12
- User story 13
- User story 18

## Outcome

Added the fade-in (0.4 s, once per section), the scrollspy underline with `aria-current`, a 3 px dark green focus outline, and the SVG heart in place of the emoji.

How it was checked: the menu marking was read from the page at three scroll positions in a real window. The fade-in was tested in a scratch copy, because this computer reports reduced motion and the real page correctly skips it. "JavaScript off" holds by construction: only the script adds the class that hides a section. The focus outline was checked in screenshots on a green button, the amber button and a menu link.

Not ticked: nobody has tabbed through the whole page with a keyboard yet; that belongs to issue 019. Cards got no hover effect on purpose, because they are not clickable; the clickable tiles, photos and buttons already had one. No focusable element sits on dark green, so that case of the 3:1 rule does not occur.
