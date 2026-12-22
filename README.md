# Learn Python Academy — Project Package

A premium responsive bilingual (Persian/English) learning-platform front end, plus a PostgreSQL/Supabase database foundation and deployment documentation.

## Run locally
- Extract the ZIP.
- Open `index.html` in a modern browser, or serve this folder with any static web server.
- No build step is required for the front-end demo.

## Included
- Responsive dark premium landing page, catalog, pricing, course and lesson views.
- Persian RTL / English LTR toggle and independent IRR/USD display.
- Local demo dashboard and content-management interface.
- Course, section, lesson and plan editing; per-lesson plan entitlements.
- Lesson text, code sample, video URL field, exercise prompt and progress tracking.
- Course search, JSON backup/restore for demo data.
- `supabase/schema.sql`: initial relational schema and row-level-security policies.
- `.env.example`: variable names only; no credentials.

## Critical deployment status
This package is a **front-end demo plus backend database foundation**, not a complete production SaaS yet. The HTML demo stores its data in the current browser's `localStorage`; its demo sign-in and admin screen are not secure and must not be used to collect real passwords or personal data. The SQL schema is a starting migration and must be reviewed/tested in a fresh Supabase project.

Before public commercial launch, a developer must implement and test: real Supabase Auth flows and server-side role authorization; connect all UI data to the database; secure private video storage and signed delivery; server-side lesson entitlement checks; payment adapter(s) and verified, idempotent webhooks; refunds and subscription lifecycle; rate limiting, backups, monitoring, privacy/terms, accessibility and security testing. Never trust a client-side subscription flag.

## Payments
The UI stores separate IRR and USD prices but does not process payments. Add Iranian and international payment providers only after confirming merchant eligibility, country coverage, applicable law, age/guardian requirements and compliant settlement. Do not bypass geographic, sanctions, identity or provider restrictions. A subscription must activate only after the backend independently verifies the provider callback/webhook, amount, currency, order reference and signature.

## Supabase setup (database foundation only)
1. Create a Supabase project using an account held by an eligible adult/business owner where required.
2. Open SQL Editor and run `supabase/schema.sql` in a new project.
3. Create the first admin profile securely from a trusted server/SQL session; never allow users to self-assign `role='admin'`.
4. Configure Auth redirect URLs and email settings.
5. Implement server-side API routes and connect the front end before enabling real accounts.

## Static hosting
Upload the contents of this folder (not the ZIP itself) to a static host compatible with your circumstances. Confirm the host's current terms and availability for the business jurisdiction before relying on it. `vercel.json` is included as a minimal static rewrite configuration, not a guarantee of service eligibility.
