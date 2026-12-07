# Baseline of the current page (`index.html`), 2026-12-07

Taken before any design change, to compare with the redesign draft (`index2.html`) at the end.
Screenshots and audit reports are outside the repository; this file keeps the results.

## Scores

| Check | Result |
|---|---|
| Lighthouse 13.7, mobile: performance | 89 |
| Lighthouse: accessibility | 96 |
| Lighthouse: best practices | 100 |
| Lighthouse: SEO | 100 |
| First contentful paint | 2.1 s |
| Largest contentful paint | 3.5 s |
| Total blocking time | 0 ms |
| Layout shift | 0 |
| Page weight on first load | 1,345 KiB |
| axe-core 4.14 | 4 issues (2 rules) |
| Structural check | 0 problems |

The page was served from a local server, so the timings are simulated mobile figures, not field
data. Use them only to compare before and after.

## What the audits flagged

| Problem | Fixed in |
|---|---|
| White text on the poster's orange cells is 2.68:1 (needs 4.5:1), two places | Phase 3 (poster rebuilt) |
| The quote strip above the header and the floating WhatsApp button are outside any landmark | Phase 2 |
| `image1` (1600 px, 316 KB) and `image18` (253 KB) load on first paint although they are below the fold; Lighthouse estimates 626 KiB could be saved by resizing | Phase 5 |
| `logo-sm.png` is 60 KB for a 56 px tall logo | Phase 5 |
| Bootstrap CSS and `site.css` block rendering for about 0.9 s on a slow phone | Phase 5 (preload; accept the rest) |

## What the screenshots showed

Looked at 1280, 768 and 390 px. The phone page is about 11,500 px tall, roughly 14 screens.

| Problem | Width | Fixed in |
|---|---|---|
| No donate button on screen once the menu is closed; the first one reachable by scrolling is about 10,000 px down | 390 | Phase 2 |
| The hero shows a building and no people | all | Phase 2 |
| Hero headline wraps to four lines in a narrow column while the photo takes 7 of 12 columns; the two buttons stack although there is room side by side | 1280 | Phase 4 |
| The header takes about 140 px and stays fixed | 1280 | Phase 2 |
| The four stat cards stack into a tall dark green block, about one full screen | 390 | Phase 3 |
| Quiénes Somos, then the poster, then Historia tell the founder's story three times in a row on the way down | all | Phase 3 |
| The poster's orange and yellow, stock photos and table borders do not match the rest of the page | all | Phase 3 |
| The carousel shows no count and no captions; on a phone it comes after the map | all | Phase 3 |
| In Cómo Ayudar, cards B and C have a large empty area above their buttons because card A is much longer | 1280 | Phase 2 |
| On a phone, Cómo Ayudar is about 3,000 px of cards before the donate card | 390 | Phase 2, 3 |
| Every heading has the same color, weight and underline; capitals for most, "Historia" in lower case | all | Phase 1, 4 |
| Cloud and heart background shapes sit behind body text in Historia and the footer | all | Phase 4 |
| The footer has no donate button and no menu | all | Phase 3 |

The map did not load in the headless screenshots, so it was not judged. Its interface language is
English (set by `!1sen!2sus` in the embed URL); Phase 5 changes it to Spanish.

## Not changed by the draft copy

`index2.html` with `css/site2.css` was compared pixel by pixel with `index.html` at the three
widths after the unused CSS rules were removed: identical.

## How to repeat

1. Serve the folder: `python -m http.server 8765 --bind 127.0.0.1`
2. Screenshots: headless Chrome with `--screenshot` and a tall `--window-size`. For 390 px, load
   a scratch page that holds `<iframe src="http://127.0.0.1:8765/index2.html" width="390">`,
   because headless Chrome will not render narrower than about 500 px.
3. Lighthouse: `npx lighthouse http://127.0.0.1:8765/index2.html --output=json`
4. axe: `npx @axe-core/cli http://127.0.0.1:8765/index2.html`. If it reports a ChromeDriver
   version mismatch, install the matching driver with
   `npx @puppeteer/browsers install chromedriver@<Chrome major version>` and pass it with
   `--chromedriver-path`.

# After the redesign (`index2.html`), 2026-12-07

## Before and after

| Check | Live page | Draft |
|---|---|---|
| Lighthouse mobile: performance | 89 (one run) | 84, 90, 93, 94 (four runs; median 93) |
| Lighthouse: accessibility | 96 | 100 |
| Lighthouse: best practices | 100 | 100 |
| Lighthouse: SEO | 100 | 66, only because the draft has `noindex` |
| First contentful paint | 2.1 s | 2.5 to 3.4 s |
| Largest contentful paint | 3.5 s | 2.5 to 3.4 s (median 2.6 s) |
| Total blocking time | 0 ms | 0 to 50 ms |
| Layout shift | 0 | 0 |
| Page weight on first load | 1,345 KiB | 748 KiB (about 450 KiB is Google's map) |
| axe-core 4.14 | 4 issues (2 rules) | 0 |
| Structural check | 0 problems | 0 problems |
| Height of the page on a phone (390 px) | about 11,500 px | about 10,100 px |
| First donate button on a phone | about 10,000 px down, or inside the menu | in the first screen, then a fixed bar |

The speed figures move a lot from run to run on this computer (performance 84 to 95 across five
runs), so read them as "about the same or a little better", not as an exact gain. First contentful
paint is later than before because the hero photo no longer competes with the text: both now
appear together. The draft's score is held back by Bootstrap's stylesheet, which the browser must
fetch from the CDN before it draws anything.

Every row of "What the audits flagged" and "What the screenshots showed" above was addressed,
except the render-blocking stylesheet, which was accepted.

## Accessibility: what was checked, and how

Checked by a real browser driven by a script (Chrome 158, real key presses):

- Tab from the top of the page to the end at 1280 px: 35 stops, the same number as the visible
  links and controls, in reading order (skip link, header, hero, ways to help, history, photo,
  map, quote, three options, donate, contact, footer menu). Every stop was on screen and had a
  focus outline at least 2 px wide. The map is Google's and draws its own focus.
- "Leer nuestra historia" opens with Enter.
- The Plan Padrino levels are one tab stop; the arrow keys change the level.
- The cover photo opens the viewer with Enter; focus moves inside; the arrow keys change the
  photo; Tab stays on the viewer's three buttons; Escape closes and focus returns to the photo.
- The phone menu opens with Enter at 320 px and reports `aria-expanded="true"`.
- At 320 px, 390 px and 640 px (the same as 200% zoom on a 1280 px screen): no sideways scrolling
  and no element wider than the screen.
- Tap targets at those widths: all at least 44 px except the text links in the contact block and
  the footer menu, which are 43 px tall.
- No link with `REEMPLAZAR-` can be reached: the two that remain in the page are hidden.

Checked by reading the page and the screenshots:

- One `<h1>`; headings go down one level at a time; each section has a heading or a label.
- Landmarks: two labelled asides, header with the main navigation, main, footer with its own
  navigation.
- Every photo has a Spanish `alt` that describes it; decorative icons are hidden from screen
  readers.
- Text below 18 px: the quote strip, the line under the hero buttons, the "Opción A" labels and
  the copyright line (15.75 px), and the level descriptions, stat text and map buttons (16 px).
- The full page at 320 px, 390 px, 768 px and 1280 px was looked at.

Not checked: a real screen reader, a real phone, Windows high-contrast mode, and browsers other
than Chrome. axe finds only part of the problems a person would.

## Review by a second session

Not done. The plan asks for a fresh session to review the whole draft against `issues/prd.md`
before it goes live.
