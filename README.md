# GSD Learning Systems — Landing Page

Public-facing landing page for GSD Learning Systems, the AI-powered compliance operations SaaS for allied health vocational programs.

## What It Is
A single-page marketing site targeting Program Directors and Deans at allied health institutions (DMS, MRI, OTA, PTA, Rad Tech, Surgical Tech). Designed to build a waitlist before launch.

## Built
March 25, 2026 — Overnight YOLO build

## Stack
- Pure HTML/CSS/vanilla JS — no build tools, no npm, no dependencies
- Google Fonts (Inter + Playfair Display) via CDN
- Waitlist emails stored to localStorage (replace with Formspree or backend endpoint before launch)

## Sections
1. Nav (fixed, navy)
2. Hero — bold headline, email waitlist form
3. Pain Section — 3 real pain point quotes from "program directors"
4. Product Suite — 5 product cards
5. How It Works — 3-step process
6. Testimonial — social proof block
7. About / Founder — credibility section
8. Pricing — 2-tier coming soon cards
9. Final CTA — second waitlist form
10. Footer

## Deploy to Cloudflare Pages
```bash
cd ~/Documents/Ai\ projects/GSD/gsd-landing
wrangler pages deploy . --project-name gsd-landing
```

## Before Launch — Replace
- Waitlist form: swap localStorage with a real endpoint (Formspree, Netlify Forms, or custom)
- Founder section: update with headshot/photo if desired
- Pricing: fill in actual price points when decided
- Testimonial: replace with real testimonials when collected

## GitHub
```bash
cd ~/Documents/Ai\ projects/GSD/gsd-landing
gh repo create andallr/gsd-landing --public --source=. --remote=origin --push
```

## Linked to
- GSD Learning Systems venture (exit path)
- Overnight Builds Catalog: memory/overnight-builds.md
