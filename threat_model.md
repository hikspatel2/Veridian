# Threat Model

## Project Overview

VeridianWealth is a fintech content platform with a public React frontend and an Express API backed by PostgreSQL. It publishes research reports, blogs, market data, and testimonials, and includes an admin panel for content management. Authentication is handled with Clerk; the browser and API both participate in session handling, while the API also brokers access to private object storage for uploaded files.

## Assets

- **Admin publishing authority** — the ability to create, edit, delete, and publish reports, blogs, market data, testimonials, and contact records. Compromise lets an attacker deface the site, push malicious content, or tamper with investment research.
- **Draft and premium research content** — unpublished reports, downloadable PDFs, and other non-public content. Exposure leaks business-sensitive material before release and can bypass intended sign-in gates.
- **User enquiry data** — names, email addresses, phone numbers, interests, and free-form messages submitted through the contact form. This is personal data and should not be publicly retrievable.
- **User sessions and admin identities** — Clerk-backed sessions and the admin allowlist. Weak enforcement here turns the admin UI into a cosmetic control instead of a security boundary.
- **Object storage contents** — uploaded PDFs, images, and other files served through `/api/storage/*`. These objects may be public or private depending on use case and must not be exposed by default.
- **Application secrets and infrastructure access** — database credentials, Clerk configuration, and object-storage signing capability available to the API server.

## Trust Boundaries

- **Browser to API** — all client requests cross into the Express backend. The browser is untrusted, so authn/authz, validation, and publication checks must be enforced server-side.
- **Public visitor to signed-in user** — some features are intentionally public while report downloads and admin actions depend on identity. Client-only gating is insufficient.
- **Signed-in user to admin** — the admin panel allows high-impact content management and data access. Admin authorization must be enforced on the API, not only in React routing.
- **API to PostgreSQL** — the API has direct authority over all stored content and contact submissions. Injection or broken access control at the route layer exposes the full dataset.
- **API to object storage** — the API can mint signed upload URLs and proxy file reads. Misclassification of private objects or missing ACL checks exposes stored files.
- **Production vs dev-only artifacts** — `artifacts/mockup-sandbox` is treated as development-only and should normally be ignored unless production reachability is demonstrated.

## Scan Anchors

- Production API entry points: `artifacts/api-server/src/index.ts`, `artifacts/api-server/src/app.ts`, `artifacts/api-server/src/routes/*`
- Production frontend entry points: `artifacts/veridian-wealth/src/main.tsx`, `artifacts/veridian-wealth/src/App.tsx`, public pages under `src/pages/*`
- Highest-risk areas: content-management routes (`reports.ts`, `blogs.ts`, `contacts.ts`, `ipos.ts`, `stocks.ts`, `sectors.ts`, `market_indices.ts`), auth middleware (`middlewares/requireAuth.ts`), object storage (`routes/storage.ts`, `lib/objectStorage.ts`), and public blog/report rendering pages
- Public surfaces: reports, blogs, testimonials, markets, screeners, contact submission, storage-serving routes
- Admin surfaces: `/admin/*` frontend routes and backend CRUD/list/delete endpoints used by admin pages
- Dev-only area usually out of scope: `artifacts/mockup-sandbox/`

## Threat Categories

### Spoofing

The system relies on Clerk to identify signed-in users, but the real security guarantee is that every privileged API route must validate a live session before acting. Admin identity cannot be inferred from frontend routing state or hidden buttons alone; server routes that mutate data or expose admin-only datasets must independently require authentication and, where applicable, admin authorization.

### Tampering

This application lets admins change published financial content, market data, testimonials, and contact records. The API must ensure that only authorized admins can create, modify, publish, or delete this data. Public submission endpoints and upload-URL issuance endpoints must not give anonymous users a way to tamper with stored content or exhaust backing resources.

### Information Disclosure

Draft blogs, unpublished reports, contact submissions, and private object-storage files are sensitive even if the frontend hides them from normal visitors. The API must filter publication state and authorization server-side, and object storage routes must enforce privacy policy before serving files. Public responses should expose only data intended for anonymous users.

### Denial of Service

Public contact submission, testimonial submission, and storage-upload initiation endpoints are attractive abuse points because they can create persistent records or consume storage and bandwidth. These routes must impose reasonable validation and abuse controls so anonymous traffic cannot flood the database or storage layer.

### Elevation of Privilege

The most important privilege boundary is between public users and admins. Any missing auth check on content-management or data-access routes effectively turns a public visitor into an admin. Publicly writable content that is later rendered in visitors' browsers also creates a path from anonymous input to script execution or broader account/session compromise if sanitization is missing.
