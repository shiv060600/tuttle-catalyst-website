# Catalyst repository — quick explainer

This page summarizes where the site code lives, how the Next.js routes and shared UI are organized, and how deployments/releases are triggered for this repository.

## Where the website JSX/layouts live

- Root HTML shell: `core/app/layout.tsx` — the top-level `<html>` and `<body>` wrapper.
- Locale providers and metadata: `core/app/[locale]/layout.tsx` — GraphQL site metadata, analytics, and providers.
- Storefront chrome (header/footer): `core/app/[locale]/(default)/layout.tsx` — renders `Header` and `Footer` around pages.
- Homepage and route components: `core/app/[locale]/(default)/page.tsx` and the per-route files under `core/app/[locale]/(default)/...` (product, category, cart, account, etc.).

Shared UI components live in `core/components/` and route-scoped UI usually appears in `_components` folders next to the route (e.g. `core/app/[locale]/(default)/product/[slug]/_components`).

Data-fetching and the GraphQL client lives under `core/client/` and data shaping utilities under `core/data-transformers/`.

## Local development

1. Ensure Node 24 and pnpm (Corepack) are installed:

```bash
corepack enable pnpm
```

2. Run the storefront locally (from repo root or `core`):

```bash
cd core
pnpm install
pnpm run dev
```

Or from repo root when using the monorepo tooling:

```bash
pnpm install
pnpm run dev
```

The `dev` script runs the generator then starts Next.js in dev mode.

## Build

Build the core site for production (server-side build):

```bash
cd core
pnpm run build
```

## How "push to live" works in this repo

- Normal code changes: commit and push branches/PRs as usual. CI (GitHub Actions) runs tests and checks on pushes/PRs.
- Package release automation: the repository uses Changesets. The workflow at `.github/workflows/changesets-release.yml` runs on pushes to branches like `canary` and `integrations/makeswift` and will publish packages (via Changesets) as configured.
- Production site deploys are triggered by tags: `.github/workflows/deploy.yml` listens for specific package tags (for example `@bigcommerce/catalyst-core@latest`) and runs a workflow that calls the Vercel CLI to deploy and alias the deployment to the demo domain. In short: pushing an appropriate tag triggers the production deployment to Vercel.

If you just `git push` a normal branch or merge a PR, it will not immediately flip production — production deploys are controlled by the repo's CI and tag-based workflows (or the One-Click Catalyst App described in the README).

## Where to look next (quick links)

- Root app shell: `core/app/layout.tsx`
- Locale providers & metadata: `core/app/[locale]/layout.tsx`
- Storefront layout (header/footer): `core/app/[locale]/(default)/layout.tsx`
- Home page: `core/app/[locale]/(default)/page.tsx`
- Shared components: `core/components/`
- GraphQL client + queries: `core/client/`
- Deploy workflow: `.github/workflows/deploy.yml`
- Changesets release workflow: `.github/workflows/changesets-release.yml`

## Short checklist for making a change and getting it live

1. Implement change, add tests where appropriate.
2. Commit and push to a feature branch, open a PR targeting `canary` (or follow your repo flow).
3. After review/merge, rely on the repo CI and changesets to create releases and tags, or create the specific deploy tag to trigger `.github/workflows/deploy.yml`.

## Multi-machine development (working on two computers)

These steps explain a safe workflow when you develop on multiple machines (e.g., laptop A and laptop B) and want to keep the repo and the live site in sync.

- Setup (do once on each machine):

  1. Clone the repo and install dependencies:

  ```bash
  git clone <repo-url>
  cd catalyst
  pnpm install
  ```

  2. Copy secure environment files (do NOT commit `.env.local`):

  ```bash
  # copy from secure store or transfer securely between your machines
  cp /path/to/secure/.env.local ./core/.env.local
  ```

  3. Verify Node.js version (this repo requires Node >=24):

  ```bash
  node -v
  corepack enable pnpm
  ```

- Daily workflow (switching between machines)

  1. On machine A make changes on a feature branch and push:

  ```bash
  git checkout -b feat/my-change
  # make edits
  git add .
  git commit -m "feat: ..."
  git push -u origin feat/my-change
  ```

  2. Open a PR and get it reviewed; merge to the repo branch your team uses for integration (this repo uses `canary` as a primary integration branch). Merging to `canary` will trigger CI; releases and production deploys follow the workflows described earlier.

  3. On machine B, fetch the latest changes and either check out the feature branch or update `canary`/`main`:

  ```bash
  # fetch everything
  git fetch origin

  # to work on the same feature branch
  git checkout feat/my-change
  git pull origin feat/my-change

  # or to update your local canary/main
  git checkout canary
  git pull origin canary
  ```

  4. If you get merge conflicts, resolve them locally, then `git add` and `git commit`, and push the resolved branch back:

  ```bash
  # resolve conflicts in your editor, then
  git add <files>
  git commit
  git push origin <branch>
  ```

- Running locally after pull

  ```bash
  # ensure deps are installed
  pnpm install

  # run dev server
  cd core
  pnpm run dev
  ```

- Deploy considerations

  - Normal `git push` or merging a PR does not immediately push to production. Production deployment in this repo is driven by the CI workflows: package releases use Changesets (`.github/workflows/changesets-release.yml`) and production site deploys are triggered by tags handled in `.github/workflows/deploy.yml` which calls the Vercel CLI.
  - To deploy a new production build you or the automation must create/publish the tag that the deploy workflow listens for (or follow your organization's release process). Do not attempt to manually run the production deploy script from a developer machine unless you understand the Vercel token and environment requirements.

- Quick tips / best practices

  - Keep `.env.local` and any secrets off the repo. Use a secure secrets manager or transfer them securely between machines.
  - Use feature branches and PRs; don't edit production deploy tags directly unless authorized.
  - Always `git fetch` then `git pull` before starting work on a branch on a second machine to minimize conflicts.
  - If `canary` is your integration branch, prefer opening PRs into `canary` rather than directly into a protected production branch.
