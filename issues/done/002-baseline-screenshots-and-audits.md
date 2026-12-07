## Parent PRD

`issues/prd.md`

## What to build

Record the state of the current page before any design change, so later phases can be compared
against it: screenshots of the whole page at 390, 768 and 1280 px, Lighthouse (mobile) and axe
results, and the structural check from `CLAUDE.md`. Screenshots and reports stay outside the
repository; the scores and the problems found are written into `issues/baseline.md`.

Type: AFK

## Acceptance criteria

- [x] Screenshots of `index.html` at 390, 768 and 1280 px were taken and looked at (390 px
      through an `<iframe width="390">` scratch page)
- [x] Lighthouse mobile scores (performance, accessibility, best practices, SEO) are recorded
- [x] axe violations are recorded
- [x] The structural check result is recorded
- [x] `issues/baseline.md` lists the scores and every visual problem seen in the screenshots,
      each with the phase of the PRD that fixes it
- [x] Nothing was added to the repository except `issues/baseline.md`

## Blocked by

None - can start immediately

## User stories addressed

- User story 23
