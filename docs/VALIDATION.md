# Validation Report

Validated **27 December 2026** (Asia/Jakarta) by actually requesting every URL in the rendered README (HTML comments excluded) with username `zrksyy`, parsing both workflow YAML files, and checking internal references. Nothing below is assumed.

## Summary

- External URLs checked: **52** — **49 returned HTTP 200**, 2 expected 404 (snake, pre-first-run), 1 LinkedIn 403 (bot block, see notes).
- Both workflow YAML files parse cleanly; permissions and triggers verified.
- Images in README: **54**, all with non-empty alt text.
- HTML tag balance: div/picture/details/summary/p/a all balanced.
- No `YOUR_...` placeholders anywhere in README; no secrets/tokens found.
- No duplicate section headings; all internal asset references exist.
- Original SVG assets rendered to PNG locally and visually inspected (banner, chibi cat, music card, meme). Japanese glyphs show as boxes only in the local test renderer (missing JP font); browsers on GitHub fall back to system Japanese fonts, and a JP font stack is set in the banner SVG.

## Workflow YAML

- `snake.yml`: parse OK · triggers `schedule, workflow_dispatch, push` · permissions `{'contents': 'write'}` · actions `Platane/snk/svg-only@v3, crazy-max/ghaction-github-pages@v4`
- `metrics.yml`: parse OK · triggers `workflow_dispatch` · permissions `{'contents': 'write'}` · actions `lowlighter/metrics@latest`

## External URL results

| Status | Type | Time | URL |
| :--- | :--- | :--- | :--- |
| 200 | image/svg+xml | 0.7s | https://capsule-render.vercel.app/api?type=waving&color=0:0d0a1a,35:312e81,65:7c3aed,100:db2777&height=230&section=header&text=Khadiq%20Zarkasy&fontSize=52&fontColor=f5f0ff&fontAlignY=38&desc=%E7%9C%9F%E5%A4%9C%E4%B8%AD%E3%81%AE%E6%A1%9C%20%C2%B7%20Midnight%20Sakura%20Developer&descSize=17&descAlignY=58&animation=fadeIn |
| 200 | image/svg+xml | 0.6s | https://capsule-render.vercel.app/api?type=waving&color=0:db2777,35:7c3aed,65:312e81,100:0d0a1a&height=140&section=footer&animation=fadeIn |
| 200 | image/svg+xml | 1.1s | https://ghchart.rshah.org/a78bfa/zrksyy |
| 200 | image/svg+xml | 1.1s | https://github-readme-activity-graph.vercel.app/graph?username=zrksyy&bg_color=120e24&color=c4b5fd&line=f472b6&point=7dd3fc&area=true&area_color=4c1d95&hide_border=true&custom_title=Contribution%20Activity |
| 200 | image/svg+xml | 0.8s | https://github-stats-extended.vercel.app/api/pin/?username=zrksyy&repo=Aiko_Bot&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&icon_color=f472b6&border_color=3b2d63 |
| 200 | image/svg+xml | 0.8s | https://github-stats-extended.vercel.app/api/pin/?username=zrksyy&repo=AnimeStreamWeb&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&icon_color=f472b6&border_color=3b2d63 |
| 200 | image/svg+xml | 1.1s | https://github-stats-extended.vercel.app/api/pin/?username=zrksyy&repo=Homeschooling_Project&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&icon_color=f472b6&border_color=3b2d63 |
| 200 | image/svg+xml | 1.2s | https://github-stats-extended.vercel.app/api/pin/?username=zrksyy&repo=Website_PBO&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&icon_color=f472b6&border_color=3b2d63 |
| 200 | image/svg+xml | 1.3s | https://github-stats-extended.vercel.app/api/top-langs/?username=zrksyy&layout=compact&langs_count=8&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&border_color=3b2d63 |
| 200 | image/svg+xml | 1.2s | https://github-stats-extended.vercel.app/api?username=zrksyy&show_icons=true&count_private=false&bg_color=120e24&title_color=c4b5fd&text_color=e9e4ff&icon_color=f472b6&border_color=3b2d63&rank_icon=github |
| 200 | image/svg+xml | 1.0s | https://github-trophies.vercel.app/?username=zrksyy&theme=algolia&no-frame=true&column=7&margin-w=8&margin-h=8 |
| 200 | text/html | 0.7s | https://github.com/zrksyy |
| 200 | text/html | 1.5s | https://github.com/zrksyy/Aiko_Bot |
| 200 | text/html | 1.1s | https://github.com/zrksyy/AnimeStreamWeb |
| 200 | text/html | 1.3s | https://github.com/zrksyy/Homeschooling_Project |
| 200 | text/html | 1.4s | https://github.com/zrksyy/Homeschooling_Project/releases/latest |
| 200 | text/html | 0.7s | https://github.com/zrksyy/Website_PBO |
| 200 | image/svg+xml | 0.7s | https://img.shields.io/badge/.Feast-2e1065?style=for-the-badge&logo=spotify&logoColor=1db954 |
| 200 | image/svg+xml | 0.4s | https://img.shields.io/badge/Anime_%C3%97_Code-500724?style=for-the-badge&logoColor=f9a8d4 |
| 200 | image/svg+xml | 0.7s | https://img.shields.io/badge/Email-khadiqzarkasy16%40gmail.com-312e81?style=for-the-badge&logo=gmail&logoColor=f9a8d4 |
| 200 | image/svg+xml | 0.3s | https://img.shields.io/badge/GitHub-zrksyy-120e24?style=for-the-badge&logo=github&logoColor=c4b5fd |
| 200 | image/svg+xml | 0.6s | https://img.shields.io/badge/Hindia-120e24?style=for-the-badge&logo=spotify&logoColor=1db954 |
| 200 | image/svg+xml | 0.9s | https://img.shields.io/badge/Indonesia-120e24?style=for-the-badge&logo=googlemaps&logoColor=7dd3fc |
| 200 | image/svg+xml | 0.8s | https://img.shields.io/badge/Informatics_Student-2e1065?style=for-the-badge&logo=graduationcap&logoColor=c4b5fd |
| 200 | image/svg+xml | 0.4s | https://img.shields.io/badge/Instagram-%40zrk4sysy.docx-500724?style=for-the-badge&logo=instagram&logoColor=f9a8d4 |
| 200 | image/svg+xml | 0.6s | https://img.shields.io/badge/J--Pop_%2F_Anime-1e1b4b?style=for-the-badge&logo=spotify&logoColor=f9a8d4 |
| 200 | image/svg+xml | 0.4s | https://img.shields.io/badge/LinkedIn-Khadiq_Zarkasy-1e1b4b?style=for-the-badge&logo=linkedin&logoColor=7dd3fc |
| 200 | image/svg+xml | 0.5s | https://img.shields.io/badge/Lomba_Sihir-500724?style=for-the-badge&logo=spotify&logoColor=1db954 |
| 200 | image/svg+xml | 0.5s | https://img.shields.io/badge/Portfolio-Visit-2e1065?style=for-the-badge&logo=vercel&logoColor=c4b5fd |
| 200 | image/svg+xml | 0.7s | https://img.shields.io/badge/Spotify-My_Profile-1db954?style=for-the-badge&logo=spotify&logoColor=white |
| 200 | image/svg+xml | 0.9s | https://img.shields.io/badge/Spotify-Profile-120e24?style=for-the-badge&logo=spotify&logoColor=1db954 |
| 200 | image/svg+xml | 0.6s | https://img.shields.io/badge/TikTok-%40zrksyy53-120e24?style=for-the-badge&logo=tiktok&logoColor=7dd3fc |
| 200 | image/svg+xml | 0.6s | https://img.shields.io/badge/YOASOBI-312e81?style=for-the-badge&logo=spotify&logoColor=7dd3fc |
| 200 | image/svg+xml | 1.0s | https://komarev.com/ghpvc/?username=zrksyy&label=Profile%20views&color=7c3aed&style=for-the-badge |
| 200 | image/svg+xml | 1.1s | https://komarev.com/ghpvc/?username=zrksyy&label=Visitors&color=db2777&style=flat |
| 200 | text/html | 0.6s | https://open.spotify.com/user/31pvejhzjnt5m4xb5l6gkmrhhhze |
| 200 | text/html | 0.8s | https://portofolio-khadiq.vercel.app |
| 404 | http-error | 0.8s | https://raw.githubusercontent.com/zrksyy/zrksyy/output/github-contribution-grid-snake-dark.svg |
| 404 | http-error | 0.5s | https://raw.githubusercontent.com/zrksyy/zrksyy/output/github-contribution-grid-snake.svg |
| 200 | image/svg+xml | 0.6s | https://readme-jokes.vercel.app/api?theme=tokyonight |
| 200 | image/svg+xml | 0.6s | https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=C4B5FD&center=true&vCenter=true&width=680&height=42&lines=Informatics+Student+from+Indonesia;Java+%26+JavaScript+Developer;Building+anime-inspired+software;Blue+hydrangea%2C+midnight+code |
| 200 | image/svg+xml | 0.4s | https://skillicons.dev/icons?i=html,css,react&theme=dark |
| 200 | image/svg+xml | 0.4s | https://skillicons.dev/icons?i=java,js&theme=dark |
| 200 | image/svg+xml | 0.6s | https://skillicons.dev/icons?i=maven,git,github,netbeans,figma,vercel&theme=dark |
| 200 | image/svg+xml | 0.7s | https://skillicons.dev/icons?i=nodejs,sqlite&theme=dark |
| 200 | image/svg+xml | 0.3s | https://skillicons.dev/icons?i=rust&theme=dark |
| 200 | image/svg+xml | 1.0s | https://skillicons.dev/icons?i=windows,apple&theme=dark |
| 200 | image/svg+xml | 1.2s | https://streak-stats.demolab.com/?user=zrksyy&background=120E24&ring=F472B6&fire=F472B6&currStreakLabel=C4B5FD&sideLabels=E9E4FF&currStreakNum=F5F0FF&sideNums=F5F0FF&dates=A5B4FC&border=3B2D63&stroke=3B2D63 |
| 200 | text/html | 0.8s | https://website-pbo.vercel.app |
| 200 | text/html | 0.9s | https://www.instagram.com/zrk4sysy.docx/ |
| 403 | http-error | 0.5s | https://www.linkedin.com/in/khadiq-zarkasy-968363391/ |
| 200 | text/html | 1.4s | https://www.tiktok.com/@zrksyy53 |

> Note: two header badges (Informatics Student, Anime × Code) were adjusted
> after this sweep because the `graduationcap` Shields logo does not exist;
> the replacement badge URLs were re-checked individually and returned
> HTTP 200 SVG.

## Expected non-200 results

- **Snake SVGs — 404 (expected).** `raw.githubusercontent.com/zrksyy/zrksyy/output/...`
  cannot exist until the profile repo is pushed and the snake workflow runs
  once, creating the `output` branch. See `docs/SETUP.md` step 4.
- **LinkedIn — 403 (bot block).** LinkedIn blocks automated requests; the URL
  was supplied by the profile owner and the badge itself loads fine. Verify
  by clicking it in a normal browser after deployment.

## Services rejected during validation

- `github-readme-stats.vercel.app` (original stats host) → **HTTP 503**
  (public instance paused, project unmaintained). Replaced with
  `github-stats-extended.vercel.app` → HTTP 200 for stats, top-langs, and
  all four repo pins.
- `github-profile-trophy.vercel.app` (original trophy host) → **HTTP 402**.
  Replaced with `github-trophies.vercel.app` → HTTP 200.

## Repository facts verified

Public GitHub API (`/users/zrksyy/repos`) confirmed these repositories exist
and are featured with accurate descriptions: `Homeschooling_Project` (Java),
`Aiko_Bot` (JavaScript/Node.js), `AnimeStreamWeb` (JavaScript/React),
`Website_PBO` (HTML), plus `Portofolio`/`Portofolio-Khadiq` and
`spoify-player`. Star counts are rendered live by the pin cards, not
hard-coded. No phone number or student ID is included anywhere.

## Not tested (honest limitations)

- The snake and metrics workflows have **not** been executed — that requires
  pushing to GitHub, which is intentionally left to the owner.
- Final visual layout on github.com (desktop/mobile, light/dark) can only be
  confirmed after deployment; markup uses only GitHub-supported HTML
  (`div`, `img`, `picture`, `details`, tables) with no JS/CSS/iframes.
- Third-party widget uptime is outside this repo's control; fallbacks are
  documented in `docs/SERVICES.md`.
