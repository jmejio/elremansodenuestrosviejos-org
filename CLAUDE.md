# CLAUDE.md

## Project

Static one-page website for **El Remanso de Nuestros Viejos**, a Colombian non-profit (Marinilla, Antioquia) that runs a home for older adults. No backend, no build step, no framework. It may be maintained later by someone else, so keep it simple: plain Bootstrap 5.3 classes, green, cream and one amber accent.

- Files: [index.html](index.html), [css/site.css](css/site.css), `assets/images/` (photos `imageN.jpg`, logo, and light copies in `assets/images/web/`).
- Preview: open `index.html` in a browser (needs internet, Bootstrap loads from the jsDelivr CDN). There is no package manifest, linter or test suite.
- Bootstrap is linked from jsDelivr, pinned to `5.3.3`, on purpose: do not vendor it. The two Bootstrap links carry `integrity` and `crossorigin`; if the version changes, the hashes must change too or Bootstrap will not load.

## History

The page was redesigned on 2026-12-07 (direction "B: ámbar y crema", chosen by the owner). The redesign was built in `index2.html` and `css/site2.css` and copied over `index.html` and `css/site.css` the same day, at the owner's request. The plan is `issues/prd.md`, the twenty finished issues are in `issues/done/`, and the before-and-after measurements are in `issues/baseline.md`.

- `index2.html` and `css/site2.css` are leftover copies of the draft. Nothing links to them. `index2.html` still has `noindex`. Do not edit them; they can be deleted once the owner no longer wants them for comparison.
- The page before the redesign is in git history (commit `a7c6d6b`).
- The site is served from the repository (the domain is in `CNAME`), so a change reaches visitors only when it is committed and pushed. Read "Before publishing" below first.

## Before publishing

These were open when the redesign replaced the old page. The first one can harm a stranger; fix it before pushing.

- **WhatsApp number.** The three option buttons and the floating button point to `573001234567`. It is the example number from an HTML comment, set at the owner's request for testing. It is not the foundation's number and may belong to a stranger. Replace it in those four links with the real number. The hidden "Celular / WhatsApp" line in the footer still has `REEMPLAZAR-CELULAR`.
- **Wompi payment link id.** The five donate links still have `REEMPLAZAR-ID`; until it is replaced, a script sends every donate button to the contact block.
- **Consent to show faces:** `People.jpg` and `image4.jpg` (hero, the same photo), image21 (photo viewer and `share.jpg`), image2 (photo viewer), image5 (history).
- **Option portraits** (`web/opcion-a/b/c.jpg`, cut from the old poster's strip, image22b) look like stock photography: source and licence are unknown, so the client should confirm they may be used.

## Waiting for the client

Nothing here can be decided in the code.

- 70 residents (hero, stats) or capacity for 50 (history).
- Whether 310 444 90 58, from the old poster, is a current number.
- Headings in sentence case instead of capitals.
- Wording written here, not by the client: the endings of the Plan Padrino messages ("como Padrino Amor ($50.000 COP al mes)", "con un Aporte Libre"), the option B button "Quiero Apoyar un Proyecto" and the B and C messages, and the labels "Leer nuestra historia" and "Ver más fotos".
- The RUT PDF for the hidden "Ver RUT (PDF)" button: save it as `assets/docs/rut.pdf` and delete `hidden` (see the HTML comment). It shows the legal representative's personal data, so check with the client before publishing it.
- A sharper original of `People.jpg` (it is only 1000 px wide and looks soft on wide screens).
- Optional, asked for in the plan: one or two short testimonials, and whether donors get a tax certificate.

**Waiting for the owner:** approval of the section order and of the photo list in `#nuestra-sede`, and whether the map should load only after a tap (the only way to bring first load under 600 KiB).

**Not tested:** a real phone, a real screen reader, and the share card (it needs the public address).

## Content

- `index.html` is the source of truth for the Spanish copy, and the client considers it complete. Do not rewrite, translate or invent copy; restructure and style it.
- This is a real charity: NIT, phone numbers, address and benefactor names are factual, so copy them exactly. The `mailto:` and `tel:` links must match the visible text. Preserve the user's IDE edits to the contact lines.
- Text quirks left as written: "Bienvenido!" without ¡, "Gerontólog@s", "1.988", and in the founder's quote "esta" without accent and the capital "Y" after the comma.
- Headings are in sentence case ("Cómo ayudar: sé parte del Remanso"); the words are the client's, only the case changed.
- Everything the visitor reads is in Spanish; code, file names and comments are in English.

## Structure

- `<html lang="es">`, one `<h1>`, a `<header>` with the navbar, `<main id="contenido">` with six `<section>`s and `<footer id="contactenos">`. In page order, with their backgrounds: `bienvenido` (photo), `cifras` (white), `quienes-somos` (cream), `nuestra-sede` (white), `done-aqui` (cream), `donar-wompi` (white), footer (cream). No two neighbors share a background; re-check if a section is added or removed. Each section has an `<h2>` except `bienvenido` (it holds the `<h1>`).
- **Navbar.** Links follow page order with labels the client specified, which differ from the section headings: Inicio (`#bienvenido`), Quiénes Somos, Nuestra Sede, Espirales de vida (`#aldea-da-vida`, a block inside `#quienes-somos`), Cómo Ayudar (Plan Padrino) (`#done-aqui`), Contacto (`#contactenos`). There are no Historia, Benefactores or Marco Legal links on purpose. The navbar must stay light because the logo has dark text. It has `.btn-wompi` "Donar Ahora" buttons in two copies: one in the top row (`d-none d-md-inline-flex`) and one inside `#menu` (`d-md-none`). From `lg` the navbar is two rows: brand, quote and donate button on top, the links centered below.
- **Quote.** "«Dignidad, amor y compañía…»" exists in two copies: from `lg` it is `.navbar-quote` in the navbar's top row; below `lg` it is a green strip above the sticky `<header>`, wrapped in `<aside class="d-lg-none" aria-label="Lema de la fundación">`, outside the header on purpose so it scrolls away.
- **Hero (`#bienvenido`).** White text aligned left: "Bienvenido!" as a small spaced line (capitals by CSS), the `<h1>`, the subtitle, the buttons and the line "Entidad sin ánimo de lucro · NIT 800.056.695-1"; the photo is in `<div class="hero-bg">` after the text. The photo is `assets/images/People.jpg`, supplied by the owner (image4 mirrored, so the people by the fountain sit in the right third); its light copies are `web/People-480/800/1000.webp`. Below `md` the owner asked for `assets/images/image4.jpg` itself (not mirrored: people on the left, garden chairs on the right; copies `web/image4-480/800/1000.webp`). The `<picture>` switches with `<source media="(max-width: 767.98px)">`; both files are 1000 by 600.
  - The photo is the background at every width; the owner asked to keep it on small screens. Below `md` the text is as wide as the screen, so the whole photo has an even black shade (62% to 50%). The owner asked for the cut to start at the photo's left edge (`object-position: 0 50%`), not at its centre, so the fountain, flowers and people show there, with the text over them. From `md` the text is on the left (`.hero-text` 24rem, 27rem from `lg`, 30rem from `xl`) with a soft black shade under it (65% at the edge, gone before the people).
  - The owner rejected a green fade, a shade that starts fully opaque and a zoomed photo: keep the shade black and light, and the photo unzoomed (`object-position: 78% 55%` keeps the people in the cut).
  - The hero must fit the owner's laptop (about 1536 by 696 CSS pixels, header included) with the button in view: from `lg` its height is `min(100vh - 11rem, 40rem)`, its padding and headline size follow the screen's height, and the text is centred vertically. Test that size after any hero change (`--window-size=1536,696`), and re-check that the words do not lie over the people.
  - Buttons: the hero's own action is the white "Conocer Nuestra Sede" (`btn-light`). The amber "Ser Padrino / Donar" is `d-md-none`: the owner does not want a second amber button where the header's "Donar Ahora" is in view.
  - Only this photo loads eagerly, with two `<link rel="preload">` in the head (one per photo, each with the same `media` as its `<source>`) whose `imagesrcset` and `imagesizes` must equal the hero's WebP `<source>`s. White text over a photo cannot be measured by axe; the shade was judged by eye.
- **`#cifras`** is a white band with a green `<h2>` and four flat cream cards (`bg-primary-subtle`, no border, no shadow). Two cards per row on phones, four from `lg`. `.stat-value` gives the big line the same height in all four cards, so "Entorno Campestre" (`.stat-words`, the client's wording) lines up with the numbers. It has no navbar link.
- **`#quienes-somos`** holds, in order: the `<h2>`, a tagline, two paragraphs beside the aerial photo (image18); the history; three cards; the founder's panel.
  - **Historia** is a native `<details class="history-details">`: the four original paragraphs, word for word, and image5. The summary "Leer nuestra historia" is the only label added.
  - **Cards.** Misión, Visión and Filosofía each have an icon in a cream circle on the left (`.card-icon`, `aria-hidden`) with the title and text in a `<div>` on its right (the owner asked for the icon beside the text). Because of that they sit side by side only from `lg`. The icons are Tabler Icons 3.56 (`home-heart`, `old`, `heart-handshake`; MIT licence), copied as `<symbol>`s (`#icono-hogar`, `#icono-mayor`, `#icono-cuidado`). The owner rejected icons drawn by hand: take new icons from Tabler's outline set.
  - **Founder's panel**, last: `<div id="aldea-da-vida" class="founder-panel bg-white">`, a white panel with the card border, radius and shadow. It is white because the portrait file (image22a) has a white background, which would show as a box on cream. It holds the old poster's message as one italic quotation in « » marks, a single `<p>` in a `<blockquote class="founder-quote">` (amber line on the left; the owner asked for one quotation, not two styled sentences, and no donate button under it), with the portrait on the left from `md` and below the text on phones. The id stays so the "Espirales de vida" links jump there. The poster's phone numbers are not on the page; the footer has the current ones.
  - The older `ubicacion`, Misión / Visión / Objeto Social and `benefactores` sections were removed by the user; do not bring them back.
- **`#nuestra-sede`** shows one photo, not a carousel or a grid (the owner found a grid too busy). `.sede-grid` (CSS grid) holds three blocks: the text with the three-item list (`.feature-list`), the photo list, and the small map (`#mapa`) with its two buttons, "Abrir en Google Maps" and "Abrir en Waze". Below `lg` they stack in that order; from `lg` the text and the map share the left half and the photo fills the right half.
  - `<ul id="fotos-sede">` lists eight photos (image1, 2, 21, 15, 14, 6, 19, 11) but CSS shows only the first, the cover, with a "Ver más fotos" label at its top and at its bottom (the owner asked for both; the top copy is `aria-hidden`). Each `<li>` holds a `<button class="photo-thumb">`; pressing the cover opens `<dialog id="visor-fotos">` with previous, next and close buttons, a "3 de 8" counter and the `alt` as caption; arrow keys change photo, Escape or a tap outside closes. The script reads everything from the list, so to add, remove or reorder photos edit only the `<ul>`; the first `<li>` is the cover.
  - The map is a plain lazy-loaded Google Maps `<iframe>` in Spanish (`!1ses!2sco`, twice in the URL), small and secondary on purpose. Its buttons are 44 px tall (`.sede-map .btn`).
- **`#done-aqui`**: three options as three equal cards side by side from `lg` (`row-cols-lg-3`), because the owner wants visitors to compare them; do not give one its own row. They stack below `lg`. The green headers (`.option-header`, 4 px amber bottom edge) share a minimum height and have a round portrait on the left of the title (`.option-photo`, 4.5rem; the owner asked for low headers with the photo beside the title). Each option ends with a green WhatsApp button.
  - The four Plan Padrino levels are all visible at once, as a single choice: four rows in `<fieldset class="level-list">`, each the `<label class="level-row">` of a radio button (`name="nivel-padrino"`) drawn as a round green check mark. "Padrino Amor" ($50.000) is picked to start with; move `checked` to change that. A script puts the picked level's `data-mensaje` into the href of `#boton-padrino`. The owner and client settled on this after trying link cards, a `<select>` and link rows: do not collapse the levels or turn the rows back into links. The description text is 1rem (16 px), the one place below the 18 px base.
  - The hidden SVG at the top of this section holds every icon `<symbol>`: `#icono-whatsapp`, `#icono-corazon` (red through `.icon-heart`) and the three card icons.
  - The slim "Cómo ayudar" strip of three link tiles was deleted at the owner's request. Do not bring it back.
- **`#donar-wompi`** holds the donate card (cream, `col-lg-6`) and beside it `<div id="marco-legal">` with the "Transparencia y marco jurídico" `<h2>`, the `<dl>` and the hidden RUT button. The donate button is a plain link to a Wompi payment link (`https://checkout.wompi.co/l/<id>`, open amount, multiple use); the steps to turn it on are in the HTML comment above it. Do not swap it for the Wompi widget or web checkout form: those need a signature computed with a secret on a server, which this site does not have. Do not put `hidden` or `d-*` on this section.
- **Footer**: three columns from `lg`: logo, contact, and a `<nav aria-label="Pie de página">` with the navbar's links (same labels and order, without "Contacto") above a "Donar Ahora" button. The contact block has the `<h2>` "Ven a visitarnos o ponte en contacto con nosotros" and client copy: address (Google Maps link), "Atención al Donante:", cell, landline "(604) 562 49 69" (`tel:+576045624969`), email and visiting hours. The "Celular / WhatsApp" line is `hidden` until the number exists; "Celular: 313 652 5841" stays visible. `.footer-legal` has extra bottom padding on phones so the donate bar never covers the last line.
- **Fixed actions.** `<aside class="fixed-actions" aria-label="Acciones rápidas">`, just before the scripts, holds the donate bar and the floating WhatsApp button. The donate bar (`.donate-bar`) shows only below `md`, where the header has no donate button; it is hidden with `visibility`, never with `hidden` or `d-*`. The WhatsApp button is always visible at the bottom right (the owner asked for that); while the bar shows, it sits inside the bar's right end.
- **Placeholders.** `REEMPLAZAR-ID` is in five donate links (navbar twice, `#donar-wompi`, footer, donate bar). While a link's `href` contains `REEMPLAZAR-`, a script sends it to `#contactenos` and removes `target`. It stops by itself once the real values are written in the HTML. With JavaScript off the placeholder links are dead.

## Scripts (bottom of `index.html`)

- **Position.** One `IntersectionObserver` watches `#bienvenido` and `#donar-wompi` and sets two classes; the CSS decides what they do. Do not add scroll listeners for this.
  - `header-compact` on `<html>` once the hero has scrolled away. From `xl` the header becomes one row of about 68 px: logo, the six links, "Donar Ahora" without the Wompi logo. Between `lg` and `xl` it stays in two rows. The header is sticky, so the script gives the lost height back as a margin (`--header-gap`) and the page does not jump.
  - `bar-on` on the `<aside class="fixed-actions">` when the hero is gone, `#donar-wompi` is not on screen and the phone menu is closed.
- **Phone menu.** A script closes it after any link in `#menu` is tapped. Do not replace it with `data-bs-toggle` on the links, because Bootstrap then cancels the jump.
- **Current section.** `<body data-bs-spy="scroll" data-bs-target="#menu">` (Bootstrap scrollspy) adds `active` to the navbar link of the section on screen (green underline); a script adds `aria-current="true"`. `cifras` and `donar-wompi` have no link.
- **Fade-in.** A script adds `reveal` to the `.container` of each section that starts below the screen, then `is-visible` once when it arrives. It does nothing under reduced motion, and with scripts off nothing is hidden. Do not put `reveal` in the HTML by hand.
- No looping animation and no autoplay anywhere (WCAG pause rule).

## Styling

- The theme is in `css/site.css`, which overrides Bootstrap CSS variables and must load after `bootstrap.min.css`. To recolor, edit those variables, not individual elements. Prefer Bootstrap utilities over new custom CSS.
- **Colors.** Green, cream and one amber accent. Cream (`#fbf6ec`) is set through `--bs-primary-bg-subtle`, so every `bg-primary-subtle` section, the footer and the hover states are cream.
- **Accent.** Amber (`--accent: #f5b301`) is for the donate action only: `.btn-donate` and the navbar's `.btn-wompi`. Its text is always dark (`--accent-text`, 9.4:1); white on amber fails contrast. Other buttons, including WhatsApp, stay green.
- **Tokens.** Accent, heading weight, radii, shadows, the warm border (`--border-warm`), the focus outline (`--focus-ring`) and the section spacing (`--section-space`) are variables at the top of `css/site.css`, with contrast ratios in comments. Sections use `.section-pad` (3rem on phones up to 5.5rem). All other spacing stays on Bootstrap's spacer utilities.
- **Type.** One system sans-serif stack (no font download); headings are weight 800.
- **Cards and corners.** `.card` is styled once: `--radius-card`, a thin `--border-warm` border and `--shadow-soft`. Do not put `border-primary` or `shadow-sm` on cards. Photos outside the hero and the map use `.media-rounded`. Every button is a pill.
- **Focus.** Links, buttons and `<summary>` get a 3 px dark green outline on keyboard focus; `.btn`, `.nav-link` and `.navbar-toggler` are named in that rule because Bootstrap removes their outline. The photo viewer's close button and the hero buttons get it in white.
- Colors meet WCAG AA (4.5:1). Re-check contrast if you change one. Bootstrap hard-codes blue for some components; `.btn-primary` and `.btn-outline-primary` are re-colored, so fix any other one before using it.
- The audience is older adults and their families: 18px base font, high contrast, tap targets of about 44 px, phone-first.
- Never use a big gutter such as `g-5` on a `.row` inside a `.container` without a breakpoint (it causes sideways scrolling on phones); use `g-4 g-lg-5`.
- On phones text comes before its photo.
- Links with `target="_blank"` get the hidden words "(se abre en una pestaña nueva)" for screen readers from one CSS rule, so new links need nothing extra.

## Images

- Every `<img>` has Spanish `alt`, `width`/`height` and a relative path. Photos below the fold use `loading="lazy"`.
- **Light copies.** `assets/images/web/` holds WebP copies of the photos the page uses, 480, 800 and 1200 px wide (or the original width when smaller), plus `logo-nav.webp` and `logo-footer.webp`. Each photo is a `<picture>`: a `<source type="image/webp">` with `srcset` and `sizes`, and the original JPEG or PNG as the `<img>` fallback. The copies were made with Pillow (Lanczos resize, WebP quality 68, the logos 85); the script is not in the repository. To add a photo: make the copies with the same names (`imageN-480.webp`...), then copy an existing `<picture>` block.
- No image is repeated on the page. Not used: image3, 7, 8, 9, 10, 12, 13, 16, 17, 20, 23, image22c, `wompi.png`, and the SVGs `nature-tranquility`, `nature-love`, `remanso-care`.
- **Logo.** `assets/images/logo.png` is the client's original: keep it untouched and never on a dark or green background. `favicon-32.png` and `apple-touch-icon.png` show the logo's symbol without the name. Regenerate the copies if the logo changes.
- **Head.** Canonical link and `og:url` are `https://elremansodenuestrosviejos.org/`. Open Graph and Twitter tags repeat the title and description; `assets/images/share.jpg` (1200×630) is cut from image21. The `NGO` JSON-LD block repeats the name, NIT, address, two phones, email and founding year from the page: change both places together.

## Workflow

Work is driven by local markdown files, never GitHub issues: `idea-to-prd` writes `issues/prd.md`, `prd-to-issues` splits it into `issues/NNN-title.md`, `issue-to-implement` builds one issue and moves it to `issues/done/`. Skills are in `.claude/skills/`. Update this file when architecture or commands change.

## Checks

- No HTML validator is installed. A structural check script (tag nesting, one `<h1>`, heading order, `alt` and `width`/`height` on every `<img>`, `title` on the `<iframe>`, `rel="noopener"` on `target="_blank"`, no inline styles) reported 0 problems for `index.html` on 2026-12-07. The script is not kept in the repository. For a full W3C check, paste the page into validator.w3.org/nu.
- Lighthouse and axe results, the commands to repeat them and the list of hand checks are in `issues/baseline.md`. They were measured on the draft before its last layout changes (hero photo, founder's panel moved): axe 0 violations; Lighthouse mobile performance 84 to 94, accessibility 100, best practices 100; first load 748 KiB, of which about 450 KiB is Google's map code. Run them again after the next change.
- Headless Chrome will not render narrower than about 500 px, so test phone widths with an `<iframe width="390">` in a scratch page. `IntersectionObserver` gives wrong first results inside that iframe, so check the donate bar and the compact header in a top-level window.
- This computer has Windows animations off, so Chrome reports `prefers-reduced-motion: reduce` and the fade-in never runs here. To see it, test a scratch copy without the `matchMedia` line.
