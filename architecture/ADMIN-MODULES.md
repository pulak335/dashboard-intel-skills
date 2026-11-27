# Admin Dashboard Module Specification

| Module | Main screens | Key actions | Suggested permission |
|---|---|---|---|
| Overview | KPIs, activity, alerts | View metrics | `dashboard.read` |
| Pages | List, editor, preview | CRUD, submit, publish | `page.*` |
| Section Builder | Block palette, reorder | Add/edit/reorder/toggle | `page.update` |
| Navigation | Header/footer menus | Nest, reorder, enable | `navigation.manage` |
| Media | Library, upload dialog | Upload, tag, edit alt, delete | `media.*` |
| Blog | Articles, categories, tags | CRUD, schedule, publish | `content.*` |
| Forms | Form builder, submissions | Configure, review, export | `form.*` |
| Users | User list, invite, profile | Invite, deactivate, assign role | `user.manage` |
| Roles | Role matrix | Grant/revoke permissions | `role.manage` |
| Appearance | Theme, logo, favicon | Edit approved tokens | `appearance.manage` |
| SEO | Defaults, page metadata, redirects | Edit metadata and redirects | `seo.manage` |
| Settings | General, locale, integrations | Update configuration | `settings.manage` |
| Analytics | Traffic, conversions | View reports | `analytics.read` |
| Audit Logs | Activity table | Search/filter/export | `audit.read` |
| System | Health, backup, cache | Diagnostics and approved operations | `system.manage` |

## Dashboard UX
- Sidebar grouped by content, users, configuration and system.
- Global search for pages and content.
- Tables support filtering, sorting and pagination.
- Page editor uses tabs: Content, SEO, Publishing, History.
- Preview is available before publishing.
- Destructive actions require confirmation and audit records.
- Show only modules the current user is allowed to access; still enforce access server-side.
