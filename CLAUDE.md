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

**Contact Form:**
- Currently shows alert on submit (placeholder behavior)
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
- Verify navigation anchors work
- Confirm animations play smoothly
- Test contact form alert behavior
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

## Styling Conventions

- Organize inline CSS by section with comment headers (e.g., `/* Hero */`, `/* Stats */`, `/* Footer */`)
- Extend existing CSS variables in `:root` rather than hard-coding colors
- Use descriptive class names: `hero-cta`, `service-card`, `stats-grid`, etc.
- Maintain semantic HTML: `<section>`, `<article>`, `<button>` over generic `<div>`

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
