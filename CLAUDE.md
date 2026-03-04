# Trades & Home Services

A trust-building website for plumbers, electricians, builders, cleaners, and home service providers.

## Build Method

This blueprint supports two build paths:

| Path | Tool | How |
|------|------|-----|
| **IDE** | Claude Code, Cursor, Codex | Clone the template, follow the build prompt, deploy via `waymaker push` or Host |
| **Conversational** | Claude Desktop, Host Direct | Describe your business, AI builds + deploys via MCP `host_app_upload` |

Both paths produce the same output. The build prompt detects your environment and guides you accordingly.

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — sections, design spec, content requirements |
| `docs/02-working/prompts/active/` | Build prompt with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Build Website | `docs/02-working/prompts/active/phase-1-build-website.md` | todo |

## Sections Quick Reference

| ID | Name | Purpose |
|----|------|---------|
| hero | Hero Banner | Business name, trade, service area, and call-to-action |
| services | Services | All services listed clearly with icons |
| trust | Trust Signals | Licences, insurance, experience, guarantees |
| gallery | Work Gallery | Before/after photos and completed project shots |
| reviews | Reviews | Customer testimonials and Google Reviews rating |
| quote | Quote/Contact Form | Simple form to request a free quote |
| service-areas | Service Areas | Suburbs, cities, and regions serviced |

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | Dark blue or green |
| Background | White |
| Accent | Orange or yellow |
| Headings | Inter / Poppins |
| Body | Inter / Poppins |
| Mood | Reliable, professional, local |

## Critical Rules

- Mobile-first responsive design
- Semantic HTML (`nav`, `main`, `section`, `footer`)
- Performance: compress images, lazy load, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast
- SEO: meta tags, structured data, semantic markup
- Single-page layout with smooth scroll navigation
- Phone number visible on every screen (sticky header or floating button)
- Trust badges (licensed, insured, years experience) above the fold
- Phone numbers use `tel:` links for one-tap calling

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/website-trades-prd.md`
2. Open the build prompt: `docs/02-working/prompts/active/phase-1-build-website.md`
3. Follow the instructions for your build path (IDE or Conversational)
4. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`

## Quick Reference

| What | How |
|------|-----|
| Dev server | Open `index.html` in browser (IDE path) |
| Deploy | `waymaker push` or MCP `host_app_upload` |
| Design spec | See PRD — Design Specification section |
| Content needed | See PRD — Content Requirements section |
