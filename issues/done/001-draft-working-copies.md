## Parent PRD

`issues/prd.md`

## What to build

Create the redesign draft as a separate page so the current page stays untouched: `index2.html`
as a copy of `index.html`, linked to its own stylesheet `css/site2.css` (a copy of
`css/site.css`). Mark the draft `noindex`. Remove the CSS rules that no element uses, in the
draft stylesheet only.

Type: AFK

## Acceptance criteria

- [x] `index2.html` exists and differs from `index.html` only in the `noindex` tag (with its
      comment) and the stylesheet link
- [x] `css/site2.css` exists and no longer has the `.story-grid*`, `.section-subtitle` or
      `.carousel-indicators` rules
- [x] `index.html` and `css/site.css` are unchanged (`git diff` shows nothing for them)
- [x] The draft renders the same as the current page at 390, 768 and 1280 px

## Blocked by

None - can start immediately

## User stories addressed

- User story 21
- User story 28
