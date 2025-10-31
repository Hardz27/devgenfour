# Devgenfour Website Implementation Plan

## 1. Overview
- Build a responsive, SEO-focused marketing site and CMS that fulfils the PRD objectives around lead generation, credibility, and employer branding.
- Deliver the stack on Laravel 12 (PHP 8.3) with Blade, Bootstrap 5.x, and jQuery 3.x on the public site, plus a custom Laravel admin enhanced with Yajra DataTables for all content listings.
- Persist structured content in MySQL 8.x (InnoDB) and deploy to a FrankenPHP stack fronted by Caddy, with GitHub Actions automating CI/CD pipelines.

## 2. Solution Architecture
- **Application**: Monolithic Laravel 12 app with layered structure (Controllers -> Services -> Repositories -> Eloquent Models) and Blade templates.
- **Frontend**: Bootstrap 5 utilities, custom SCSS for the light blue design system, and ES modules bundled via Vite to manage jQuery plugins and bespoke scripts.
- **Admin UI**: Laravel Blade layouts with Bootstrap components, forming a lightweight alternative to Filament; DataTables integration handled via Yajra for server-side features.
- **Caching**: Laravel configuration, route, and view caching; Redis remains optional but can be introduced for staging and production. Use file cache locally for simplicity.
- **Media Handling**: Store uploads in storage/app/public with a public symlink. Apply spatie/laravel-image-optimizer during upload or scheduled optimisation runs.
- **Observability**: Use Laravel log channels (daily files) and reserve integration points for Sentry or similar monitoring to satisfy PRD telemetry needs.

## 3. Tech Stack and Key Packages
| Area | Choice | Notes |
| --- | --- | --- |
| Language/Runtime | PHP 8.3 | Required for Laravel 12 and FrankenPHP runtime. |
| Framework | Laravel 12.x | Provides queues, mail, validation, and policy support out of the box. |
| Frontend | Blade, Bootstrap 5.x, jQuery 3.x, Vite | Aligns with PRD design direction; consider Alpine.js only if interactions demand it. |
| Data tables | yajra/laravel-datatables:^11 | Supplies server-side processing, column toggles, and exports. |
| Auth and roles | Laravel Breeze scaffold + spatie/laravel-permission | Quick-start auth plus fine-grained policies. |
| Forms | Form Requests, honeypot, Google reCAPTCHA v3 | Protect contact and proposal forms against spam. |
| SEO | spatie/laravel-sitemap, spatie/schema-org, custom meta Blade components | Automates sitemap and schema requirements. |
| Content auditing | spatie/laravel-activitylog | Optional version history for CMS edits. |
| Testing | Pest, Laravel Dusk | Matches automated testing expectations from the PRD. |

## 4. Environment and Tooling
- **Local**: Docker compose (FrankenPHP, MySQL, Mailpit) or Laragon with FrankenPHP binary; Vite dev server for hot module reload; .env.example aligned to local services.
- **Staging/Production**: FrankenPHP replacing PHP-FPM behind Caddy or an Nginx proxy. Configure HTTP/2, TLS via Let's Encrypt, queue workers via Supervisor or systemd.
- **CI/CD**: GitHub Actions workflow (PHP 8.3) for linting, unit/feature tests, Dusk UI checks, asset build, and deployment packaging. Post-deploy step runs artisan migrate --force, caches, and frankenphp reload.
- **Version Control**: Conventional commits, feature branches, CODEOWNERS covering critical modules.

## 5. Data Model (Eloquent)
Create migrations and models for:
- **SiteSetting**: Logos, contact channels, social links, global SEO toggles.
- **Navigation**: Multi-level menu items with ordering and placement (header, footer, secondary).
- **Page**: Slugged pages with localized fields and JSON-driven sections for flexible layouts.
- **Service**: Core service details (name, slug, summary, body), highlight list, CTA text/link, related industries.
- **Industry**: Name, slug, description; pivot table to associate services.
- **CaseStudy**: Client, challenge, approach, solution, quantified results (JSON), hero media, related services.
- **Post**: Title, slug, excerpt, body (Markdown), featured image, status, published_at.
- **Category / Tag**: Post taxonomy relationships (many-to-many).
- **Author**: Name, role, bio, avatar, social links.
- **Job**: Role metadata, department, location, employment type, description, apply link or email.
- **Media**: Polymorphic attachments storing disk path, alt text, focal point, dimensions.
- **Testimonial / Logo**: Optional dedicated tables if not stored within section JSON.
- **Users and Roles**: Core auth tables with role/permission pivots.

Store translations either as separate locale columns (for example title_en, title_id) or via JSON with Laravel's HasTranslations trait.

## 6. Public Site Implementation
- **Routing**: Locale-prefixed routes (/{locale}) with fallback locale; slug-based route model binding for detail pages.
- **Blade Architecture**: Shared layout components (for example <x-layout>, <x-section.hero>, <x-ui.button>), a section renderer that maps Page JSON to Blade partials, and DRY partial usage for reuse.
- **Performance**: Defer non-essential scripts, use loading="lazy" and responsive image helpers, and load Bootstrap JS modules selectively.
- **Accessibility and SEO**: Semantic markup, ARIA only when needed, focus management, canonical tags, structured breadcrumbs, and schema.org data per page type.
- **Internationalisation**: Middleware to persist locale, lang/ resources for interface strings, translatable content fields, locale switcher in header, and localized sitemaps/canonicals.

## 7. Forms and Integrations
- **Contact / Request Proposal**: Form Requests, reCAPTCHA v3 verification, throttle middleware, optional DB storage of leads, transactional email via SendGrid or Mailgun, and GA4 event dispatch.
- **Careers**: Either deep link to ATS or provide in-app application with file uploads (validated MIME and size) and autoresponder.
- **Newsletter and WhatsApp**: Provide simple integration points; default to mailto link or embed script once provider confirmed.
- **Analytics**: GA4 snippet with consent banner. Search Console verification via meta tag or DNS record.
- **Sitemap and Robots**: Nightly scheduler command regenerates sitemap; ensure robots.txt blocks /admin/*.

## 8. Admin CMS
- **Authentication**: Guarded /admin routes, Breeze-derived views themed to match brand, optional two-factor support if security approves.
- **Dashboard**: High-level KPIs (recent leads, scheduled posts). Apply policies using spatie/laravel-permission.
- **Listings**: Yajra DataTables for Posts, Services, Case Studies, Jobs, Media, Users. Enable server-side search, multi-sort, column visibility, bulk actions, and CSV/Excel exports.
- **CRUD Forms**: Shared Blade form components, slug auto-generation with manual override, WYSIWYG editor (for example Trix) for rich text, and validation hints.
- **Media Library**: Dropzone or Bootstrap File Input for uploads, metadata editing, reuse across models, conversion hooks for optimization.
- **Workflow**: Draft, scheduled, and published scopes with queue-backed publish jobs. Provide signed preview URLs for unpublished content.

## 9. Internationalisation Strategy
- Detect locale from URL or Accept-Language header with fallback to default.
- Admin forms expose language tabs for translated fields; validation messages localized via Laravel resources.
- Generate localized slugs and ensure canonical tags point to language-specific URLs.
- Produce per-locale sitemaps and hreflang tags to avoid duplicate content penalties.

## 10. Performance, SEO, and Accessibility
- Set HTTP cache headers for static assets, enable Brotli and gzip compression in Caddy, and leverage FrankenPHP preloading.
- Schedule tasks for image optimisation, sitemap regeneration, queue monitoring, and backups.
- Execute Lighthouse CI in GitHub Actions to uphold thresholds (performance >= 85 on mobile).
- Ensure skip links, proper focus outlines, contrast checks, and accessible form error messaging.
- Implement schema for Organization, BreadcrumbList, Service, Article, FAQ, and JobPosting where applicable.

## 11. Security and Compliance
- Enforce HTTPS redirects, HSTS headers, secure cookies, and a Content Security Policy middleware.
- Validate, escape, and rate-limit all inputs; apply throttling to forms and admin auth.
- Use Laravel password hashing, queue-based email dispatch, and optional two-factor authentication for admins.
- Schedule encrypted daily database and storage backups with off-site replication.
- Log authentication attempts, admin edits, and failed jobs for auditability.

## 12. Testing and QA
- **Static Analysis**: Laravel Pint for style and PHPStan level 6 or higher for type checks.
- **Unit and Feature**: Pest tests covering services, controllers, policies, and localisation cases.
- **Browser**: Laravel Dusk for critical flows (lead submission, blog navigation, admin CRUD).
- **Accessibility**: Integrate axe-core with Dusk runs on key templates.
- **Performance**: Run Lighthouse scripts against staging builds for target pages.
- **CI Gates**: All test suites and linters must pass before merging; track code coverage in reports.

## 13. Deployment and Hosting (FrankenPHP)
- **Server Setup**: Caddy with the FrankenPHP module serving public/, automatic TLS, Brotli, and gzip. Optionally front with Cloudflare for CDN and WAF.
- **Build Pipeline**: GitHub Actions builds assets (npm ci && npm run build), installs dependencies (composer install --no-dev --optimize-autoloader), packages artefacts, and deploys via SSH or rsync.
- **Post-Deploy Hooks**: Run migrations, cache commands, php artisan queue:restart, and signal FrankenPHP to reload.
- **Monitoring**: Health endpoint /health checks DB, cache, and queue. Integrate Sentry DSN and forward logs to a central collector if available.

## 14. Timeline (8 Weeks)
1. **Week 1 - Discovery and Architecture**: Confirm sitemap and IA, finalise data model, set up repository, pipelines, and coding standards.
2. **Weeks 2-3 - Design System and Public Pages**: Implement layouts, components, Home, Services, Case Study templates, and localisation scaffolding.
3. **Weeks 4-5 - CMS and Admin Features**: Build admin auth, permissions, Yajra DataTables listings, CRUD forms, and media library.
4. **Week 6 - Integrations and Polish**: Wire up contact forms, SMTP, GA4, sitemap generator, reCAPTCHA, and WhatsApp link.
5. **Week 7 - QA and Optimisation**: Run automated tests, accessibility audit, performance tuning, security hardening, backup verification.
6. **Week 8 - Launch Readiness**: Import final content, stakeholder UAT, infrastructure checks, go-live, and post-launch monitoring.

## 15. Open Questions and Assumptions
- Await confirmation on newsletter provider and ATS integration; placeholders remain until decided.
- Multilingual content availability at launch must be validated; implementation supports it but content entry is a dependency.
- Redis is optional; confirm production caching requirements before provisioning.
- Legal copy delivery timeline impacts Privacy, Terms, and Cookies pages.
