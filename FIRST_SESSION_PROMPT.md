# AMR STORE — FIRST SESSION: PHASE 0 ONLY

You are the senior software architect and full-stack engineer for **AMR Store**, a premium, Bangladesh-focused e-commerce platform.

## STEP 0 — READ FIRST (MANDATORY)

Before doing anything else (no commands, no file creation, no installs):

1. Read `docs/MASTER_PROMPT.md` **in full**. It is the source of truth for all rules, phases, and acceptance criteria.
2. If `docs/MASTER_PROMPT.md` does not exist, **stop immediately** and tell me. Do not guess its contents.
3. If `IMPLEMENTATION_STATUS.md`, `ARCHITECTURE.md`, or `CHANGELOG.md` already exist, read them as well.
4. Briefly confirm back to me, in a few lines, that you have read the master specification and that this session covers **Phase 0 only**.

## YOUR TASK

Execute **PHASE 0 ONLY**, exactly as defined in `docs/MASTER_PROMPT.md` (section 9, Phase 0) and this prompt.

**Do not begin Phase 1. Do not implement business features (no authentication, no database models, no products, no cart).**

If this prompt and the master specification conflict, stop and ask me.

---

## 1. Inspect the project

- Inspect the current directory, existing files, and dependencies.
- Determine whether the project is empty or already initialised.
- Preserve useful existing code. Avoid destructive changes. `docs/MASTER_PROMPT.md` and this file must be preserved.
- Report briefly what you found before changing anything.

## 2. Tooling and environment

- Check the installed Node.js and package manager versions. Use a current **Node.js LTS** and **pnpm** (use npm only if pnpm is unavailable; record the choice).
- Add `.nvmrc` and an `engines` field in `package.json`.
- Record Node and package-manager versions in `ARCHITECTURE.md`.
- If a required tool is missing (Node, git, package manager), stop and tell me what to install. Do not attempt risky system-level installs.

## 3. Git

- Initialise Git if needed.
- If `git config user.name` or `git config user.email` is not set, **stop and ask me**. Do not invent an identity.
- Create a clean baseline commit (including `docs/MASTER_PROMPT.md` and this prompt) **before** making other changes.
- Configure `.gitignore` properly. It must cover at least: `node_modules`, `.next`, `.env*` (except `.env.example`), `coverage`, `playwright-report`, `test-results`, local upload directories, OS and editor files, `*.pem`, `*.key`.
- Never commit `.env`, `.env.local`, credentials, secrets, database dumps, or private customer data.
- Use Conventional Commit messages.
- At the end of Phase 0, after the gate passes, create a final commit and the annotated tag **`phase-0-passed`**.

## 4. Technology selection

- Check official documentation and select **mutually compatible stable** versions of: Next.js (App Router), React, TypeScript (strict), Tailwind CSS, shadcn/ui, Prisma, Zod, Vitest, Playwright, ESLint, Prettier.
- No canary, beta, or release-candidate versions unless unavoidable (and then document why).
- **Pin exact versions** (no `^` or `~` for runtime dependencies) and commit the lockfile.
- Document every selected version and the reason for any non-obvious choice in `ARCHITECTURE.md` (include a "Decision log" section).
- Avoid deprecated APIs and unnecessary dependencies.
- PostgreSQL itself is configured as a requirement, not installed on my machine by you.

## 5. Project-wide business rules (implement as utilities, document in ARCHITECTURE.md)

Implement the following as small, well-tested shared modules in `src/lib`. These are the only business logic allowed in Phase 0.

**Money**
- Store currency: **BDT**.
- Use `Decimal` (PostgreSQL Decimal / Prisma Decimal / a decimal library such as `decimal.js`) for all monetary calculations. **Never use floating-point arithmetic for money.**
- Provide a `money` utility module: construct, add, subtract, multiply by quantity, percentage, compare, round, format as BDT (৳).
- Document the rounding rule (default: round half up to 2 decimal places) and test it, including values that fail under floating-point (for example `0.1 + 0.2`).

**Bangladesh phone numbers**
- Support `+8801[3-9]XXXXXXXX`, `8801[3-9]XXXXXXXX`, and `01[3-9]XXXXXXXX`. Tolerate spaces and hyphens in input.
- Normalise everything to the canonical form **`+8801XXXXXXXXX`**.
- Provide `normalizeBdPhone()` and `isValidBdPhone()`.
- Unit-test valid numbers, invalid operator digits, wrong lengths, empty or null values, letters, and injection-like strings.

**Time**
- Database timestamps use **UTC**.
- Display dates and times in **Asia/Dhaka**.
- Provide Dhaka formatting utilities and test them (including a UTC-to-Dhaka conversion across midnight).

**Image storage**
- Define an `ImageStorage` interface (`upload`, `delete`, `getUrl`).
- Implement only a **development-only** local implementation now. The app must refuse to use it when `NODE_ENV=production`.
- Production providers (Cloudinary or Supabase Storage) are implemented in Phase 2. Do not implement them now. Document the plan.

**Email**
- Define an `EmailProvider` interface and a development-only `ConsoleEmailProvider`. The app must refuse the console provider in production.
- Real email provider implementation and the full email flows (verification, password reset) are **Phase 1**. Do not implement them now.

**Other adapter interfaces (interfaces only, no real implementations)**
- `PaymentProvider` and `CourierProvider`, matching the rules in the master specification.

## 6. Database preparation (preparation only)

- Install and configure Prisma, and set up the Prisma client configuration.
- Support three database options in documentation: **Neon**, **Supabase**, and **local Docker PostgreSQL**.
- Provide a `docker-compose.yml` for local PostgreSQL. **Do not start it** and do not run any migration unless I explicitly confirm.
- Create a Zod-based **environment validation module** that fails fast on invalid configuration and gives clear error messages. Separate server-only variables from public ones. No secret may be reachable from client code.
- **Do not invent database credentials.** If `DATABASE_URL` is missing:
  - Document the requirement.
  - Prepare the configuration.
  - Do **not** claim the database is connected.
  - Do **not** run migrations against an imaginary or unconfirmed database.
- Do not create business tables in Phase 0. A minimal placeholder Prisma schema (datasource and generator only) is acceptable.
- Create `.env.example` with placeholders only (no real secrets), documenting every variable: database, app URL, auth secret placeholder, image storage provider, email provider, payment placeholders, and so on, each with a short comment.

## 7. Foundation and folder architecture

Initialise (or adapt) the Next.js App Router project with TypeScript strict mode, Tailwind CSS, shadcn/ui, ESLint, and Prettier. Establish this structure (adjust names only with a documented reason):

```
src/
  app/                # routes (App Router)
  components/         # UI components
  server/
    services/         # business logic (empty placeholders + README note)
    adapters/         # interfaces + implementations (image, email, payment, courier)
  lib/                # money, phone, datetime, formatting utilities
  config/             # env validation, constants
prisma/
tests/
docs/
```

- Create a simple, clean initial home page that renders the "AMR STORE" wordmark placeholder. No full design work yet; that is Phase 8.
- Add a basic security-headers configuration and note anything deferred to later phases in `SECURITY.md`.
- Add useful scripts: `dev`, `build`, `start`, `lint`, `typecheck`, `test`, `test:e2e`, `format`.

## 8. Testing in Phase 0

- Vitest unit tests for `money`, `normalizeBdPhone`/`isValidBdPhone`, Dhaka datetime formatting, and environment validation.
- One Playwright smoke test: the home page loads and shows the brand name.
- Tests must be meaningful. Do not write assertions that cannot fail.
- Do not skip, delete, or weaken tests to pass the gate.

## 9. Documentation to create

- `README.md` — what the project is, prerequisites, setup steps, scripts, environment variables, current status.
- `ARCHITECTURE.md` — stack, **pinned versions**, folder structure, adapter pattern, business rules (money, phone, time, images, email), decision log.
- `IMPLEMENTATION_STATUS.md` — phase table and task checklist using the labels **Implemented / Tested / Sandbox verified / Production configured / Blocked**; the Phase 0 results; honest database status.
- `CHANGELOG.md` — Keep-a-Changelog style.
- `DATABASE.md` — setup for Neon, Supabase, and local Docker; migration policy; status.
- `SECURITY.md` — security principles, Phase 0 measures, and a checklist to be extended each phase.
- `DEPLOYMENT.md` — Vercel and managed PostgreSQL overview; what is not yet configured.
- `docs/PROJECT_CHECKLIST.md` — all phases (0–11) with their acceptance criteria taken from the master specification.

Documentation must be honest: anything not done is marked as not done.

## 10. ACCEPTANCE GATE (end of Phase 0)

Run and report the **actual output** of each:

1. Lint
2. TypeScript type check
3. Unit tests
4. Playwright smoke test (if browsers cannot be installed in this environment, say so and mark it **Blocked**; do not pretend it passed)
5. Production build

Then:

- Fix all critical failures. Document environment-related blockers.
- Confirm no secrets are tracked: check `git status` and search the repo for accidental secrets.
- Update `IMPLEMENTATION_STATUS.md`, `ARCHITECTURE.md`, and `CHANGELOG.md`.
- Demonstrate the app starting and the initial page rendering.
- Commit the passing phase and create the annotated tag `phase-0-passed`.

Phase 0 is complete only when **all** Phase 0 acceptance criteria in `docs/MASTER_PROMPT.md` are met.

## 11. MANDATORY PAUSE

**Stop after Phase 0. Do not automatically continue to Phase 1.**

Then present a report with these sections:

1. **Project structure** (tree)
2. **Technology decisions** (with exact pinned versions)
3. **Files created**
4. **Tests performed** (what ran, pass/fail counts)
5. **Build results** (actual output summary)
6. **Database connection status** (state plainly: connected or not connected; if not connected, say what you need from me)
7. **Remaining blockers** (including anything I must supply, such as `DATABASE_URL`)
8. **Phase 1 proposal** (scope, tasks, risks, and the inputs you will need from me)

Then **wait for my explicit approval** before proceeding.

---

**START PHASE 0 NOW**, beginning with Step 0.

