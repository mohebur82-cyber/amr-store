# AMR STORE — PHASED AUTONOMOUS DEVELOPMENT MASTER SPECIFICATION

**Document status:** Source of truth for the AMR Store build.
**Audience:** An autonomous coding agent (Claude Code or equivalent) working inside the project directory.
**Rule of precedence:** If a session prompt conflicts with this document, stop and ask the owner. If a phase's acceptance criteria conflict with a general rule, the stricter rule wins.

---

## 0. HOW TO USE THIS DOCUMENT

1. Read this entire document before doing anything in a session.
2. Work on **one phase per session** wherever possible.
3. Do not begin a phase until the previous phase's acceptance gate has passed and the owner has approved moving on.
4. Never claim a feature is complete unless it is implemented **and** tested.
5. Be honest about status. Use only these labels in `IMPLEMENTATION_STATUS.md`:
   - **Implemented** — code exists.
   - **Tested** — automated tests exist and pass.
   - **Sandbox verified** — verified against a provider's sandbox with real sandbox credentials.
   - **Production configured** — live credentials and approval exist and the flow was verified.
   - **Blocked** — cannot proceed because of an external dependency (credentials, approval, service).

---

## 1. PROJECT RULES (NON-NEGOTIABLE)

### 1.1 Working rules
- Inspect the existing project before modifying anything. Preserve useful existing code. Avoid destructive changes.
- Maintain these files continuously: `IMPLEMENTATION_STATUS.md`, `ARCHITECTURE.md`, `CHANGELOG.md`.
- Read all three at the start of every session.
- Do not ask unnecessary questions. Make reasonable decisions, and record them in `ARCHITECTURE.md` under "Decision log". **Do** stop and ask when: credentials are needed, a decision is irreversible or costs money, git identity is missing, or this document is ambiguous on something that affects the data model or payments.
- Never skip a failing test silently. Never disable, delete, or weaken a test to make a gate pass.
- Never replace a working implementation with a mock to make a test pass. Mocks are allowed only as clearly named test adapters.
- Never fake payment success, courier success, or email delivery in production code paths.
- Never expose secrets in code, logs, error messages, client bundles, or git history.
- Never run migrations or destructive commands against a database the owner has not confirmed.
- Never invent credentials, API keys, or merchant IDs.
- Do not build future-phase features early. Do not over-engineer.

### 1.2 Git rules
- Initialise git if needed. If `git config user.name` or `user.email` is unset, **stop and ask the owner**; do not invent an identity.
- Create a clean baseline commit before changes.
- Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`).
- Commit at the end of each completed task group; at the end of each phase, create a final phase commit and an annotated tag `phase-N-passed` (for example `phase-0-passed`).
- Never commit `.env`, `.env.*` (except `.env.example`), credentials, private keys, database dumps containing customer data, or uploaded files.
- `.gitignore` must cover: `node_modules`, `.next`, `.env*` (except `.env.example`), `coverage`, `playwright-report`, `test-results`, local upload directories, OS files, editor files, `*.pem`, `*.key`.

### 1.3 Dependency rules
Before installing dependencies:
1. Check official documentation for current stable releases.
2. Select mutually compatible stable versions (no canary, beta, or release-candidate unless unavoidable and documented).
3. Pin exact versions in `package.json` (no `^` or `~` for runtime dependencies) and commit the lockfile.
4. Record Node, package manager, and all major dependency versions in `ARCHITECTURE.md`.
5. Add an `.nvmrc` (or `.node-version`) and an `engines` field.
6. Do not upgrade dependencies arbitrarily in later phases. Upgrades require a dedicated, documented task.
7. Avoid deprecated packages and unnecessary dependencies. Justify each non-trivial dependency in `ARCHITECTURE.md`.

---

## 2. PRODUCT VISION

**Brand:** AMR Store (wordmark styled "AMR STORE" in headers, "AMR Store" in prose).
**Market:** Bangladesh first, architecture suitable for later international expansion.
**Model (initial):** Single-owner online retail store.
**Catalog:** The owner may sell fashion, clothing, baby and children's products, lifestyle, home, electronics, beauty, accessories, and more. **New categories, attributes, and products must be creatable from the admin panel with no source-code change.**
**Design:** Premium, minimalist, trustworthy; clear typography, warm-neutral or white backgrounds, restrained accent colour, generous whitespace, subtle micro-interactions, excellent accessibility, mobile-first. Original branding; do not copy any existing site. Avoid generic template aesthetics.

**Future expansion (architecture-ready, not built early):** Bangla interface, international sales and currencies, mobile apps (Android/iOS) reusing the same backend services, AI recommendations, loyalty, referrals, gift cards, multiple warehouses, multiple courier providers, wholesale/B2B, multi-vendor marketplace.

---

## 3. TECHNOLOGY

| Area | Choice |
|---|---|
| Framework | Next.js (stable, App Router), React, TypeScript **strict mode** |
| Styling/UI | Tailwind CSS, shadcn/ui, Lucide icons |
| Validation | Zod (all external input validated server-side) |
| Database | PostgreSQL |
| ORM | Prisma (migrations, seed scripts) |
| Auth | Auth.js (or another established, maintained framework) with secure sessions |
| Unit/integration tests | Vitest |
| End-to-end tests | Playwright |
| Lint/format | ESLint, Prettier |
| Deployment target | Vercel-compatible |
| DB hosting | Neon, Supabase, or local Docker PostgreSQL |
| Image storage | Cloudinary or Supabase Storage (production); local disk (development only) |
| Email | Resend or compatible transactional provider (production); console adapter (development only) |
| SMS | Provider-agnostic interface only until a Bangladesh provider is chosen |
| Rate limiting / cache | Redis-compatible architecture (e.g., Upstash) where needed; in-memory fallback for development only |

Architecture principles:
- Server Components by default; Client Components only when interactivity requires them.
- Business logic lives in a modular **service layer** (`src/server/services/*`), not inside route handlers or components. Server Actions and API routes are thin wrappers that authenticate, authorise, validate, and call services.
- API design must allow a future mobile app to reuse the same services (stable, versioned REST endpoints where appropriate).
- Every adapter boundary (payments, couriers, email, SMS, image storage, AI, rate limiting) is an **interface with swappable implementations**, selected by environment configuration.

---

## 4. PROJECT-WIDE BUSINESS RULES

### 4.1 Currency and money
- Store currency: **BDT** (Bangladeshi Taka, symbol ৳).
- All monetary columns use PostgreSQL `Decimal` / Prisma `Decimal` with fixed precision (default `Decimal(12, 2)`; document the choice).
- **Never use JavaScript floating-point `number` arithmetic for money.** Use a decimal library (e.g., `decimal.js`, which Prisma uses) or integer minor units consistently, behind a single `money` utility module.
- All pricing, discount, shipping, tax, and total calculations happen **server-side** in one tested pricing service. Never trust client-provided prices, totals, or discounts.
- Define and document the rounding rule (default: round half up to 2 decimal places, applied at defined points) and test it.
- Store the currency code on orders and payments to support future multi-currency.
- Order items store a **snapshot** of name, SKU, unit price, and discount at purchase time. Later catalog edits must never change historical orders.

### 4.2 Bangladesh phone numbers
- Accept: `+8801[3-9]XXXXXXXX`, `8801[3-9]XXXXXXXX`, and `01[3-9]XXXXXXXX`. Tolerate spaces and hyphens on input.
- Normalise all stored numbers to a single canonical form: **`+8801XXXXXXXXX`** (E.164).
- Provide `normalizeBdPhone(input)` and `isValidBdPhone(input)` utilities with thorough unit tests (valid, invalid, edge, injection-like strings).
- Reject numbers whose operator digit is outside `[3-9]` after the leading `01`, and any wrong length.

### 4.3 Time and locale
- Store all timestamps in **UTC**.
- Display dates and times in **Asia/Dhaka** (UTC+6, no DST). Provide formatting utilities; never format dates ad hoc.
- Default language: English. Architect for Bangla later using a proper i18n framework (no hard-coded UI strings scattered through components; use message catalogues from the start of UI work, and ensure Bangla fonts render correctly when added).
- Number and currency formatting goes through a single formatting utility.

### 4.4 Image storage strategy
- Define an `ImageStorage` interface: `upload`, `delete`, `getUrl` (and transformation/thumbnail helpers where the provider supports them).
- Implementations: `LocalDevImageStorage` (**development only**), `CloudinaryImageStorage`, `SupabaseImageStorage`. Selected by `IMAGE_STORAGE_PROVIDER`.
- The application must **refuse to start in production** with the local provider.
- Upload validation: allowed MIME types (JPEG, PNG, WebP, AVIF), verify actual file signature (magic bytes, not only extension or header), maximum size limit, safe generated filenames, no path traversal, strip or ignore EXIF location data where practical.
- Store provider public IDs and URLs in the database; generate responsive sizes and thumbnails; serve via CDN; use Next.js image optimisation with an allow-listed domain configuration.

### 4.5 Email and notifications
- Define an `EmailProvider` interface.
- `ConsoleEmailProvider` is **development only** (logs to the server console; the app must refuse it in production). A production provider (e.g., Resend) implements the same interface.
- Email templates are rendered from code-managed templates (admin-editable templates are a later phase).
- Define an `SmsProvider` interface (no real provider is required until the owner selects one). Orders must work without SMS.

### 4.6 Data and privacy
- Collect the minimum personal data required. Customers can only access their own data.
- Never log passwords, tokens, full payment payloads containing sensitive values, or full session secrets.
- Soft-delete where appropriate; keep order and payment records for accounting.

---

## 5. DATABASE REQUIREMENTS

Use PostgreSQL with Prisma. Design a normalised schema with primary keys, foreign keys, unique constraints, indexes (including for search and common filters), timestamps (`createdAt`, `updatedAt`), appropriate deletion policies, and `Decimal` money fields.

Entities (introduced in the phase that needs them; do not create all in Phase 1):
`User`, `Account`, `Session`, `VerificationToken`, `Role`, `Permission`, `RolePermission`, `Address`, `Category`, `Brand`, `Product`, `ProductImage`, `ProductOption`/`ProductOptionValue` (size, colour, etc.), `ProductVariant`, `Inventory`, `InventoryMovement`, `StockReservation`, `Cart`, `CartItem`, `Wishlist`, `WishlistItem`, `Order`, `OrderItem`, `OrderAddress`, `OrderStatusHistory`, `Payment`, `PaymentTransaction`, `Refund`, `Shipment`, `ShippingZone`, `ShippingRate`, `Coupon`, `CouponUsage`, `Promotion`, `Review`, `ReturnRequest`, `Notification`, `NewsletterSubscriber`, `StoreSetting`, `HomepageSection`, `Banner`, `AuditLog`, `WebhookEvent` (for idempotent callback handling).
Future-ready, built only in the optional phase: `Warehouse`, `Supplier`, `PurchaseOrder`.

Rules:
- Money fields are `Decimal`. No floats for money anywhere.
- Orders, order items, and payments are never hard-deleted.
- Order numbers are unique, human-friendly, non-guessable-enough for tracking (tracking requires order number **plus** phone or email verification).
- Inventory changes only through a single transactional inventory service that writes `InventoryMovement` records.
- Provide migrations, seed scripts (clearly separated: required reference data vs. development demo data), and `DATABASE.md` with setup for Neon, Supabase, and local Docker.
- Seed data must never run against production unless explicitly invoked with a safe flag.

---

## 6. SECURITY REQUIREMENTS

Review against OWASP Top 10 / ASVS guidance. Implement:
- Password hashing with a modern algorithm (Argon2id or bcrypt with a proper cost); never plaintext.
- Secure, HTTP-only, SameSite cookies; secure session handling; session invalidation on password change.
- Server-side authorisation on **every** protected action and API (never rely on hidden UI).
- RBAC with permissions (see §9, Phase 5); object-level authorisation (customers access only their own data).
- Zod validation on all inputs; protection against mass assignment (explicit field allow-lists).
- SQL injection prevention (Prisma parameterisation; raw queries only when unavoidable and parameterised).
- XSS prevention (no unsafe HTML rendering; sanitise any rich text; CSP headers).
- CSRF protection where applicable (Server Actions and cookie-authenticated routes).
- Rate limiting on login, registration, password reset, checkout, coupon application, search, tracking lookup, and webhook endpoints (where appropriate).
- Account enumeration resistance on login, registration, and password reset.
- File upload validation (see §4.4).
- Webhook/callback signature or server-side verification and idempotency.
- Security headers (CSP, HSTS in production, X-Content-Type-Options, Referrer-Policy, frame protection).
- Audit logging of sensitive admin actions and order/payment status changes.
- Secrets only via environment variables; `.env.example` contains placeholders only.
- A living `SECURITY.md` with a security review checklist, updated at the end of each phase.

---

## 7. PAYMENT RULES

These apply to every payment integration.

- Use a **payment provider abstraction**: `PaymentProvider` with `initiate`, `verify`, `handleCallback/webhook`, `refund`, and `getStatus`, plus a registry selecting providers by configuration.
- **Cash on Delivery (COD)** is the initial live method and must always work independently of any gateway.
- Never store card numbers, CVV, or full card data. Card entry happens on the gateway's hosted page.
- Never trust the browser. A redirect to a "success" URL is **not** proof of payment. Mark a payment paid only after **server-side verification** with the provider's official validation/query API (and signature/hash checks where the provider supplies them), including verifying that **amount, currency, and order reference match** the server's own order record.
- Duplicate callbacks and repeated verification calls must be **idempotent**: no duplicate payments, no duplicate stock changes, no duplicate emails. Use a unique constraint on provider transaction IDs and a `WebhookEvent` table.
- Keep **payment status and order status separate**. Statuses to handle: `PENDING`, `AUTHORIZED` (if applicable), `PAID`, `FAILED`, `CANCELLED`, `EXPIRED`, `PARTIALLY_REFUNDED`, `REFUNDED`.
- Maintain `PaymentTransaction` records for every provider interaction (request ID, provider reference, status, amounts, sanitised payload).
- Pending-payment orders must have a defined expiry and stock-release rule.
- Refunds go through the provider's official refund API where available, with a manual-refund fallback recorded in the system. Refund actions require a specific permission and are audited.
- **Never claim a gateway is live without real merchant credentials and a successful verified transaction.** Use environment variables, sandbox mode flags, and document exactly what each provider needs.
- Verify each provider's current API contract against **official documentation at implementation time**; do not rely on memory of endpoints or field names.

Provider notes (verify against current official docs before building):
- **SSLCOMMERZ** — session initiation, hosted payment page, IPN, and server-side order validation using the validation API (`val_id`), plus refund API. Sandbox credentials are obtainable by registering for a sandbox account.
- **bKash** — merchant checkout (tokenised) flow: token grant, create payment, execute payment, query payment, refund. Requires a bKash merchant account and credentials.
- **Nagad** — merchant payment API with key-based request signing and verification. Requires merchant onboarding and key exchange.
- **Cards** — via SSLCOMMERZ or another supported gateway; no direct card handling.
- **International gateway** — architecture only (interface-compatible); not implemented until requested.

`PAYMENT_SETUP.md` must list, per provider: required credentials, how to obtain them, required environment variables, sandbox vs. live switching, callback/IPN URLs to register, and current status using the labels in §0.

---

## 8. TESTING AND PHASE GATE REQUIREMENTS

### 8.1 Testing standards
- Vitest for unit and integration tests; Playwright for end-to-end tests.
- Integration tests that touch the database must use an isolated test database (never the development or production database); document how it is provisioned.
- Tests for business-critical logic are mandatory (money, phone, pricing, inventory, orders, payments, authorisation).
- Concurrency tests for stock (two simultaneous orders for the last unit) and duplicate payment callbacks.
- Payment tests use sandbox or clearly named test adapters; document which tests use which.

### 8.2 Phase gate (run at the end of every phase)
1. TypeScript type check passes (strict).
2. Lint passes.
3. Unit tests pass.
4. Integration tests pass (where the phase has database logic).
5. End-to-end tests pass (where the phase has user flows).
6. Production build succeeds.
7. Security review of the phase's changes; update `SECURITY.md`.
8. Update `IMPLEMENTATION_STATUS.md` (use the status labels), `ARCHITECTURE.md`, and `CHANGELOG.md`.
9. Record any failures honestly; fix critical failures; document environment-related blockers.
10. Demonstrate the working functionality (commands run, outputs observed).
11. Commit and tag `phase-N-passed`.
12. **Stop and wait for owner approval before the next phase.**

If a test cannot run because an external service or credential is unavailable, say so explicitly, test through an isolated adapter or sandbox, and mark the item **Blocked** or **Tested (adapter only)**. Never mark it Sandbox verified or Production configured without real verification.

---

## 9. PHASES

> Each phase lists scope and **acceptance criteria**. A phase is complete only when every criterion is met and the gate in §8.2 has passed.

### PHASE 0 — Project foundation
**Scope**
- Inspect the project; initialise Next.js (App Router, TypeScript strict), Tailwind, shadcn/ui, ESLint, Prettier.
- Configure Vitest and Playwright (with at least one smoke test each).
- Establish folder architecture: `src/app`, `src/components`, `src/server/services`, `src/server/adapters`, `src/lib` (money, phone, datetime, formatting), `src/config`, `prisma`, `tests`, `docs`.
- Create `.env.example`, `.gitignore`, `.nvmrc`, `docker-compose.yml` (local PostgreSQL; do not start it unprompted).
- Implement and test the shared utilities: `money`, `normalizeBdPhone`/`isValidBdPhone`, Dhaka date formatting.
- Define adapter **interfaces** (ImageStorage, EmailProvider, PaymentProvider, CourierProvider) and the development-only image-storage implementation. No business features.
- Prepare Prisma configuration and an environment-variable validation module (Zod). Fail fast on invalid configuration. If `DATABASE_URL` is missing, document it and **do not claim the database is connected**.
- Create documentation: `README.md`, `ARCHITECTURE.md`, `IMPLEMENTATION_STATUS.md`, `CHANGELOG.md`, `DATABASE.md`, `SECURITY.md`, `DEPLOYMENT.md`, and a minimal `docs/PROJECT_CHECKLIST.md`.

**Acceptance criteria**
- App starts and an initial page renders.
- TypeScript, lint, unit tests, Playwright smoke test, and production build all pass.
- Money, phone, and datetime utilities exist with passing tests (including edge cases).
- Dependency versions are pinned and documented.
- Environment validation works and `.env.example` has no real secrets.
- Documentation exists and states the database connection status honestly.
- Git baseline and `phase-0-passed` tag exist.

### PHASE 1 — Database and authentication
**Scope**
- Connect PostgreSQL (after the owner supplies `DATABASE_URL`); Prisma schema and migrations for `User`, `Account`, `Session`, `VerificationToken`, `Role`, `Address`, `AuditLog`.
- Registration, login, logout, email verification, password reset (tokens are single-use, hashed at rest, expiring).
- Development console email adapter and the production email-provider interface with a Resend implementation (activated only with credentials).
- Roles: **Super Admin, Store Manager, Customer** (extended in Phase 5).
- Admin route protection (middleware plus server-side checks); customer address book; rate limiting on auth endpoints.
- Seed script that creates reference roles and a first Super Admin from environment-provided values (never hard-coded credentials).

**Acceptance criteria**
- Database connection verified and migrations apply cleanly on a fresh database.
- Registration, email verification, login, logout, and password reset work end to end (via console adapter in development).
- Passwords are hashed; reset and verification tokens are single-use and expire.
- Admin routes reject unauthenticated and non-admin users server-side.
- One customer cannot read or modify another customer's addresses or profile (tested).
- Account-enumeration and rate-limit behaviours tested.
- Gate passes; tag `phase-1-passed`.

### PHASE 2 — Product catalogue
**Scope**
- Categories (hierarchical, ordering, active flag, image, SEO fields), brands, products (simple and variable), options and variants (size, colour, material, etc.; variant-level price, SKU, stock, images), tags, SEO fields, publish scheduling, product status.
- Admin CRUD for categories, brands, and products (create, edit, publish/unpublish, soft-delete, duplicate).
- Image upload through the `ImageStorage` adapter with validation; implement Cloudinary and/or Supabase adapter (activated with credentials) and the dev adapter.
- Public catalogue: shop page, category and subcategory pages, brand pages, product detail pages, related products.
- Search: PostgreSQL full-text search (with trigram/typo tolerance where practical) across name, SKU, brand, category; autocomplete suggestions.
- Filters: price, category, brand, size, colour, availability, rating (when reviews exist); sorting; pagination.
- Bulk CSV import/export with validation and an import report.

**Acceptance criteria**
- All catalogue data comes from PostgreSQL (no hard-coded product arrays).
- Admin can create categories, products with variants, upload images, publish and unpublish; unpublished items never appear publicly.
- Search, filters, sorting, and pagination work and are tested, including SKU and brand search.
- Upload validation rejects wrong types, spoofed extensions, and oversized files (tested).
- Non-admin users cannot call catalogue admin actions (tested).
- CSV import rejects malformed rows safely and reports errors.
- Gate passes; tag `phase-2-passed`.

### PHASE 3 — Cart and checkout (COD)
**Scope**
- Guest cart (cookie/session-bound) and authenticated cart; persistence; merge on login; variant selection; quantity validation; stock validation.
- Server-side pricing service: unit prices, discounts, shipping, tax (if configured), coupons (basic architecture: percentage and fixed, with validation), free-shipping threshold.
- Checkout: guest and registered; saved addresses; fields: name, phone (BD-validated and normalised), optional email, district, city, area, full address, delivery instructions, shipping method, payment method.
- Bangladesh delivery areas: Inside Dhaka, Outside Dhaka, and configurable zones (seed data; admin editing arrives in Phase 5).
- COD order creation with order confirmation page and confirmation email.
- Idempotent order submission (idempotency key) to prevent duplicate orders on double-click or retry.

**Acceptance criteria**
- Add, update, and remove cart items; invalid quantities rejected.
- Client-supplied prices are ignored; all totals are recomputed server-side (tested with tampered requests).
- Checkout validates stock and Bangladesh phone numbers.
- COD order is created with correct totals, item snapshots, and shipping.
- Double-submitting checkout does not create duplicate orders (tested).
- Guest cart merges into the customer cart on login.
- Gate passes; tag `phase-3-passed`.

### PHASE 4 — Orders and inventory
**Scope**
- Order statuses: Pending, Confirmed, Processing, Packed, Shipped, Out for Delivery, Delivered, Cancelled, Returned, Refunded; defined legal transitions enforced in one state-machine service.
- `OrderStatusHistory` and audit entries for every status change (who, when, from, to, note).
- Transactional inventory service: stock deduction at order creation (or reservation, per documented rule), reservation expiry for pending-payment orders, adjustments, restoration on cancellation/return, `InventoryMovement` history, low-stock alerts, configurable negative-stock policy (default: disallowed).
- Admin order management: list, filter, view, change status, add notes, cancel, tracking number entry.
- Printable invoice and packing slip.
- Cancellation rules (customer vs. admin, by status).

**Acceptance criteria**
- Order creation and stock deduction are in one database transaction.
- Concurrent orders for the last unit: exactly one succeeds (tested).
- Cancellation restores stock exactly once, even if repeated (tested).
- Illegal status transitions are rejected (tested).
- Every status change is audited.
- Duplicate requests do not duplicate stock deductions.
- Invoice and packing slip render correct data.
- Gate passes; tag `phase-4-passed`.

### PHASE 5 — Admin dashboard and RBAC
**Scope**
- Dashboard: gross sales, net sales, revenue, total/pending/delivered/cancelled orders, average order value, new vs. repeat customers, top products and categories, low stock, recent orders, refunds, payment statistics, revenue trend charts — **computed from real data only**.
- Modules: products, categories, brands, inventory, orders, customers, shipping zones and rates (including weight-based and free-shipping thresholds), coupons and promotions (full rule set: percentage/fixed, category/product-specific, minimum purchase, maximum discount, usage limits, per-customer limits, schedule, free shipping), reviews moderation, returns and refunds queue, store settings, basic reports, audit log viewer.
- Roles extended: Super Admin, Store Manager, Product Manager, Order Manager, Inventory Manager, Customer Support, Marketing Manager, Finance Manager — with a configurable permission matrix.
- Staff account management.

**Acceptance criteria**
- Admin can manage the store without editing source code.
- All admin writes persist to PostgreSQL.
- Permissions enforced server-side on every action and API; permission matrix tested per role.
- No fake or hard-coded analytics numbers.
- Coupon rules validated server-side and abuse cases tested (reuse, expiry, limits, stacking).
- Gate passes; tag `phase-5-passed`.

### PHASE 6 — SSLCOMMERZ (sandbox)
**Scope**
- Implement the SSLCOMMERZ provider using official documentation: session initiation, redirect to hosted page, success/fail/cancel handling, IPN endpoint, server-side validation via the validation API, amount/currency/order-reference matching, transaction records, refund architecture and refund call, reconciliation job/report, pending-payment expiry.
- Order creation for online payment follows the Payment Rules (§7); stock handling follows Phase 4 reservation rules.
- COD continues to work independently.

**Acceptance criteria**
- Sandbox payment lifecycle works (initiate, pay, validate, order marked paid), **if sandbox credentials are supplied**; otherwise the status is **Blocked** and the flow is tested through a clearly named test adapter.
- Payment is marked paid only after server-side validation with matching amount, currency, and reference.
- Invalid or tampered callbacks are rejected.
- Duplicate IPN/callback calls are idempotent (no duplicate payments, stock changes, or emails) (tested).
- Failed, cancelled, and expired payments handled correctly, with stock released.
- `PAYMENT_SETUP.md` documents SSLCOMMERZ requirements and status.
- Gate passes; tag `phase-6-passed`.

### PHASE 7 — Shipping and customer experience
**Scope**
- Shipment records, tracking numbers, delivery status updates, COD collection tracking, delivery notes.
- Manual shipping workflow (must work without any courier API).
- `CourierProvider` adapters for Pathao, Steadfast, and RedX: shipment booking, tracking, status sync, cancellation, COD reconciliation — **enabled only when official API credentials exist**; otherwise disabled and documented in `SHIPPING_SETUP.md`.
- Public Track Order page (order number plus phone or email verification; rate-limited).
- Customer dashboard: profile, addresses, order history, order details, order progress, return requests, refund status, notification preferences, password management.
- Return request workflow and refund workflow (admin approval, restock decision, refund through provider or manual).
- Transactional emails: welcome, verification, reset, order confirmation, payment confirmation, shipment, delivery, cancellation, refund, return updates.

**Acceptance criteria**
- Shipping calculation and zone rules work.
- Admin can update delivery status; customers see progress.
- Track Order does not leak data without verification (tested).
- Customers cannot access others' orders or returns (tested).
- Manual shipping works with all courier adapters disabled.
- Return and refund workflows persist and are audited.
- Gate passes; tag `phase-7-passed`.

### PHASE 8 — Premium storefront, marketing, SEO
**Scope**
- Homepage (all sections admin-managed): announcement bar, navigation and mega menu, search with autocomplete, hero slider, featured categories, trending, new arrivals, best sellers, promotions, flash sale, brand showcase, testimonials, newsletter, trust badges, footer.
- Wishlist; product reviews and ratings (verified-purchase option, moderation); recently viewed; frequently bought together; product comparison (if practical).
- Content pages: About, Contact, FAQ, Shipping, Returns, Privacy, Terms.
- SEO: dynamic metadata, canonical URLs, Open Graph, sitemap, robots, Product and Breadcrumb structured data, SEO-friendly slugs.
- Performance and accessibility: image optimisation, lazy loading, loading/error/empty states, skeletons, keyboard navigation, colour contrast, ARIA where needed.
- Analytics integration points (GA4, Meta Pixel) behind a **consent mechanism**; Google Search Console and Merchant Center preparation.
- Mobile-first polish: sticky add-to-cart, touch-friendly controls, fast mobile checkout.
- Brand assets: wordmark/logo, favicon, colour and typography tokens.

**Acceptance criteria**
- All navigation works; responsive layouts verified at mobile, tablet, and desktop sizes.
- Homepage content is editable from admin.
- Metadata, sitemap, and structured data validate.
- Accessibility checks performed and results recorded (automated audit plus manual keyboard pass).
- Lighthouse results recorded for key pages (targets: Performance, Accessibility, SEO, Best Practices strong; record actual numbers honestly).
- Tracking scripts load only after consent.
- Production build passes; tag `phase-8-passed`.

### PHASE 9 — bKash, Nagad, and additional payment methods
**Scope**
- bKash merchant checkout provider and Nagad merchant provider implemented to the Payment Rules, from current official documentation, activated only with real credentials.
- Provider selection UI driven by configuration (only enabled methods appear).
- Refund support per provider where available.

**Acceptance criteria**
- Each provider passes adapter-level tests (initiate, verify, idempotent callback, failure, cancellation, refund).
- A provider is labelled **Sandbox verified** only if actually exercised against its sandbox with real sandbox credentials; otherwise **Blocked**.
- Disabled providers never appear at checkout.
- Gate passes; tag `phase-9-passed`.

### PHASE 10 — Launch hardening and deployment
**Scope**
- Full security review against OWASP; dependency audit; secrets audit (including git history); rate-limit and header verification.
- Performance review; database index review; caching strategy; error monitoring and logging plan.
- Backup and restore procedure tested on a non-production database; migration procedure documented.
- Production configuration: Vercel, managed PostgreSQL, image storage, email provider, domain, environment variables, webhook URLs.
- Full end-to-end regression covering the critical scenarios in §10.
- Complete documentation set (see §11) and a production launch checklist.

**Acceptance criteria**
- All critical end-to-end scenarios pass.
- No known critical or high-severity security findings open.
- Backup and restore verified.
- Production configuration checklist completed or items explicitly marked **Blocked** with owner action required.
- Production build succeeds; `phase-10-passed` tag created.

### PHASE 11 — Optional advanced modules (only after launch stability)
AI recommendations and support assistant (never inventing stock, order, payment, or delivery information; always using database records; safe fallbacks; no keys in the frontend), loyalty points, referrals, gift cards, abandoned-cart recovery, advanced analytics, multiple warehouses, suppliers and purchase orders, Bangla/English switching, additional currencies with reliable exchange-rate sources, PWA (installable, manifest, offline fallback), wholesale/B2B, multi-vendor marketplace. Each is a **separate module** that must not destabilise core commerce, with its own acceptance criteria agreed with the owner before work begins.

---

## 10. CRITICAL END-TO-END SCENARIOS (must pass before launch)

1. Customer registers and verifies email.
2. Customer logs in.
3. Customer searches and filters products.
4. Customer adds products (with variants) to the cart.
5. Customer checks out with COD; order, items, totals, and shipping are correct.
6. Customer pays through a sandbox gateway; payment is verified server-side.
7. Inventory updates safely; the last unit cannot be oversold under concurrency.
8. Admin processes the order through statuses; changes are audited.
9. Customer tracks the order.
10. Customer cannot access another customer's order.
11. Duplicate payment callbacks create no duplicate orders, payments, stock changes, or emails.
12. Cancellation restores stock exactly once.
13. Refund and return workflows complete correctly.
14. Non-admin users cannot reach admin functions; each staff role is limited to its permissions.

---

## 11. REQUIRED DOCUMENTATION

Maintained throughout and complete by Phase 10:
`README.md`, `ARCHITECTURE.md` (including versions and decision log), `DATABASE.md`, `SECURITY.md`, `PAYMENT_SETUP.md`, `SHIPPING_SETUP.md`, `DEPLOYMENT.md` (including backups, restore, migrations, secrets, monitoring), `TESTING.md`, `IMPLEMENTATION_STATUS.md`, `CHANGELOG.md`, `.env.example`, `docs/PROJECT_CHECKLIST.md`.

---

## 12. SESSION CONTINUITY

**At the start of every session:**
1. Read this document, `IMPLEMENTATION_STATUS.md`, `ARCHITECTURE.md`, and `CHANGELOG.md`.
2. Inspect the current code and git log.
3. Identify the last completed phase and the first incomplete task.
4. Resume from there. Do not restart the project.

**At the end of every session:**
1. Update completed and remaining tasks.
2. Record test and build results (actual outputs, not assumptions).
3. Record blockers and decisions.
4. Record exact next steps.
5. Commit.

If context is limited, prefer finishing and documenting a smaller scope over starting more work.

---

## 13. DEFINITION OF DONE (LAUNCH READINESS)

AMR Store is launch-ready only when:
- Database is connected and migrations are reproducible.
- Customer authentication works, including verification and reset.
- Product management and search work with database-driven data.
- Cart and COD checkout work with server-side pricing.
- Orders persist correctly and inventory remains consistent under concurrency.
- Admin dashboard and RBAC work with real data.
- At least one online gateway is **Sandbox verified** (and **Production configured** before taking live online payments).
- Security review completed; automated tests pass; production build succeeds.
- Deployment, backup, and restore documentation is complete and tested.
- `IMPLEMENTATION_STATUS.md` truthfully distinguishes: **Implemented**, **Tested**, **Sandbox verified**, **Production configured**, and **Blocked by external credentials**.

---

## 14. OWNER-SUPPLIED INPUTS (the agent must ask for these, never invent them)

- `DATABASE_URL` (Neon, Supabase, or local Docker confirmation).
- Git identity (name and email).
- Image storage credentials (Cloudinary or Supabase Storage).
- Email provider credentials (e.g., Resend) and a verified sender domain.
- SSLCOMMERZ sandbox credentials; later live merchant credentials.
- bKash and Nagad merchant credentials (after approval).
- Courier credentials (Pathao, Steadfast, RedX).
- SMS provider selection and credentials.
- Domain name, business legal information, return and shipping policy wording, and tax settings.
- Initial Super Admin email and a strong initial password (supplied through environment, never committed).

