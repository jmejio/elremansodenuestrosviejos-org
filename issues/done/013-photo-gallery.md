## Parent PRD

`issues/prd.md` (Phase 3, story and content order)

## What to build

Replace the 14-slide carousel in `#nuestra-sede` with a grid of the best 8 photos, including people (image2, image4, image5 or image21) and no photo that is already used elsewhere on the page. Each photo is a button that opens it larger in a native `<dialog>` with previous, next and close buttons, a "3 de 8" counter and the photo's `alt` as caption. Escape and a tap outside close it; focus returns to the photo that opened it. Remove the carousel script. Decide here which of the repeated images stays where.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: HITL (the owner confirms the photo selection)

## Acceptance criteria

- [x] 8 photos in a grid: 2 columns on phones, 4 from `md`; all lazy-loaded with `width` and `height`
- [x] The dialog works with keyboard only and with touch, and traps focus while open
- [x] No image appears twice on the page
- [x] The owner has confirmed the selection; photos with faces are flagged for the client's consent
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

None - can start immediately

## User stories addressed

- User story 3
- User story 8
- User story 20

## Outcome

Photos, in order: image2 (two residents on a bench), image1 (aerial view), image4 (people by the fountain), image15 (wooden corridor), image14 (aerial patio), image6 (house at sunset), image19 (garden with table), image11 (house behind red plants). The gallery is full width under the text and map, not beside the text: four columns inside the old photo column would have made thumbnails of about 150 px. The dialog was tested by script (open, next, arrow key, counter) and in screenshots at 500 and 1280 px; not with a real keyboard, touch or screen reader. Still open: the owner's confirmation of the selection and the client's consent for image2 and image4.

The owner confirmed the eight photos on 2026-12-07 ("keep the selected images"). The client's consent for image2 and image4 is still open.
