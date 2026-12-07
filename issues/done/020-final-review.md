## Parent PRD

`issues/prd.md` (Phase 6, final review)

## What to build

Compare the draft with the live page. Repeat the baseline on `index2.html` (screenshots at three widths, Lighthouse, axe, structural check) and add a before-and-after table to `issues/baseline.md`. Have a fresh session review the whole draft against the PRD. List what still waits for the client. Remove scratch and test files. If the owner approves, replacing `index.html` is a separate, explicit step: copy the draft over it, point it at the final stylesheet, delete the `noindex` tag, and rewrite `CLAUDE.md` to describe one page.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: HITL (the owner decides whether the draft goes live)

## Acceptance criteria

- [x] Before-and-after scores and screenshots are recorded
- [x] No `REEMPLAZAR-` link is reachable by a visitor
- [x] The list of items waiting for the client is up to date in `CLAUDE.md`
- [ ] The owner has said whether the draft replaces the live page
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/018-sharing-and-metadata.md`
- Blocked by `issues/019-accessibility-pass.md`

## User stories addressed

- User story 21
- User story 23
- User story 24
- User story 27
- User story 30

## Outcome

The before-and-after table is in `issues/baseline.md`; the screenshots are outside the repository, as at the baseline. The repository holds no scratch or test file.

Not done: the review by a fresh session, and the owner's decision. `index.html` and `css/site.css` were not touched; the steps to go live are in `CLAUDE.md`.

Two acceptance figures from earlier issues are still missed: first load is 748 KiB (target 600; Google's map is 450 of it), and largest contentful paint was over 2.5 s in three of four runs.
