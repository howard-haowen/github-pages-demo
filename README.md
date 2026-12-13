# github-pages-demo

GitHub Pages demos, one branch per demo, all live at the same time.

## Layout

- `main` — this README, the deploy workflow, and the root landing page source.
- `demo/<name>` — one demo per branch. Push to publish.
- `gh-pages` — published output only. Do not edit by hand.
  - `/` — landing page listing demos
  - `/assets/` — shared assets (kept across deploys)
  - `/<name>/` — each demo, e.g. `/hello/`

Live site: https://howard-haowen.github.io/github-pages-demo/

## Add a demo

```bash
git checkout -b demo/my-demo main
# put index.html (and any files) at the repo root of this branch
git push origin demo/my-demo
```

GitHub Actions publishes the branch to `gh-pages/my-demo/` with
`keep_files: true`, so the root page, `assets/`, and other demos stay put.
Shared files are reachable from a demo as `../assets/...`.

## One-time setup

Repo Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
branch `gh-pages`, folder `/ (root)`.
