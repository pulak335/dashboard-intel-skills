---
name: public-website-analyzer
description: Analyze a public website's visible pages, information architecture, UI patterns, responsive behavior and observable interactions.
---

# Public Website Analyzer

## Goal
Create a reproducible, evidence-based analysis of a user-supplied public website. This skill is for observation and product discovery, not unauthorized penetration testing or asset extraction.

## Inputs
- Public URL
- Scope and permission
- Optional target devices, languages and competitor/reference URLs

## Procedure
1. Normalize the URL; record canonical host and redirect destination.
2. Check robots.txt and sitemap.xml when available. Follow site terms and crawl directives. Do not bypass restrictions.
3. Discover pages from sitemap, visible menus, footer links and same-origin internal links.
4. Limit crawl depth and request rate. Deduplicate canonical URLs and query variants.
5. Inspect page types: home, listing, detail, about, contact, pricing, article, search, account/login (only the public shell), legal and error pages.
6. For each representative page record:
   - URL, page title, purpose and audience
   - Header, navigation, hero, content sections, sidebar, footer
   - Layout grid, typography roles, color roles, spacing and imagery style
   - Responsive changes at desktop/tablet/mobile
   - Visible interactions and their observed outcomes
   - Forms and fields, without submitting real personal data
   - Metadata, heading hierarchy, image alt text and link labels
   - Loading, empty, error and success states when observable
7. Use browser developer tools only for ordinary public rendering diagnostics. Do not enumerate hidden endpoints, inspect secrets, or attempt access escalation.
8. Capture screenshots only where permitted; store references and viewport dimensions.
9. Mark each conclusion `Observed`, `Inferred` or `Unknown`, with confidence `High`, `Medium` or `Low`.
10. Produce the report and feature matrix.

## Analysis dimensions
- Information architecture: navigation depth, page families, taxonomy, footer structure.
- UX: primary user journeys, calls to action, friction, consistency and responsive affordances.
- Visual system: layout, typography scale, color roles, border/radius/shadow patterns, image ratios.
- Functionality: search, filters, pagination, tabs, accordions, carousels, forms and account entry points.
- Content: content types, fields, relationships, localization and publishing freshness.
- SEO: title, description, canonical, robots, headings, structured data, internal linking and sitemap.
- Accessibility: landmarks, keyboard reachability, focus visibility, labels, contrast concerns and alt text.
- Performance: perceived loading, image formats/sizes, layout shifts and publicly measurable metrics if tools allow.

## Safety constraints
- Do not log in, create accounts, submit purchases, send messages, or trigger irreversible actions.
- Do not collect or reproduce personal data.
- Do not scrape at high volume or evade rate limits.
- Do not copy source code, proprietary assets or protected text.
- If blocked, stop and report the limitation; never try to circumvent it.

## Output
- Executive summary
- Scope, date and limitations
- Page inventory
- Page-type/component map
- User journey map
- Feature matrix
- Design-token proposal (descriptive, not copied branding)
- SEO/accessibility/performance observations
- Unknowns and questions
- Evidence links and confidence levels

## Acceptance criteria
A second developer should be able to understand what was observed, what remains unknown, and what must be built without guessing.
