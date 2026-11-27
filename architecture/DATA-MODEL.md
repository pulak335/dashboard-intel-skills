# Data Model Blueprint

This is a logical blueprint; refine relationships and field types in Prisma before migration.

| Entity | Important fields | Purpose |
|---|---|---|
| User | id, email, name, status, createdAt | Admin identity |
| Role | id, key, name | Role grouping |
| Permission | id, key, description | Granular capability |
| UserRole | userId, roleId | User-role join |
| RolePermission | roleId, permissionId | Role-permission join |
| Page | id, slug, type, status, currentPublishedRevisionId | Page identity |
| PageRevision | id, pageId, version, title, description, contentJson, createdBy, publishedAt | Draft/published revision |
| PageSection | id, revisionId, type, order, enabled, dataJson, schemaVersion | Typed page blocks |
| NavigationMenu | id, key, name, location | Header/footer menu |
| NavigationItem | id, menuId, parentId, label, href, order, enabled | Nested navigation |
| MediaAsset | id, storageKey, url, mimeType, size, altText, uploadedBy | Media metadata |
| SiteSetting | key, valueJson, updatedBy | Global settings |
| Redirect | id, fromPath, toPath, statusCode | Slug redirects |
| FormDefinition | id, key, schemaJson, enabled | Public form schema |
| FormSubmission | id, formId, payloadJson, status, createdAt | Form submissions |
| AuditLog | id, actorId, action, entityType, entityId, metadataJson, createdAt | Admin audit trail |

## Key constraints
- Unique `Page.slug`, `NavigationMenu.key`, `FormDefinition.key`, `SiteSetting.key`.
- Index `Page.status`, `PageRevision.pageId`, `PageSection.revisionId`, `AuditLog.createdAt`, `FormSubmission.formId`.
- Use foreign keys and deliberate delete policies.
- Store only necessary personal data; define retention and export policies.
- Do not store raw passwords. Delegate identity to a vetted auth provider or use a standard password-hashing library.
- Avoid storing secrets in `SiteSetting.valueJson`; use a secret manager.
- Consider locale columns or translation tables if multilingual content is required.
