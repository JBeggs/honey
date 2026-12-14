# Honey & Related Products (Template 2)

**Live demo:** https://honey-silk.vercel.app

Source repo: [github.com/JBeggs/honey](https://github.com/JBeggs/honey) (`git@github.com:JBeggs/honey.git`).

Next.js 16 storefront for **PLAN-02-HONEY.md**. Forked from `wire-and-bead` with Honey themes (Farm-to-Jar / Premium Natural / Bee Edu). Dev server uses port **3003** (avoids clashing with other local storefronts, e.g. `plant-sanctuary` on 3002). Default company slug: **`honey`**.

## Quick start

```bash
git clone https://github.com/JBeggs/honey.git
cd honey
npm install
cp .env.example .env.local
# Set NEXT_PUBLIC_API_URL and NEXT_PUBLIC_COMPANY_SLUG as needed
npm run dev
```

Open [http://localhost:3003](http://localhost:3003).

## Backend

Same django-crm API as other templates. Provision a company (slug `honey` or your choice) via `/admin/setup`. First-party catalog products use blank `supplier_slug`; checkout uses `isCourierGuyCartItem` — see PLAN-02 pitfall section.

## Themes

`data-theme`: `farm-to-jar` (default), `premium-natural`, `bee-edu`. Cookie / localStorage key: `site_theme`.

## Scripts

- `npm run dev` — dev server (port 3003)
- `npm run build` — production build
- `npm test` — Vitest

## Deployment and CI

- Deployed on Vercel (https://honey-silk.vercel.app). `vercel.json` sets the build command to `npm run lint && npm run test && npm run build`, so lint and unit tests must pass for a deploy to succeed.
- GitHub Actions (`.github/workflows/test.yml`) runs `npm ci`, `npm run lint` and `npm run test` on pushes and pull requests to `main`.
- Cypress end-to-end specs live in `cypress/e2e` (`npm run test:e2e`, needs the backend running); see `TESTING.md`.

## Environment

Copy `env-template.txt` or `.env.example` to `.env.local`. Real `.env*` files are git-ignored; only the example files are committed. `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_COMPANY_SLUG` are the settings that matter for a normal run.
