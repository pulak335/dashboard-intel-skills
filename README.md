# Website Intelligence — Antigravity Skills Package

A modular workflow for analyzing **public websites** and building an original, fully dynamic website with a centrally managed admin dashboard.

## Important boundaries
- Analyze only public pages and assets that are accessible without bypassing authentication, paywalls, CAPTCHAs, robots restrictions, or other access controls.
- Do not attempt to discover private APIs, credentials, hidden admin routes, or personal data.
- Treat the target website as reference material. Recreate general layout patterns and functionality, but do not copy protected text, logos, images, branding, source code, or proprietary assets without permission.
- Never claim that a scan is exhaustive. Record pages visited, limitations, confidence, and unknowns.
- Do not deploy, overwrite production data, send messages, or incur paid service costs without explicit user approval.

## Package contents
- `SKILL.md`: orchestrator and project-wide rules.
- `skills/*/SKILL.md`: focused skills for research, architecture, implementation, CMS, QA and security.
- `architecture/`: reference architecture, data model and API outline.
- `workflows/`: repeatable end-to-end workflow.
- `templates/`: analysis report, page inventory, acceptance checklist and environment template.

## Recommended stack
- Next.js App Router + TypeScript
- Tailwind CSS + shadcn/ui
- PostgreSQL + Prisma
- Auth.js or a vetted OIDC provider
- Zod validation
- S3-compatible object storage or Cloudinary
- Playwright for browser testing
- Vitest for unit tests

The package intentionally does not pin versions. Select mutually compatible stable versions at implementation time and commit the lockfile.

## Install in a project
Copy this folder into the repository, then configure your coding agent to read `SKILL.md` first. In Antigravity, add the skill files to the project context/rules area supported by your installed version, or keep them in the repository and explicitly instruct the agent to follow them.

## First task prompt
> Read `website-intelligence-skills/SKILL.md` and all relevant child skills. Analyze the public website at [URL]. Produce the page inventory, evidence-based analysis report, feature matrix, original design direction, architecture proposal, and implementation plan. Do not start coding until I approve the plan.

## Definition of done
A website is not considered fully dynamic merely because it has an admin page. Every editable public-facing field must be persisted, validated, permission-checked, exposed through a controlled server-side data layer, and rendered on the public site. Include draft/published states, preview, audit trail, error states, tests and safe defaults.
