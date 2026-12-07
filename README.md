# Spotter

A record-grounded gym membership assistant, designed for a 400-member gym.

## Product overview

Spotter explores how members can access gym information, manage membership and check in without relying on unsupported AI-generated answers.

- Shared information: semantic retrieval over approved gym records, filtered by membership tier.
- Private information: exact lookup scoped to the authenticated member.
- Membership: QR check-in and payment or renewal workflows.
- Uncertain answers: staff handoff rather than speculation.

## Design and engineering principles

The product requirements prioritize traceable answers, member privacy and server-confirmed payments. Private or financial answers require supporting records and confirmation dates. These are design requirements, not independently verified production guarantees.

## Development status

MVP under development. Database migrations are committed in `prisma/migrations/`, and ESLint is configured in `.eslintrc.json`. Default-branch CI coverage needs correction. Production readiness and security have not been independently certified.

**Authentication decision pending:** `AGENTS.md` requires SMS OTP-only member login. The current default branch implements password-based login, and `feature/authentication` contains additional staff access controls. These implementations do not supersede the OTP requirement. Do not deploy or merge authentication work until the product owner approves a compliant direction.

## Stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 14 (App Router), TypeScript |
| Database | PostgreSQL with pgvector, via Prisma |
| Payments | Flutterwave |
| Embeddings | Gemini free tier |
| Tests | Vitest |

## Prerequisites

- Node.js 18.17 or newer
- PostgreSQL with the [pgvector](https://github.com/pgvector/pgvector) extension installed and creatable in your database
- A Flutterwave account, a Gemini API key, and an SMS OTP provider account (any of these can be left blank while the matching feature is still being built)

## Setup

```bash
git clone https://github.com/Hasoye/Spotter.git
cd Spotter
npm install            # also runs `prisma generate` via postinstall
cp .env.example .env   # use `copy .env.example .env` on Windows
```

Fill in `.env.example`'s values in `.env`. Every variable is listed there with a pointer to the rule file that explains it. `DATABASE_URL` is required for anything that touches the database; the rest are required only by the feature that uses them.

Create the database, apply the schema, and start the dev server:

```bash
npx prisma migrate deploy # apply committed migrations to a disposable development database
npm run dev              # http://localhost:3000
```

> Review the committed SQL before applying migrations. Schema changes and new migrations require approval under `AGENTS.md`; never point development commands at a production database.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint via `next lint` |
| `npm run test` | Run the Vitest suite once (`vitest run`) |
| `npx prisma generate` | Regenerate the Prisma client (runs automatically on `npm install`) |
| `npx prisma studio` | Browse the database locally |

Run `npm run lint` and `npm run test` before every commit. CI is configured to run both, plus `npm run build`, on the branches described below.

ESLint uses the committed `next/core-web-vitals` preset. Unit tests use mocks; passing them does not establish database, SMS-provider, or production readiness.

## Project layout

```
app/                Next.js App Router pages and layouts
app/api/            API route handlers
components/         UI components (never touch the database directly)
lib/                Shared server-side logic, Prisma client, tuned constants
prisma/             schema.prisma and migrations
Docs/               Product requirements document
.agent/rules/       Detailed engineering rules (auth, payments, retrieval, security, ...)
.github/workflows/  CI
```

`lib/` holds server code only. `components/` calls into `lib/`, never into the database. A new top-level folder is never added without updating `.agent/rules/structure.md` in the same change.

## Where the rules live

This repo keeps detail out of any single summary file. Before changing something, read the file that owns it:

- Product scope and requirements: [`Docs/spotter-prd-revised.md`](Docs/spotter-prd-revised.md)
- How to work in this codebase: [`AGENTS.md`](AGENTS.md)
- Engineering rules — schema, auth, retrieval, vector search, payments, security, staff routing, testing, git workflow: [`.agent/rules/`](.agent/rules)
- Database schema: [`prisma/schema.prisma`](prisma/schema.prisma)
- Environment variables: [`.env.example`](.env.example)

## CI

`.github/workflows/ci.yml` runs on pushes to `main` and to any `feature/*`, `fix/*`, or `chore/*` branch, and on pull requests to `main`:

```
npm ci → npm run lint → npm run test → npm run build
```

This repository's default branch is `master`, which the workflow does not list. Pushes to `master` do not trigger CI today.

## Contributing

Branch from `master` using `feature/short-name`, `fix/short-name`, or `chore/short-name`. Never commit directly to the default branch. One commit covers one function, one file, or one endpoint, and starts with an imperative verb. A schema change and a feature change never share a commit.
