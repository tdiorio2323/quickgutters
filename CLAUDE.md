# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Quick Gutters is a static HTML/CSS/JavaScript website for a gutter services company in Providence, RI. No build process, dependencies, or package.json required - pure static files ready for deployment to Netlify, Vercel, or traditional hosting.

## Architecture

**Single-Page + Service Pages Model:**
- `index.html` - Homepage with shared global styles, CSS variables, animations (rain drops), and contact form logic
- `services/*.html` - Five service detail pages (installation, repair, cleaning, guards, downspouts) that mirror the homepage structure

**Design System:**
- CSS variables defined in `:root` provide consistent "rainy-night" palette (midnight, steel, rain, copper, silver)
- Google Fonts: Bebas Neue (headings) + Source Sans 3 (body)
- Rain animation background created with JavaScript-generated droplets and CSS keyframes
- 4-space indentation, semantic HTML elements preferred

**JavaScript Architecture:**
- All functionality lives in inline `<script>` tags at end of HTML files
- Vanilla JavaScript (no frameworks or dependencies)
- Key features: rain animation generator, parallax scrolling, form validation, scroll reveals, testimonial carousel, before/after slider, gallery modal, mobile menu
- Custom cursor implementation with ripple effects on interactive elements
- Intersection Observer API for scroll-triggered animations
- Stats counter animation that runs once when scrolled into view

**Contact Form:**
- Client-side validation with real-time feedback (validators object in index.html:1654)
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
- New service pages should be added to `services/` directory and mirror `index.html` structure
- Global styles, CSS variables, and shared animations live in `index.html` `<style>` block
- Service pages replicate core styling but may customize hero sections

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

- Netlify/Vercel read directly from this folder - no build step
- Keep filenames lowercase without spaces for predictable URLs
- Forms can be upgraded to live submission via Netlify Forms (`netlify` attribute) or Formspree endpoint
- Free SSL included on modern hosts; enable Let's Encrypt for traditional hosting
- Optimize images to ≤500 KB before uploading

## Commit Style

Follow Conventional Commits for searchable history:
- `feat: add copper hero animation`
- `fix: correct Providence phone number`
- `docs: update deployment instructions`
