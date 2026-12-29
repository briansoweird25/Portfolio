# Portfolio — Warm editorial UI spec

**Date:** 2026-11-29
**Supersedes:** `2026-11-21-glassmorphism-ui.md`
**Inspiration:** [marwieang.com](https://www.marwieang.com/) — warm neutral tones, SVG grain texture, floating double-frame sidebar, circular portrait, big stats, accent feature card, Figtree + Newsreader italic.

**Build:** unchanged — plain HTML/CSS/JS, no build step, static (Netlify). `index.html`, `css/style.css` and `js/main.js` were rewritten; demo pages untouched.

## Design language

- **Palette:** warm paper neutrals — `#fcfcfb` background / `#0f0f11` dark, nine ink/muted/faint/subtle shades, green accent `#2f9e5b`, red feature gradient, all flipped by `data-theme`.
- **Grain + vignette:** inline SVG `feTurbulence` noise at 5% opacity over everything (body, sidebar, cards, feature) and a radial vignette pseudo-element for depth.
- **Typography:** Figtree 300–900 for all body/UI text; Newsreader italic for the About pull-quote. Tight letter-spacing on headings, tabular-nums on counters and dates.
- **Floating sidebar:** fixed left 260px panel with a 5px outer cushion (26px outer radius) wrapping an inner panel card (21px radius, `--panel-ring` ring, grain surface). Icon nav with group labels ("Portfolio" / "More"), counts (07, 11), Contact pill, theme toggles, GMT+8/Antipolo footer.
- **Mobile drawer:** sidebar transforms off-screen on ≤920px with a scrim overlay. Topbar with hamburger, brand name and green availability dot. Close button (✕) inside the drawer.
- **Radius + shadows:** 10px base radius; soft layered shadows (`--shadow-soft`, `--shadow-panel`, `--shadow-lg`). Feature card has a deep red shadow.

## Layout

- **Hero:** 240px circular greyscale portrait (`assets/photo.jpg` — formal studio photo, head-and-shoulders crop, color on hover), name, role, bio, link row (email/phone/figma ↗).
- **Stats:** three-column grid — `4+ yrs` Experience, `7` Projects, `PH` Country — each with a top-right ↗ arrow. Sub-meta line: "Available for freelance · Antipolo City · E-commerce background".
- **Feature card:** red gradient accent card ("Right now — Building real projects."), links to #projects, arrow animates on hover.
- **Projects grid:** two-column (single on ≤700px), seven `.proj` article cards. Six have `assets/previews/*.jpg` screenshots (lazy-loaded, 16:10 aspect, rounded 12px). #07 is a `.proj__shot--alt` tile with a big "07" number. Each card: meta label, title, blurb, tag chips, foot row (Details button → modal, demo/external link).
- **Experience rows:** three positions, hairline borders, role + org · year, description.
- **Stack spec table:** four rows (Core / Frameworks / Backend & data / Design) as a `<dl>` with `176px | 1fr` columns.
- **Skills spec table:** six rows with level badge (Advanced/Intermediate), description.
- **About:** Newsreader italic pull-quote + body paragraph.
- **Contact:** two cards side-by-side — info card (email, copy button, phone/location/availability facts) and Netlify form card (first/last name, email, subject, message with counter, send button).
- **Footer:** copyright + "Back to top ↑".

## Behavior (all retained)

- `Ctrl+K` / `⌘K` command palette (9 commands: navigate, copy email, toggle theme, open Figma).
- Theme toggle (light/dark) with localStorage persistence.
- Intersection-observer active-nav highlighting and scroll-reveal.
- Mobile sidebar drawer (hamburger open, scrim/close/Escape/nav-click close, auto-close on resize >920px).
- Project detail modal (Details button opens `<dialog>`, includes samples for Listed, demo/Figma links).
- Contact form with validation (required fields, email regex), Netlify POST submission with status messages.
- Copy-email toast.
- Dynamic year in footer.

## Verification

- **Portfolio test (`test-portfolio.js`):** 7 `.proj` cards with correct titles, 6 preview images load (lazy), alt tile "07", Details → modal opens with correct content, Figma link present, palette opens with 9 commands, form validation blocks empty submit.
- **Design assertions:** Figtree body font, 26px outer sidebar radius (fixed position), 21px inner panel radius, SVG grain in `::before`, radial vignette in `::after`, 3-column stats, radial-gradient feature card, Newsreader italic About quote, 240×240 circular portrait.
- **Overflow sweep:** `scrollWidth ≤ innerWidth` at 1440/1280/1100/1024/960/900/820/768/600/520/414/390/360/320px.
- **Tablet (900px):** 2-column project grid, `.col` width ≤ 640px.
- **Mobile (390px):** single-column projects, hamburger visible, drawer opens/closes (close button + scrim).
- **Full-site crawl (`validate-all-pages.js`):** 15 HTML pages — 0 broken links, 0 broken images, 0 overflow, 0 runtime errors.
- **Theme:** dark applies and reverses correctly.
- **No console/page errors** in either theme at any viewport.
