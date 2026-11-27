---
name: website-intelligence-orchestrator
description: Orchestrate public website analysis and build a fully dynamic Next.js website controlled through a secure admin dashboard.
---

# Website Intelligence — Main Skill

## Mission
Given a public website URL, inspect its publicly accessible experience, document its structure and observable behavior, then plan and implement an original, maintainable Next.js website with a secure admin control center. The admin must control public content and supported site settings without editing code.

## Operating principles
1. **Evidence before assumptions.** Distinguish observed facts, inferred behavior and unknowns. Attach a URL and observation note to important findings.
2. **Public-only inspection.** Do not bypass login, paywalls, CAPTCHA, rate limits, robots restrictions or technical access controls. Do not probe private endpoints or hidden systems.
3. **Respect IP and privacy.** Use the reference site to understand broad information architecture and user flows. Do not copy proprietary code, protected copy, brand identity, photography or assets unless the user owns or has licensed them.
4. **Plan before building.** Deliver an analysis and implementation plan, then wait for approval before major implementation or destructive actions.
5. **Dynamic means database-backed.** Public-facing pages, navigation, reusable sections, media, SEO, forms and global settings must be manageable through authorized admin workflows where applicable.
6. **Secure by default.** Enforce authorization on the server, validate all input, protect uploads, rate-limit sensitive routes and log privileged changes.
7. **No false completion claims.** Report what was tested, what was not tested, and any remaining limitations.

## Required inputs
- Target public URL (required before scanning).
- Optional: brand name, target audience, required pages, preferred visual direction, hosting constraints, integrations, languages, and user roles.
- If URL is missing, ask for it. Do not invent a target.

## Workflow
### Phase 1 — Scope and permission
- Confirm the target URL and that the user is authorized to use it as a reference.
- Define scope: homepage only or all discoverable public pages; desktop/mobile; languages; forms and interactive flows.
- Respect robots.txt, terms, rate limits and access controls. Use conservative request rates.

### Phase 2 — Public website reconnaissance
Delegate to `skills/public-website-analyzer/SKILL.md`.
- Inspect sitemap.xml and robots.txt where available and permitted.
- Build a page inventory from visible navigation, internal links and sitemap.
- Inspect representative pages at desktop and mobile sizes.
- Record navigation, content hierarchy, visible components, interactions, responsive behavior, accessibility cues, metadata and performance observations.
- Do not submit forms with real personal data or trigger purchases, account creation, messages or other side effects.
- Mark inaccessible or unverified features as unknown.

### Phase 3 — Findings and product definition
- Produce `templates/analysis-report.md` and `templates/page-inventory.csv`.
- Create a feature matrix with: feature, evidence, proposed behavior, admin control, data model, priority and acceptance test.
- Identify reusable page templates and components.
- Propose an original visual system rather than a pixel-perfect protected copy.
- Highlight assumptions, risks, dependencies and open questions.

### Phase 4 — Architecture
Delegate to `skills/architecture-planner/SKILL.md`.
- Design the Next.js App Router application, PostgreSQL schema, Prisma models, API/server actions, authentication, RBAC, media storage, caching and deployment.
- Map every admin-editable field to a database field and public rendering location.
- Define draft/publish and preview behavior.
- Wait for approval of the architecture and scope.

### Phase 5 — Implementation
Delegate to:
- `skills/frontend-builder/SKILL.md`
- `skills/backend-database-builder/SKILL.md`
- `skills/admin-dashboard-builder/SKILL.md`
- `skills/dynamic-cms-builder/SKILL.md`

Implement in small vertical slices:
1. Foundation, environment validation and database.
2. Authentication, roles and audit logging.
3. CMS models and admin shell.
4. Pages, sections, navigation and media.
5. Public rendering and SEO.
6. Forms, submissions and integrations.
7. Preview, publishing, caching and invalidation.
8. Analytics and operational settings.

### Phase 6 — Verification
Delegate to `skills/qa-accessibility-performance/SKILL.md` and `skills/security-review/SKILL.md`.
- Run typecheck, lint, unit, integration and browser tests.
- Verify every admin edit is reflected on the public site after publish.
- Test unauthorized access and role boundaries.
- Check mobile, keyboard, accessibility, metadata, sitemap, robots and error states.
- Produce a test report and unresolved-issues list.

### Phase 7 — Handover
Provide:
- Architecture and data-flow diagram (Mermaid).
- Page and feature inventory.
- Admin module guide.
- Environment variable reference without secrets.
- Database migration and backup instructions.
- Deployment and rollback steps.
- Test results and known limitations.

## Required deliverables
1. Public website analysis report with evidence and confidence.
2. Page inventory and interaction matrix.
3. Original design system and component map.
4. Approved architecture and database schema.
5. Working public website and admin dashboard.
6. Role/permission matrix and audit log.
7. Automated tests and security checklist.
8. Deployment and maintenance guide.

## Quality gates
- No editable public content hard-coded in React components.
- No admin authorization enforced only in the client.
- No secrets committed to source control.
- No unvalidated HTML or unsafe rich-text rendering.
- No upload accepted based only on filename or browser MIME type.
- No public form without server validation and abuse controls.
- No destructive migration or production action without approval.
