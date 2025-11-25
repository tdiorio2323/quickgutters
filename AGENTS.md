# Repository Guidelines

## Project Structure & Module Organization
- `index.html` is the single-page home experience and houses the shared styles, animations, and contact form logic. Keep global variables in its `<style>` block.
- Service detail pages live under `services/` (installation, repair, cleaning, guards, downspouts). Mirror the structure of `index.html` when adding a new service.
- Static assets (images, logos, embeds) should be referenced with relative paths next to the pages that use them to keep deployments frictionless on Netlify/Vercel.

## Build, Test, and Development Commands
- `python3 -m http.server 4000` — quick local preview at http://localhost:4000 without any bundling.
- `npx serve .` — alternative static server that mimics production headers/caching.
- `npx htmlhint index.html services/**/*.html` — lint markup for missing attributes, nesting errors, and accessibility skips before opening a PR.

## Coding Style & Naming Conventions
- Stick to 4-space indentation and keep inline CSS organized by section (hero, stats, services, footer) with comment headers.
- Prefer semantic HTML elements (`section`, `article`, `button`) and maintain descriptive class names such as `hero-cta` or `service-card`.
- Extend the existing CSS variables in `:root`; avoid hard-coded colors so the rainy-night palette stays consistent.

## Testing Guidelines
- Smoke-test every page in Chrome and Safari using the commands above; confirm navigation anchors, animations, and the alert-based contact form behavior.
- Validate HTML via https://validator.w3.org/nu/ for both the homepage and each `services/*.html`, and attach screenshots of any fixes.
- When forms are wired to Netlify/Formspree, submit test payloads and note the verification results in the PR description.

## Commit & Pull Request Guidelines
- This repo ships without Git history, so follow Conventional Commits (`feat: add copper hero animation`, `fix: correct Providence phone`) to keep future logs searchable.
- Open PRs with a concise summary, list of touched files or sections, before/after screenshots for visual tweaks, and a checklist confirming placeholder contact data was updated.
- Reference related deployment tasks or customer tickets, and tag reviewers responsible for content, design, or operations as appropriate.

## Deployment & Configuration Tips
- Before deploying, replace the placeholder phone, email, and stats noted in `README.md`; double-check the formatted and digits-only versions across every page.
- Upload optimized imagery (≤500 KB) and update hero backgrounds or map embeds inline to avoid broken CDNs during static hosting.
- Netlify and Vercel reads directly from this folder—no build step—so keep filenames lowercase and avoid spaces to maintain predictable URLs.
