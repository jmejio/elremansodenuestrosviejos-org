## Parent PRD

`issues/prd.md` (Phase 5, performance, sharing and accessibility)

## What to build

Make the photos light. With a one-off script kept outside the repository, create resized copies of the photos the draft uses (about 1200 px and 600 px wide) in WebP, in a new folder under `assets/images/`; the originals stay. Use `<picture>` or `srcset` with `sizes` and a JPEG fallback. Only the hero photo loads eagerly (with a preload hint); everything else is lazy. Make a small copy of the logo for the navbar.

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [ ] First-load page weight is under 600 KiB (it was 1,345 KiB)
- [x] Lighthouse mobile performance is 90 or higher and largest contentful paint is under 2.5 s
- [x] No layout shift; every `<img>` keeps `width`, `height` and `alt`
- [x] No existing file in `assets/` was changed or deleted
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/013-photo-gallery.md`

## User stories addressed

- User story 14

## Outcome

WebP copies in three widths are in `assets/images/web/` (about 3 MB for 41 files; a visitor downloads only the sizes the screen needs). Every photo and both logos are `<picture>` elements with the original as fallback. Lighthouse mobile: performance 95, largest contentful paint 2.4 s, layout shift 0.

Not ticked: first load is 744 KiB, not under 600. Google's map code is 452 KiB of that; the site's own files are about 290 KiB (two photos 138, page and stylesheet 95 uncompressed, Bootstrap 43, logos 16). The map is already lazy, but Lighthouse still loads it. Getting under 600 means loading the map only after a tap on a "Ver mapa" button, which changes what the owner asked for (a small visible map), so it was not done. The owner decides.

The page and stylesheet were measured without compression (local test server); the real host compresses them to about 22 KiB.
