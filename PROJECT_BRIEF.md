# Monisha personal website (Astro + Tailwind + Cloudflare Pages)

## Goal
Rebuild my old Squarespace personal site as a custom-coded static site.
Match the existing vibe/design and functionality (multi-page navigation, sections of text, background video sections, etc.)
No logins. Mostly static.

## Tech
- Astro (static site)
- Tailwind CSS
- Hosting target: Cloudflare Pages
- Keep domain at Squarespace (DNS later)

## Current structure
- Base layout in src/layouts/BaseLayout.astro
- Nav + Footer components in src/components/
- Pages: Home, About, Work, Contact in src/pages/

## Style direction
- Modern, minimal, editorial, “Squarespace-quality”
- Strong typography, lots of whitespace, subtle borders/opacity, smooth scroll
- We will later recreate specific pages from screenshots

## Cursor rules
- Prefer small, safe edits (don’t refactor everything at once)
- When adding new sections/components, create reusable components
- Keep routes simple: /, /about, /work, /contact
- Keep the site static-first; use minimal JS only when needed
