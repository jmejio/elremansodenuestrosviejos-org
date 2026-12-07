## Parent PRD

`issues/prd.md` (Phase 5, performance, sharing and accessibility)

## What to build

Make the link look right when shared, and tidy the head. Add Open Graph and Twitter card tags with a 1200×630 share image made from a site photo, a canonical URL (`https://elremansodenuestrosviejos.org/`), and `NGO` structured data in JSON-LD built only from data already on the page (name, NIT, address, phones, email). Add a 32 px favicon and a 180 px touch icon made from `logo.png`. Add `integrity` and `crossorigin` to the two Bootstrap CDN links. Set the map embed to Spanish (`!1ses!2sco`).

All changes go in `index2.html` and `css/site2.css`. Do not edit `index.html` or `css/site.css`.
Use the design tokens at the top of `css/site2.css`; the amber accent is for the donate action only.

Type: AFK

## Acceptance criteria

- [ ] The share tags validate (check with a card preview tool or by sharing the URL after deploy)
- [x] The JSON-LD parses and holds no data that is not on the page
- [x] The page still works with the `integrity` hashes (Bootstrap loads, menu opens)
- [x] The map shows its controls in Spanish
- [x] Screenshots at 390, 768 and 1280 px were taken and looked at; no sideways scrolling at 390 px
- [x] The structural check reports 0 problems and client copy is unchanged
- [x] `CLAUDE.md` ("Redesign draft" section) describes the change

## Blocked by

- Blocked by `issues/017-image-delivery.md`

## User stories addressed

- User story 9
- User story 15

## Outcome

Added the canonical link, Open Graph and Twitter tags, the share image, the `NGO` JSON-LD block, a 32 px favicon, a 180 px touch icon, the two `integrity` hashes (computed from the files jsDelivr serves; they equal the ones Bootstrap publishes) and the Spanish map setting.

Checked: the JSON-LD parses; with the hashes Bootstrap loads, the phone menu opens and the photo viewer works; the map button reads "Abrir en Maps". The only value in the JSON-LD not written literally on the page is the country code "CO".

Not ticked: the share card cannot be tested until the page is on the public address, because the preview tools fetch the image from there. Test it by sending the link on WhatsApp after the draft goes live. The share image shows the visiting family from the hero photo, so it needs the same consent.
