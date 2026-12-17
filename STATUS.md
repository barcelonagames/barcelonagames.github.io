# Status: Barcelona Games website (published build)

_Last updated: 2026-12-17, by Claude Code (initial write-up from repo contents)_

## State

Active. The last commit to `main` was on 2026-12-14. The site is maintained by committing built files to `main`.

## What works today

- The repo is a complete static site set up for GitHub Pages at https://playbarcelonagames.com (custom domain in `CNAME`). The live site was not fetched for this write-up.
- 31 routes are published (plus the not-found page): the home page; company pages in English and Spanish; the Weekend Games page with its crew and memories pages; edition recaps, gallery, game rules and a newcomer guide; one trophy page; the "Road to Games" pages; registration and thank-you pages; and the privacy, participation-terms and photo-consent pages.
- `robots.txt`, `sitemap.xml` (15 URLs) and `llms.txt` are in place.
- Whether the forms, the external API and the admin pages work end to end cannot be checked from this repo: Unknown: confirm with owner.

## In progress

- Nothing is recorded as in progress. There are no branches other than `main`.

## Next steps

1. Record where the source project lives and how it exports and deploys to this repo (currently Unknown: confirm with owner), and write it into `AGENTS.md` and `ARCHITECTURE.md`.
2. Check that the changes made directly to built files since 2026-11-28 also exist in the source project, so the next full export does not undo them.
3. Decide whether these docs stay in this public repo, given that they are served on the live site and a full redeploy could remove them.

## Blockers and open questions

- Location of the site source and of the deploy script: Unknown: confirm with owner.
- Location of the source for the external API the pages call: Unknown: confirm with owner.
- Whether the deploy replaces the whole tree or history of `main` (history starts with a single deploy commit on 2026-11-28): Unknown: confirm with owner.

## Unmerged work

- None. No other branches and no open pull requests.

## Recent decisions

Taken from the commit history; reasons are not recorded.

- 2026-12-14: Added a privacy policy page at `/privacy/`.
- 2026-12-14: Simplified the company sports day page (`team-building/`) with reveal cards and host languages; made as a direct edit to the built files.
- 2026-12-03: Published seven Weekend Games highlight photos on the memories page and linked the full photo album.
- 2026-11-28: First deploy commit in this repo's history (390 files).
