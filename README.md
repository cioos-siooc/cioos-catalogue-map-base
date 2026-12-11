# CIOOS Catalogue Map Base

Base Next.js application used to build CIOOS/OGSL catalogue maps: a searchable, filterable map of datasets pulled from a CKAN catalogue (Leaflet/MapLibre).

This repo is used two ways:

- as a **standalone app**, with its own GitHub Pages preview deployments (see [Continuous Integration](#continuous-integration) below), and
- as a **reusable GitHub Action** (`action.yaml`) that downstream "config" repos — `ogsl-catalogue-map`, `baseline-catalogue-map`, `rqm-catalogue-map`, `cioos-catalogue-map-template` — call to build their own branded map from just a `config.yaml` and `public/` folder.

![Catalogue Map Diagram](docs/cioos-catalogue-map.drawio.svg)

## Project structure

- `app/` – Next.js App Router pages, layout, locale handling, and the config loader (`app/config.js`)
- `components/` – React components (`Map.js`, `FilterSection.js`, `ItemsList.js`, `LeftMenu.js`, `DatasetDetails.js`, shadcn-based primitives in `components/ui/`, ...)
- `lib/` – shared utilities
- `scripts/` – build-time scripts: `fetchCkanPackages.js` (fetches the CKAN catalogue into `public/packages.json`), `checkMarkdownPages.js`
- `config.yaml` – default configuration, documented in [CONFIG.md](CONFIG.md)
- `public/` – static assets, logos, and markdown content pages (`about.md`, `a-propos.md`)
- `action.yaml` – reusable composite GitHub Action consumed by downstream config repos
- `.github/workflows/` – this repo's own CI/CD (see [.github/workflows/README.md](.github/workflows/README.md) for the full breakdown)

## How downstream sites use this

A downstream repo (e.g. `ogsl-catalogue-map`) holds only a `config.yaml` and a `public/` folder, plus a workflow that calls this repo's action:

```yaml
- uses: cioos-siooc/cioos-catalogue-map-base@main
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
```

That action (`action.yaml`):

1. Checks out `cioos-catalogue-map-base@main`
2. Checks out the config repo into `config/`, then copies `config/*` over the base code
3. Runs `npm ci`, `npm run lint`, `npm run build`
4. Deploys the resulting static export (`out/`) to GitHub Pages

## Local development

Recommended: open this repo in the provided `.devcontainer` (VS Code).

1. `npm install`
2. `npm run dev` – dev server at `http://localhost:3000`
3. `npm run build` – fetches CKAN data, then runs `next build` (static export to `out/`)
   - `SKIP_FETCH=true npm run build` – rebuild without re-fetching CKAN data
   - `npm run load_data` – fetch CKAN data only, no build

To preview another site's branding locally (e.g. OGSL), copy that repo's `config.yaml` and `public/` into this one before running `npm run dev` — don't commit the copy.

## Configuration

All `config.yaml` options are documented in [CONFIG.md](CONFIG.md).

`config.yaml`, `CONFIG.md`, and the markdown content pages (`public/about.md`, `public/a-propos.md`) are kept in sync with `cioos-catalogue-map-template` via [.github/workflows/sync-template.yaml](.github/workflows/sync-template.yaml) (list of synced files in `.github/sync.yml`).

## Continuous Integration

- **Lint**: `npm run lint` (ESLint) runs on every push/PR to `main` and `development`, as part of `deploy-maps.yaml`.
- **Deploy (this repo)**: [deploy-maps.yaml](.github/workflows/deploy-maps.yaml) builds and deploys this repo's own GitHub Pages preview:
  - `main` → `/main/`, `development` → `/development/`, each PR → `/pr-{number}/`, plus an `index.html` listing all deployments
  - PR previews are removed automatically when the PR closes ([cleanup-pr-deployments.yaml](.github/workflows/cleanup-pr-deployments.yaml))
  - Full details, caching strategy, and troubleshooting: [.github/workflows/README.md](.github/workflows/README.md)
- **Deploy (downstream sites)**: each config repo builds/deploys itself via its own workflow calling `action.yaml`, as described above — not via this repo's CI.
