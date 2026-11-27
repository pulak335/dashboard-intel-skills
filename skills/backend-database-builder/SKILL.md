---
name: backend-database-builder
description: Implement PostgreSQL/Prisma data models, validated server operations, APIs and secure persistence.
---

# Backend & Database Builder

## Core rules
- Use Prisma with PostgreSQL.
- Validate request bodies, query parameters and server-action inputs with Zod.
- Authenticate and authorize every protected operation on the server.
- Use transactions for multi-record changes.
- Use parameterized ORM queries; never concatenate untrusted SQL.
- Apply pagination limits and query allowlists.
- Return consistent errors without leaking stack traces or secrets.
- Add rate limiting to login, password reset, public forms and expensive endpoints.
- Keep audit events for privileged changes.

## Baseline entities
- User, Role, Permission, UserRole
- Page, PageRevision, PageSection
- NavigationMenu, NavigationItem
- MediaAsset
- SiteSetting
- Redirect
- FormDefinition, FormSubmission
- AuditLog
- ApiKey (only if required; store hashed keys and show secret once)

## Data lifecycle
- Editors create/update draft revisions.
- Authorized publishers publish or schedule content.
- Public rendering reads published revision only.
- Unpublish removes content from public output and invalidates caches.
- Slug changes create redirect records when appropriate.
- Soft-delete content when recovery/audit requirements justify it.

## API conventions
- Use resource-oriented routes and consistent status codes.
- Use cursor or bounded page pagination.
- Add idempotency keys for operations that may be retried.
- Never expose internal database IDs or fields unnecessarily.
- Document all endpoints and permission requirements.

## Database quality
- Add unique constraints for slug and key fields.
- Add indexes for public lookup, status, createdAt and foreign keys.
- Define delete behavior intentionally.
- Use migrations; never manually alter production schema.
- Test migrations against a disposable database before production.
