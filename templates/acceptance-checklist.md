# Acceptance Checklist

## Public site
- [ ] All approved public pages exist.
- [ ] Public pages render published database content.
- [ ] Draft content is inaccessible to anonymous visitors.
- [ ] Navigation and footer are database-managed.
- [ ] Forms validate on client and server.
- [ ] SEO metadata, canonical, sitemap and robots are correct.
- [ ] Responsive behavior and error states are tested.

## Admin
- [ ] Authentication and session expiry work.
- [ ] Server-side permissions protect every operation.
- [ ] Pages can be drafted, previewed, published and unpublished.
- [ ] Section order and visibility can be managed.
- [ ] Navigation can be edited.
- [ ] Media uploads validate content and size.
- [ ] Users and roles are manageable by authorized roles.
- [ ] Audit logs capture privileged changes.
- [ ] Settings and SEO can be managed.
- [ ] Empty, loading, error and permission-denied states exist.

## Operations
- [ ] Environment variables are documented, no secrets committed.
- [ ] Database migrations are reproducible.
- [ ] Backups and restore are tested.
- [ ] Monitoring and error reporting are configured.
- [ ] Rollback plan exists.
- [ ] Critical/high security issues are resolved.
- [ ] User approved production deployment.
