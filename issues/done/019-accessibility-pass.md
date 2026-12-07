## Parent PRD

`issues/prd.md` (Phase 5, performance, sharing and accessibility)

## What to build

A full accessibility pass on the finished draft: keyboard walk-through of every control, reading order and landmarks, heading outline, `alt` text of every photo, contrast of every color pair, tap targets of about 44 px with space between them, 200% zoom and 320 px width without loss of content, links that open a new tab say so to screen readers. Fix what is found.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [x] axe reports 0 violations and Lighthouse accessibility is 100
- [x] Every interactive element is reachable and operable by keyboard in a logical order
- [x] At 320 px and at 200% zoom nothing is cut off or overlaps
- [x] A list of what was checked by hand is added to `issues/baseline.md`
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/016-motion-and-states.md`

## User stories addressed

- User story 10
- User story 11
- User story 12
- User story 13

## Outcome

The pass found little, because earlier issues had fixed the landmarks, contrast and focus. Fixed here: the two map buttons (39 px tall, 14 px text) are now 44 px and 16 px; links that open a new tab announce it to screen readers; long words in the stat cards break at a syllable.

The keyboard walk-through was done by a script pressing real keys in Chrome, not by a person; the list is in `issues/baseline.md`. Left as they are: text links in the contact block and footer menu are 43 px tall, one pixel under the target. Not checked: a real screen reader and a real phone.
