# DayFrame-Web

This repository is the static brochure/marketing website for **DayFrame**, a
desktop-first app for Windows (Mac support is planned) that brings email, calendar, contacts,
and other personal-productivity modules together behind one familiar
shell with a glanceable, dynamically updating tile rail.

This repo contains only the marketing site — not the DayFrame application
itself. There is no build step, framework, or package manager involved; it's
hand-written HTML/CSS.

## Hosting

- Served via **GitHub Pages** from the `site/` directory.
- Custom domain: **getdayframe.app** (see `site/CNAME`).
- Deployment is handled by the GitHub Actions workflow in
  `.github/workflows/static.yml`, which publishes `site/` on pushes to `main`.

## Structure

- `site/index.html` — the single page of the site (hero, purpose, what's-new
  release section, module tile grid, preview-status section).
- `site/branding.html` — brand assets page: wordmarks, logo mark, colors and usage rules.
- `site/privacy.html`, `site/terms.html` — legal pages.
- `site/css/style.css` — all styling; brand colors and tile-rail theme are
  defined as CSS custom properties at the top of the file.
- `site/img/` — image assets (app screenshot, social share image, favicons).
- `site/img/brand/` — downloadable brand kit. The mark is a clean redraw (`dayframe-mark.svg`,
  plus PNG renders) of the app's tile-grid icon; the wordmarks are transparent light- and
  dark-background versions of the app repo's `docs/img/logo-wordmark.png`.
- `site/sitemap.xml` and `site/robots.txt` — SEO. Add every new page to the sitemap, and bump a
  page's `<lastmod>` when its content changes. Every page carries a `<link rel="canonical">`.
- `site/CNAME` — GitHub Pages custom domain configuration.

## Notes for future changes

- The site's visual identity intentionally mirrors the app's own tile-rail
  UI (bold blue gradient squares, dark navy background) — keep new sections
  and assets consistent with the palette in `style.css`.
- DayFrame 1.0 is a **public preview in the Microsoft Store**; the current build is
  1.0 Preview 7 (tag `v1.0.0-preview.7`, 2026-12-15, Store package 1.0.7.0)
  (https://apps.microsoft.com/detail/9MW9FNK1H1N3, Store ID `9MW9FNK1H1N3`). The site's
  download is Microsoft's `<ms-store-badge>` element, whose script and artwork load from
  `get.microsoft.com`. Each one wraps a plain Store link with a local copy of the badge
  (`site/img/ms-store-badge.svg`), which shows only when that script doesn't load.
  There is no public zip download: the source repo is private.
- When a new release ships, update the meta descriptions, the "What's new"
  section (eyebrow date, heading, feature cards), the module tile grid
  (`tile-live` on by default, `tile-optin` disabled by default, `tile-muted`
  planned) and the "Get DayFrame" section. Keep feature claims to what the
  GitHub release notes for that tag actually list, and merge release content only once the
  Store is serving that build.
