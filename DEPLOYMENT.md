# Deployment

## Where it runs

The app is a static site served by GitHub Pages at
<https://xrai-studio.github.io/Dogs_True_Age_v2/>.

Every push to `main` runs `.github/workflows/pages.yml`, which installs, tests, builds,
checks the build under a subpath and force-pushes `dist/` to the `gh-pages` branch. You can also run it by hand from the Actions
tab ("Deploy to GitHub Pages"). GitHub Pages must be set to serve the `gh-pages` branch
(Settings, Pages, "Deploy from a branch", branch `gh-pages`, folder `/ (root)`).

Vite uses `base: './'`, so the same build works at a domain root and under a subpath such
as `/Dogs_True_Age_v2/`.

## MacScott apps catalog

The app shows on `scott.macscott.net/apps` and `alexander.macscott.net/apps` because this
repo has the `macscott-app` topic and a valid `macscott.json` on `main`. The catalog
(`XRAI-Studio/macscott-sites`) reads the manifest and embeds the app from its `liveUrl`;
nothing is copied to the showcase. The catalog refreshes about once an hour.

Rules for `macscott.json` (schema in `macscott-sites/lib/manifest.ts`):

- `schemaVersion` is `1`; `title` 1 to 80 characters; `description` 1 to 500.
- `owner` is `scott` or `both` for an `XRAI-Studio` repo (`both` shows it on both sites).
- `liveUrl` must be HTTPS and not on a `macscott.net` address.
- `accent` is required, a six-digit hex colour (`#f59e0b`, chosen by Scott).
- `screenshot` is optional, a repo-relative path read at the pinned commit.
- Any other key is rejected and drops the app from the catalog.
- Only the default branch (`main`) is read.

If the app doesn't appear, the showcase's `GET /api/catalog-status` (Bearer-protected)
gives the rejection reason. For a refresh in seconds instead of hourly, a workflow step can
`POST https://scott.macscott.net/api/revalidate` with the showcase's revalidate secret,
stored here as the repo secret `MACSCOTT_REVALIDATE_SECRET`.

## Checks

```bash
npm ci
npm test
npm run build
npm run smoke:subpath   # serves dist/ under a subpath and checks the assets load
npm run smoke:browser   # runs the built app under a subpath in Chromium
```

`.github/workflows/ci.yml` runs the tests, build and both smoke checks on every push and pull
request.
