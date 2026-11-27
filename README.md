# Dashboard Intel Skills

A modular workflow for analyzing **public websites** and building original, fully dynamic Next.js applications with secure admin dashboards.

## Important boundaries

- Analyze only public pages and assets that are accessible without bypassing authentication, paywalls, CAPTCHAs, robots restrictions, or other access controls.
- Do not attempt to discover private APIs, credentials, hidden admin routes, or personal data.
- Treat the target website as reference material. Recreate general layout patterns and functionality, but do not copy protected text, logos, images, branding, source code, or proprietary assets without permission.
- Never claim that a scan is exhaustive. Record pages visited, limitations, confidence, and unknowns.
- Do not deploy, overwrite production data, send messages, or incur paid service costs without explicit user approval.

## Install with Skills CLI

This repository is public and can be installed directly from GitHub using its owner/repository identifier:

```bash
npx skills add pulak335/dashboard-intel-skills
```

To install globally and accept the CLI prompts automatically (matching the previous install behavior), use:

```bash
npx skills add pulak335/dashboard-intel-skills -g -y
```

The `pulak335/` owner prefix is required for GitHub shorthand; `dashboard-intel-skills` by itself is not a unique source identifier. The CLI can discover the skills in this repository. For details about the CLI and supported agents, see [Skills](https://skills.sh/).

## Package contents

- `SKILL.md`: project-wide orchestrator and rules.
- `skills/*/SKILL.md`: focused skills for research, architecture, implementation, CMS, QA, and security.
- `architecture/`: reference architecture, data model, and API outline.
- `workflows/`: repeatable end-to-end workflow.
- `templates/`: analysis report, page inventory, acceptance checklist, and environment template.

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

## Use in a project

After installation, ask your coding agent to read the installed skill's `SKILL.md` and relevant child skills. If using the repository directly, start with the root `SKILL.md` and then consult the focused skills under `skills/`.

## First task prompt

> Read the Dashboard Intel Skills orchestrator and all relevant child skills. Analyze the public website at [URL]. Produce the page inventory, evidence-based analysis report, feature matrix, original design proposal, and architecture plan. Do not begin major implementation until I approve the plan.

## Definition of done

A website is not considered fully dynamic merely because it has an admin page. Every editable public-facing field must be persisted, validated, permission-checked, exposed through a controlled server-side interface, and verified on the public site after publishing.
