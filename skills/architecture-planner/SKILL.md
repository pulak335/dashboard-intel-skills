---
name: architecture-planner
description: Design a secure, maintainable Next.js App Router architecture and database model for a dynamic CMS-controlled website.
---

# Architecture Planner

## Default architecture
- Next.js App Router + TypeScript
- PostgreSQL + Prisma
- Server Components by default; Client Components only for interactive UI
- Server Actions for same-app mutations where appropriate; route handlers for public APIs/webhooks
- Zod schemas at every trust boundary
- Auth.js or managed OIDC; secure, HTTP-only cookies
- RBAC enforced in server services and route handlers
- S3-compatible media storage or Cloudinary
- Redis/managed cache only when justified
- Playwright + Vitest

## Layers
1. Presentation: public pages, admin UI, reusable components.
2. Application: use cases, server actions, route handlers.
3. Domain: page, section, navigation, media, user, form and publishing rules.
4. Persistence: Prisma repositories and PostgreSQL.
5. Infrastructure: identity provider, storage, email, analytics, cache and monitoring.

## Suggested repository layout
```text
src/
  app/
    (public)/
    (auth)/
    admin/
    api/
  components/
    public/
    admin/
    ui/
  features/
    pages/
    sections/
    navigation/
    media/
    forms/
    users/
    settings/
  lib/
    auth/
    db/
    permissions/
    validation/
    storage/
    cache/
  server/
    services/
    repositories/
  types/
prisma/
  schema.prisma
  migrations/
tests/
  unit/
  integration/
  e2e/
```

## Design decisions
- Use a page-template plus typed-section model; avoid arbitrary executable code in CMS content.
- Use explicit block types such as `hero`, `richText`, `featureGrid`, `faq`, `testimonial`, `cta`, `imageText`, and `gallery`.
- Store section data as validated JSON with a versioned schema, or use normalized tables for complex relational content.
- Separate draft and published content. Public routes read only published revisions.
- Preview uses an authenticated, short-lived, signed token; never expose drafts to anonymous visitors.
- Use stable slugs and unique constraints. Handle redirects when slugs change.
- Invalidate relevant caches after publish, unpublish, navigation or global-setting changes.
- Add optimistic concurrency/version fields to prevent overwriting another editor's changes.
- Keep secrets in environment variables or a secret manager.

## Required design artifacts
- Context and container diagram
- Data-flow diagram
- Entity relationship diagram
- Route map
- RBAC matrix
- API contract
- Cache/invalidation strategy
- Backup, restore and rollback strategy
- Threat model and assumptions

## Architecture approval gate
Do not implement until the user approves:
- required modules and roles
- database approach
- public page types
- hosting and storage assumptions
- external integrations and their costs
