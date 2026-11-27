---
name: dynamic-cms-builder
description: Implement a database-backed CMS so authorized admins can manage public pages and content without code changes.
---

# Dynamic CMS Builder

## Core concept
Use page records plus typed, schema-validated sections. Public pages are assembled from published data; admins edit draft content in the dashboard.

## Supported section types (initial set)
- Hero
- Rich text
- Image and text
- Feature grid
- Logo strip
- Statistics
- Testimonials
- FAQ
- Call to action
- Gallery
- Pricing table
- Contact details
- Blog feed

Each type needs:
- Zod schema
- Admin editing form
- Preview renderer
- Public renderer
- Accessibility rules
- Unit tests

## Publishing workflow
`Draft → In Review → Approved → Published → Archived`
- A publisher can publish approved revisions.
- Scheduled publish requires a trusted scheduler and timezone-aware timestamp.
- Preview tokens expire and are scoped to a specific revision.
- Public routes never query draft content.
- Publishing invalidates page, navigation, sitemap and relevant metadata caches.

## Dynamic controls
- Page title, slug, description and status
- Section content, order and visibility
- Header/footer navigation
- Site-wide contact details and social links
- Logo, favicon and approved theme tokens
- SEO and social metadata
- Redirects and localization fields

## Rich text safety
- Prefer structured rich-text JSON.
- Sanitize HTML server-side if HTML is unavoidable.
- Never execute scripts, event handlers, iframe embeds or arbitrary CSS from content.
- Allowlist safe link protocols and approved embed providers.

## Acceptance tests
- Create draft page → preview → publish → verify public route.
- Edit published page → verify public page remains unchanged until republished.
- Unpublish → verify public route is removed or returns configured not-found/redirect.
- Change navigation → verify public header/footer updates after cache invalidation.
- Attempt unauthorized publish → receive 403 and record no mutation.
