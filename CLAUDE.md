# CLAUDE.md

## Project overview

Personal website for jokvalen.no, built with **Quartz v5** (not v4: config is `quartz.config.yaml`, there is no `quartz.config.ts` / `quartz.layout.ts`). Content is Markdown notes in `content/`, linked with `[[wikilinks]]`, and can be opened as an Obsidian vault. Deployed to GitHub Pages via `.github/workflows/deploy.yml` on push to `master`.

The old Jekyll site lives in `master`'s history. Quartz upstream is the `upstream` remote (branch `v5`).

## Dev commands

```bash
npm ci                          # install dependencies (first time)
npx quartz build --serve        # local preview on http://localhost:8080 (restart after editing quartz.config.yaml)
git pull upstream v5            # update Quartz
npm run images                  # regenerate favicon + social card (scripts/og/make-images.mjs)
```

## Custom code (everything else is stock Quartz)

- `quartz/static/home-graph.js` — full-size graph on the homepage (force-graph, data from `/static/contentIndex.json`). Clicking a node shows the note in an info box; "Åpne siden" only shows when the text is cut off.
- `content/index.md` — homepage intro text plus the graph markup and script tags.
- `quartz/styles/custom.scss` — homepage layout, info box, header bar, 800px note column.
- `quartz/cfg.ts` + `quartz/plugins/emitters/componentResources.ts` — added a `posthog-cookieless` analytics provider (own name, so upstream's `posthog` branch stays untouched), and a script that makes dark mode the default. These are core Quartz files, so expect merge conflicts here on `git pull upstream v5`.
- `quartz/components/Head.tsx` (core file, expect merge conflicts) — canonical link, homepage URL as `/` (not `/index`), `og:locale`, `og:type=profile` on Om meg, no title suffix on the homepage, `seoTitle` frontmatter override, and JSON-LD from `quartz/components/structuredData.ts` (WebSite + Person on the homepage, ProfilePage on Om meg). Keep the Person facts there in sync with `content/Om meg.md` and `content/llms.txt`.
- `content/robots.txt` and `content/llms.txt` — copied as-is to the site root.

## Decisions

- Minimal site on purpose: search, reader mode, explorer, sidebar graph, backlinks, table of contents, breadcrumbs, date and reading time are disabled. Date/reading time might come back for a future blog.
- `enableSPA: false` so the homepage graph script runs on every page load.
- Notes with `draft: true` are not published (old posts in `content/blogg/`).
- Meta descriptions: use `socialDescription` frontmatter, not `description` (note-properties would show `description` on the page). Only needed where the first paragraph makes a poor description, e.g. hub pages that are just link lists.
- Old Jekyll URLs (`/om/`, `/2013/06/06/….html` etc.) redirect via `aliases` frontmatter. `aliases` is left out of note-properties' visible fields for that reason.
- Social previews: the og-image plugin is off; every page shares one dark PNG card, `quartz/static/og-image.png` (PNG because LinkedIn handles WebP unreliably). The favicon (`quartz/static/icon.png`, also used for `favicon.ico`) is a small node graph matching the card.
- Titles: `pageTitleSuffix` is " – Jo Kvalen" (the name on LinkedIn); the homepage uses `seoTitle` instead.
- Name: "Jo Aleksander Bakke Kvalen" is the main name, "Jo Kvalen" the alternate (JSON-LD `alternateName`). Employers appear only as background; client work is described by industry.

## Open items

- Analytics: PostHog Cloud EU in cookieless mode (`cookieless_mode: 'always'`), so nothing is stored on the visitor's device and there is no consent banner. Only page views, page leave and three custom events (`outbound_link_clicked`, `graph_note_opened`, `graph_page_opened`); autocapture, replay, heatmaps, surveys and exception capture are off in the init call. The PostHog project needs "Cookieless server hash mode" and "Discard client IP data" turned on. Opt-out button `.analytics-optout` on `content/Personvern.md` (stores `denied` in localStorage `analytics-consent`; `respect_dnt` is on too). The privacy page is `unlisted: true`, so it stays out of the graph and sitemap; linked from the footer. Keep it in sync if tracking changes (new events, retention, provider).
- Amplitude was used until December 2026 (US project "jokvalen.no", appId 873031). The privacy page promised to delete it when no longer used: delete the Amplitude project once PostHog is live. The `AMP_*` cleanup in componentResources.ts can be removed after 2027-12, when the old cookies have expired.
