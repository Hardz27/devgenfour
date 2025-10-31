# Product Requirements Document (PRD)

## 1. Executive Summary

**Product**: Devgenfour Company Website (responsive, SEO‑ready, CMS‑driven).
**Goal**: Strengthen credibility, acquire qualified B2B leads, and support employer branding.
**Design Style**: Elegant, clean, and professional with **light‑blue accents**.
**Tech Stack**: **Laravel 11 + Blade + Bootstrap 5.x + jQuery 3.x**.
**Admin Panel**: Laravel admin (Filament/Nova) with **DataTables** for all data management screens.

---

## 2. Objectives & KPIs

**Business Objectives**

1. Drive qualified inbound leads from organic & direct channels.
2. Position Devgenfour as a senior, trustworthy software house.
3. Support talent acquisition and employer branding.

**KPIs (quarterly, baseline = launch week)**

* 3–5 qualified leads/week via forms/WhatsApp/Email.
* Primary CTA CTR ≥ 3% on Services & Case Studies.
* Core Web Vitals (mobile): LCP ≤ 2.5s, CLS ≤ 0.1, INP ≤ 200ms.
* ≥10 non‑branded keywords in Top‑10 (GSC).
* ≥30% new applicants mention the website as the source.

---

## 3. Scope

**In‑scope**

* Design system (color, typography, components) with light‑blue accents.
* Website build using **Laravel 11 (Blade)**, **Bootstrap 5.x**, **jQuery 3.x**.
* **Admin panel** for content management using **Filament/Nova**; **all index/listing screens must use DataTables** (server‑side where applicable) for search, sort, pagination, and column visibility.
* Core pages (see Sitemap), Blog/Insights, Case Studies, Contact & Request Proposal forms.
* Integrations: GA4, Google Search Console, reCAPTCHA, SMTP (SendGrid/Mailgun), optional WhatsApp link.
* Technical SEO & schema.org, sitemap.xml, robots.txt.
* **Internationalization scaffold** (ID/EN) via Laravel `lang/`.
* CI/CD via GitHub Actions; deploy to Nginx + PHP‑FPM; SSL; automated DB/storage backups.

**Out‑of‑scope (future)**

* Client portal, custom chatbot, project cost calculator.
* Advanced CRM integration (HubSpot/Salesforce) post‑MVP research.

---

## 4. Primary Personas

1. **B2B Decision Maker** (Founder/CTO/IT Manager) — seeks credibility, time‑to‑value, pricing range, and proof of experience.
2. **Procurement/Non‑Tech Stakeholder** — needs compliance, methodology, SLA, and legal footprint.
3. **Candidates** — look for culture, stack, benefits, and hiring process.

---

## 5. Information Architecture & Sitemap

* **Home**: Value prop, hero CTAs, services overview, industries, client logos, featured case studies, testimonials.
* **About**: Mission, values, methods, certifications, leadership/team, milestones.
* **Services** (hub + detail pages): Discovery/Consulting, Web, Mobile, Cloud/DevOps, QA & Automation, Maintenance.
* **Industries**: Fintech, Health, Education, Retail, Public, etc.
* **Case Studies**: Listing + detail (problem → approach → solution → measurable results, stack, duration, testimonial).
* **Tech Stack**: FE/BE/Data/Cloud/QA and certifications.
* **Blog/Insights**: Categories, tags, author pages.
* **Careers**: Culture, openings, hiring process, apply link.
* **Contact / Request Proposal**: Form, office info, map, business hours, WhatsApp/Email.
* **Legal**: Privacy, Terms, Cookies.

Breadcrumbs and consistent secondary nav on Services/Case Studies/Blog.

---

## 6. Content & Copy Guidelines

**Tone**: Professional, concise, outcome‑driven, evidence‑based.
**Home Hero**: 8–12 word headline + subheadline + primary CTA (Request Proposal) + secondary CTA (View Case Studies).
**Case Study**: Problem → Approach → Solution → Results (quantified KPIs: e.g., “−38% incidents, +22% conversion, −30% TTM”).
**SEO**: One focus keyword/page, 2–3 supporting; single H1; semantic H2/H3; meta title ≤60 chars, meta description 150–160 chars.
**Word Count**: Services 700–1,200; Blog 1,200–1,800; Case Studies 600–1,000.
**Media**: Real team photos, light illustrations, iconography consistent with light‑blue accent.

---

## 7. Visual Design System

**Palette**

* Primary: **#56CCF2** (Light Blue) / Hover: #2D9CDB
* Dark Neutral: #0F172A; Light Neutral: #F8FAFC
* Feedback: Success #22C55E; Warning #F59E0B; Error #EF4444

**Typography**

* Headings: Inter/Plus Jakarta Sans 600–700
* Body: Inter/Source Sans 400–500; line‑height ≥1.6

**Components**

* Sticky app bar, Services mega menu, rounded CTAs (radius 14–16px), soft‑shadow cards (radius 16–20px), testimonial slider, logo grid, stats counter, tabs, accordion FAQ.

**Motion & Accessibility**

* Subtle micro‑interactions (150–250ms). WCAG 2.2 AA contrast; clear focus states; keyboard navigable; alt text for media.

---

## 8. Functional Features

* **Admin Panel**: Role/permission (spatie), CRUD for Pages, Services, Case Studies, Posts, Media, Jobs. **All listings use DataTables** (server‑side processing for large datasets) with:

  * Global & per‑column search, multi‑column sort, pagination, column visibility, export (CSV/Excel), and bulk actions.
  * Row‑level actions (View/Edit/Delete); status filters; date range filters.
* **Forms**: Contact & Request Proposal (name, email, company, project type, budget range, message), validation, reCAPTCHA v3, honeypot, rate limiting; SMTP via SendGrid/Mailgun; optional WhatsApp deep link.
* **Blog**: Categories, tags, authors, related posts, code blocks, table of contents.
* **Case Studies**: KPI fields, stack, timeline, team roles, testimonial.
* **Site Search**: Basic (Scout + Meilisearch/Algolia optional).
* **Localization**: i18n scaffold for ID/EN.
* **Cookie Banner**: Consent handling; Privacy/Terms pages.

---

## 9. Integrations

* **Analytics**: GA4 + GTM; Google Search Console.
* **Email**: SendGrid/Mailgun (SMTP/API) with SPF/DKIM.
* **Maps**: Google Maps Embed.
* **ATS**: Workable/Greenhouse (optional) or structured mailto.

---

## 10. Non‑Functional Requirements & Performance Targets

* **Performance**: LCP ≤ 2.5s (mobile), CLS ≤ 0.1, INP ≤ 200ms; **TTFB 200–300ms** (Nginx + PHP‑FPM + OPcache; route/config/view cache; optional full‑page cache on public pages).
* **SEO Tech**: Blade SSR, canonical, schema (Organization, Breadcrumb, Article, Service), sitemap.xml, robots.txt.
* **Security**: HTTPS, HSTS, CSP, X‑Frame‑Options, X‑Content‑Type‑Options; Laravel CSRF; input validation/sanitization; throttle; reCAPTCHA.
* **Reliability**: Uptime ≥ 99.9%/mo; daily **DB & storage** backups; rollback plan (previous release + DB snapshot).
* **Compatibility**: Chrome/Safari/Firefox/Edge; 320–1440px viewports; Bootstrap grid.
* **Observability**: Structured logs (JSON), Sentry for error monitoring.
* **Maintainability**: PSR‑12 code style, modular Blade components/partials, service classes, repository pattern where relevant.

---

## 11. Technical Architecture

* **Application**: **Laravel 11**, PHP **8.3+**, Blade, **Bootstrap 5.x**, **jQuery 3.x**, Bootstrap Icons/Feather.
* **Admin**: **Filament (recommended)** / Laravel Nova + **DataTables** (Yajra/DataTables.net) with server‑side mode for large tables.
* **Data**: MySQL 8 / PostgreSQL 15; Redis for cache & queues.
* **Caching**: Route/config/view cache, OPcache; image optimization (spatie/image); CDN (Cloudflare) for static assets.
* **Deployment**: GitHub Actions → Laravel Forge/Envoy → staging & production; Nginx + PHP‑FPM; optional S3‑compatible storage.
* **Search**: Laravel Scout + Meilisearch/Algolia (optional).

---

## 12. Content Model (Eloquent)

**Core Models**: SiteSetting, Navigation, Page, Service, CaseStudy, Post, Category, Tag, Author, Job, Media.
**Sections** (JSON + Blade partials): Hero, FeatureList, Steps, Stats, Testimonial, LogoGrid, CTA, Pricing, FAQ, ContactSection.

---

## 13. Key User Flows

**Lead Gen**: Landing → Services → Case Study → Contact/Request Proposal → email notification + log to sheet/CRM (optional).
**Hiring**: Home → Careers → Job Detail → Apply (ATS/email) → auto‑reply.
**Admin Content**: Login → DataTables list (filter/sort/search) → Create/Edit → Publish → Validate in preview.

---

## 14. Acceptance Criteria

**Global**

* The entire site is **fully responsive** (mobile‑first) for widths 320px to 1440px; no horizontal scrolling; tap targets ≥ 44×44px; font sizes respect prefers‑reduced‑motion.
* Lighthouse: Performance ≥ 85 (mobile), Accessibility ≥ 90, Best Practices ≥ 90, SEO ≥ 90.

**Admin (DataTables)**

* All listing pages (Posts, Services, Case Studies, Jobs, Media, Users) use **DataTables** with search, multi‑column sort, pagination, column show/hide, and export (CSV/Excel). Server‑side processing is used when record count > 1,000.
* Bulk actions (publish/unpublish/delete) work and are permission‑gated.

**Pages**

* Home: Hero with H1/subheadline; 2 CTAs; CLS < 0.1.
* Services: Breadcrumbs, service cards, primary CTA; valid Service schema.
* Case Study: KPI fields render; images lazy‑load; valid Article JSON‑LD.
* Blog: TOC, related posts by category/tag; code highlighting.
* Contact: Validations; reCAPTCHA; rate‑limited; emails delivered via SMTP; GA4 events fired.

**SEO/Tech**

* sitemap.xml/robots.txt generated; canonical tags; zero errors in Rich Results test.

---

## 15. Release Plan & Timeline (8 weeks)

1. **Discovery (W1)**: Requirements lock, sitemap, low‑fi wireframes, content plan.
2. **Design (W2–W3)**: UI kit, hi‑fi key screens (Home, Services, Case Study, Blog, Contact).
3. **Build (W4–W6)**: Laravel app, Blade components, admin panel with DataTables, forms & integrations, i18n scaffold.
4. **Content & QA (W7)**: Content entry, on‑page SEO, functional/accessibility testing, performance tuning.
5. **Launch (W8)**: Security hardening, analytics, Search Console, go‑live.

Go/No‑Go at the end of each phase.

---

## 16. Testing & QA

* **Automated**: Pest/PHPUnit (unit/feature), Laravel Dusk (e2e), accessibility (axe), performance (Lighthouse), visual regression (optional Percy/Chromatic‑like approach via Dusk screenshots).
* **Security**: CSRF/XSS/SQLi tests, throttling, reCAPTCHA + honeypot, header audits.
* **Checklists**: Pre‑launch SEO (meta, canonical, schema), custom 404/500, 301 redirects, favicon & web manifest, queues/mail on prod.

---

## 17. Risks & Mitigations

* **Late content** → CMS placeholders + parallel editing; hard content deadlines.
* **Mobile performance** → next/image‑like optimization via responsive images, deferring non‑critical JS, reduce third‑party scripts.
* **Spam** → reCAPTCHA + honeypot + throttling.
* **Scope creep** → Change request form + impact analysis + PM approval.

---

## 18. Governance & RACI

* **Sponsor**: CEO Devgenfour — A
* **PM**: Senior PM — A/R
* **UX/UI**: Lead Designer — R
* **Frontend**: Tech Lead — R
* **Backend/CMS**: Engineer — R
* **SEO/Content**: SEO Specialist, Copywriter — R
* **QA**: QA Lead — R
* **DevOps**: Platform Eng — R
* **Legal/Compliance**: Ops — C
* **Sales/HR**: C

---

## 19. Telemetry & Observability

* **GA4 events**: view_item (CaseStudy), generate_lead (Form submit), select_content (CTA click), site_search.
* **Error monitoring**: Sentry Laravel SDK; structured logs to CloudWatch/ELK.
* **Healthcheck**: `/health` endpoint (DB, cache, queue) for uptime monitoring.

## 20. Appendices

* **Priority Components**: Header, Footer, Hero, FeatureGrid, Testimonial, LogoGrid, CaseStudyCard, PostCard, CTASection, ContactForm.
* **URL Structure**: `/services`, `/services/<slug>`, `/case-studies/<slug>`, `/blog/<slug>`, `/careers`, `/contact`.
* **Robots**: Block `/admin/*`, allow public.

> **Design note**: Light‑blue accent is the primary highlight color. Apply consistently to CTAs, links, icons, and key highlights while preserving ample whitespace and tight typography for an elegant, clean, and professional feel. **All pages and admin screens must be fully responsive.**
