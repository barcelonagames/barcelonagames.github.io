# Architecture: Barcelona Games website (published build)

## Overview

This repo is the published output of a Next.js static export (App Router, React 18). There is no server and no build step here: GitHub Pages serves the files at the root of `main` as they are, under the custom domain in `CNAME`. Each route is a folder with an `index.html` for the first load and an `index.txt` payload that Next.js fetches for in-site navigation; shared JavaScript and CSS sit under `_next/static/` with hashed names. Anything dynamic (forms, registration, the admin pages, the crew wall) happens in the browser by calling external services.

The source project that produces this export is not in this repo. Where it lives: Unknown: confirm with owner. `games-action/README.md` refers to `/public/games/` and `/marketing/photo-gen-prompts.md`, paths that exist only in that source project.

## Stack

| Layer | Choice | Notes |
|---|---|---|
| Frontend | Next.js static export, React 18.3.1 | Exact Next.js version is not recorded in the output. three.js with the Draco decoder renders the 3D trophy model. `scrollcraft/scrollcraft.js` is a dependency-free scroll interaction script. |
| Backend / API | None in this repo | Pages call an external API on Vercel (`bg-road-api.vercel.app`: `/api/notify-lead`, `/api/community-words`, `/api/road`). Its source is not here: Unknown: confirm with owner. |
| Data | None in this repo | Data lives in the external services below. |
| Hosting / deploy | GitHub Pages, root of `main` | `.nojekyll` and `CNAME` at the root. No GitHub Actions workflow in the repo. |
| External services | Luma, Formspree, a Google Apps Script web app, Google Analytics, Microsoft Clarity, Google Fonts | Seen as URLs in the built HTML and JavaScript. Luma handles event registration; Formspree receives form submissions; the Apps Script URL is configured as a sheet webhook. |

## Layout

```
index.html, index.txt     Home page
404.html, 404/            Not-found page
_next/static/             Next.js build output: chunks/, css/, media/, and one build-id folder
CNAME, .nojekyll          GitHub Pages config: custom domain; serve files without Jekyll
robots.txt, sitemap.xml   Crawl rules and the list of indexable pages
llms.txt                  Plain-text summary of the site for AI assistants
google*.html              Google site verification file

for-companies/, team-building/, corporate-retreats/, olympic-company-retreat/
                          Company pages (English)
es/                       Spanish company pages: empresas/, team-building/, retiros-de-empresa/
                          (the last two each have a gracias/ thank-you page)
weekend-games/            Weekend Games retreat page, plus crew/ (crew wall) and memories/
                          (both noindex), and image folders batovi/, carousel/, venue/
first-edition/, edition-03/, gallery/, games/, meet-people-barcelona/
                          Community pages: edition recaps, photo gallery, game rules, newcomer guide
trophy/004/               Trophy page for one edition, with champions/, photos/, full/ and a photo zip
road/                     "Road to Games" browser game (noindex), with rules/, admin/, sprites/, seats/
register/, reserve/       Pages that send visitors to Luma to book
confirmation/, thanks/    Post-form pages (noindex)
admin/, community/admin/  Admin pages (noindex): admin/ only says the dashboard moved to Luma
privacy/, participation-terms/, photo-consent/
                          Legal pages

photos/                   Edition and community photos used by the pages
videos/                   Video files and their poster images
games/                    Game poster images (next to the games page)
games-action/             README for a planned photo library; no photos yet
downloads/                PDFs and a cover image offered for download
trophy/*.glb, *.stl       3D trophy and medal models
draco/                    Draco decoder files for the 3D model
booking-assets/, host/, logo/, sponsors/
                          Images for the booking pages, host portrait, logo, sponsor logos
og.jpg, og.png, og.svg, hero-community.jpg, favicon.svg
                          Social share images, a hero image and the favicon
```

## Key flows

1. **Page load.** The browser requests a route such as `/team-building/`. GitHub Pages returns `team-building/index.html`, which loads CSS from `_next/static/css/` and JavaScript from `_next/static/chunks/` (`webpack-*.js`, `main-app-*.js`, `app/layout-*.js`, then `app/team-building/page-*.js`). Later navigation inside the site fetches `<route>/index.txt` instead of a full page.
2. **Company enquiry.** Forms on the company pages post from the browser to Formspree. The shared layout chunk also holds an endpoint on the external API (`/api/notify-lead`) and a Google Apps Script web app URL (a `SheetSync` component is loaded by the layout). The visitor then lands on `thanks/` or an `es/.../gracias/` page.
3. **Event registration.** `register/` and `reserve/` link out to Luma. Nothing is stored in this repo.
4. **Admin and crew pages.** `community/admin/` and `road/admin/` show an "Admin key" field and call the external API with the key the user types; the key is not in the repo. `weekend-games/crew/` loads a `WeekendCrew` component (`_next/static/chunks/3859-*.js`) that reads and writes crew entries through an API URL or a Supabase REST endpoint passed to it as properties. No key for either is stored as a file in this repo.

## Data model

None in this repo. There is no database, schema or migration here. Form submissions, registrations, crew entries and game scores are held by the external services listed above; their schemas are not recorded in this repo (Unknown: confirm with owner).

## Environments and deployment

- One environment: production. GitHub Pages serves the root of `main` at https://playbarcelonagames.com (set by `CNAME`) and https://barcelonagames.github.io/. The Pages setting itself cannot be read from the repo; this is inferred from the layout and the absence of a workflow.
- Deploying is a commit to `main`. The first commit (2026-11-28, "Deploy 2026-11-28 15:46", 390 files) came from a deploy identity, which suggests a script in the source project copies the export here. The script is not in this repo: Unknown: confirm with owner.
- Environment variables: none are read here. Any build-time values were inlined into the output by the source project's build.

## Decisions worth knowing

- `.nojekyll` is present because GitHub Pages would otherwise skip folders that start with an underscore, including `_next/`.
- Routes use trailing slashes and one folder per route, so plain static hosting works without rewrite rules.
- `robots.txt` blocks admin, thank-you, registration and private pages, and lists AI crawlers explicitly as allowed on public pages. `llms.txt` exists for the same reason: to be found by AI assistants.
- Git history holds only the commits since 2026-11-28. Earlier history is not in this repo.
- Some commits after the first deploy change the built files directly (for example an edit to `team-building/index.html`). Those changes exist only here unless they were also made in the source project.
