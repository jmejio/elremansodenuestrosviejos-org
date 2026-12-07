# CLAUDE.md

## Project

Static one-page website for **El Remanso de Nuestros Viejos**, a Colombian non-profit (Marinilla, Antioquia) that runs a home for older adults. No backend, no build step, no framework. It may be maintained later by someone else, so keep it simple: plain Bootstrap 5.3 classes, green and white.

- Files: [index.html](index.html), [css/site.css](css/site.css), `assets/images/` (photos `imageN.jpg`, logo).
- Preview: open `index.html` in a browser (needs internet, Bootstrap loads from the jsDelivr CDN). There is no package manifest, linter or test suite.
- Bootstrap is linked from jsDelivr, pinned to `5.3.3`, on purpose: do not vendor it.

## Content

- `index.html` is the source of truth for the Spanish copy, and the client considers it complete. Do not rewrite, translate or invent copy; restructure and style it.
- This is a real charity: NIT, phone numbers, address and benefactor names are factual, so copy them exactly. The `mailto:` and `tel:` links must match the visible text. Preserve the user's IDE edits to the contact lines.
- Text quirks left as written: "Bienvenido!" without ¡, "Gerontólog@s", "1.988".
- Everything the visitor reads is in Spanish; code, file names and comments are in English.

## Structure to preserve

- `<html lang="es">`, one `<h1>`, a `<header>` with the navbar, `<main id="contenido">` with ten `<section>`s (`bienvenido`, `ubicacion`, `quienes-somos`, `vision`, `objeto-social`, `nuestra-sede`, `historia`, `done-aqui`, `benefactores`, `marco-legal`) and `<footer id="contactenos">`. Each section has an `<h2>` except `ubicacion` (it has `aria-label`, no navbar link) and `vision` / `objeto-social`. Those two are Quienes Somos split into their own background bands: their titles are `<h3>` (with `aria-labelledby`), and only `quienes-somos` (Misión, plus the "Quienes Somos" `<h2>`) has a navbar link. Their photos go on the right / left / right (Misión, Visión with `flex-md-row-reverse`, Objeto Social).
- The footer's top tier is the logo and Contáctenos. The map (`#mapa`) was moved by the user into `#nuestra-sede`, inside the text column, under the three-item list (on phones it comes before the carousel). The user wants it small and secondary: a plain lazy-loaded Google Maps `<iframe>` inside `.ratio.map-frame` (2:1 shape set in `css/site.css`), with two small buttons below (`btn-sm py-2`, about 40 px tall): "Abrir en Google Maps" and "Abrir en Waze" (a `waze.com/ul?ll=...` link using the coordinates from the embed URL).
- The callout "«Dignidad, amor y compañía…»" is styled as a quote (italic, « » marks) and exists in two copies: from `lg` it is `.navbar-quote`, centered in the navbar's top row between the brand and the Wompi button (it takes only the leftover space and wraps to two lines); below `lg` it is a green strip above the sticky `<header>` (`d-lg-none`), outside the header on purpose so it scrolls away and the sticky bar stays short.
- The hero (`#bienvenido`) has, in order: "Bienvenido!" as a small line above the title, the `<h1>` headline, the subtitle (`.lead`), two buttons (primary "Ser Padrino / Donar" to `#done-aqui`, outline "Conocer Nuestra Sede" to `#nuestra-sede`), and the original welcome paragraph. Headline, subtitle and button labels were given by the client. There is no video tour yet, so the second button goes to the photo carousel.
- Right after the hero, `#cifras` ("CIFRAS QUE HABLAN") is a dark green band (`bg-primary`, white `<h2>`) with four white stat cards. It is dark on purpose: it sits between a light green and a white section, so neither alternating color fits. It has no navbar link.
- `#quienes-somos` now comes right after `#cifras` and replaced the old `#ubicacion` section (its location paragraph and "Cómo llegar" button are gone; the address and map remain in the footer). It holds the `<h2>` "QUIÉNES SOMOS: NUESTRA HISTORIA Y VOCACIÓN", a tagline, two paragraphs beside the aerial photo (image18), and three cards: Nuestra Misión, Nuestra Visión, Nuestra Filosofía. Copy was given by the client. The user removed the older Misión / Visión / Objeto Social bands. The section list under "Structure to preserve" predates these changes; the current order is `bienvenido` (light green), `cifras` (dark green), `quienes-somos` (white), `nuestra-sede` (light green), `aldea-da-vida` (white, `aria-label` "Espirales de vida", no heading), `historia` (light green), `done-aqui` (white), `donar-wompi` (light green), `marco-legal` (white), footer (light green). The user removed `benefactores`.
- `#nuestra-sede` has the `<h2>` "NUESTRA SEDE: «ALDEA DA VIDA»", a tagline, and a row with the client's text and three-item list on the left (`col-lg-5`) and the `#fotos-sede` carousel on the right (`col-lg-7`); below `lg` the text comes first.
- `#done-aqui` has the `<h2>` "CÓMO AYUDAR: SÉ PARTE DEL REMANSO" and three options with client copy: A, Plan Padrino (four contribution levels and a WhatsApp button); B, infrastructure projects; C, volunteering (with a WhatsApp button); then the Wompi badge. The options are three equal cards side by side from `lg`, laid out like a plan comparison (green `.option-header` of equal height, intro, list, button pinned to the bottom); they stack below `lg`. Each option ends with a WhatsApp button with a small WhatsApp icon (an inline SVG `<symbol id="icono-whatsapp">` defined once at the top of the section and reused with `<use>`; white via `currentColor`, `aria-hidden`); the three links are `https://wa.me/REEMPLAZAR-CELULAR?text=...`: the number is not defined yet, so they do not work until it is replaced (see the HTML comment there). The client gave only the Plan Padrino prefilled message; the option B label ("Quiero Apoyar un Proyecto") and the B and C messages were written here and are unconfirmed.
- `#marco-legal` has the `<h2>` "TRANSPARENCIA Y MARCO JURÍDICO" and a definition list with client copy (NIT written "800.056.695-1" here; the footer still has "800056695-1"). It ends with a `hidden` "Ver RUT (PDF)" button: the client has not provided the RUT yet; save it as `assets/docs/rut.pdf` and delete `hidden` (see the HTML comment). Check with the client before publishing it, because a RUT shows the legal representative's personal data.
- The footer contact block has the `<h2>` "Ven a visitarnos o ponte en contacto con nosotros" and client copy: address (Google Maps link), "Atención al Donante:", cell, landline, email and visiting hours. The landline now has an area code, "(604) 562 49 69", so it is a `tel:+576045624969` link. The "Celular / WhatsApp" line is `hidden` until the client defines the WhatsApp number (same `REEMPLAZAR-CELULAR` placeholder as the option buttons; see the HTML comment); meanwhile the existing "Celular: 313 652 5841" line stays visible.
- A floating WhatsApp button (`.whatsapp-float`, fixed bottom right, 56 px circle, `aria-label` "Chatear por WhatsApp") sits just before the scripts. It reuses the `#icono-whatsapp` symbol and the `REEMPLAZAR-CELULAR` placeholder, with no prefilled message. In total the placeholder is in five links: the three option buttons, the hidden footer line and this button.
- Navbar links follow page order with labels the client specified, which differ from the section headings: Inicio (`#bienvenido`), Quiénes Somos, Nuestra Sede, Espirales de vida (`#aldea-da-vida`), Cómo Ayudar (Plan Padrino) (`#done-aqui`), Contacto (`#contactenos`). There are no Historia, Benefactores or Marco Legal links on purpose.
- Sections alternate `bg-primary-subtle` / `bg-white`, starting light green and ending light green at the footer. If you add or remove a section, re-check that no two neighbors match.
- Every `<img>` has Spanish `alt`, `width`/`height` and a relative path (`assets/images/imageN.jpg`). Photos below the fold use `loading="lazy"`. Photos are cropped with `ratio ratio-4x3` + `object-fit-cover`.
- Nuestra Sede (`#fotos-sede`) is a manual carousel (arrows only, no autoplay) because the user removed the Pausar button. Do not add autoplay back without a pause button (WCAG: anything that moves by itself for over 5 s needs one) and reduced-motion handling.
- Right after `#done-aqui` there is the donation section (`<section id="donar-wompi">`), the page's main call to action: a light green band with a centered white `.donate-card` (heart, `<h2>` and sentence reused from client copy, a pill "Donar Ahora" `.donate-btn`, and a small "Plataforma de pago Wompi · Una idea de Bancolombia" line with `wompi-logo.png`). It is followed by `marco-legal` (white) and the footer (light green). No looping animation on purpose (WCAG pause rule). `assets/images/wompi.png` (the full badge) is no longer used on the page. The button is a plain link to a Wompi payment link (`https://checkout.wompi.co/l/<id>`, open amount, multiple use); the steps to turn it on are in the HTML comment above it. Do not swap it for the Wompi widget or web checkout form: those need an integrity signature computed with a secret on a server, which this site does not have. The navbar also has `.btn-wompi` buttons to the same payment link, in two copies: one in the top row next to the brand (`d-none d-md-inline-flex`, tablets and desktop) and one inside `#menu` after the links (`d-md-none`, phones, where the top row has no room). Their label is "❤️ Donar Ahora" (the heart is `aria-hidden`) followed by the Wompi logo, `assets/images/wompi-logo.png`: the wordmark cropped from `wompi.png` with a transparent background (do not use the full `wompi.png` badge there, it is unreadable at button size). All three hrefs carry the same payment link id.
- From `lg` the navbar is two rows: brand and Wompi button on top, the menu links centered on their own row below (`flex-lg-wrap` on the navbar `.container` plus `flex-basis: 100%` on the collapse in `css/site.css`). It is about 138 px tall there, so `scroll-padding-top` is `9rem` from `lg`; re-check it if the navbar height changes. Do not put display utilities (`d-*`) on the `#donar-wompi` `<div>`, because they override `hidden`.
- The script at the bottom of `index.html` closes the phone menu after a section link is tapped. Do not replace it with `data-bs-toggle` on the links, because Bootstrap then cancels the jump to the section.

## Styling

- The green theme is in `css/site.css`, which overrides Bootstrap CSS variables and must load after `bootstrap.min.css`. To recolor, edit those variables, not individual elements. Prefer Bootstrap utilities over new custom CSS.
- Colors meet WCAG AA (4.5:1). Re-check contrast if you change one.
- Bootstrap hard-codes blue for some components; `.btn-primary` and `.btn-outline-primary` are re-colored in `css/site.css`, so fix any other one before using it.
- The audience is older adults and their families: 18px base font, high contrast, tap targets of about 44 px (standalone links use `d-inline-block py-2`), phone-first.
- Never use a big gutter such as `g-5` on a `.row` inside a `.container` without a breakpoint (it causes sideways scrolling on phones); use `g-4 g-lg-5`.
- Breakpoints: the hero and footer stack until `lg`; photo-and-text rows go side by side from `md`. On phones text comes before its photo.
- The navbar must stay light because the logo has dark text.

## Logo

`assets/images/logo.png` is the client's original: keep it untouched and never on a dark or green background. The page uses `logo-sm.png` (360 px wide copy); regenerate it from `logo.png` if the logo changes.

## Open items

- Repeated images: image4, 5, 6, 10, 11 appear twice, and image18 is in both `#ubicacion` and the carousel. The user has not decided which to drop.
- Ask the client whether the third phone number in `image22.jpg` (310 444 90 58) belongs in Contáctenos. The landline "562 49-69" has no area code, so it is not a `tel:` link.
- Photos total about 4 MB; resizing to about 1200 px wide would help.
- No meta description yet (needs new copy).
- The page has not been checked in a browser. Do that before calling the design finished. Headless Chrome will not render narrower than about 500 px, so test phone widths with an `<iframe width="390">` in a scratch page.

## Workflow

Work is driven by local markdown files, never GitHub issues: `idea-to-prd` writes `issues/prd.md`, `prd-to-issues` splits it into `issues/NNN-title.md`, `issue-to-implement` builds one issue and moves it to `issues/done/`. Skills are in `.claude/skills/`. Update this file when architecture or commands change.

## Checks

- No HTML validator is installed. A structural check script was used once (tag nesting, one `<h1>`, heading order, `alt` and `width`/`height` on every `<img>`, `title` on the `<iframe>`, `rel="noopener"` on `target="_blank"`, no inline styles, every `<section>` has a heading or `aria-label`); it reported 0 problems on 2026-12-07. For a full W3C check, paste the page into validator.w3.org/nu.
- The "Aldea Da Vida" poster is two layout tables (`role="presentation"`, one for `md` and up, one for phones). Its cell colors are the classes `.poster-orange` / `.poster-yellow`, set through Bootstrap's `--bs-table-bg` variable (a plain `background-color` class does not win over `.table`). White text on the orange (#e6870b) is about 2.6:1, below WCAG AA; the user has not decided whether to darken it.
