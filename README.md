# Barcelona Games website (published build)

The public website of Barcelona Games, a social sports club in Barcelona: beach games, Weekend Games retreats, and team building and retreats for companies. This repo holds only the built static site that GitHub Pages serves; it does not hold the source that generates it.

## Project resources

| Resource | Where |
|---|---|
| Source code | https://github.com/barcelonagames/barcelonagames.github.io (built output only; location of the site source: Unknown: confirm with owner) |
| Live site or app | https://playbarcelonagames.com (custom domain from `CNAME`; also https://barcelonagames.github.io/) |
| Media, assets and documents | Private Google Drive folder (not linked here because this repo is public) |
| Index of all projects | Kept in the owner's private hub repo |

## Run it locally

There is nothing to install or build here: no `package.json`, no build script, no tests. The repo root is a finished static export. To preview it, serve the repo root with any static file server and open `index.html` through it (pages use absolute paths such as `/_next/...`, so opening files straight from disk does not work).

To change the site properly, change the source project and export again. Where that project lives is not recorded in this repo: Unknown: confirm with owner.

## Docs in this repo

| File | Read it when |
|---|---|
| `STATUS.md` | Resuming work: current state and next steps |
| `ROADMAP.md` | Deciding what to build next |
| `ARCHITECTURE.md` | Changing how the project is structured |
| `AGENTS.md` | You are an AI agent: the rules for working here |
| `CLAUDE.md` | Claude-only additions to `AGENTS.md` |
| `games-action/README.md` | Working on the game photo library (naming rules and target list) |

Everything in this repo, these docs included, is public and served on the live site. See the rules in `AGENTS.md`.
