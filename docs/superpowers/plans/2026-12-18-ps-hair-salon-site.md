# P. S. Hair Salon Static Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page static website for P. S. Hair Salon & Wellness Spa that drives phone calls and WhatsApp messages.

**Architecture:** One `index.html` with all sections, one `styles.css` (design tokens + layout + motion), one minimal `script.js` (scroll reveal + current year). No build step, no framework, no external requests except the Google Maps embed. Works with JS disabled.

**Tech Stack:** Plain HTML5, CSS3 (custom properties, grid/flex, `@starting-style`-safe transitions), vanilla JS, JSON-LD structured data.

**Spec:** `C:\Users\Nhlan\Desktop\ps-hair-salon\docs\2026-12-18-ps-hair-salon-design.md`

## Global Constraints

- Files live in `C:\Users\Nhlan\Desktop\ps-hair-salon\` (`index.html`, `styles.css`, `script.js`).
- Every fact traces to the spec's Content sources: phone `+27 72 832 4118`, address `56 6th St, Randfontein, Johannesburg, 1759`, hours (Mon closed; Tue/Thu/Fri 9–6; Wed 9–5; Sat 11–6; Sun 10–5), 4.7★/16 reviews, services list. No invented content.
- Call link: `tel:+27728324118`. WhatsApp link: `https://wa.me/27728324118`.
- JSON-LD `BeautySalon` with address, geo (-26.1800449, 27.703832), hours, telephone, aggregateRating.
- Motion per emil-design-eng: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`; press `scale(0.97)`; transitions ≤300ms; hover effects gated by `@media (hover: hover) and (pointer: fine)`; full `prefers-reduced-motion` opt-out.
- No test suite (global standard: verification is operational, in-browser). No invented placeholder controls: every button must act (call, WhatsApp, directions).
- Do not ship stock photo dependencies; design must stand without photos.

## Review Focus

- **Mobile tap targets:** Call/WhatsApp buttons must be ≥44px tall and thumb-reachable at 375px — verified by screenshot at 375px.
- **Hours accuracy:** A typo in opening hours misleads real customers — verified by comparing rendered hours against the spec table.
- **JS-off behavior:** Content must be fully readable if `script.js` never runs (reveal classes must not hide content permanently) — verified by loading with JS disabled.
- **External embed failure:** Google Maps iframe may be blocked — address + directions link must remain usable without it — verified in the rendered page.
- **Contrast/legibility:** Body text on the warm palette must pass readable contrast — checked in browser at both viewports.

---

### Task 1: Page scaffold with hero, header, and services

**Files:**
- Create: `index.html`
- Create: `styles.css`

**Interfaces:**
- Produces: document structure `<header class="site-header">`, `<section id="home">` hero with `.btn-call` (`href="tel:+27728324118"`) and `.btn-whatsapp` (`href="https://wa.me/27728324118"`), `<section id="services">` grid; CSS custom properties `--ease-out`, `--cream`, `--plum`, `--gold` on `:root`.

- [ ] **Step 1: Write `index.html` head and top sections** — doctype, meta viewport, title `P. S. Hair Salon & Wellness Spa | Randfontein`, meta description, link to `styles.css`; sticky header (salon name + Call button); hero (welcome line, Call + WhatsApp buttons); services section with the six services from the spec (hair, facials, body sculpting, eyebrow threading, lashes, waxing, makeup).
- [ ] **Step 2: Write base `styles.css`** — `:root` tokens (colors, `--ease-out`), reset, typography, header/hero/services styles, mobile-first, buttons ≥44px with `:active { transform: scale(0.97) }` and `transition: transform 160ms var(--ease-out)`.
- [ ] **Step 3: Open in browser** — load `index.html` via the harness browser at 1440px and 375px; confirm header, hero, services render and buttons are tappable; no console errors.

### Task 2: Reviews, hours & location, footer

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

**Interfaces:**
- Consumes: tokens and button classes from Task 1.
- Produces: `<section id="reviews">` with 3 real review quotes from the spec; `<section id="hours">` with the exact hours table + address + `https://maps.google.com/?daddr=56+6th+St,+Randfontein,+Johannesburg,+1759,+South+Africa` link + map iframe; `<footer>` with phone, WhatsApp, hours recap.

- [ ] **Step 1: Add reviews section** — rating badge `4.7 ★ · 16 Google reviews`, three verbatim reviews from the spec (top-rated, ≤ their original length).
- [ ] **Step 2: Add hours & location section** — full weekly hours exactly per Global Constraints, address, directions link, Google Maps embed iframe (`q=56+6th+St,+Randfontein`), graceful fallback (address text sits beside/above iframe).
- [ ] **Step 3: Add footer** — copyright with dynamic year span, tap-to-call, WhatsApp link.
- [ ] **Step 4: Style sections** — reviews cards, hours table, responsive map container (`aspect-ratio`), footer; hover styles gated behind `@media (hover: hover) and (pointer: fine)`.
- [ ] **Step 5: Browser check** — 1440px and 375px: all sections render, hours match spec exactly, map loads or degrades to the address link, no console errors.

### Task 3: JSON-LD structured data + polish + motion

**Files:**
- Modify: `index.html`
- Modify: `styles.css`
- Create: `script.js`

**Interfaces:**
- Consumes: all content from Tasks 1–2.
- Produces: `<script type="application/ld+json">` BeautySalon object; `script.js` exporting nothing — adds `.is-visible` to `[data-reveal]` elements via IntersectionObserver (progressive enhancement: base CSS keeps content visible when JS absent) and sets `#year` text.

- [ ] **Step 1: Add JSON-LD** — name, telephone, address (PostalAddress), geo (-26.1800449, 27.703832), openingHoursSpecification for all 7 days, aggregateRating 4.7/16, priceRange, url.
- [ ] **Step 2: Write `script.js`** — IntersectionObserver reveal (`once: true`, threshold 0.15) and year stamp; guard so missing JS leaves content visible.
- [ ] **Step 3: Motion pass** — reveal = opacity + `translateY(8px)` 300ms `var(--ease-out)`; stagger 50ms for grid items; `@media (prefers-reduced-motion: reduce)` disables transforms.
- [ ] **Step 4: JSON-LD validation** — parse the JSON-LD in the browser console or `node -e` to confirm it is valid JSON.
- [ ] **Step 5: JS-off check** — load page with JS disabled (browser setting or `file://` with blocked script): all content visible.
- [ ] **Step 6: Full journey verification** — final pass at 1440px and 375px: screenshot each viewport, confirm every section, click Call (confirm `tel:` href), WhatsApp (confirm `wa.me` href), directions link; report Status/Verification/Browser lines.

### Task 4: Final verification report

- [ ] **Step 1: Full-page screenshots** at 1440px and 375px, reviewed visually for layout breaks, contrast, and tap targets.
- [ ] **Step 2: Report** with Status / Verification / Browser lines, coverage counts (sections exercised / succeeded), and any gaps (e.g., map embed blocked).
