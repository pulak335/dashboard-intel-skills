---
name: security-review
description: Review the dynamic website and admin dashboard for common web application security risks.
---

# Security Review

## Threat model
Protect admin accounts, customer submissions, CMS content, media storage, API credentials, database records and deployment secrets.

## Mandatory controls
- Authentication and server-side authorization on every protected action.
- Least-privilege RBAC and MFA for privileged users where supported.
- CSRF protection appropriate to the auth/session architecture.
- Secure, HTTP-only, SameSite cookies; TLS in production.
- Zod validation and output encoding.
- ORM/parameterized database access.
- Rate limiting and abuse controls for public endpoints.
- Safe file upload: allowlisted formats, size limits, signature/content checks, randomized storage keys, malware scanning where available, and non-executable storage.
- Rich text sanitization and strict embed allowlists.
- Security headers and a carefully tested Content Security Policy.
- Secrets in secret manager/environment; rotate exposed credentials.
- Audit logging for privileged actions and data exports.
- Backups encrypted, access-controlled and restore-tested.
- Dependency and container scanning in CI.

## Review checklist
- Can anonymous users access admin data or draft content?
- Can an editor perform publisher/owner actions?
- Are object-level permissions checked, not just route access?
- Can uploaded content execute in the site origin?
- Can stored content inject script or unsafe URLs?
- Are login, reset and public form endpoints rate-limited?
- Are errors leaking tokens, SQL, paths or stack traces?
- Are exports and bulk actions permission-checked and audited?
- Are secrets absent from repository, logs and client bundles?

## Scope
Perform defensive review only on the user's own implementation or systems they are authorized to test. Do not run intrusive tests against the reference website. Report findings with severity, impact, evidence and remediation.
