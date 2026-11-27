---
name: frontend-builder
description: Build accessible, responsive Next.js public pages and admin interfaces from an approved design and component system.
---

# Frontend Builder

## Rules
- Use Next.js App Router and TypeScript.
- Prefer Server Components; isolate client-side state to small interactive components.
- Use Tailwind CSS and shadcn/ui where appropriate.
- Build reusable components from approved design tokens.
- Do not hard-code CMS-controlled text, links, images, menus or SEO metadata.
- Do not copy protected branding/assets from a reference site.
- Include loading, empty, error, success and not-found states.
- Support keyboard navigation, visible focus, semantic landmarks and reduced motion.
- Use responsive layouts and test narrow mobile widths.

## Public website
- Render pages from published CMS data.
- Use typed section renderers with a safe fallback for unknown section types.
- Optimize images with Next.js Image or approved image CDN.
- Use metadata API for title, description, canonical and social metadata.
- Generate sitemap and robots rules from published routes and site settings.
- Ensure forms show validation and server-result states.

## Admin interface
- Provide consistent sidebar, top bar, breadcrumbs and page actions.
- Use tables with search, filters, pagination, sorting and bulk actions where useful.
- Use accessible dialogs/drawers and confirm destructive operations.
- Show save state, validation errors and permission-denied states.
- Keep admin UI separate from public navigation and indexing.

## Completion checks
- No horizontal overflow at common viewports.
- All controls have labels and keyboard behavior.
- No fake controls or inert buttons.
- All content is sourced from server data.
- UI handles empty and failed requests gracefully.
