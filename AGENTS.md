# Agent instructions: Barcelona Games website (published build)

These rules apply to every AI agent working in this repo, whichever tool it runs in (Claude Code, Codex, Antigravity, Cursor or another).

## Start of session

1. Read `STATUS.md`. It says what state the project is in and what to do next.
2. Read `ROADMAP.md` if the task is about new work.
3. Read `ARCHITECTURE.md` before changing structure, data models or deployment.

## Project rules

- **Run:** no command exists in this repo. It is prebuilt static output; serve the repo root with any static file server to preview it.
- **Test:** none. There are no tests here.
- **Build / deploy:** no build happens here. GitHub Pages serves the root of `main`, so a push to `main` changes the live site at https://playbarcelonagames.com. The build runs in a separate source project whose location is not recorded here (Unknown: confirm with owner).
- **Everything here is public.** The repo is public, and because of `.nojekyll` GitHub Pages serves every file as it is, Markdown included. `AGENTS.md` is reachable at `/AGENTS.md` on the live site, and so is any other file you add. Never write private business information, personal details, internal plans, client names, credentials or private links (for example a Google Drive link that is not meant to be public) into any file in this repo. Describe only what is already public on the site or evident from the repo structure.
- **This is generated output.** The HTML, the `index.txt` files next to it, and everything under `_next/` are produced by a Next.js static export. They are minified and tied together by hashed file names. Prefer changing the source project and exporting again. If you patch a file here by hand, say so in `STATUS.md`, because the next full export will overwrite the patch unless the same change is made in the source.
- **A page has two files.** Each route has `index.html` (first load) and `index.txt` (the payload Next.js uses for in-site navigation). A text change made in only one of them shows up inconsistently.
- **Do not rename or delete files under `_next/`, `draco/` or `scrollcraft/`.** Pages refer to them by exact path.
- **Do not remove `CNAME` or `.nojekyll`.** Without `CNAME` the custom domain stops working; without `.nojekyll` GitHub Pages stops serving the `_next/` folder.
- **Keep `robots.txt`, `sitemap.xml` and `llms.txt` in step with the pages.** Admin, thank-you and private pages are disallowed in `robots.txt` on purpose.
- **Do not force-push `main` and do not replace the whole tree** without checking that the docs and any hand-made patches are kept. History in this repo starts on 2026-11-28 with a single deploy commit.

## Where things live

- Built site and these docs: this repo.
- Site source (components, content, build config): not in this repo. Unknown: confirm with owner.
- Footage, design files, exports and business documents: the Google Drive folder linked in `README.md`. Do not commit large media. Only web-ready files that a page actually uses belong here; originals and unused takes belong in Drive.
- Secrets: never in the repo. Nothing here needs one: the site is static, and the admin pages ask for a key in the browser at the time of use. Where keys for the external services are kept: Unknown: confirm with owner.

## Session handoff (required)

Before ending any session in which something changed:

1. Update `STATUS.md`: the date, what now works, what is in progress, the next three steps in order, and any blocker.
2. Update `ROADMAP.md`: remove what shipped, add work you discovered.
3. Update `ARCHITECTURE.md` if the structure, data model or deployment changed.
4. Commit and push. Work that is not pushed does not exist for the next agent.

`STATUS.md` is a snapshot, not a diary: rewrite it rather than appending, and keep it under about 60 lines.
