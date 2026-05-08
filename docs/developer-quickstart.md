# Developer Quickstart — Catalyst (concise)

Purpose: one-page reference with everything you need to develop, run, test, and deploy locally or to your own host.

## 1) Repo summary
- Monorepo with core Next.js storefront in `core/`.
- Key areas:
  - `core/app/` — Next.js app routes/layouts (site JSX)
  - `core/components/` — shared UI
  - `core/client/` — GraphQL client + queries
  - `core/data-transformers/` — response shaping
  - `packages/` — helper packages (create-catalyst, etc.)

## 2) Prerequisites
- Node >= 24
- Corepack + pnpm
- Git and (optionally) GitHub CLI (`gh`)

Install:

```bash
corepack enable pnpm
pnpm -v
node -v
gh --version  # optional
```

## 3) Clone & setup (one-time)

```bash
# clone (your choice of upstream or fork)
git clone <repo-url>
cd catalyst
pnpm install
```

Copy secrets (do NOT commit):

```bash
# example: securely copy .env.local into core/
cp /secure/path/.env.local core/.env.local
```

## 4) Run locally

From `core/`:

```bash
cd core
pnpm run dev
```

This runs the generator then `next dev`. Open http://localhost:3000

## 5) Build / Start (production-like)

```bash
cd core
pnpm run build
pnpm start
```

## 6) Common developer commands

- Lint: `pnpm run lint` (from `core/`) or `pnpm run lint` at repo root using turbo
- Typecheck: `pnpm run typecheck` (repo) or `pnpm run typecheck` (core)
- Run tests (repo): `pnpm run test`

## 7) GraphQL / codegen
- The project runs `generate` before build/dev. If you need to re-generate artifacts manually:

```bash
cd core
pnpm run generate
```

## 8) Folder map (quick)
- `core/app/layout.tsx` — root HTML shell
- `core/app/[locale]/layout.tsx` — metadata, providers
- `core/app/[locale]/(default)/layout.tsx` — header/footer
- `core/app/[locale]/(default)/page.tsx` — homepage
- `core/components/` — UI components

## 9) Multi-machine workflow (short)
- Make changes on machine A in a feature branch:

```bash
git checkout -b feat/thing
# make changes
git add .
git commit -m "feat: ..."
git push -u origin feat/thing
```

- On machine B:

```bash
git fetch origin
git checkout feat/thing
git pull origin feat/thing
pnpm install
cd core && pnpm run dev
```

- Resolve conflicts locally when `git pull` reports them, then `git add`, `git commit`, `git push`.

## 10) Where to push (your choices)
- Your personal GitHub repo (recommended for independent work):

```bash
git remote add origin git@github.com:YOU/catalyst.git
git push -u origin main
```

- Contribute upstream to BigCommerce's repo:
  - Fork `bigcommerce/catalyst` on GitHub
  - Push branch to your fork
  - Open a PR against upstream (base `canary`)

You cannot push directly to `bigcommerce/catalyst` unless you have write access.

## 11) How branches & deploys work
- **canary** — integration branch where PRs merge. After merge, CI (Changesets) may auto-publish packages and create release tags.
- Release tags trigger `.github/workflows/deploy.yml` which deploys to Vercel and aliases the demo domain.
- Normal pushes/merges to `canary` do NOT immediately update the demo — a release tag must be created/pushed.
- Maintainers or CI automation (Changesets) handle tag creation; you cannot manually trigger unless you have repo write access.

## 12) Releases & production deploys (how this repo does it)
- Package releases: `.github/workflows/changesets-release.yml` runs Changesets on pushes to `canary` (and other branches) and publishes packages.
- Production deployment: `.github/workflows/deploy.yml` is tag-triggered — when a release tag like `@bigcommerce/catalyst-core@latest` is pushed, the workflow uses Vercel CLI and repo secrets to deploy and alias the domain.

If you want your own live site, push your code to your repo and connect it to Vercel (or deploy manually).

## 13) Recommended minimal workflow (developer)
1. Create feature branch from `canary`. 2. Implement + test locally. 3. Commit and push to your fork or personal repo. 4. Open PR to upstream `canary` if contributing. 5. After maintainer review/merge, CI handles releases and tagging.

## 14) Troubleshooting
- On missing env / tokens: check `core/.env.local` and required BigCommerce variables.
- If Next fails to build: `pnpm run generate` then `pnpm run build` to see errors.
- If GraphQL queries fail: ensure STOREFRONT_TOKEN and channel settings are correct.
- Files disappeared after branch switch? Make sure to `git add` and `git commit` your changes before switching branches, or they will be lost if untracked.

## 15) Useful links
- Docs homepage: https://catalyst.dev/docs/
- Repo deploy workflow: `.github/workflows/deploy.yml`
- Changesets release workflow: `.github/workflows/changesets-release.yml`
