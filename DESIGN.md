---
name: Inês Trovão — Nutricionista — design system
based_on: Airbnb DESIGN.md (https://getdesign.md/airbnb/design-md)
colors:
  primary: #2A8C82 (teal — CTAs, accents)
  primary-active: #1F6E66
  peach: #E8A27C (route markers, warmth)
  mint: #DDF1EC
  ink: #1F2D2B
  muted: #5E6F6C
  canvas: #FFFFFF
  soft: #F5F8F7
typography: Plus Jakarta Sans 400–700 (Airbnb Cereal substitute: geometric, friendly, modest weights)
---

## Concept
**O percurso** — the visit is a route with three stages; a dotted route line draws itself on scroll behind the stage cards. Location tabs (Lisboa/Setúbal/Sintra) swap the photo. Cycling as the personal thread.

## Kept from Airbnb
White canvas, one accent, soft radii (10/16/24/pill), the single Airbnb shadow tier, photo-first service cards with floating white badges, pill tabs.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Deep teal #04221F · acid lime #C8F031 · white. No beige, cream or pastel backgrounds.
- **Typography:** Archivo Expanded 800–900 (race-poster) + Archivo.
- **Slogan policy:** only the client's own words from Instagram. None → name + profession; her own bio words "Nutrition lover · Cycling addict" shown as-is.
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @inestrovaonutricionista):** her mint #A4CEC4 (every highlight cover and text post) as the accent on deep teal #04221F / #0B6E63 · white. Mint is never a full section background (no pastel backgrounds); the CTA band is teal #0B6E63. Replaces acid lime.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).

## v5 (22 dez 2026)
Current design. One clean stylesheet replaces the layered v1 to v4 CSS; same palette (deep teal #04221F, teal #0B6E63, mint #A4CEC4) and Archivo Expanded.
- Hero: full-bleed photo of a cyclist on a climb. "Como funciona" is the profile of that climb with three points above their columns. The city names are the tabs.
- Signature motion: the climb is uncovered left to right, once. Nothing else moves beyond a short fade.
- "Online" removed until the client confirms online consultations.

## Instagram match (25 Dec 2026), current
Mint #A5CDC4 of her highlight covers and posts, light mint #B0EAD4 boxes, Bodoni Moda + Mrs Saint Delafield script + Poppins, round line icons like her highlights.
