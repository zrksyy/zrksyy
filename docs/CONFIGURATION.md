# Configuration Guide

All personal values live in the **config comment block at the top of
`README.md`**. When something changes, update that block first, then
find/replace the old value in the rest of the file.

## Current configuration

| Key | Value |
| :--- | :--- |
| `GITHUB_USERNAME` | `zrksyy` |
| `DISPLAY_NAME` | Khadiq Zarkasy |
| `LOCATION` | Indonesia |
| `BIO` | Informatics student building anime-inspired software |
| `INSTAGRAM` | `zrk4sysy.docx` |
| `TIKTOK` | `zrksyy53` |
| `PORTFOLIO` | https://portofolio-khadiq.vercel.app |
| `EMAIL` | khadiqzarkasy16@gmail.com |
| `LINKEDIN` | https://www.linkedin.com/in/khadiq-zarkasy-968363391/ |
| `SPOTIFY_PROFILE` | https://open.spotify.com/user/31pvejhzjnt5m4xb5l6gkmrhhhze |

> The email above is the address already published on the public portfolio
> site. If you ever want it hidden, remove the email badge in the
> "Connect With Me" section and this row.

## Color palette — Midnight Sakura × Cyberpunk × Blue Hydrangea

| Role | Hex |
| :--- | :--- |
| Background (midnight) | `#0d0a1a` |
| Card background | `#120e24` |
| Lavender (titles) | `#c4b5fd` |
| Sakura pink (accents) | `#f472b6` |
| Hydrangea blue | `#60a5fa` / `#7dd3fc` |
| Text | `#e9e4ff` |
| Border | `#3b2d63` |

Widget URLs encode these colors in query parameters (`bg_color=120e24`,
`title_color=c4b5fd`, …). To re-theme, find/replace the hex values
(without `#`) across `README.md` and the snake workflow.

## Common edits

- **Typing lines** — edit the `lines=` parameter of the
  `readme-typing-svg.demolab.com` image. Lines are separated by `;`,
  spaces are `+`.
- **Tech stack** — edit the `i=` icon list in each `skillicons.dev` image.
  Icon names: https://skillicons.dev — only list tech you actually use;
  keep "Currently Exploring" honest.
- **Featured projects** — change the `repo=` parameter of a pin card and
  the matching row in the project table.
- **Snake colors** — edit `color_snake` / `color_dots` in
  `.github/workflows/snake.yml`, then re-run the workflow.
- **Artwork** — original SVGs live in `assets/`. You may swap in your own
  images or properly licensed GIFs; keep files small (< 500 KB), keep the
  `alt` text meaningful, and never hotlink random image hosts.
- **Spotify playlist** — the Music Corner currently links to the Spotify
  *profile*. If you publish a playlist later, add its URL as a second
  badge next to the profile badge.

## Secrets

No secrets are stored in this repository. The only optional secret is
`METRICS_TOKEN` for the metrics workflow, stored in
**Settings → Secrets and variables → Actions** (see `docs/SETUP.md`).
