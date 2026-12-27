---
name: client-site-customization
description: Adapt this Nuxt starter for a client by updating branding, business content, contact settings, routes, SEO, and integrations. Use for client onboarding or rebranding work, not general feature changes.
---

# Customize the client site

Use this skill when turning the Vogcar-based starter into a client website.

## Workflow

1. Read the repository `AGENTS.md`, root `README.md`, and `vogcar/README.md`. Check `git status` and preserve unrelated edits.
2. Base client facts, service descriptions, contact details, images, and claims on information the user provides. Ask for missing details when they materially affect the page; do not invent business claims.
3. Update `vogcar/.env.example` with non-secret setup values for the client: `SITE_URL`, `NUXT_PUBLIC_SITE_URL`, `NUXT_PUBLIC_SITE_NAME`, `NUXT_PUBLIC_MEDIA_URL`, `NUXT_PUBLIC_LOGO_PATH`, `NUXT_PUBLIC_WHATSAPP_NUMBER`, and `NUXT_PUBLIC_TEXT_NUMBER`. Keep credentials out of tracked files. Use the ignored `vogcar/.env.local` only for local values the user supplies.
4. Replace the Vogcar-specific identity and content in `vogcar/app/`: logo and favicon, page copy, city/service references, contact links, metadata, and structured data. Keep all user-facing copy in the language already used by the relevant page unless asked to change it.
5. Update `vogcar/nuxt.config.ts` for the client's site name, URL, sitemap URLs, exclusions, and prerendered routes. `NUXT_PUBLIC_LOGO_PATH` is joined to `NUXT_PUBLIC_MEDIA_URL`; use a path beginning with `/`.
6. Search the repository for old brand names, domains, phone numbers, locations, and service terms. Review remaining matches to distinguish intentional examples from missed client-specific content.
7. Run only relevant verification when the user requests it or the change needs it. App commands run from `vogcar/`: `pnpm lint`, `pnpm typecheck`, and `pnpm build`.
8. Commit, push, or deploy only when the user explicitly asks.
