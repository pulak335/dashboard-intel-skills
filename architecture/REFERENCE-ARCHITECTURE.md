# Reference Architecture

## High-level flow

```mermaid
flowchart TD
  Visitor[Public Visitor] --> Next[Next.js Public App]
  Admin[Admin User] --> AdminUI[Admin Dashboard]
  AdminUI --> Auth[Identity + Session]
  Next --> Services[Server-side Application Services]
  AdminUI --> Services
  Services --> RBAC[Authorization + Validation]
  RBAC --> DB[(PostgreSQL / Prisma)]
  Services --> Media[Object Storage / CDN]
  Services --> Cache[Cache / Revalidation]
  Services --> Mail[Email Provider]
  Services --> Analytics[Approved Analytics Provider]
  DB --> Published[Published CMS Data]
  Published --> Next
  Services --> Audit[Audit Log]
```

## Public request
1. Resolve requested slug.
2. Fetch published revision only.
3. Validate stored section data against its schema version.
4. Render the matching section component.
5. Generate page metadata.
6. Cache public response according to policy.

## Admin mutation
1. Verify session.
2. Check granular permission on the server.
3. Validate input with Zod.
4. Execute transaction.
5. Write audit event.
6. Invalidate affected cache tags/paths.
7. Return safe result.

## Suggested routes
### Public
- `/`
- `/[slug]`
- `/blog`
- `/blog/[slug]`
- `/search`
- `/contact`

### Admin
- `/admin`
- `/admin/pages`
- `/admin/pages/new`
- `/admin/pages/[id]`
- `/admin/navigation`
- `/admin/media`
- `/admin/blog`
- `/admin/forms`
- `/admin/forms/[id]/submissions`
- `/admin/users`
- `/admin/roles`
- `/admin/appearance`
- `/admin/seo`
- `/admin/settings`
- `/admin/analytics`
- `/admin/audit-logs`

## API outline
Use server actions for same-origin dashboard mutations when suitable. Use route handlers for external integrations and documented APIs.

| Method | Route | Permission |
|---|---|---|
| GET | `/api/public/pages/[slug]` | Public, published only |
| GET | `/api/public/navigation/[key]` | Public |
| POST | `/api/forms/[key]/submissions` | Public + rate limit |
| GET/POST | `/api/admin/pages` | `page.read` / `page.create` |
| PATCH/DELETE | `/api/admin/pages/[id]` | `page.update` / `page.delete` |
| POST | `/api/admin/pages/[id]/publish` | `page.publish` |
| POST | `/api/admin/media` | `media.upload` |
| GET | `/api/admin/audit-logs` | `audit.read` |

## Caching
- Cache only published public data.
- Keep draft/preview requests private and non-cacheable.
- Invalidate by page slug, page ID, navigation key and global settings tag.
- Ensure unpublish and permission changes invalidate relevant cached responses.
