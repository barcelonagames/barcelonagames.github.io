# Roadmap: Barcelona Games website (published build)

What comes next, in priority order. Shipped work is removed from here; `STATUS.md` records what works today.

## Now

- No plans are recorded in this repo. It holds built output only: there are no plan documents, no open pull requests, no other branches, and the minified output carries no TODO notes. Plans for the site, if written down, are in the source project or elsewhere (Unknown: confirm with owner).

## Next

- Nothing recorded.

## Later

Open items visible in the repo. None of them is confirmed as planned work.

- `games-action/README.md` describes a target library of 20 game photos (two per game for ten games). The folder holds only that README.
- `photos/weekend-games-2026/` holds only a `.gitkeep` file.
- The `road/` page describes the "Road to Games" game as closed for now.

## Not doing

- Nothing recorded.

## Suggestions (not yet agreed)

These come from the initial write-up on 2026-12-17, not from the owner.

- Record in `AGENTS.md` where the source project lives and the exact command that exports and deploys it, so any agent can make a change the right way.
- Decide whether these six docs should live here at all. They are public on the live site, and a full redeploy that replaces the tree would remove them. The source project may be the better home, with only a short pointer kept here.
- If the docs stay, add them to the disallow list in `robots.txt` so they are not indexed.
- Carry the hand-made changes to built files (see `STATUS.md`) back into the source project so the next export does not undo them.
- Reduce the repo size. Videos are about 144 MB of a 236 MB working tree. Some media files are not referenced by any page in the export; confirm they are unused, then move originals to Drive.
- Remove `.DS_Store` from the repo and add a `.gitignore`.
