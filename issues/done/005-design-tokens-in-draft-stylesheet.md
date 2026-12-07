## Parent PRD

`issues/prd.md`

## What to build

Record the chosen direction as CSS variables at the top of `css/site2.css` (accent color and its
hover and active shades, heading font, body font, spacing scale, radius, shadow), each with a
comment giving its contrast ratio where it carries text. Apply them to the hero of `index2.html`
as the first real use, so the tokens are proven on the page and not only declared.

After this issue, split phases 2 to 6 of the PRD into issue files.

Type: AFK

## Acceptance criteria

- [x] The tokens are declared once, at the top of `css/site2.css`, and nothing else in the file
      hard-codes the same values
- [x] The hero of `index2.html` matches the chosen variant at 390, 768 and 1280 px
- [x] Every text and background pair meets WCAG AA (4.5:1), with the ratios in comments
- [x] `index.html` and `css/site.css` are unchanged
- [x] `CLAUDE.md` describes the tokens and the new accent color rule
- [x] Phases 2 to 6 are split into issue files

## Blocked by

- Blocked by `issues/001-draft-working-copies.md`
- Blocked by `issues/004-design-direction-variants.md`

## User stories addressed

- User story 22
- User story 26

## Outcome

Spacing has no token: it stays on Bootstrap spacer utilities. Besides the hero, the tokens were applied to the three donate buttons, the section heading underline and the donate card, and all section headings were put in sentence case.
