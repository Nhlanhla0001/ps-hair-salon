# P. S. Hair Salon & Wellness Spa — Static Website Design

Date: 2026-12-18 · Status: Approved (verbal, this conversation)

## Intent

A static marketing website for the owner's salon, P. S. Hair Salon & Wellness Spa
(56 6th St, Randfontein, Johannesburg, 1759). Visitors arrive mostly on phones from
Google search or social links and need four things fast: what the salon offers, when
it's open, where it is, and how to book. The site must convert a browser into a phone
call or WhatsApp message.

## Goals

- One-tap **Call to Book** (`tel:+27728324118`) and **WhatsApp** from any screen.
- Full services list: hair, facials, body sculpting, eyebrow threading, lashes, waxing, makeup.
- Real reviews (Google aggregate 4.7★ / 16 reviews) shown as social proof.
- Complete weekly hours, address, and embedded Google Map with directions link.
- Structured data (JSON-LD `LocalBusiness`/`BeautySalon`) so Google surfaces hours and rating.
- Fast, mobile-first, works when JavaScript is off, deployable to any static host.

## Non-goals / Anti-goals

- No booking engine, no contact-form backend (calls and WhatsApp only).
- No CMS, no build tooling, no framework — plain HTML/CSS/JS.
- No invented content: every service, hour, review, and contact detail traces to the
  Google listing, Fresha listing, or the existing Wix site (pshair.wixsite.com/pshairhomestead).
- Not a redesign of the Wix site's brand — its content is reused, the look is new.

## Approaches considered

1. **Multi-page static site** (Home / Services / Specials / Contact) — mirrors the Wix
   structure. Rejected: a small local salon converts best from one scrollable page; a
   phone number buried one click away loses bookings.
2. **Keep the Wix site** — rejected: user asked for a static website.
3. **Single-page static site** — **chosen.** One `index.html`, one stylesheet, minimal JS.
   Loads fast, works on any host, tap-to-call always visible, SEO via JSON-LD.

## Design direction (decided)

- **Mode:** Persuade (impeccable) — the visitor decides and acts; the design earns the call.
- **Craft floor:** impeccable `craft-floor.md` rules apply to every UI edit.
- **Motion (emil-design-eng):** restrained; entrance reveals via opacity + `translateY`
  with `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`; press feedback `scale(0.97)` on
  `:active`; hover gated behind `@media (hover: hover) and (pointer: fine)`; all
  movement animations disabled under `prefers-reduced-motion`.
- **Palette:** warm spa tones (soft cream, deep plum/mauve, gold accent) matching a
  beauty/wellness brand; legible contrast on text.
- **Typography:** one display serif for headings + clean sans for body (system-safe,
  no webfont blocking; optionally self-hosted with `font-display: swap`).
- **Imagery:** no client photos supplied yet → use tasteful CSS/SVG treatment and
  placeholder-free layout; if no photo exists, the design must stand without one.
  (Explicit gap: real salon photos are a future asset the owner can supply.)

## Structure

```
ps-hair-salon/
  docs/2026-12-18-ps-hair-salon-design.md   ← this file
  index.html                                 single page, all sections
  styles.css                                 design tokens + layout
  script.js                                  minimal: reveal-on-scroll, year
```

Sections: sticky header (name + Call button) → hero (welcome, Call + WhatsApp) →
services grid → reviews → hours & location (map) → contact footer.

## Content sources (verified)

- Google Business listing: address, phone, hours, 4.7★/16 reviews, accessibility notes.
- Fresha listing: service names (body sculpting, facial, eyebrow threading, makeup).
- Wix site: waxing, eyelashes, specials, welcome copy tone.
- WhatsApp: `https://wa.me/27728324118`.

## Verification

- Open `index.html` in the harness browser (pinned Chrome via playwright/chrome-devtools);
  walk the full page at 1440px and 375px; confirm tap-to-call and WhatsApp links,
  hours render, map embeds, JSON-LD validates, no console errors.
- Report Status / Verification / Browser lines per the global standard.

## What's left to the builder

Implement the page per this doc, then verify in the browser end to end.
