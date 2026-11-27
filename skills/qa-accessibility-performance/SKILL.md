---
name: qa-accessibility-performance
description: Test functionality, responsive behavior, accessibility, SEO and performance of the public website and admin dashboard.
---

# QA, Accessibility & Performance

## Test pyramid
- Unit: validation schemas, permissions, section renderers and utilities.
- Integration: services, database transactions, publishing and cache invalidation.
- E2E: public journeys and admin create/edit/preview/publish flows.

## Required scenarios
- Public page loads for every published slug.
- Draft page is not accessible to anonymous users.
- Admin login, logout, session expiry and role restrictions work.
- Editor cannot publish if permission is absent.
- Publisher can publish an approved revision.
- Media upload rejects unsupported and oversized files.
- Form validation works on client and server.
- Navigation and global settings update after publish.
- Search, filtering, pagination and empty states work.
- Slug change preserves intended redirect behavior.
- Mobile layouts work at narrow, medium and wide widths.
- Keyboard-only navigation and visible focus work.
- 404, 500, loading and offline/error states are understandable.

## Accessibility
Aim for WCAG 2.2 AA:
- Semantic HTML and landmarks
- Labels and accessible names
- Keyboard access and focus management
- Contrast checks
- Alt text and decorative-image handling
- Reduced-motion support
- Error messages associated with fields

## SEO
- Unique title and description
- Canonical URL
- Correct robots directives
- XML sitemap of published pages
- Open Graph/Twitter metadata
- Structured data only when accurate
- Heading hierarchy and descriptive links

## Performance
- Use optimized responsive images.
- Avoid unnecessary client JavaScript.
- Measure Core Web Vitals with real or lab data and label the source.
- Cache public published content; invalidate on publish.
- Avoid N+1 queries and oversized payloads.

## Output
Publish test commands, pass/fail summary, evidence, defects, severity and untested areas.
