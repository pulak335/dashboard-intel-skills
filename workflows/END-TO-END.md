# End-to-End Implementation Workflow

## Gate 0 — Discovery
Input: public URL, permission confirmation and desired scope.
Output: scope note, constraints and crawl plan.
Stop if URL is absent or access is restricted.

## Gate 1 — Analysis
- Inspect public pages at agreed scope.
- Create page inventory and component map.
- Document observed user journeys and visible functionality.
- Produce analysis report and confidence/unknowns.
Approval: user approves findings and intended feature set.

## Gate 2 — Product and design
- Convert features into user stories and acceptance criteria.
- Define page templates, section types and original design tokens.
- Confirm languages, user roles, forms, integrations and analytics.
Approval: user approves scope and design direction.

## Gate 3 — Architecture
- Create route map, ERD, RBAC matrix and API contract.
- Decide auth provider, storage, email, hosting and cache.
- Define migration, backup, restore and rollback plan.
Approval: user approves architecture and any paid services.

## Gate 4 — Build foundation
- Scaffold Next.js App Router with TypeScript.
- Configure lint, formatting, environment validation and CI.
- Add Prisma, PostgreSQL and first migration.
- Add auth, RBAC and audit logging.

## Gate 5 — CMS and dashboard
- Implement pages/revisions/sections.
- Implement navigation, media and settings.
- Implement editor, preview and publish flow.
- Add role-aware dashboard navigation and server checks.

## Gate 6 — Public site
- Build public templates and typed section renderers.
- Render published content only.
- Add metadata, sitemap, robots, redirects and forms.
- Add caching and invalidation.

## Gate 7 — Verification
- Unit, integration and Playwright E2E tests.
- Accessibility and responsive checks.
- Security review and dependency scan.
- Verify admin edits flow to the public site.
- Fix critical/high defects before release.

## Gate 8 — Release and handover
- Stage deployment, run migrations, smoke test.
- Obtain approval before production cutover.
- Document rollback, backup and restore.
- Provide admin training and known limitations.
