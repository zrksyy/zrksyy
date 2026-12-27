# Setup & Deployment Guide

This repository is the special GitHub profile repository for **@zrksyy**.
GitHub shows `README.md` from a public repository named exactly like your
username (`zrksyy/zrksyy`) at the top of your profile page.

## 1. Create the repository

1. On GitHub, create a **new public repository** named exactly `zrksyy`.
2. Do **not** initialize it with a README/license (this project already has one).
3. Unzip `github-profile-zrksyy.zip` — `README.md` must be at the root.

## 2. Push the files

From the unzipped folder:

```bash
git init
git branch -M main
git add .
git commit -m "feat: midnight sakura profile README"
git remote add origin https://github.com/zrksyy/zrksyy.git
git push -u origin main
```

> If the repository already exists with commits, clone it first, copy these
> files in, then commit and push normally.

## 3. Enable workflow write permissions (required for the snake)

Repo → **Settings → Actions → General → Workflow permissions** →
select **Read and write permissions** → Save.

The workflows also declare `permissions: contents: write` in YAML, but the
repository-level setting must allow it.

## 4. Run the contribution snake once

Repo → **Actions → Generate Contribution Snake → Run workflow**.

This creates the dedicated **`output`** branch containing:

- `github-contribution-grid-snake.svg` (light)
- `github-contribution-grid-snake-dark.svg` (dark)

⚠️ Until this first run finishes, the snake images in the README will show
as broken — that is expected, because the `output` branch does not exist yet.
After the first run it refreshes automatically every day at 03:17 UTC
(10:17 Asia/Jakarta), on every push to `main`, and on manual dispatch.
No personal access token is needed; it uses the built-in `GITHUB_TOKEN`.

## 5. (Optional) Enable GitHub Metrics

The metrics workflow is **manual-only** until you add a token, so it never
fails on a schedule. To enable it:

1. Create a classic personal access token with `public_repo` + `read:user`
   scopes (add `repo` only if you want private-repository metrics).
2. Repo → **Settings → Secrets and variables → Actions → New repository
   secret** → name `METRICS_TOKEN`, value = the token.
   **Never commit the token to any file.**
3. Repo → **Actions → Generate GitHub Metrics → Run workflow**.
4. Uncomment the `metrics.svg` image block in `README.md` (it is wrapped in
   an HTML comment near the Activity Timeline section).
5. Optionally uncomment the `schedule:` block in
   `.github/workflows/metrics.yml` for daily refreshes.

## 6. Verify

- [ ] Profile page `https://github.com/zrksyy` shows the README
- [ ] Header, typing animation, and badges load
- [ ] Stats / languages / streak / trophies cards load
- [ ] Snake workflow is green and the `output` branch exists
- [ ] Snake animation renders in both light and dark GitHub themes
- [ ] All social badges open the right profiles
- [ ] README looks good on mobile (GitHub app / narrow browser)

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Snake image broken | Run the snake workflow once (step 4); check the `output` branch exists |
| Workflow fails with permission error | Enable "Read and write permissions" (step 3) |
| Stats card blank/slow | Third-party service hiccup — see fallbacks in `docs/SERVICES.md` |
| Metrics workflow fails | `METRICS_TOKEN` secret missing/expired — recreate it (step 5) |
| Scheduled workflow stopped | GitHub pauses schedules after 60 days without repo activity; push a commit or run manually |
