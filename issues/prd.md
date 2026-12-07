# PRD: Web design review of the one-page site

## Problem Statement

The site of Fundación Remanso de Nuestros Viejos has two jobs: move a visitor to donate, sponsor
or volunteer, and tell families and partners what the home offers. The structure and the client's
copy are in place, but the page has not been reviewed as a whole for persuasion, visual polish or
behavior on a phone, and it has never been checked in a browser.

A first read found these problems, ordered by how much each one costs donations:

- **Blockers.** The three "Donar Ahora" links and five WhatsApp links still hold placeholders
  (`REEMPLAZAR-ID`, `REEMPLAZAR-CELULAR`), so every primary action is a dead link. On phones the
  donate button is only inside the collapsed menu.
- **Trust and consistency.** The hero and the stats say 70 residents while Historia says capacity
  for 50. The founder story is told twice. The NIT is written two ways. The poster shows phone
  numbers that differ from the footer. The callout quote appears three times. The embedded map
  loads in English.
- **Emotional pull.** The hero photo is an empty building and no resident's face appears until
  Historia. Photos with people exist and are unused (image2, image4, image21). There is no
  testimonial. The Plan Padrino amounts all lead to the same WhatsApp chat.
- **Visual design.** One typeface for everything, most headings typed in capitals, green and
  white only (so the donate button looks like every other button), a poster built from layout
  tables in orange and yellow with white-on-orange text at about 2.6:1, a sticky navbar about
  138 px tall on desktop, and a 14-slide carousel with no position indicator and no people.
- **Technical.** No Open Graph tags (a link shared on WhatsApp shows no preview card), about 6 MB
  of photos with no `srcset` or WebP, dead CSS rules, three unused SVGs, and a partly outdated
  `CLAUDE.md`.

## Solution

Review and redesign the page in six phases, each split into small issues that an AI model builds
one at a time and a second, fresh AI session reviews.

The redesign is built in a new file, `index2.html`, with its own stylesheet, `css/site2.css`.
The current `index.html` and `css/site.css` are not edited at all, so the two pages can be
compared side by side. Replacing `index.html` with the finished draft is a separate decision
taken after the final review.

Design direction, to be confirmed in phase 1 with screenshots:

- Warm, human, calm. Faces first, buildings second.
- One warm accent taken from the roofs and flowers in the photos (a terracotta or amber), used
  only for the donate action. Green stays the brand color.
- Two type roles: a serif for headings and a system sans-serif for body text.
- Fewer, stronger sections: Historia merged into Quiénes Somos, the poster rebuilt as a normal
  section, the ask brought closer to the top.

The visitors are older adults and their families, often on a mid-range phone and arriving from a
WhatsApp link. "Advanced UX" here means fast, obvious and calm: modern browser features that need
no library, and no heavy animation.

### Phases

0. **Baseline.** Working copies, "before" screenshots at 390, 768 and 1280 px, Lighthouse and axe
   scores, structural check, dead-code cleanup in the draft, `CLAUDE.md` brought up to date.
1. **Design direction.** Two or three hero-plus-one-section variants as scratch files, compared
   in screenshots; the chosen one recorded as variables at the top of the draft stylesheet; a
   decision on heading case.
2. **Donation path.** A slim donate bar fixed to the bottom on phones; a one-row navbar after
   scrolling on desktop; a hero photo with residents and one line of reassurance; each Plan
   Padrino level as its own clear choice; the legal data placed next to the donate card; no
   placeholder link reachable by a visitor.
3. **Story and content order.** Proposed order: hero, cifras, a short "cómo ayudar" teaser,
   quiénes somos with the history merged in (longer text behind a native `<details>`), nuestra
   sede, the poster message rebuilt as a two-column section with a `<blockquote>`, cómo ayudar in
   full, donar, transparencia, contacto. The carousel becomes a grid of the best 8 photos that
   opens a larger view in a native `<dialog>`.
4. **Visual polish and motion.** Type scale, spacing and card style applied everywhere; one short
   fade on scroll, once, off under `prefers-reduced-motion`; scrollspy highlight in the navbar;
   hover and focus states; the emoji heart replaced with an inline SVG.
5. **Performance, sharing and accessibility.** Photos resized to 1200 px with WebP copies and
   `srcset`; Open Graph tags, share image, canonical URL and `NGO` structured data; `integrity`
   hashes on the CDN links; the map in Spanish; a full accessibility pass; a favicon set.
6. **Final review.** Screenshots and audits repeated on the draft and compared with the current
   page; remaining open items written into `CLAUDE.md`.

## User Stories

1. As a possible donor on a phone, I want a donate button that is always within reach, so that I
   can give at the moment I decide to.
2. As a possible donor, I want every button I tap to work, so that I do not lose trust in the
   foundation.
3. As a possible donor, I want to see the residents and the people who care for them as soon as
   the page opens, so that I feel who my donation helps.
4. As a possible donor, I want to see what each amount pays for and choose that amount directly,
   so that giving takes one decision.
5. As a possible donor, I want the foundation's legal identity next to the donate button, so that
   I know the money goes to a registered non-profit.
6. As a possible sponsor, I want the Plan Padrino levels presented as clear choices, so that I can
   pick the one I can afford each month.
7. As a possible volunteer, I want to find how to offer my time quickly, so that I can contact the
   foundation without reading the whole page.
8. As a family member looking for a home for a relative, I want to see the grounds and rooms in
   good photos, so that I can judge the place before visiting.
9. As a family member, I want the address, a map and directions in Spanish, so that I can plan a
   visit.
10. As an older adult with weaker eyesight, I want large, high-contrast text and a clear heading
    hierarchy, so that I can read the page without effort.
11. As a visitor with unsteady hands, I want tap targets of about 44 px with space between them,
    so that I tap what I mean to.
12. As a visitor who uses a keyboard or a screen reader, I want a logical reading order, visible
    focus and labelled controls, so that I can use every part of the page.
13. As a visitor sensitive to motion, I want animation to stop when my device asks for reduced
    motion, so that the page does not make me unwell.
14. As a visitor on a slow mobile connection, I want the page to load quickly, so that I do not
    give up before it appears.
15. As someone who receives the link on WhatsApp, I want a preview card with a photo and title, so
    that I know what the link is before opening it.
16. As a visitor, I want the same facts everywhere on the page (number of residents, phone
    numbers, NIT), so that nothing makes me doubt the rest.
17. As a visitor, I want the foundation's story told once and well, so that I am not asked to read
    it twice.
18. As a visitor, I want the navbar to show which section I am in, so that I keep my bearings on a
    long page.
19. As a visitor on a laptop, I want the fixed header to take little room, so that I see more of
    the content.
20. As a visitor browsing the photos, I want to see how many there are and open one larger, so
    that I can look at the place in detail.
21. As the site owner, I want the redesign in a separate file, so that I can compare it with the
    current page and switch only when I am satisfied.
22. As the site owner, I want to choose the visual direction from screenshots of real variants, so
    that I decide on what I can see.
23. As the site owner, I want before-and-after screenshots and audit scores, so that I can show
    the client what improved.
24. As the site owner, I want a list of what only the client can supply, so that I can ask for
    everything at once.
25. As a future maintainer, I want one HTML file, one stylesheet and plain Bootstrap classes, so
    that I can change the page without learning a toolchain.
26. As a future maintainer, I want the colors, fonts and spacing as variables at the top of the
    stylesheet, so that I can restyle the page in one place.
27. As a future maintainer, I want `CLAUDE.md` to describe the page as it is, so that an AI model
    or a person does not act on outdated notes.
28. As a future maintainer, I want unused CSS and files removed from the draft, so that I do not
    have to work out what is still in use.
29. As the client, I want my copy left as I wrote it, so that the site says what I approved.
30. As the site owner, I want scratch and test files removed when the work ends, so that the
    repository holds only the site.

## Implementation Decisions

- The draft page and the draft stylesheet start as exact copies of the current ones. All work
  from phase 1 on goes into the draft pair. The current pair is frozen.
- The draft carries a `noindex` robots tag until it replaces the current page.
- The assets folder is shared. New files are added; no existing image is changed or deleted.
- Bootstrap 5.3.3 stays on the jsDelivr CDN. No framework, build step, CMS or server.
- New behavior uses platform features only: `IntersectionObserver`, native `<dialog>` and
  `<details>`, Bootstrap scrollspy, CSS custom properties, `prefers-reduced-motion`.
- The design tokens (accent color, heading font, spacing scale, radius, shadow) are CSS variables
  at the top of the draft stylesheet, with contrast ratios in comments.
- A warm accent color is allowed for the donate action only. This changes the "green and white"
  rule and needs the owner's approval in phase 1.
- Placeholder links are hidden or disabled until their real values exist.
- The donate action stays a plain link to a Wompi payment link. If the client creates one
  fixed-amount link per Plan Padrino level, each level gets its own button; otherwise each level
  opens WhatsApp with the level named in the message.
- Client copy is not rewritten or translated. Text is moved, merged or folded behind `<details>`.
  New copy (testimonials, tax-certificate wording) is requested from the client.
- Residents' faces are published only with the client's confirmation of consent.
- One issue per AI session. Inside a session: edit, screenshot at 390 / 768 / 1280 px, read the
  screenshots, fix, run the structural check. A second, fresh session reviews the diff and the
  screenshots against the acceptance criteria before the commit.
- The owner approves at three points: the phase 1 direction, the phase 3 order, and the final
  review.
- Phases 0 and 1 are split into issues now. Phases 2 to 6 are split after the phase 1 direction
  is chosen, because their details depend on it.

## Update Documents

- Update `CLAUDE.md` in phase 0 to describe the page as it is and to say that the draft pair is
  the redesign and the current pair is frozen.
- Update `CLAUDE.md` again whenever a phase changes the structure, the tokens or the checks.

## Testing Decisions

- There is no test suite, and none is added. A good check here looks at what the visitor gets,
  not at how the markup is written.
- Screenshots of every section at 390, 768 and 1280 px, before and after. Headless Chrome will not
  render narrower than about 500 px, so the 390 px shots use an `<iframe width="390">` scratch
  page.
- Lighthouse on mobile (target: performance and accessibility at 90 or higher) and axe (target:
  0 violations), run through `npx` so nothing is added to the repository.
- The structural check described under "Checks" in `CLAUDE.md` (tag nesting, one `<h1>`, heading
  order, `alt` and size on every image, `title` on the iframe, `rel="noopener"` on new-tab links,
  no inline styles, a heading or label on every section), at 0 problems.
- Manual checks before the final review: tab through the page, tap every link on a real phone,
  share the URL in WhatsApp and confirm the preview card, open the page with reduced motion on.
- No `REEMPLAZAR-` string reachable by a visitor.

## Out of Scope

- A framework, build step, CMS or server. The Wompi widget (it needs a server-side signature).
- Rewriting or translating client copy; writing testimonials or other new copy.
- Autoplay, parallax, video backgrounds or looping animation.
- Replacing the current page with the draft. That is decided after the final review.

## Further Notes

Needed from the client. These block real results and no model can supply them.

| Item | Blocks |
|---|---|
| Wompi payment link id (and optionally one link per Padrino amount) | Every donate button |
| WhatsApp number | Five links, including the floating button |
| Correct number of residents (70 or 50) | Hero, cifras, historia |
| Confirmation of consent to show residents' faces | Hero photo, gallery |
| Which phone numbers are current (310 444 90 58?) | Poster, footer |
| One or two short testimonials or a resident's story | Emotional pull (new copy) |
| Whether donors get a tax certificate, and the wording | Reassurance near the donate button |
| Agreement to an accent color and to heading case | Phase 1 |

Scratch pages, screenshots and audit reports are kept outside the repository. Any test file that
does end up in the repository is removed in the final review (user story 30).
