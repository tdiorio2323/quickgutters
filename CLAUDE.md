# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Quick Gutters is a static HTML/CSS/JavaScript website for a gutter services company in Providence, RI. No build process, dependencies, or package.json required - pure static files ready for deployment to Netlify, Vercel, or traditional hosting.

## Architecture

**Single-Page + Service Pages Model:**
- `index.html` (~1760 lines) - Feature-rich homepage with all shared global styles, CSS variables, animations, and contact form logic
- `services/*.html` (~1000-1300 lines each) - Five service detail pages (installation, repair, cleaning, guards, downspouts) with simpler structure than homepage

**Key Architectural Differences:**
- Homepage: Full interactive experience with rain animation (120 droplets), custom cursor, parallax scrolling, stats counter, testimonial carousel, before/after slider, gallery modal, and comprehensive form validation
- Service pages: Simplified versions with basic navigation, hero section, benefits list, and CTA - no custom cursor or complex animations
- Each page is fully self-contained with inline CSS and JavaScript (no external stylesheets or JS files)

**Design System:**
- CSS variables defined in `:root` provide consistent "rainy-night" palette (midnight, steel, rain, copper, silver)
- Homepage uses: `--midnight: #050b16`, `--steel: #142840`, `--rain: #4a90b8`, `--copper: #ffb36b`
- Service pages use slightly different shades: `--midnight: #0a1628`, `--steel: #1e3a5f`, `--copper: #b87333`
- Google Fonts: Bebas Neue (headings) + Source Sans 3 (body)
- Glassmorphism effects: `backdrop-filter: blur(18px)` with semi-transparent backgrounds
- 4-space indentation, semantic HTML elements preferred

**JavaScript Architecture:**
- All functionality lives in inline `<script>` tags at end of HTML files
- Vanilla JavaScript (no frameworks or dependencies)
- Homepage features (index.html): page loader, rain animation generator (120 droplets), custom cursor tracking, parallax scrolling, stats counter (Intersection Observer), form validation, testimonial carousel (auto-rotation), before/after slider, gallery modal, mobile menu, scroll reveals
- Service pages: Mobile menu toggle only
- Custom cursor implementation with ripple effects on interactive elements
- Intersection Observer API for scroll-triggered animations
- Stats counter animation that runs once when scrolled into view

**Contact Form:**
- Client-side validation with real-time feedback (validators object in index.html:1663)
- Validation rules: name (≥2 chars), phone (≥7 digits), email (optional but validated), service (required), message (≥10 chars)
- Toast notifications for success/error states
- Currently prevents default submit and shows toast (placeholder behavior)
- Ready to be wired to Netlify Forms, Formspree, or EmailJS per README deployment instructions

## Development Commands

**Local Preview:**
```bash
# Quick HTTP server (recommended)
python3 -m http.server 4000
# Access at http://localhost:4000

# Alternative with production-like headers
npx serve .
```

**Linting:**
```bash
# Validate HTML markup before committing
npx htmlhint index.html services/**/*.html

# W3C validation (manual): https://validator.w3.org/nu/
```

**Testing Checklist:**
- Smoke test all pages in Chrome and Safari
- Test mobile menu toggle (hamburger icon)
- Verify navigation anchors and smooth scrolling work
- Test all interactive JavaScript features:
  - Rain animation renders and varies in intensity
  - Parallax scrolling on hero/sections
  - Stats counter animates on first scroll into view
  - Form validation shows real-time feedback
  - Testimonial carousel auto-rotates and manual navigation works
  - Before/after slider responds to drag
  - Gallery modal opens/closes and displays full images
  - Service card tilt effect on hover
  - Scroll reveals fade in elements
- Test contact form validation (name, phone, email, service, message)
- Validate HTML with W3C validator for both homepage and all service pages

## Pre-Deployment Checklist

Search and replace these placeholders across ALL HTML files:
- `(401) 555-1234` → Real phone number
- `4015551234` → Real phone number (digits only)
- `info@quickguttersri.com` → Real email address

Optional updates:
- Founding year (currently "since 2009")
- Stats numbers (years experience, homes serviced)
- Service area cities
- Business hours

## File Organization

- Keep static assets (images, logos) with relative paths next to pages that use them
- New service pages should be added to `services/` directory
- When creating new service pages, use existing service pages as templates (NOT index.html) since they have simpler structure
- Global styles and CSS variables are duplicated in each HTML file's `<style>` block - changes must be propagated manually
- Service pages have their own simplified navigation and styling - they don't inherit from homepage

## Interactive Features Implementation

**Homepage (index.html) includes:**
- Page loader with skeleton shimmer effects (hidden once content ready)
- Custom cursor that follows mouse with smooth interpolation
- Rain animation with 120 dynamically-generated droplets, variable intensity
- Parallax scrolling on sections (data-parallax attribute controls speed)
- Stats counter that animates numbers once when scrolled into view
- Mobile hamburger menu with slide-in navigation
- Service cards with 3D tilt effect on hover
- Testimonial carousel with auto-rotation and dot navigation
- Before/after image slider with draggable handle
- Gallery with modal lightbox (click thumbnails to enlarge)
- Form validation with real-time feedback and toast notifications
- Ripple button effects on CTAs
- Scroll-triggered reveals using Intersection Observer

**Key JavaScript Patterns:**
- Event delegation for performance (where applicable)
- Throttled scroll/mousemove handlers to avoid jank
- `requestAnimationFrame` for smooth animations
- Intersection Observer for lazy-loading effects
- Dataset attributes for configuration (e.g., `data-scroll`, `data-parallax`, `data-image`)

## Styling Conventions

- Organize inline CSS by section with comment headers (e.g., `/* Hero */`, `/* Stats */`, `/* Footer */`)
- Extend existing CSS variables in `:root` rather than hard-coding colors
- Use descriptive class names: `hero-cta`, `service-card`, `stats-grid`, etc.
- Maintain semantic HTML: `<section>`, `<article>`, `<button>` over generic `<div>`
- Accessibility: Include ARIA labels, semantic landmarks, and keyboard navigation support
- Animations use CSS keyframes with JavaScript triggering class changes
- Glassmorphism effects use `backdrop-filter: blur()` with semi-transparent backgrounds

## Deployment Notes

- Netlify/Vercel read directly from this folder - no build step (Vercel config already exists in `.vercel/project.json`)
- Keep filenames lowercase without spaces for predictable URLs
- Forms can be upgraded to live submission via Netlify Forms (`netlify` attribute) or Formspree endpoint
- Free SSL included on modern hosts; enable Let's Encrypt for traditional hosting
- Optimize images to ≤500 KB before uploading

## Common Modifications

**Adding a new service page:**
1. Copy an existing service page from `services/` directory (NOT index.html)
2. Update `<title>`, meta description, hero text, and benefits list
3. Update navigation links to match other service pages
4. Add link to new page in navigation of all other pages

**Updating contact information globally:**
1. Use find/replace across ALL HTML files (index.html + services/*.html)
2. Replace: `(401) 555-1234`, `4015551234`, `info@quickguttersri.com`
3. Search for approximately 6 occurrences per file (nav, hero, footer, etc.)

**Modifying colors/theme:**
1. Update CSS variables in `:root` of each HTML file separately
2. Homepage and service pages use slightly different color values
3. Test glassmorphism effects after color changes (backdrop-filter compatibility)

**Editing JavaScript features:**
- Homepage JavaScript lives at bottom of index.html (lines ~1400-1762)
- Service pages have minimal JavaScript (mobile menu only, ~50 lines)
- Rain animation: modify droplet count (currently 120) or intensity in createRainDrops()
- Form validation: adjust validators object at index.html:1663

## Commit Style

Follow Conventional Commits for searchable history:
- `feat: add copper hero animation`
- `fix: correct Providence phone number`
- `docs: update deployment instructions`
