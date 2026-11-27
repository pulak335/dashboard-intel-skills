---
name: admin-dashboard-builder
description: Build a secure, role-aware admin control center for managing all supported website modules.
---

# Admin Dashboard Builder

## Admin modules
1. Overview: published pages, drafts, recent activity, form submissions and operational alerts.
2. Pages: create/edit, slug, template, sections, preview, publish, schedule, unpublish and archive.
3. Section builder: reorder sections, enable/disable, configure typed blocks and preview.
4. Navigation: header/footer menus, nested items, internal/external links and ordering.
5. Media library: upload, folders/tags, alt text, dimensions, usage references and safe deletion.
6. Blog/content: categories, tags, authors, articles, related content and publishing workflow.
7. Forms: definitions, fields, validation rules, submissions, spam status and export permissions.
8. Users: invite, deactivate, assign roles and review access history.
9. Roles & permissions: role matrix and least-privilege defaults.
10. Appearance: approved theme tokens, logo, favicon and layout options.
11. SEO: per-page metadata, canonical, social cards, redirects, sitemap and robots controls.
12. Global settings: site name, locale, timezone, contact details and integrations.
13. Analytics: aggregated traffic and conversion metrics from an approved analytics provider.
14. Audit log: actor, action, entity, timestamp, outcome and safe before/after summary.
15. System: health status, backup status, cache operations and environment diagnostics without revealing secrets.

## UX requirements
- Search, filter, sort and pagination on large collections.
- Clear save/publish states and unsaved-change warnings.
- Preview before publish.
- Confirm destructive operations and explain consequences.
- Empty, loading, error and permission-denied states.
- Accessible forms and keyboard support.
- Responsive admin layout.

## Permissions
Use granular permissions, not only role-name checks. Example:
- `page.read`, `page.create`, `page.update`, `page.delete`, `page.publish`
- `media.read`, `media.upload`, `media.delete`
- `navigation.manage`
- `user.manage`, `role.manage`
- `settings.manage`
- `audit.read`
- `form.submissions.read`, `form.submissions.export`

Suggested roles:
- Owner: all permissions
- Administrator: operational administration, but no ownership transfer
- Editor: manage content and media, cannot manage users/roles
- Publisher: review and publish content
- Analyst: read-only analytics and reports
- Support: limited user/form support access

## Security requirements
- Enforce permissions on server operations and data access.
- Protect admin routes with authentication and authorization.
- Require MFA for privileged accounts when supported.
- Log role changes, publishing, deletion, settings changes and exports.
- Do not show secrets after initial creation.
- Avoid unrestricted HTML, SQL, shell commands or arbitrary script fields in CMS.
