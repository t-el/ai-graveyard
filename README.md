# AI Graveyard & Oracle

Every day, one real AI claim, prediction or launch from 6–24 months ago, quoted exactly and graded against what actually happened: verdict + 0–10 score, plus a running leaderboard. Pipeline: **daily report + leaderboard entry → Hugo → GitHub Actions → GitHub Pages**.

Live: `https://t-el.github.io/ai-graveyard/`

Every day a new report lands in `content/reports/YYYY-MM-DD.md` on `main`, with commit message `report: YYYY-MM-DD`. That push triggers `.github/workflows/deploy.yml`, which builds with Hugo and deploys to GitHub Pages.

```
Report writer ──commit content/reports/YYYY-MM-DD.md──▶ main ──▶ GitHub Actions (hugo --minify) ──▶ GitHub Pages
```

## What's in the repo

| Path | What it does |
|---|---|
| `hugo.toml` | Site config: name, SEO, menus, palette defaults, monetization settings (empty = hidden on the public site). |
| `docs/report-style.md` | **The report spec**: front matter, section order, sourcing rules, safety line, checklist. |
| `content/reports/` | Daily reports. `2026-11-27.md` is the reference sample. Permalinks: `/reports/YYYY/MM/DD/`. |
| `data/leaderboard.yaml` | One entry per graded claim (append-only). Rendered and aggregated per claimant by `layouts/leaderboard.html` at `/leaderboard/` (`content/leaderboard.md`). |
| `content/about/`, `content/advertise.md` | About page and Advertise page (mailto `elkarroumytaha@gmail.com`). |
| `scripts/publish-report.sh` | Validates a report (front matter + required sections), build-checks it, commits and pushes. |
| `layouts/_partials/get_cover.html`, `get_cover_base.html`, `cover.html`, `templates/` | Auto-generated cover images and Open Graph / Twitter share tags. |
| `layouts/_partials/extend_head.html`, `extend_post_content.html` | Money blocks (AdSense, newsletter, sponsor, affiliates), rendered only when configured. |
| `layouts/_partials/social_icons.html`, `footer.html` | Subpath-safe RSS icon; footer without personal links. |
| `assets/css/extended/theme.css` | Gothic palette: charcoal, bone, oxblood and verdigris; Cinzel/Cormorant typography; verdict badges. |
| `assets/images/cover-base.png.b64` | Branded 1200×630 cover base, stored base64 and decoded by Hugo at build time. |
| `assets/fonts/*.ttf.b64` | Cormorant Garamond (SIL OFL, see `OFL.txt`), static instances, Latin subset, base64, decoded at build to paint the title and the `Verdict · score` line onto the tombstone cover. |
| `.github/workflows/deploy.yml` | Build and deploy to Pages on every push to `main`. PaperMod is checked out pinned to commit `118119693d8b5ac211b939775678310973bcb232` (no submodule; `themes/` is gitignored). |

Why base64 assets: the repo is managed through the GitHub API (text files only), so binary images and fonts are stored as `.b64` and decoded with `resources.FromString … encoding.Base64Decode` during the build. To change the cover, edit a PNG locally and run `base64 -w0 cover-base.png > assets/images/cover-base.png.b64`.

Built in: RSS (`/ai-graveyard/index.xml`, plus `/reports/index.xml` and per-tag feeds), `sitemap.xml`, `robots.txt`, tags, archive, search, reading time, share buttons.

## Cover images

Every report gets a cover (and matching `og:image` / `twitter:image`) automatically: Hugo paints the title and date onto the cover base. To use a custom image, put it under `static/images/` or `assets/images/` and set (no leading slash, so the `/ai-graveyard/` subpath stays intact):

```yaml
cover:
  image: "images/my-cover.png"
  alt: "Short description"
```

## Setup

1. Repo: `t-el/ai-graveyard` (public).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Actions → "Deploy Hugo site to GitHub Pages" → run (or push any commit). `baseURL` is injected by `actions/configure-pages`.

Daily writer: a scheduled Grok Bot routine picks one 6–24-month-old AI claim, verifies the quote and the outcome, writes the report per `docs/report-style.md`, and commits `content/reports/YYYY-MM-DD.md` **and** the appended `data/leaderboard.yaml` entry in one commit with message `report: YYYY-MM-DD`. Locally you can use:

```bash
scripts/publish-report.sh /path/to/draft.md            # date defaults to today (Africa/Casablanca)
NO_PUSH=1 scripts/publish-report.sh draft.md           # commit only
```

### Local development

```bash
git clone https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
(cd themes/PaperMod && git checkout 118119693d8b5ac211b939775678310973bcb232)
hugo server -D          # http://localhost:1313
```

## Monetization notes

Settings live in `[params.monetization]` in `hugo.toml`. A block renders only when its fields are filled in; empty means nothing appears on the public site.

1. **Newsletter**: set `newsletterAction` (Beehiiv, Buttondown, ConvertKit, MailerLite form action) and optionally `newsletterCTA`.
2. **Sponsors**: set `sponsorText` + `sponsorURL`. Never grade a current sponsor's claims. The `/advertise/` page is always public.
3. **Affiliates**: add `[[params.monetization.affiliates]]` entries (`name`, `url`, `blurb`); rendered with `rel="sponsored"` and a disclosure.
4. **AdSense**: after ~20–30 quality posts, set both `adsenseClient` and `adsenseSlotInArticle`. 

## Content policy

We grade claims, not people: verbatim quotes with links, sourced outcomes, a published rubric, and a corrections process. No characterizations of anyone's honesty or motives. See `docs/report-style.md` §8.
