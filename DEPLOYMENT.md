# Deployment

## Where it runs

The app is a static site served by GitHub Pages at
<https://xrai-studio.github.io/Dogs_True_Age_v2/>.

Every push to `main` runs `.github/workflows/pages.yml`, which installs, tests, builds and
force-pushes `dist/` to the `gh-pages` branch. You can also run it by hand from the Actions
tab ("Deploy to GitHub Pages"). GitHub Pages must be set to serve the `gh-pages` branch
(Settings, Pages, "Deploy from a branch").

Vite uses `base: './'`, so the same build works at a domain root and under a subpath such
as `/Dogs_True_Age_v2/`.

## MacScott apps catalog

The app shows on `scott.macscott.net/apps` and `alexander.macscott.net/apps` because this
repo has the `macscott-app` topic and a valid `macscott.json` on `main`. The catalog
(`XRAI-Studio/macscott-sites`) reads the manifest and embeds the app from its `liveUrl`;
nothing is copied to the showcase. The catalog refreshes about once an hour.

## Checks

```bash
npm ci
npm test
npm run build
npm run smoke:subpath   # serves dist/ under a subpath and checks the assets load
npm run smoke:browser   # runs the built app under a subpath in Chromium
```

`.github/workflows/ci.yml` runs all four on every push and pull request.
